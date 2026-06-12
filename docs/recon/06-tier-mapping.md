# 06 — Tier Mapping: 4-Tier Decision-Intelligence Platform → Existing Code

> **Phase 0.5 delta, read-only.** Maps the client's 4-tier vision (Tier 1 UAV/defence watch =
> MVP; Tier 2 critical materials & component risk; Tier 3 country risk; Tier 4 Info Hunter;
> plus cross-cutting layers) onto the upstream codebase, and feeds the revised phase plan in
> `05-feasibility-call.md`. Tier definitions are taken from the tasking — the in-repo
> `claude.md` still carries only the Phase-0 mission text; this file is the recorded mapping
> (flagged, not guessed).
>
> **Tags:** **KEEP** = exists, use as-is · **REUSE** = exists, repoint/re-weight/re-skin ·
> **REPLACE** = mechanism kept, content swapped · **NET-NEW** = does not exist, build.
> **Effort:** S ≈ ≤3 days · M ≈ 1–2 weeks · L ≈ 3+ weeks (per item, single engineer).

## 0. Headline finding

The 4-tier vision fits the fork **better than the Phase-0 lean-watch framing did**. Upstream
already contains working versions of what each tier needs at its core:

| Tier needs | Already in the codebase | Evidence |
|---|---|---|
| T2 materials risk | Critical-minerals RPC + supply-chain shock engine | `server/worldmonitor/supply-chain/v1/get-critical-minerals.ts`, `_minerals-data.ts` (Gallium, Germanium, Lithium, Cobalt, Rare Earths), `get-country-cost-shock.ts`, `_bilateral-hs4-lazy.ts` (Comtrade HS4) |
| T3 country risk | Two country-scoring engines + country cards | CII (`shared/cii-weights.ts`, `server/_shared/cache-keys.ts:69`) + resilience (`server/worldmonitor/resilience/v1/_dimension-scorers.ts`, `_indicator-registry.ts`, `get-resilience-ranking.ts`); `src/components/CountryDeepDivePanel.ts`, `CountryBriefPanel.ts`, `CountryTimeline.ts` |
| Scenarios | Queue-based scenario engine + geopolitical shock templates | `server/worldmonitor/scenario/v1/run-scenario.ts` (Redis `scenario-queue:pending`), templates in `server/worldmonitor/supply-chain/v1/scenario-templates.ts:44-104` (`taiwan-strait-full-closure`, `hormuz-tanker-blockade`, `us-tariff-escalation-electronics`, …) |
| Exposure tagging / T4 hook | Entity registry with alias/keyword/sector indexes | `src/config/entities.ts` (`ENTITY_REGISTRY`), `src/services/entity-index.ts` (byAlias/byKeyword/bySector/byType maps), `server/worldmonitor/sanctions/v1/lookup-entity.ts` |
| Reports | Daily digest/brief pipeline incl. email render | `scripts/seed-digest-notifications.mjs` (~2.9k lines), `scripts/lib/brief-compose.mjs`, `server/_shared/brief-render.js`, Resend delivery |

Consequence (Step 1 of the tasking): **commodity/macro modules are re-tagged KEEP-reuse** in
`01-module-inventory.md` — they are the Tier-2 substrate, and keeping them **dissolves the
Phase-0 proto-dependency risk**: `brief-story-context.ts:75-77` couples to market/economic via
Redis cache keys (`market:stocks-bootstrap:v1`, `market:commodities-bootstrap:v1`,
`economic:macro-signals:v1`), **not** generated proto types (grep over kept domains found zero
`generated/server/worldmonitor/{market,economic,trade}` imports). With the domains kept, the
keys stay seeded and no stub is needed.

---

## 1. Tier 1 — UAV/Defence Watch (THE MVP — unchanged scope + one thin hook)

The MVP is exactly the Phase-0 GO scope. Modules forming it:

