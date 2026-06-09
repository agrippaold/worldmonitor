# 05 — Feasibility Call: GO vs PIVOT

## Verdict: **GO — fork-and-strip.** (High confidence)

Fork `koala73/worldmonitor` and strip it to a single self-hosted defense/drone variant.
**Do not rebuild greenfield.** The three defining requirements of the target —
(1) fully self-hostable, (2) AI synthesis/translation 100% local, (3) multilingual with
first-class CN/RU — are **already supported, first-class capabilities** in this codebase, not
gaps we'd have to fill. The valuable engine (multi-source ingestion → relevance scoring → AI
brief synthesis → dual map → 24-locale i18n → multi-channel alerting → defense data
integrations) is **modular and extractable**; the entanglement that exists is with cleanly
**removable** concerns (non-defense variants, Pro/billing, desktop, telemetry, marketing),
each gated behind variant config, env flags, or `isDesktopRuntime()`/auth checks.

## Why GO (grounded in Steps 1–5)

| Target requirement | Already present? | Evidence |
|---|---|---|
| Self-hostable on client infra | **Yes, documented** | `docker-compose.yml` (app+Redis+REST-proxy+relay), `SELF_HOSTING.md`, "runs with no env vars" (`README.md:76`). |
| Local-only AI (Ollama, zero external) | **Yes, default-capable** | `server/_shared/llm.ts:127` `PROVIDER_CHAIN=['ollama','groq','openrouter','generic']` — Ollama first; external keys unset ⇒ no external AI. One patch: `scripts/lib/brief-llm.mjs:97`. |
| Zero telemetry/egress achievable | **Yes, small change set** | All telemetry env-gated off except 3 unconditional sites (Umami `index.html:185`, Vercel `inject` `main.ts:850`, Google Fonts `index.html:285`); web-API redirect no-ops off `*.worldmonitor.app` (`runtime.ts:143-145`). See `03` §9. |
| Multilingual incl. CN/RU | **Yes, scaffolding present** | 24 locales incl. complete `zh`+`ru` (`i18n.ts:15`); per-feed `lang` filtering (`rss.ts:357-360`); auto-translate precedent (OREF, `oref-alerts.ts`). See `04`. |
| Defense/drone data sources | **Yes, ~20 already wired** | ACLED, UCDP, OpenSky military flights, GDELT, OREF, AIS, MIRTA bases, satellites, submarine cables, GPS-jamming, defense RSS. See `02` §A. |
| Domain-tunable synthesis | **Yes, prompt-driven** | Prompts are editable strings (`shared/brief-llm-core.js:21-26,172-199`); scoring config-driven (`list-feed-digest.ts`). |
| One-variant strip path | **Yes, by design** | 7 variants from one tree; `VITE_VARIANT`, `src/config/variants/`, clean detection (`variant.ts:1-33`). Adding `defense` is a trodden path. |
| Map self-hostable | **Yes** | PMTiles offline (`basemap.ts:7-10,31-32`); no Mapbox token. |
| License posture | **Compliant** | AGPL-3.0; internal-only use needs no distribution; `LICENSE` preserved. |

**The greenfield alternative is strictly worse.** Rebuilding would mean re-creating: a
dual WebGL map (deck.gl flat + globe.gl 3D, ~11k lines), a 24-language i18n layer with RTL, a
500-feed ingestion pipeline with SSRF allowlisting + tiering + ML classification, an
LLM-provider-routed brief synthesis engine with caching/dedup, in-browser ONNX ML, and ~20
defense data integrations (ACLED/UCDP/OpenSky/GDELT/AIS/OREF/MIRTA…) that already work offline.
That is many engineer-months to reach parity the fork has on day one.

## Honest counter-arguments (and why they don't flip the call)

- **Scale / strip surface is large** (~254k LOC TS, 117 API endpoints, 34 server domains, 276
  protos, 149 seed scripts). *Mitigation:* removal is mechanical and additive-safe — delete
  CUT domains + their protos, regenerate, prune variants/panels. The proto codegen (`buf`) and
  edge-bundle guardrail tests make breakage loud, not silent.
- **Pro/SaaS coupling** (Convex 74 files, Clerk, DodoPayments). *Mitigation:* confirmed **not
  required for the core dashboard** — free read-only needs no auth (per Area-G recon). They
  only gate Pro features; CUT them. The single real rebuild is **decoupling alerting from the
  Convex entitlement gate** (`notification-relay.cjs:126-159`) — bounded work.
- **`brief-llm.mjs:97` pins OpenRouter** for digest prose. *Mitigation:* one-line change.
- **Desktop coupling** (~21 files behind `isDesktopRuntime()`). *Mitigation:* coupling is
  weak/gated; web deploy already runs without Tauri.

None of these touch the core engine; all are addressed in the phased plan.

## Phased plan

### Phase 1 — Strip the CUT list (make it boot as a lean web SPA)
**Goal:** one `full`-derived build with all non-defense/SaaS/desktop/telemetry surfaces removed,
still typechecks, builds, and serves via Docker.

