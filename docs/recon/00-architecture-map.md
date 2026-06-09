# 00 — Architecture Map

> **Phase 0 reconnaissance — READ-ONLY.** Upstream: `koala73/worldmonitor`, AGPL-3.0,
> Copyright (C) 2024–2026 Elie Habib (`LICENSE:1-2`). Fork goal: strip to a single-purpose,
> self-hosted, multilingual **defense/drone intelligence monitor** (see `claude.md`).
> All findings below are from code/config in this tree as of recon date.

## 0. TL;DR

World Monitor is a **vanilla-TypeScript SPA + Vite** real-time intelligence dashboard
(~254k LOC of TS across `src/`, `server/`, `api/`) that aggregates **65+ external data
providers** and **500+ RSS feeds** into a dual map (deck.gl flat + globe.gl 3D) and ~86
panels, with **AI-synthesised briefs**, **24-locale i18n**, cross-domain correlation, and
multi-channel alerting. It ships **6 site variants** from one codebase (`full`, `tech`,
`finance`, `commodity`, `happy`, `energy`) plus a **Tauri 2 desktop app**.

Crucially for the fork: **self-hosting, local-only AI, and multilingual ingestion are
already first-class, supported capabilities** — not features we have to invent. See
`05-feasibility-call.md` for the GO recommendation.

## 1. Tech stack (verified in `package.json`)

| Layer | Tech | Evidence |
|---|---|---|
| Frontend | Vanilla TS, Vite 6, Preact 10 (runtime), no state lib | `package.json:124,163`; `ARCHITECTURE.md:9` |
| Maps | `deck.gl` 9 + `maplibre-gl` 5 (flat), `globe.gl` 2 + three.js (3D), `pmtiles` 4, `supercluster` 8 | `package.json:134-165` |
| In-browser ML | `@xenova/transformers` 2 (Transformers.js), `onnxruntime-web` | `package.json:144,160` |
| Desktop | Tauri 2 (Rust) + Node.js sidecar | `package.json:104`; `src-tauri/` |
| AI / LLM | Ollama / Groq / OpenRouter / generic OpenAI-compat / Anthropic SDK | `server/_shared/llm.ts:127`; `package.json:129` |
| Contracts | Protocol Buffers (276 `.proto`) via **sebuf** framework + `buf` | `proto/`; `package.json:100`; `ARCHITECTURE.md:174` |
| API | 60+ Vercel Edge Functions (`api/`), bundled per-file | `ARCHITECTURE.md:122-127` |
| Cache | Redis (Upstash hosted **or** self-hosted via REST proxy) | `server/_shared/redis.ts`; `docker-compose.yml:72-104` |
| Auth/SaaS | Clerk (auth), Convex (backend), DodoPayments (billing) — **Pro-only, optional** | `convex/`; `api/create-checkout.ts` |
| Notifications | Telegram bot, Slack, Discord, Email (Resend), Web Push (VAPID) | `scripts/notification-relay.cjs` |
| Telemetry | Sentry, Vercel Analytics, Axiom, Umami, MCP telemetry — **all env-gated/removable** | see `03-egress-and-opsec.md` |

## 2. Deployment topology (from `ARCHITECTURE.md:56-68`, `docker-compose.yml`, `SELF_HOSTING.md`)

Two deployment models coexist:

**(A) Cloud (production worldmonitor.app):** Vercel (SPA + Edge Functions + middleware) →
Railway (AIS relay + seed crons) → Upstash Redis; Convex Cloud for contact/waitlist/billing;
Mintlify docs proxied at `/docs`; Tauri desktop binaries; GHCR container image.

**(B) Self-hosted (already documented in `SELF_HOSTING.md`):** a single `docker compose`
stack — `worldmonitor` (nginx + Node API under supervisord), `worldmonitor-redis`,
`worldmonitor-redis-rest` (Upstash-compatible REST proxy), `worldmonitor-ais-relay`. Seed
scripts run on the host and write to Redis. **"The app runs with no environment variables"**
(`README.md:76`); public sources work key-free.

```
Browser/Desktop ──fetch /api/*──► Edge Funcs (Vercel)  ──┐
                                  or Node API (Docker)   ├─► Upstash/local Redis ◄── seed-*.mjs / ais-relay
                          Railway/local AIS relay ───────┘        (writes cache + seed-meta:<key>)
                                  ▲
        65+ upstream providers (Finnhub, ACLED, UCDP, OpenSky, GDELT, NASA FIRMS, AIS, ...)
```

## 3. Frontend architecture (from `ARCHITECTURE.md:72-114`, verified)