| Capability | Module / files | Tag | Effort |
|---|---|---|---|
| Feed ingestion engine | `src/services/rss.ts`, `api/rss-proxy.js`, `shared/rss-allowed-domains.json`, `shared/source-tiers.json`, `scripts/ais-relay.cjs` (RSS/Telegram loops) | **KEEP** | — |
| Feed catalog → defence/UAV + CN/RU | `src/config/feeds.ts`, `server/worldmonitor/news/v1/_feeds.ts` (`lang` field), `data/telegram-channels.json` | **REPLACE** (content) | M |
| ~20 defence sources | OpenSky/military flights (`scripts/seed-military-flights.mjs`), ACLED/UCDP/GDELT (`seed-conflict-intel.mjs`, `seed-gdelt-intel.mjs`), OREF (`ais-relay.cjs:111`), AIS, MIRTA bases (`fetch-mirta-bases.mjs`), satellites, cables, GPS-jamming (`api/gpsjam.js`), sanctions (`seed-sanctions-pressure.mjs`), defence RSS — full list `02-data-sources.md` §A | **KEEP** | — |
| Map (flat + globe, self-hosted tiles) | `src/components/DeckGLMap.ts`, `GlobeMap.ts`, `src/config/basemap*.ts` (PMTiles), `map-layer-definitions.ts` pruned to defence layers (commodity/energy layers **deferred, not deleted** — Tier 2 reuses them) | **KEEP** / prune | S |
| i18n + CN/RU ingestion w/ local translation | `src/services/i18n.ts` (24 locales incl. zh/ru), `rss.ts:357-360` lang filter, OREF auto-translate pattern (`src/services/oref-alerts.ts`) generalised → `translateFeedItem()` via Ollama | **KEEP** + **NET-NEW (S–M)** | M |
| Ollama synthesis | `server/_shared/llm.ts:127` (ollama first), prompts `shared/brief-llm-core.js` domain-tuned, patch `scripts/lib/brief-llm.mjs:97` | **KEEP** + **REPLACE** (prompts) | S–M |
| Alerting (Slack/Telegram/email) | `scripts/notification-relay.cjs` channels; **decouple Convex entitlement gate** (`:126-159`) | **KEEP** + REPLACE gate | M |
| Variant: `defense` | new `src/config/variants/defense.ts` + `variant.ts:1-33` allowlist + `variant-meta.ts` | **REPLACE** | S |
| Self-host + egress lockdown | `docker-compose.yml`, `docker/`; the 3 egress removals (Umami `index.html:185`, Vercel `inject` `src/main.ts:850`, Google Fonts `index.html:285`) + preconnect strip (`index.html:274-280`) | **KEEP** + REPLACE | S |

### Thin "MGI exposure tagging" hook (the ONLY Tier-2/3 foretaste in the MVP)

Goal: every ingested item can carry an `mgi-exposure` tag so briefs/alerts already show
impact-on-MGI — **a dictionary + a scoring boost + a prompt line. Nothing more.**

| Piece | Hook point | Tag | Effort |
|---|---|---|---|
| Exposure dictionary (MGI products, platforms, components, named competitors, materials-of-interest as keywords/aliases) | New entries in `src/config/entities.ts` `ENTITY_REGISTRY` (schema already has `aliases`, `keywords`, `sector`, `type`) — matched via existing `src/services/entity-index.ts`; server-side mirror as a JSON keyword file following the `shared/diplomacy-keywords.json` precedent (consumed by `shared/brief-filter.js` keyword machinery) | **NET-NEW (data)** + **REUSE** (matcher) | S |
| Relevance boost | `computeImportanceScore()` in `server/worldmonitor/news/v1/list-feed-digest.ts:266-289` — add an exposure boost exactly like the existing diplomacy-flashpoint `+18` boost | **REUSE** (pattern) | S |
| Brief surfacing | One system-prompt line in `shared/brief-llm-core.js` ("flag direct relevance to <client> products/supply chain when present") + tag chip on brief cards | **REPLACE** (prompt) | S |
| Alert routing | Exposure tag as a rule predicate in `notification-relay.cjs` sensitivity matching (`:662-666`) | **REUSE** | S |

Total thin-slice effort: **S–M (≈2–4 days)**. The full exposure *model* (product→component→
material graph) is deliberately **not** in the MVP — see §5.1.

---

## 2. Tier 2 — Critical Materials & Component Risk (reuse commodity/macro)

Basis = the re-tagged commodity/macro modules. What exists, what gets repointed, what's new:

### 2a. REUSE as-is (the substrate)

