# 01 — Module Inventory (KEEP / CUT / REPLACE / INVESTIGATE)

> Disposition legend — **KEEP**: core to a defense monitor, port as-is. **CUT**: remove
> (non-defense variant, SaaS, desktop, telemetry, marketing). **REPLACE**: keep the
> mechanism, swap the content (feeds, prompts, branding). **INVESTIGATE**: decide after a
> spike. Decisions are scoped to the *target* = one self-hosted defense/drone variant with
> local AI. Citations are `path` or `path:line`.
>
> **Phase 0.5 revision (tier mapping, see `06-tier-mapping.md`):** commodity/macro modules
> (`market/`, `economic/`, `trade/` domains, commodity seeds/data, FRED/IMF/BIS) are
> **re-tagged CUT → KEEP-reuse**: they are the substrate of Tier 2 (critical materials &
> component risk). Side effect: this **dissolves the proto-dependency risk** flagged in §D.3 —
> `brief-story-context.ts:75-77` couples to these domains via Redis cache keys only
> (no generated-type imports), so keeping them seeded removes the need for stubs.
> Rows below carry a "(P0.5)" marker where the disposition changed. Tier-1 MVP scope is
> unchanged — kept-for-reuse modules are *retained, not shipped* in the MVP variant.

## A. Top-level directories

