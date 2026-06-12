# 05 — Feasibility Call: GO vs PIVOT

> **Phase 0.5 revision:** the client vision is now a **4-tier decision-intelligence platform**
> (T1 UAV/defence watch = MVP · T2 critical materials & component risk · T3 country risk ·
> T4 Info Hunter) with cross-cutting layers (MGI exposure model, knowledge graph, risk
> scoring, scenarios, reports, human-in-the-loop, roles). The tier→code mapping is in
> `06-tier-mapping.md`; this file's plan is extended to four sequential phases. **The GO
> stands — and strengthens**: the larger vision reuses *more* of the fork (scenario engine,
> two country-scoring engines, critical-minerals RPC, entity registry all already exist).
> Tier 1 remains the MVP and is **not** expanded; later tiers are retained-not-shipped code
> plus phased additions.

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
  edge-bundle guardrail tests make breakage loud, not silent. *(P0.5: the strip is also now
  smaller — `market`/`economic`/`trade` are retained for Tier 2, see `01` and `06` §0. The
  `brief-story-context.ts` coupling concern is **resolved**: cache-key-level only, zero
  generated-type imports from those domains in kept code.)*
- **Pro/SaaS coupling** (Convex 74 files, Clerk, DodoPayments). *Mitigation:* confirmed **not
  required for the core dashboard** — free read-only needs no auth (per Area-G recon). They
  only gate Pro features; CUT them. The single real rebuild is **decoupling alerting from the
  Convex entitlement gate** (`notification-relay.cjs:126-159`) — bounded work.
- **`brief-llm.mjs:97` pins OpenRouter** for digest prose. *Mitigation:* one-line change.
- **Desktop coupling** (~21 files behind `isDesktopRuntime()`). *Mitigation:* coupling is
  weak/gated; web deploy already runs without Tauri.

None of these touch the core engine; all are addressed in the phased plan.

## Phased plan (P0.5 — four sequential phases mapping to the four tiers; NOT parallel)

Cross-cutting layers (`06` §5) follow the rule: **thin slice in Phase 1, deepened in each
later phase** — never built speculatively ahead of the tier that needs them.

### Phase 1 — Tier 1 MVP: UAV/defence watch (the only "must ship")
**Goal:** one `defense` variant, self-hosted, zero external AI/telemetry, defence/UAV + CN/RU
feeds, Ollama synthesis, alerting, and a *thin* MGI-exposure tag — and nothing more.