| Module | Files | Tag |
|---|---|---|
| Critical minerals RPC + data | `server/worldmonitor/supply-chain/v1/get-critical-minerals.ts`, `_minerals-data.ts` (Ga, Ge, Li, Co, REE today) | **REUSE** |
| Commodity prices | `server/worldmonitor/market/v1/list-commodity-quotes.ts`, `get-cot-positioning.ts`, seeds `seed-commodity-quotes.mjs`, `seed-cot.mjs`, `shared/commodities.json` | **REUSE** |
| Macro/econ context | `server/worldmonitor/economic/v1/` (`get-fred-series*.ts`, `_bis-shared.ts`, `get-bis-*.ts`, IMF via `_seed-utils.mjs:750`, `get-macro-signals.ts`) | **REUSE** |
| Trade dependency | `_bilateral-hs4-lazy.ts` (UN Comtrade HS4 bilateral flows), `get-sector-dependency.ts`, `get-country-products.ts`, import-HHI in `server/worldmonitor/resilience/` (`COMTRADE_API_KEYS` rotation) | **REUSE** |
| Shock/cost modelling | `get-country-cost-shock.ts`, `get-multi-sector-cost-shock.ts`, `_multi-sector-shock.ts`, chokepoint suite (`get-chokepoint-*.ts`, `_portwatch-upstream.ts`) | **REUSE** |
| Map layers | `minerals`, `miningSites`, `processingPlants`, `commodityPorts`, `waterways`, `pipelines`, `storageFacilities` in `map-layer-definitions.ts` + `shared/mining-sites.js` | **REUSE** (re-enable for defense variant in Phase 2) |
| Sanctions/entity lookup | `server/worldmonitor/sanctions/v1/list-sanctions-pressure.ts`, `lookup-entity.ts` (OFAC SDN), `seed-fatf-listing.mjs` | **REUSE** |

### 2b. REPOINT (content/config change on existing machinery)

| Item | Where | Effort |
|---|---|---|
| Materials list → defence-relevant set: **titanium, tungsten, antimony, gallium/GaN feedstock, germanium, graphite, battery precursors (Li/Co/Ni), magnet REEs (Nd/Dy)** — Ga/Ge/Li/Co/REE present; **titanium & tungsten & antimony absent** from `_minerals-data.ts` (grep) | `_minerals-data.ts` + `shared/mining-sites.js` + minerals layer | M |
| Price coverage for those materials | `shared/commodities.json` + `seed-commodity-quotes.mjs` (Yahoo/AlphaVantage symbols where listed; minor-metals pricing is often non-exchange → INVESTIGATE source, e.g. trade-press RSS as proxy signal) | M |
| Semiconductors/RF/GaN, batteries as *news verticals* | New feed-catalog sections + `source-tiers.json` entries (SemiAnalysis-class outlets, supplier press) — pure catalog work on T1's REPLACE | S–M |
| Export controls as events | No dedicated export-control code exists (grep over `sanctions/`, `trade/` found none). Repoint: treat BIS Entity-List / EU-dual-use updates as a curated feed + keyword class in `list-feed-digest.ts`; sanctions domain renders pressure | S–M |
| HS4 dependency views for the above materials | `get-sector-dependency.ts` / Comtrade keys config | S |

### 2c. NET-NEW

| Item | What it is | Hook | Effort |
|---|---|---|---|
| **Material → component → MGI-product linking** | The mapping "gallium → GaN MMIC → datalink/EW module → MGI platform X" with per-edge confidence + source. This is the Tier-2 half of the exposure model (§5.1) | Extends the §1 entity registry; rendered in a new "component risk" panel (clone of an existing panel class, e.g. pattern of `CrossSourceSignalsPanel.ts`); scored via the same importance-boost path | **L** (model + data curation is the long pole, not code) |
| Component-risk rollup score | "Which MGI products are exposed to which active disruptions" — joins exposure model edges with live signals (minerals, chokepoints, sanctions, export-control events) | New RPC in `supply-chain/v1` following `get-country-cost-shock.ts` shape; **approximate-first**: weighted keyword/entity join, every score traceable to listed source items | **M–L** |

---

## 3. Tier 3 — Country Risk

### 3a. Already covered by the geopolitical core