| Module | Path | Disp. | Why | Key deps / coupling |
|---|---|---|---|---|
| Edge API endpoints | `api/` (117 files, 47 domains) | **KEEP+CUT mix** (P0.5) | Keep defense-relevant domains (conflict, military, maritime, aviation, cyber, intelligence, news, natural, seismology, radiation, infrastructure, sanctions, imagery, webcam, forecast, scenario, displacement, unrest, supply_chain, shipping, thermal, wildfire, health) **+ KEEP-reuse `market/`, `economic/`, `trade/` (Tier-2 substrate: commodity quotes, FRED/IMF/BIS macro, Comtrade dependency)**. CUT consumer-prices/giving/positive-events domains (research: see §D.6) + `create-checkout`, `customer-portal`, `referral`, `product-catalog`, `download`, `og-story`, `story`. | `_*.js` helpers (KEEP `_cors`,`_rate-limit`,`_api-key`,`_relay`,`_rss-*`; CUT `_sentry-*`). Per-file esbuild bundling. |
| Server domain handlers | `server/worldmonitor/` (34 domains) | **KEEP+CUT mix** (P0.5) | Mirrors `api/`. Keep the defense set **+ KEEP-reuse `market/` (commodity quotes, COT), `economic/` (FRED/BIS/IMF macro signals), `trade/` — basis for Tier 2 materials/component risk (`06-tier-mapping.md` §2)**; CUT `consumer-prices/`, `giving/`, `positive-events/` (`research/`: keep defense-patents slice, §D.6). | `server/_shared/` (redis, llm, rate-limit). Bundled into edge funcs. |
| Shared server libs | `server/_shared/` | **KEEP** (1 REPLACE) | `redis.ts`, `gateway.ts`, `router.ts`, `llm.ts` are the engine. `llm.ts:127` already lists Ollama first → local AI ready. | `usage.ts` (Axiom) → see `03`; gate stays off. |
| Browser SPA | `src/` | **KEEP** (heavy internal CUT) | The dashboard. Keep `app/`, `components/` (defense panels), `config/`, `services/`, `workers/`, `locales/`, `types/`, `utils/`. | Internal pruning of finance/market/crypto/happy panels + services. |
| Map components | `src/components/DeckGLMap.ts`, `GlobeMap.ts` | **KEEP** | Self-hostable WebGL maps; no Mapbox token (`basemap.ts`). PMTiles offline-capable. | `deck.gl`, `maplibre-gl`, `globe.gl`, `pmtiles`. |
| Map layer registry | `src/config/map-layer-definitions.ts` | **REPLACE (prune)** (P0.5) | ≈55 layers w/ variant filtering (`:109-150`). Keep defense layers (bases, conflicts, military, ais, gpsJamming, satellites, cables, nuclear, irradiators, hotspots, displacement, ucdpEvents, protests); **defer (don't delete) commodity/energy layers (`minerals`, `miningSites`, `processingPlants`, `commodityPorts`, `waterways`, `pipelines`, `storageFacilities`) — re-enabled for Tier 2**; drop finance/happy layers. | `getLayersForVariant()`. |
| Variant config | `src/config/variants/` (7 files) | **REPLACE** (P0.5) | Add `defense.ts`; keep `base.ts`. CUT `finance.ts`, `happy.ts`, `tech.ts`; **`commodity.ts` + `energy.ts` re-tagged KEEP-reuse as donor configs for Tier-2 panels/layers (not shipped as variants)**; `full.ts` becomes the basis for `defense`. | `src/config/index.ts` re-exports active variant. |
| Variant detection | `src/config/variant.ts` (`:1-33`), `variant-meta.ts` | **REPLACE** | Add `defense` to allowlist + hostname rule; set SEO/meta. | hostname / `VITE_VARIANT` / localStorage. |
| Services | `src/services/` (188 files) | **KEEP+CUT mix** | Keep `rss.ts`, `i18n.ts`, `summarization.ts`, `oref-alerts.ts`, `bootstrap.ts`, `runtime.ts`, map/data services. CUT `clerk.ts`, `billing.ts`, `checkout.ts`, `webmcp.ts`, market/crypto/finance services. | `clerk.ts`/`billing.ts` import `@sentry/browser`. |
| Web workers | `src/workers/` | **KEEP** | `ml.worker.ts` (ONNX, runs in-browser, no egress), `analysis.worker.ts` (clustering/correlation), `vector-db.ts`. Local AI/ML already client-side. | `@xenova/transformers`, `onnxruntime-web`. |
| Locales | `src/locales/` (24 JSON) | **KEEP** | 23 languages + en incl. `zh.json`, `ru.json`, `ar.json` already complete. | `i18next`; `i18n.ts:15`. |
| Generated stubs | `src/generated/` | **KEEP (regenerate)** | Proto output. Regenerate after pruning domains. | `make generate`, `buf`. |
| Protobuf contracts | `proto/` (276 protos, 34 svcs) | **KEEP+CUT mix** | Delete protos for CUT domains, regenerate. Largest mechanical coupling. | sebuf v0.11.0 plugins; `proto-check.yml` CI. |
| Shared data/config | `shared/` | **KEEP+REPLACE** (P0.5) | KEEP `brief-*.js` (synthesis core), `geography.js`, `country-*.json`, `rss-allowed-domains.json` (**REPLACE contents** → defense+CN/RU domains), `source-tiers.json` (**REPLACE**). **KEEP-reuse `commodities.json` + `mining-sites.js` (Tier-2 materials); `stocks.json` INVESTIGATE (competitor-watch scope)**. CUT `crypto/etfs/defi/stablecoins` JSON. | used by edge funcs + relay + seeds. |
| Seed scripts | `scripts/seed-*.mjs` (149) | **KEEP+CUT mix** (P0.5) | Keep defense seeds (military-flights, conflict-intel, gdelt-intel, fire-detections, sanctions, climate-news, displacement, cyber-threats, prediction-markets, military-bases, portwatch, defense-patents). **KEEP-reuse commodity/macro seeds (commodity-quotes, cot, market-quotes, fred/bis-based, jodi, gie/entso-e, comtrade/import-hhi, resilience) — Tier-2/3 substrate (`06` §2–3)**. CUT crypto/gulf/grocery/bigmac/consumer-price/happy seeds. | `_seed-utils.mjs`, Redis. |
| Relay service | `scripts/ais-relay.cjs` + `Dockerfile.relay` | **KEEP** | AIS + OpenSky + OREF + RSS proxy + Telegram OSINT. Self-hostable container (`docker-compose.yml:61`). Optional (`_relay.js:8` returns null w/o `WS_RELAY_URL`). | `ws`, `telegram`, `RELAY_SHARED_SECRET`. |
| Notification relay | `scripts/notification-relay.cjs`, `seed-digest-notifications.mjs` | **KEEP+REPLACE** | Alert/digest engine (Telegram/Slack/Discord/Email/WebPush). **REPLACE** the fail-closed Convex entitlement gate (`:126-159`) with internal-auth/no-gate. | Convex `/relay/entitlement`, Upstash, Resend, VAPID. |
| i18n translate tool | `scripts/translate-locales.mjs` | **REPLACE** | Backfills UI locales via Claude Haiku (`:41`, `ANTHROPIC_API_KEY`). Re-point to local Ollama for zero external AI. | Anthropic SDK. |
| Docker self-host | `docker/`, `docker-compose.yml`, `Dockerfile` | **KEEP** | The self-host backbone (nginx + Node API + Redis + REST proxy). Already works key-free. | supervisord, `redis-rest-proxy.mjs`. |
| Deploy nginx | `deploy/nginx/` | **KEEP** | brotli api-proxy config. | — |
| Desktop shell | `src-tauri/` | **CUT** | Out of scope (no desktop binaries). Coupling weak/gated (`runtime.ts:609`). | Tauri, sidecar. |
| Convex backend | `convex/` (74 files) | **CUT/INVESTIGATE** | Stores users/entitlements/alertRules/channels/payments. **Not required for core dashboard** (free read-only needs no auth). INVESTIGATE: alertRules/notificationChannels storage must be re-homed (local DB/JSON) if self-hosted alerts are wanted. | Convex Cloud, Clerk, Dodo. |
| Consumer prices | `consumer-prices-core/` | **CUT** | Standalone Postgres price service; non-defense. | own Railway, Postgres. |
| Blog site | `blog-site/` | **CUT** | Marketing blog. `postinstall` builds it (`package.json:33`) — remove hook. | own deps. |
| Pro marketing | `pro-test/` | **CUT** | Separate Pro sales site w/ its own Clerk/Dodo/Sentry. | Clerk, Dodo, Sentry. |
| Cloudflare worker | `workers/api-cors-preflight/` | **CUT** | Owns CORS for `api.worldmonitor.app` (cloud infra we won't run). | Cloudflare. |
| Docs site | `docs/` | **CUT/KEEP mix** | CUT Mintlify marketing build; KEEP `docs/data-sources.mdx` as a source reference; KEEP new `docs/recon/`. | Mintlify. |
| E2E tests | `e2e/` | **KEEP (prune)** | Keep runtime-fetch + map + theme; drop variant-specific finance/commodity specs. | Playwright. |
| Unit tests | `tests/` | **KEEP (prune)** | Keep edge-fn guardrail, cache-key, handler tests for kept domains. | `node:test`. |
| Plans/todos | `plans/`, `todos/` | **CUT** | Upstream project notes, not code. | — |

## B. Key root files

| File | Disp. | Why |
|---|---|---|
| `LICENSE` | **KEEP (untouched)** | AGPL-3.0, Elie Habib. Internal use compliant; copyleft preserved. |
| `index.html` | **REPLACE** | Strip Umami (`:185`), Sentry/Clerk/api.worldmonitor preconnects (`:274-279`), Google Fonts (`:285`); re-brand SEO/JSON-LD (`:71-150`). See `03`. |
| `src/main.ts` | **REPLACE** | Remove Sentry init (`:35`) + Vercel `inject()` (`:850`); keep runtime/theme/i18n bootstrap. |
| `middleware.ts` | **KEEP (simplify)** | Bot filtering + OG. Drop social-OG story routes tied to marketing. |
| `vite.config.ts` | **KEEP (edit)** | 64.9 KB build/PWA config. Remove Google-Fonts SW cache rule (`:900`); keep PMTiles/offline. |
| `vercel.json` | **CUT/INVESTIGATE** | Vercel-specific routing/CSP/headers. Not used in Docker self-host (nginx owns headers). Keep as reference for CSP parity. |
| `docker-compose.yml` + `Dockerfile*` | **KEEP** | Self-host + relay + seed-bundle images. |
| `nixpacks.toml` | **CUT** | Railway relay build (cloud). |
| `Makefile` | **KEEP** | Proto generation (`make generate`). |
| `.env.example` | **REPLACE** (P0.5) | Trim to defense sources + local-LLM + self-host secrets **+ keep Tier-2 keys (FRED, EIA, IMF, GIE/ENTSO-E, COMTRADE, WTO, ALPHA_VANTAGE)**; drop Dodo/Clerk/Convex/Axiom/Sentry sections. See `02`/`03`. |
| `package.json` | **REPLACE** | Drop `@clerk/clerk-js`, `@dodopayments/convex`, `dodopayments-checkout`, `convex`, `@sentry/browser`, `@vercel/analytics`, `@vercel/og`, `@aws-sdk/client-s3`; drop variant build scripts + `blog` postinstall + desktop scripts. |
| `claude.md` (mission) | **KEEP** | Fork charter. |
| `ARCHITECTURE.md`, `AGENTS.md`, `README.md`, `SELF_HOSTING.md` | **REPLACE** | Re-document for the single defense variant. |
| `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `DEPLOYMENT-PLAN.md` | **KEEP/REPLACE** | Keep AGPL/security posture; re-point project URLs. |

## C. Subsystem deep-dive notes (with file:line)

**Feed ingestion (KEEP mechanism, REPLACE catalog).**
`src/config/feeds.ts` (client catalog, variant-keyed) + `server/worldmonitor/news/v1/_feeds.ts`
(`VARIANT_FEEDS`, per-feed `lang`) are the catalogs. SSRF allowlist `shared/rss-allowed-domains.json`
(≈338 domains). Tiers `shared/source-tiers.json` (T1 wire → T4 aggregators). Fetch path:
`api/rss-proxy.js` (direct or relay fallback for blocked domains) → `src/services/rss.ts`
`fetchFeedWithClassification()` → ML classify → Redis (`feed:v2:<scope>`). Telegram OSINT in
`scripts/ais-relay.cjs` + `data/telegram-channels.json`.

**AI synthesis (KEEP, already local-capable).**
Provider routing `server/_shared/llm.ts:27-103` (per-provider creds), `:127`
`PROVIDER_CHAIN = ['ollama','groq','openrouter','generic']`, `:153-171` `resolveProviderChain`,
`:194-199` `callLlmTool` (default groq) / `callLlmReasoning` (default openrouter).
Prompts in `shared/brief-llm-core.js:21-26` (`WHY_MATTERS_SYSTEM`), `:172-199`
(`WHY_MATTERS_ANALYST_SYSTEM_V2`), `:69-80` (user template); country brief prompt
`server/worldmonitor/intelligence/v1/get-country-intel-brief.ts:74-99`. Batch cron
`scripts/lib/brief-llm.mjs:97` **hardcodes `skipProviders=['ollama','groq']`** (pins OpenRouter)
— must change for local-only. In-browser ML `src/workers/ml.worker.ts` (no egress).

**Map (KEEP).** `src/config/basemap.ts:7-10,31-32` PMTiles (`VITE_PMTILES_URL`) + OpenFreeMap
fallback (`:18-19`); `basemap-styles.ts:23-28` registers `pmtiles://`. No Mapbox token.

**Variants (REPLACE).** Detection `variant.ts:1-33`; registration via `src/config/index.ts`;
adding `defense` = new `variants/defense.ts` + allowlist entry + meta + hostname rule.

**Alerting (KEEP + REPLACE gate).** Scoring `list-feed-digest.ts` `computeImportanceScore`
(severity 55% / tier 20% / corroboration 15% / recency 10% + diplomacy boost). Delivery
`notification-relay.cjs` channels (`:320-658`). Pro gate `:126-159` (Convex, fail-closed) →
REPLACE with internal trust for an internal tool.

**Auth (CUT for core; REPLACE if internal SSO wanted).** Clerk client `src/services/clerk.ts`;
server `server/auth-session.ts`. Core dashboard needs **no auth** (free read-only). Pro gating
is the only consumer. INVESTIGATE: a thin internal auth (reverse-proxy SSO / basic-auth) if the
client wants access control — far smaller than Clerk+Convex.

## D. INVESTIGATE backlog (resolve in Phase 1 spikes)

1. **Alert state without Convex** — where to persist `alertRules` / `notificationChannels`
   (local SQLite/JSON vs. minimal Convex self-host). Needed only if self-hosted alerts ship.
2. **`scripts/lib/brief-llm.mjs:97`** OpenRouter pin — confirm safe to switch to Ollama for
   digest prose without quality regression.
3. **Proto prune blast radius — RESOLVED (P0.5).** Verified: kept domains import **zero**
   generated types from `market`/`economic`/`trade` (grep over intelligence, forecast,
   scenario, news, resilience, supply-chain). The only coupling is Redis cache keys
   (`brief-story-context.ts:75-77`: `market:stocks-bootstrap:v1`,
   `market:commodities-bootstrap:v1`, `economic:macro-signals:v1`) — and those domains are
   now KEEP-reuse for Tier 2, so the keys stay seeded and no stub is needed. Residual
   (small): the same check before cutting `consumer-prices`/`giving`/`positive-events`
   protos — these are leaf domains, low risk.
4. **`middleware.ts` + `vercel.json` CSP** vs. `docker/nginx*.conf` CSP parity when fonts
   are self-hosted and telemetry hosts removed.
5. **Desktop-gated panels** (`isDesktopRuntime()`, ≈21 files) — confirm each kept panel
   degrades cleanly to web-only after `src-tauri/` removal.
6. **`research/` domain (P0.5)** — CUT overall, but `scripts/seed-defense-patents.mjs`
   (PatentsView defence/dual-use patents) is Tier-2/competitor-relevant; identify the RPC
   that serves it and keep that slice.