- **Strip the CUT list — EXCEPT commodity/macro** (`market/`, `economic/`, `trade/` domains,
  commodity seeds/data and `commodity.ts`/`energy.ts` donor configs are *retained, not
  shipped*; their panels/layers simply aren't in the `defense` variant). Remove: `src-tauri/`,
  `pro-test/`, `blog-site/`, `consumer-prices-core/`, `workers/`, `plans/`, `todos/`;
  `consumer-prices`/`giving`/`positive-events` domains (+ protos, regenerate; `research/` —
  keep the defense-patents slice, `01` §D.6); Pro/billing/MCP endpoints; `convex/`,
  `src/services/clerk.ts`, `billing.ts`, `checkout.ts`, `webmcp.ts`; `package.json` SaaS deps.
- **Repoint feeds** to defence/UAV/military-tech + competitor + civilian-drone outlets, with
  CN/RU sources (`lang:'zh'/'ru'`, `stateAffiliated`, `propagandaRisk`) in
  `src/config/feeds.ts` + `server/worldmonitor/news/v1/_feeds.ts` +
  `shared/rss-allowed-domains.json` + `shared/source-tiers.json` + `data/telegram-channels.json`;
  local-LLM feed translation via the generalised OREF pattern (`04` §5).
- **Domain-tune synthesis:** prompts in `shared/brief-llm-core.js`, scoring keywords/weights in
  `list-feed-digest.ts`.
- **Thin MGI-exposure tagging** (`06` §1): exposure dictionary as `ENTITY_REGISTRY` entries
  (`src/config/entities.ts`) + keyword JSON (diplomacy-keywords pattern), an exposure boost in
  `computeImportanceScore()` (`list-feed-digest.ts:266-289`), one prompt line, tag chip,
  alert-rule predicate. **2–4 days, no product→component graph yet.**
- **Self-host hardening:** the 3 unconditional egress removals (Umami `index.html:185`, Vercel
  `inject` `src/main.ts:850`, Google Fonts `index.html:285` → self-hosted fonts) + preconnect
  strip (`index.html:274-280`); the `scripts/lib/brief-llm.mjs:97` ollama patch; Convex-decouple
  for alerting (`notification-relay.cjs:126-159` → internal trust / small local store);
  PMTiles tiles; reverse-proxy auth if access control is wanted; re-brand; `LICENSE` untouched.
- **Modules touched:** `src/config/*`, `server/worldmonitor/news/`, `shared/*`, `index.html`,
  `src/main.ts`, `scripts/notification-relay.cjs`, `scripts/lib/brief-llm.mjs`, `proto/` (leaf
  cuts only), `package.json`, `docker/`.
- **Top risks:** scope creep from later tiers into the MVP (hold the line: exposure *tagging*
  only); CN/RU feed reachability/translation quality (label propaganda, don't suppress);
  alert-state persistence choice. **Effort: ~5–7 weeks.**

### Phase 2 — Tier 2: critical materials & component risk (reuse commodity/macro)
**Goal:** materials/components watch on the retained substrate (`06` §2).

- **Re-enable** commodity/macro panels + map layers (`minerals`, `miningSites`,
  `processingPlants`, `commodityPorts`, …) inside the `defense` variant; reuse
  `get-critical-minerals.ts`, commodity quotes/COT, FRED/BIS/IMF macro, Comtrade dependency
  (`_bilateral-hs4-lazy.ts`, `get-sector-dependency.ts`), cost-shock RPCs.
- **Repoint:** extend `_minerals-data.ts` + `shared/mining-sites.js` to the defence set
  (titanium, tungsten, antimony absent today — verified); price symbols in
  `shared/commodities.json` (minor-metals pricing → INVESTIGATE, `06` §6.1); semis/RF-GaN/
  battery feed verticals; export-control updates as curated feed + keyword class (`06` §2b).
- **Net-new:** material→component→MGI-product linking on the entity registry + a
  component-risk rollup RPC (approximate-first, source-traceable; `06` §2c).
- **Modules touched:** `server/worldmonitor/supply-chain/`, `market/`, `economic/`,
  `shared/commodities.json`, `mining-sites.js`, feed catalogs, `src/config/variants/defense.ts`
  (panel/layer additions), new exposure-model data files.
- **Top risks:** **exposure-model curation is the long pole** (domain knowledge from MGI, not
  code); minor-metals price-data licensing; export-control source quality.
  **Effort: ~4–6 weeks engineering + ongoing curation.**

### Phase 3 — Tier 3: country risk (extend the geopolitical core)
**Goal:** country cards + scoring with an MGI lens (`06` §3).

- **Reuse:** CII (`shared/cii-weights.ts`) + resilience engine
  (`_dimension-scorers.ts`, `_indicator-registry.ts`, `get-resilience-ranking.ts`), country
  cards (`CountryDeepDivePanel.ts`, `CountryBriefPanel.ts`, `get-country-intel-brief.ts`),
  choropleth layers — re-weighted toward defence-relevant dimensions.
- **Net-new:** sanctions-as-events timeline (diff OFAC/EU lists → digest events); country-card
  "MGI angle" section (exposure-model join); procurement/tender sources (INVESTIGATE, `06` §6.5).
- **Modules touched:** `shared/cii-weights.ts`, `server/worldmonitor/resilience/`,
  `sanctions/`, `intelligence/v1/get-country-intel-brief.ts`, country panels.
- **Top risks:** score explainability (keep every number traceable to indicators — the
  resilience engine already works this way); double-counting between CII and resilience
  profiles. **Effort: ~3–4 weeks.**

### Phase 4 — Tier 4: Info Hunter (net-new, compliance-gated, LAST)
**Goal:** only the integration seam from this codebase; the hunter is a separate project.

- **Hook (S):** entity-click → `investigate-entity` action event via the existing entity index
  (`src/services/entity-index.ts`), `SignalModal.ts`, and the `api/chat-analyst.ts` action-event
  channel; hand off `{entityId, aliases, context}` to an external service (`06` §4).
- **Compliance gate BEFORE build:** GDPR/DPIA for person-level investigation, licensed-data
  redistribution terms, export-control awareness, per-source ToS. These requirements stay
  quarantined in Tier 4 — they must not leak into Tiers 1–3.
- **Modules touched (this repo):** entity index + modal + action-event plumbing only.
- **Top risks:** compliance scope; keeping the hunter out-of-process so the monitor stays
  AGPL-clean and zero-egress by default. **Effort: hook S; hunter unestimated (separate).**

**Total to the shippable MVP (Phase 1): ~5–7 weeks** — unchanged from Phase 0, since the
commodity/macro retention shrinks the strip while the thin exposure tag adds days, not weeks.
Full four-tier build-out: roughly **3–4.5 months** of engineering beyond the MVP, dominated by
exposure-model curation, **plus** the separately-scoped Tier-4 service.

## Top risks (whole effort) & mitigations (P0.5)

1. **MVP scope creep** (new highest) — the 4-tier vision tempting Tier-2/3 work into Phase 1.
   *Mitigate:* the only tier foretaste allowed in the MVP is the thin exposure *tag*
   (dictionary + boost + prompt line); everything else waits for its phase.
2. **MGI exposure-model curation** — the product→component→material mapping is domain
   knowledge, not code; it gates Tier 2's value. *Mitigate:* approximate-first with per-edge
   sources/confidence; schedule MGI engineering time as a dependency, start curation during
   Phase 1.
3. **Alerting ↔ Convex decoupling** — the one genuine rebuild. *Mitigate:* scope to a small
   local store; internal tool can default to "all internal users authorised."
4. **AGPL hygiene** — keep `LICENSE`, copyright headers, and source-availability for internal
   users; keep Tier 4 out-of-process. *Mitigate:* internal-use-only posture; never relicense.
5. **CN/RU source reliability & bias** — state-affiliated propaganda. *Mitigate:* the schema
   already has `propagandaRisk`/`stateAffiliated`; label and weight, don't hide.
6. **Upstream drift** — diverging from a fast-moving upstream. *Mitigate:* internal product,
   not a tracking fork; cherry-pick security fixes deliberately.
7. **Proto/sebuf prune coupling** — *downgraded from #1*: resolved for `market`/`economic`/
   `trade` (kept for Tier 2; cache-key coupling only, zero generated-type imports — `01` §D.3).
   Residual: repeat the grep before cutting the leaf domains (`consumer-prices`, `giving`,
   `positive-events`).

## One-line answer
**GO.** The engine is extractable, the hard parts (self-host, local AI, multilingual, defence
data) already exist, and the 4-tier vision *increases* reuse — scenario engine, country scoring,
critical minerals, and entity registry are already in the tree. Ship the Tier-1 MVP in ~5–7
weeks, then layer Tiers 2–4 on retained code, with Tier 4 compliance-gated and last.