- **Remove:** `src-tauri/`, `pro-test/`, `blog-site/`, `consumer-prices-core/`, `workers/`,
  `plans/`, `todos/`; non-defense domains in `api/` + `server/worldmonitor/` (`market`,
  `economic`, `trade`, `consumer-prices`, `giving`, `positive-events`, `research`) + their
  `proto/` definitions; Pro/billing endpoints (`api/create-checkout.ts`, `customer-portal.ts`,
  `referral/`, `product-catalog.js`, `download.js`, `mcp*`); `convex/`, `src/services/clerk.ts`,
  `billing.ts`, `checkout.ts`, `webmcp.ts`; telemetry (`api/_sentry-*.js`,
  `@sentry/browser`/`@vercel/analytics` from `main.ts`, Umami from `index.html`).
- **Edit:** `package.json` (drop Clerk/Convex/Dodo/Sentry/Vercel/AWS deps + variant/desktop/blog
  scripts); `vite.config.ts`; run `make generate`; fix typecheck fallout in `data-loader.ts`,
  panel registry, `src/config/`.
- **Risk:** **proto/codegen blast radius** — kept domains (intelligence/forecast) may import CUT
  domains' generated types via `brief-story-context.ts`; may need a thin `market` context stub.
  Spike this first. **Effort: 1–2 weeks.**

### Phase 2 — Re-point feed catalog, domain-tune synthesis, add CN/RU
**Goal:** the content becomes defense/drone-specific and multilingual.

- **Feeds:** rebuild `src/config/feeds.ts` + `server/worldmonitor/news/v1/_feeds.ts` around
  defense/drone/military-tech + competitor + civilian-drone outlets; add CN/RU sources
  (`lang:'zh'`/`'ru'`, `stateAffiliated`, `propagandaRisk`); extend
  `shared/rss-allowed-domains.json` + `shared/source-tiers.json` + `data/telegram-channels.json`.
- **Synthesis:** retune prompts in `shared/brief-llm-core.js` (defense lexicon, designations),
  adjust `list-feed-digest.ts` scoring weights/keywords for drone/defense relevance.
- **Local translation:** generalise OREF auto-translate (`oref-alerts.ts`) into
  `translateFeedItem()` routed to Ollama via `llm.ts:194-199`; add `*-zh-en.json`/`*-ru-en.json`
  glossaries; hook into `rss.ts`. Re-point `translate-locales.mjs` to Ollama. (Detail in `04` §5.)
- **Map:** prune `map-layer-definitions.ts` to defense layers; create `variants/defense.ts` +
  register in `variant.ts`/`variant-meta.ts`/`config/index.ts`.
- **Risk:** translation quality + propaganda-source handling (label, don't suppress); CN/RU feed
  reachability from client egress (may need relay/proxy). **Effort: 2–3 weeks.**

### Phase 3 — Self-host hardening, alerts, branding
**Goal:** production-ready internal tool with zero external egress and working alerts.

- **Egress lockdown:** execute `03` §9 items 1–9 (fonts, preconnects, analytics, PMTiles tiles,
  local-LLM pinning); add a CI egress test asserting no `worldmonitor.app`/analytics hosts in the
  built bundle.
- **Alerts:** decouple `notification-relay.cjs:126-159` from Convex (internal-trust or a small
  local store for `alertRules`/`notificationChannels`); keep Telegram/Slack/email/web-push
  delivery (these are intentionally external per channel choice).
- **Auth (optional):** if the JV wants access control, front the SPA with reverse-proxy SSO /
  basic-auth rather than re-adding Clerk.
- **Branding:** `index.html` SEO/JSON-LD, theme/favicons, `README`/`ARCHITECTURE`/`AGENTS`/
  `SELF_HOSTING` re-docs; **leave `LICENSE` + AGPL/copyright notices intact**.
- **Risk:** alert state persistence choice; CSP parity between `docker/nginx*.conf` and removed
  `vercel.json`. **Effort: 1.5–2 weeks.**

**Total to a usable internal defense monitor: ~5–7 weeks** of focused work, versus
many months for greenfield parity.

## Top risks (whole effort) & mitigations

1. **Proto/sebuf prune coupling** (highest) — kept domains importing CUT generated types.
   *Mitigate:* Phase-1 spike maps the dependency graph; keep thin context stubs if needed.
2. **Alerting ↔ Convex decoupling** — the one genuine rebuild. *Mitigate:* scope to a small
   local entitlement store; internal tool can default to "all internal users authorised."
3. **AGPL hygiene** — keep `LICENSE`, copyright headers, and source-availability for internal
   users. *Mitigate:* internal-use-only is the simplest compliant posture; never relicense.
4. **Upstream drift** — diverging from a fast-moving upstream. *Mitigate:* this is an internal
   product, not a tracking fork; cherry-pick security fixes deliberately.
5. **CN/RU source reliability & bias** — state-affiliated propaganda. *Mitigate:* the schema
   already has `propagandaRisk`/`stateAffiliated`; label and weight, don't hide.

## One-line answer
**GO.** The engine is extractable and the hard parts (self-host, local AI, multilingual, defense
data) already exist; the work is removal + re-pointing + a single alerting decouple — far cheaper
and lower-risk than greenfield.
