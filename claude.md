# CLAUDE.md — MGI Strategic Intelligence Platform (WorldMonitor fork)

## What this is
A self-hosted, multilingual decision-intelligence platform for the MGI Italia JV
(MGI Engineering x Vigilar Group). Built by forking WorldMonitor (koala73/worldmonitor,
AGPL-3.0) and stripping/extending it. Internal tool, MGI as client zero. Not resold (yet).

NOT "another OSINT dashboard". Thesis: less noise, every signal tied to "impact on MGI +
suggested action". A signal becomes a decision by passing through MGI's own exposure model
(components/materials, suppliers, target countries, programs, competitors).

## Status
- Phase 0 reconnaissance: DONE. Decision = GO (fork-and-strip). See docs/recon/00..05.
- Current step: tier-mapping delta (read-only, docs/recon only) -> then Phase 1 Tier 1 MVP build.

## The 4 tiers (product scope — built IN ORDER, not all at once)
- Tier 1 — UAV & Defence Tech Watch  <- THE MVP. Multilingual observatory: competitor +
  new armaments/military tech + civilian drone tech, map, alerts, daily brief.
- Tier 2 — Critical Materials & Component Risk  (gallium, titanium, RF/GaN, batteries...)
- Tier 3 — Geopolitical & Country Risk
- Tier 4 — Supplier / Sanctions Intelligence (Info Hunter)  <- net-new, last, compliance-gated.
Cross-cutting (built thin in Tier 1, deepened later): MGI exposure model, knowledge graph,
risk scoring, reports (daily/weekly/monthly), human-in-the-loop validation, role-based filtering.

## Hard constraints (every phase)
- SCOPE DISCIPLINE: the MVP is Tier 1 only, plus a THIN slice of the MGI exposure model so even
  the MVP says "impact on MGI", not generic news. Do NOT build Tiers 2-4 in the MVP.
- PUBLIC OSINT ONLY. Never classified, non-public, or export-controlled (ITAR/UK/EU) data.
- SELF-HOSTED on infra MGI controls. Zero external egress is a feature.
- LOCAL AI ONLY: Ollama for synthesis/translation, no external AI calls (Groq/OpenRouter
  optional, off by default).
- MULTILINGUAL, first-class CN + RU (translation local via the LLM).
- EXPLAINABLE, NOT PROPHETIC: risk scores and scenarios must be sourced, confidence-tagged,
  human-validated. No "magic number", no unqualified predictions to a Board.
- PRESERVE the LICENSE (AGPL) and all attribution. Internal use = compliant.

## Recon facts that drive the build (confirmed in docs/recon)
- Local AI already default: server/_shared/llm.ts:127 PROVIDER_CHAIN = ['ollama','groq',
  'openrouter','generic']. PATCH: scripts/lib/brief-llm.mjs:97 hard-skips ollama — fix it.
- Self-host shipped: docker-compose.yml + SELF_HOSTING.md, "runs with no env vars".
- Zero-egress = remove 3 unconditional sites: Umami (index.html:185), Vercel inject()
  (main.ts:850), Google Fonts (index.html:285). Web-API redirect already no-ops off
  *.worldmonitor.app (runtime.ts:143-145) — a self-host on its own domain never phones home.
- ~20 defence sources already wired: ACLED, UCDP, OpenSky military, GDELT, OREF, AIS, MIRTA,
  satellites, submarine cables, GPS-jamming, defence RSS.
- Multilingual: 24 locales incl. complete zh+ru (i18n.ts:15), per-feed lang filter
  (rss.ts:357-360), auto-translate precedent OREF he->en (oref-alerts.ts).
- Alerting coupled to a Convex Pro entitlement gate (notification-relay.cjs:126-159) —
  decouple for internal use.
- Commodity/macro modules (FRED/IMF/BIS, commodity variant): KEEP-and-reuse for Tier 2
  (materials/prices/export-control). Keeping them also dissolves the proto-dependency risk
  via brief-story-context.ts.

## Keep / Cut / Replace (source of truth: docs/recon/01-module-inventory.md)
- KEEP: feed ingestion, dual WebGL map, i18n/multilingual, AI synthesis (Ollama-routed),
  alerting (after Convex-decouple), variant-config, the ~20 defence sources, AND commodity/
  macro modules (reused in Tier 2).
- CUT: desktop/Tauri (src-tauri/), non-defence consumer variants, binary download/auto-update,
  Pro/billing entitlement, the 3 telemetry/egress sites, marketing-site.
- REPLACE: feed/source catalog (-> defence/UAV/drone + CN/RU), synthesis prompts (-> domain-
  tuned + impact-on-MGI tagging), branding.
- NET-NEW (on top, not in upstream): MGI exposure model, knowledge graph (approximate first),
  risk scoring engine, reports, human-in-the-loop UI, role-based filtering, Tier 4/Info Hunter.

## Conventions
- Read-only phases (recon, tier-mapping) create/update ONLY docs/recon/. Build phases write code.
- Findings cite file:line. When uncertain, write INVESTIGATE — never assume.
- No filler. Tier 1 first; everything else is roadmap.