| Capability | Files | Tag |
|---|---|---|
| Conflict events | ACLED/UCDP/GDELT seeds + `server/worldmonitor/conflict/v1/` | **KEEP** |
| Country instability scoring | **CII v8** — `shared/cii-weights.ts`, `api/_cii-risk-cache-keys.js`, `CII_RISK_SCORE_CACHE_KEYS` (`server/_shared/cache-keys.ts:69`), relay CII seed loop; 31 Tier-1 countries (`README.md:43`) | **REUSE** |
| Country structural scoring | **Resilience engine** — `server/worldmonitor/resilience/v1/_dimension-scorers.ts`, `_indicator-registry.ts`, `_pillar-membership.ts`, `get-resilience-ranking.ts`, `get-resilience-score.ts` | **REUSE** |
| Country cards / deep-dives | `src/components/CountryBriefPanel.ts`, `CountryBriefPage.ts`, `CountryDeepDivePanel.ts`, `CountryTimeline.ts`; AI country brief `server/worldmonitor/intelligence/v1/get-country-intel-brief.ts:74-99` | **REUSE** (re-skin) |
| Sanctions pressure per country | `list-sanctions-pressure.ts`, `seed-sanctions-pressure.mjs` (OFAC), `seed-fatf-listing.mjs` | **REUSE** |
| Choropleth map | `ciiChoropleth`, `resilienceScore` layers in `map-layer-definitions.ts` | **REUSE** |

### 3b. NET-NEW / REPOINT for Tier 3

| Item | What | Hook | Effort |
|---|---|---|---|
| Defence-relevant country lens | Re-weight CII/resilience dimensions toward what matters to MGI (export-control posture, defence-industrial activity, supplier presence, conflict proximity to suppliers/customers) | `shared/cii-weights.ts` + a new weight profile in `_macro-fiscal-weights.ts`-style module; **REUSE the engines, swap the weights** | M |
| Sanctions-as-events timeline | Sanctions *changes* as dated events in country cards + alerting (today sanctions render as pressure level, not event stream) | New seed diffing OFAC/EU lists → events into the digest pipeline (`list-feed-digest.ts` category) | M |
| Country card "MGI angle" section | Exposure-model join: suppliers/customers/competitors located in country X | Extends `get-country-intel-brief.ts` context (`brief-story-context.ts` pattern) once §5.1 exists | S–M (after exposure model) |
| Procurement/tender signals | INVESTIGATE — no procurement source exists upstream (USA Spending is US-only: `seed-usa-spending.mjs`). EU TED / national tender feeds = new sources | M (sources) |

---

## 4. Tier 4 — Info Hunter (NET-NEW, deliberately last, NOT designed here)

Per tasking: integration point + compliance flags only.

- **Integration point (the seam exists):** entity chips/clicks. The client-side entity index
  (`src/services/entity-index.ts` over `src/config/entities.ts`) identifies entities in
  rendered items; `server/worldmonitor/sanctions/v1/lookup-entity.ts` is the existing
  entity-lookup RPC shape; `src/components/SignalModal.ts` is the existing click-through
  surface; and `api/chat-analyst.ts` already streams **action events**
  (`{"action":{"type":"suggest-widget",…}}`, see file header) — an `investigate-entity`
  action type slots into that same event channel. **The hook is: entity-click → action event →
  hand off `{entityId, aliases, context}` to an external Info-Hunter service.** Nothing inside
  this codebase needs to know how the hunter works.
- **Keep it out-of-process:** Info Hunter should be a separate service behind that hook, so the
  monitor stays AGPL-clean, zero-egress by default, and the hunter can be switched off
  per-deployment.
- **Compliance flags (separate track, gate before any build):** GDPR/profiling rules for
  person-level investigation (lawful basis, DPIA), licensed-data terms (corporate registries,
  trade databases — most prohibit redistribution/caching), export-control/ITAR awareness on
  technical-data collection, and per-source ToS (scraping). These do **not** apply to Tiers
  1–3 (public OSINT feeds, aggregate data) and must not be allowed to leak requirements into
  the MVP.
- **Effort:** hook stub **S**; the hunter itself unestimated here (separate project).

---

## 5. Cross-cutting layers (thin slice in Phase 1, deepened per phase)