- **Entry** `src/main.ts` (60.7 KB): inits Sentry (`:35`), Vercel Analytics (`:850`), meta
  tags, runtime fetch patches (`:858-860`), theme; constructs `App`.
- **`App.init()`** (`src/App.ts`, 92 KB) runs 8 phases: storage+i18n → ML worker → sidecar
  wait → two-tier bootstrap hydration → layout → UI components → parallel data load →
  smart-poll refresh loop.
- **Component model**: all panels extend a `Panel` base class (`src/components/`, 164 files);
  debounced `setContent(html)`, event delegation, resizable spans persisted to localStorage.
- **Dual map**: `DeckGLMap.ts` (7,267 lines, WebGL flat) and `GlobeMap.ts` (3,594 lines, 3D
  globe). Layer registry in `src/config/map-layer-definitions.ts` (≈55 layers) with
  per-renderer + per-variant + premium gating.
- **State**: no external store; a mutable `AppContext` object; URL state sync via
  `src/utils/urlState.ts`.
- **Workers**: `analysis.worker.ts` (Jaccard clustering + correlation), `ml.worker.ts`
  (ONNX embeddings/sentiment/summarisation/NER), `vector-db.ts` (IndexedDB vector store).

## 4. Backend / API architecture (from `ARCHITECTURE.md:118-168`, verified)

- **`api/`** (117 endpoint files, 47 domain dirs): self-contained Vercel Edge Functions.
  Two kinds — proto-generated **domain gateways** (`api/<domain>/v1/[rpc].ts` via
  `server/gateway.ts:createDomainGateway`) and **hand-written operational** endpoints
  (auth, checkout, MCP, bootstrap, health, notifications).
- **`server/`** (335 `.ts`, 34 domain dirs under `server/worldmonitor/`): bundled *into*
  edge functions at deploy. `server/_shared/` holds Redis, rate-limit, **LLM routing**,
  caching, usage telemetry.
- **Edge constraint**: `api/*.js` cannot import `../src/` or `../server/`; enforced by
  `tests/edge-functions.test.mjs` + pre-push esbuild check (`AGENTS.md:104-107`).
- **Caching**: 4-layer (bootstrap seed → in-memory → Redis `cachedFetchJson` coalescing →
  upstream), tiered TTLs (fast 5m … daily 24h), ETag/304.

## 5. Proto/RPC contract system

`proto/` (276 `.proto`, 34 services) → `buf generate` → `src/generated/{client,server}/`
+ OpenAPI specs. sebuf `(sebuf.http.config)` annotations map RPCs to HTTP. CI enforces
freshness (`.github/workflows/proto-check.yml`). **This is the largest single coupling**:
removing a domain means deleting its proto + regenerating; see risk notes in `05`.

## 6. Data pipeline

`/api/bootstrap` batch-reads cached keys; SPA hydrates in two tiers. **Seed scripts**
(`scripts/seed-*.mjs`, 149 of them) fetch upstream → transform → `atomicPublish()` to Redis
with `seed-meta:<key>` for freshness. The Railway/local **AIS relay** (`scripts/ais-relay.cjs`)
runs continuous loops (AIS, OpenSky, OREF sirens, RSS proxy, market/UCDP/GPSJAM seeds).
`api/health.js` grades every key OK/STALE/WARN/EMPTY against `maxStaleMin`.

## 7. Desktop (CUT candidate)

Tauri 2 Rust shell (`src-tauri/src/main.rs`) manages tray + keyring secrets + spawns a Node
**sidecar** (`src-tauri/sidecar/local-api-server.mjs`) that loads `api/` handlers locally and
forces IPv4. `src/services/runtime.ts:installRuntimeFetchPatch()` reroutes `/api/*` to the
sidecar. Coupling to the SPA is **weak/gated** (≈21 files behind `isDesktopRuntime()`); web
deploy is unaffected if Tauri is removed.

## 8. Top-level directory roles (every dir + key root files — see `01-module-inventory.md` for KEEP/CUT)

