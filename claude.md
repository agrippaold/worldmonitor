# CLAUDE.md — Internal Defense/Drone Intelligence Monitor (WorldMonitor fork)

## Mission
Strip a fork of WorldMonitor (koala73/worldmonitor, AGPL-3.0) into a single-purpose,
self-hosted, multilingual news/tech-intelligence dashboard for the defense & drone
sector. Internal tool for the MGI Italia JV (MGI Engineering × Vigilar Group).
Not resold to third parties.

## CURRENT PHASE: PHASE 0 — RECONNAISSANCE (READ-ONLY)
We are NOT building yet. Goal: understand the upstream codebase and decide, with
evidence, whether to (A) fork-and-strip or (B) rebuild greenfield. Do NOT modify,
delete, or refactor anything. The ONLY writes permitted are new files under docs/recon/.

## Hard constraints (every phase)
- PUBLIC open-source intelligence ONLY. Never integrate classified, non-public, or
  export-controlled (ITAR/UK/EU) technical data.
- SELF-HOSTABLE on infra the client controls. External egress is a liability, not a
  feature: minimize and document every outbound call.
- LOCAL AI ONLY in the target build: synthesis/translation via local Ollama, ZERO
  external AI API calls (Groq/OpenRouter optional, off by default).
- MULTILINGUAL, first-class Chinese + Russian ingestion (translation done locally by the LLM).
- PRESERVE the LICENSE file and all copyright/attribution notices (AGPL). Internal use = compliant.

## Target scope (context only, not this phase)
Aggregate defense/drone/military-tech news + competitor news + adjacent civilian drone
tech, worldwide, multilingual → AI-synthesized briefs, relevance tagging, alerts
(Slack/Telegram/email), map view. Self-hosted, internal auth.

## Upstream facts (known — verify only if a doc contradicts)
- Stack: Vanilla TS + Vite; map = globe.gl/Three.js + deck.gl/MapLibre; desktop = Tauri 2
  (src-tauri/); AI = Ollama/Groq/OpenRouter + Transformers.js; contracts = Protobuf (proto/);
  60+ Vercel Edge Functions (api/); Railway relay; Redis/Upstash; PWA/service worker; Convex (convex/).
- Ships 6 variants from one codebase (world, tech, finance, commodity, happy, energy) + desktop
  binaries. We want ONE defense variant; everything else is a removal candidate.

## Keep / Cut heuristics (confirm in recon)
- KEEP: feed ingestion, AI synthesis, map rendering, i18n/multilingual, alerting, variant-config.
- CUT: desktop/Tauri (src-tauri/), non-defense variants + their data, binary download/auto-update,
  Pro/billing, analytics/telemetry, marketing-site.
- REPLACE: feed/source catalog (→ defense/drone + CN/RU), synthesis prompts (→ domain-tuned), branding.
- INVESTIGATE: Convex/Upstash cloud coupling (self-hostable?), Railway relay (what it proxies,
  can we drop it?), any phone-home/license check.

## Conventions
- Recon output: markdown under docs/recon/, one file per area.
- When uncertain, write it as INVESTIGATE — never assume.
- No filler. Findings with file paths and file:line where possible.