| # | Layer | Tag | Hook into existing code | Effort (thin → full) |
|---|---|---|---|---|
| 5.1 | **MGI exposure model** (products ↔ components ↔ materials ↔ suppliers ↔ competitors) | **NET-NEW** (data model + curation) | Thin slice = §1 dictionary in `ENTITY_REGISTRY` + `list-feed-digest.ts` boost + prompt line. Full = structured registry (JSON/SQLite) consumed by T2 linking (§2c), T3 country-angle (§3b), and synthesis context (`brief-story-context.ts` adds an `mgiExposure` bundle) | S → **L** (curation-heavy; engineering M) |
| 5.2 | **Knowledge graph** | **NET-NEW** (approximate-first) | Precursors exist: NER (`src/workers/ml.worker.ts`), entity co-occurrence + clustering (`src/workers/analysis.worker.ts`), vector store (`src/workers/vector-db.ts`), entity index. Approximate-first = **entity co-occurrence edge lists in Redis/SQLite with source-article refs per edge** (explainable: every edge cites its articles). NOT a graph DB, no inferred hidden links — that drifts toward T4 compliance territory | M → L |
| 5.3 | **Risk scoring engine** | **REUSE + extend** | Two engines exist (CII weights `shared/cii-weights.ts`; resilience `_dimension-scorers.ts` + `_indicator-registry.ts`). Extend = new weight profiles + an MGI-exposure dimension; importance scoring for items already in `list-feed-digest.ts:266-289` | S → M |
| 5.4 | **Predictive scenarios** | **REUSE + extend** | Engine exists: `scenario/v1/run-scenario.ts` (queued jobs), templates `supply-chain/v1/scenario-templates.ts` (Taiwan-strait, Hormuz, tariff-escalation already there), `forecast/v1/` (`get-forecasts.ts`, `trigger-simulation.ts`). "Explainable, not prophetic" = stay with **deterministic shock templates + LLM-narrated implications citing live data**, exactly the existing pattern; add defence-supply templates (e.g. "gallium export ban", "Black-Sea drone-component corridor closure"). Avoid probabilistic forecasting claims | S → M |
| 5.5 | **Reports (daily/weekly/monthly)** | **REUSE + parameterise** | Daily exists end-to-end: `scripts/seed-digest-notifications.mjs` → `scripts/lib/brief-compose.mjs` → `server/_shared/brief-render.js` → Resend/`RESEND_FROM_BRIEF` (`.env.example:442`). Weekly/monthly = cadence + window + audience parameters on the same pipeline; route via self-hosted SMTP instead of Resend for zero-SaaS (INVESTIGATE swap) | S → M |
| 5.6 | **Human-in-the-loop** | **NET-NEW** (small) | Precedents: `BRIEF_VALIDATOR_MODE` (`.env.example:774`), shadow A/B in `api/internal/brief-why-matters.ts` (`BRIEF_WHY_MATTERS_PRIMARY/SHADOW`), hallucination validators in `shared/brief-llm-core.js:232+`. Net-new = a review/approve queue (Redis list + small UI) gating outbound reports/alerts above a severity threshold | M |
| 5.7 | **Role-based filtering** | **NET-NEW** (mechanism exists as pattern) | The premium-gating + variant machinery is the pattern: per-layer `premium` flags (`map-layer-definitions.ts:16-24`), `PREMIUM_RPC_PATHS` (`src/shared/premium-paths`), variant panel allowlists (`src/config/variants/*`). Replace "free/pro" with internal roles (e.g. exec/analyst/engineering) sourced from reverse-proxy auth headers (Phase-1 auth decision in `05`), mapping role → panel/layer/feed/report visibility | M |

---

## 6. INVESTIGATE (carried into phase gates)

1. **Minor-metals pricing sources** (titanium sponge, tungsten APT, antimony, gallium) — most
   are not exchange-traded; Yahoo/AlphaVantage won't carry them. Candidate: trade-press feeds
   as qualitative signals; licensed price indices have redistribution terms (check before use).
2. **Export-control event source** — no structured public API for BIS Entity List / EU dual-use
   updates found in the codebase; likely curated RSS/scrape + manual tier. Confirm in Phase 2.
3. **Resend → self-hosted SMTP swap** for reports (5.5) to keep the zero-SaaS posture.
4. **`research/` domain disposition** — Phase 0 CUT it, but `seed-defense-patents.mjs`
   (PatentsView, defence/dual-use patents) is Tier-2/competitor-relevant. Confirm which RPC
   serves patents and keep that slice.
5. **Procurement/tender sources for T3** (EU TED etc.) — net-new sources, scope in Phase 3.
6. **Scenario template schema fit** for defence-supply scenarios — templates today are
   chokepoint/tariff-shaped (`scenario-templates.ts:20` schema); confirm it expresses
   export-ban-style shocks without schema change.
7. **`claude.md` refresh** — the tier vision should be written into the repo mission file at
   Phase-1 kickoff so future sessions don't work from the lean-watch framing.