| Path | One-line role |
|---|---|
| `api/` | 117 Vercel Edge Function endpoints (47 domains) + `_*.js` shared helpers (CORS, rate-limit, API key, relay, sentry). |
| `server/` | Server-side code bundled into edge funcs: `_shared/` (redis, llm, rate-limit, usage), `gateway.ts`, `router.ts`, `worldmonitor/<domain>/` handlers (34 domains). |
| `src/` | Browser SPA: `app/`, `components/` (164), `config/` (53, incl. `variants/`), `services/` (188), `workers/`, `locales/` (24), `generated/`, `types/`, `utils/`. |
| `src-tauri/` | Tauri 2 Rust desktop shell + Node `sidecar/`. **CUT.** |
| `proto/` | 276 protobuf service definitions (sebuf) + `buf.yaml`/`buf.gen.yaml`. |
| `shared/` | Cross-platform JSON/JS configs: `rss-allowed-domains.json` (SSRF allowlist), `source-tiers.json`, `brief-*.js` (synthesis core), markets/crypto/geography data. |
| `scripts/` | 280 files: 149 `seed-*.mjs`, `ais-relay.cjs` relay, `notification-relay.cjs`, `translate-locales.mjs`, build/lint/audit helpers, `scripts/package.json`. |
| `data/` | Static datasets: `telegram-channels.json` (OSINT), `israeli-localities-he-en.json` + `oref-threat-translations-he-en.json` (bilingual He→En), `gamma-irradiators*.json`. |
| `convex/` | 74 files — Convex backend (users, entitlements, alertRules, notificationChannels, payments, followedCountries). **Pro/SaaS only.** |
| `consumer-prices-core/` | Standalone Postgres-backed price service (own Railway deploy). **CUT (non-defense).** |
| `blog-site/` | Static marketing blog built into `public/blog/`. **CUT.** |
| `pro-test/` | Separate Pro marketing site (own Clerk/Dodo/Sentry). **CUT.** |
| `docs/` | Mintlify docs site + `docs/data-sources.mdx`, `docs/architecture.mdx`. |
| `deploy/` | `nginx/brotli-api-proxy.conf` (edge proxy config). |
| `docker/` | Self-host build: `Dockerfile`, `nginx.conf*`, `supervisord.conf`, `redis-rest-proxy.mjs`, `Dockerfile.redis-rest`, `build-handlers.mjs`. **KEEP (self-host backbone).** |
| `workers/` | Cloudflare Worker `api-cors-preflight` for `api.worldmonitor.app`. **CUT (cloud infra).** |
| `e2e/` | Playwright specs (theme, circuit-breaker, runtime-fetch, visual regression). |
| `tests/` | `node:test` unit/integration suite (server handlers, cache keys, edge-fn guardrails). |
| `plans/`, `todos/` | Internal planning/notes. |
| `src/generated/` | Proto-generated client/server stubs (DO NOT EDIT). |
| **Root files** | `index.html` (SPA shell + telemetry/preconnects — see `03`), `middleware.ts` (bot filtering, OG), `vite.config.ts` (64.9 KB build config + PWA), `vercel.json` (12.9 KB headers/CSP/routes), `docker-compose.yml` + `Dockerfile*` (self-host + relay + seed bundles), `nixpacks.toml` (Railway relay build), `Makefile` (proto gen), `.env.example` (38.7 KB — full source/cred inventory), `package.json`, `tsconfig*.json`, `biome.json`, `playwright.config.ts`, `claude.md`/`CLAUDE` mission file, `ARCHITECTURE.md`, `AGENTS.md`, `README.md`, `SELF_HOSTING.md`, `DEPLOYMENT-PLAN.md`, `LICENSE` (AGPL-3.0 — **untouched**). |

## 9. Subsystem cross-reference

| Subsystem | Primary files | Detail report |
|---|---|---|
| Feed/source ingestion | `shared/rss-allowed-domains.json`, `shared/source-tiers.json`, `src/config/feeds.ts`, `server/worldmonitor/news/v1/_feeds.ts`, `api/rss-proxy.js`, `scripts/ais-relay.cjs`, `src/services/rss.ts`, `scripts/seed-*.mjs` | `01`, `02` |
| AI synthesis | `server/_shared/llm.ts`, `shared/brief-llm-core.js`, `shared/brief-filter.js`, `server/worldmonitor/intelligence/v1/`, `scripts/lib/brief-llm.mjs`, `src/workers/ml.worker.ts` | `01`, `03`, `04` |
| Map rendering | `src/components/DeckGLMap.ts`, `GlobeMap.ts`, `src/config/map-layer-definitions.ts`, `src/config/basemap*.ts` | `01` |
| i18n / multilingual | `src/services/i18n.ts`, `src/locales/*.json`, `src/services/rss.ts` (lang filter), `src/services/summarization.ts`, `src/services/oref-alerts.ts`, `scripts/translate-locales.mjs` | `04` |
| Alerting | `scripts/notification-relay.cjs`, `scripts/seed-digest-notifications.mjs`, `server/worldmonitor/news/v1/list-feed-digest.ts`, `api/slack/`, `api/discord/` | `01` |
| Variant config | `src/config/variant.ts`, `src/config/variants/*.ts`, `src/config/variant-meta.ts`, `src/config/index.ts` | `01`, `05` |
| Auth/users | `src/services/clerk.ts`, `server/auth-session.ts`, `convex/` | `01`, `03` |
