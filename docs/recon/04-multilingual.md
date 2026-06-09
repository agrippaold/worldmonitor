# 04 — Multilingual System & Adding Chinese + Russian Defense Sources

> How the language system and native-language feeds work today, then exactly what it takes
> to add curated **Chinese** and **Russian** defense sources with **local-LLM translation**.
> Bottom line: the UI-i18n and per-feed-language scaffolding **already exist** (incl. complete
> `zh` + `ru` locales); the **one missing piece** is automatic, ingest-time translation of
> *article content* — and the codebase already contains a working precedent for it (OREF
> Hebrew→English) plus a local-LLM provider chain to power it.

## 1. UI internationalisation (i18next)

| Aspect | Evidence | Detail |
|---|---|---|
| Init | `src/services/i18n.ts:73-131` `initI18n()` | Custom detector `wmExplicit`: explicit `localStorage['wm-locale-explicit']` → `navigator` language. |
| Languages | `src/services/i18n.ts:15` | **24 locales** incl. `en, de, fr, es, it, pt, nl, sv, pl, cs, hr, hu, bg, el, ro, tr, ru, ar, zh, ja, ko, th, vi, hi` — `zh` and `ru` **present and complete**. (24 files in `src/locales/*.json`.) |
| Loading | `src/services/i18n.ts:23-26` | `import.meta.glob('../locales/*.json')` lazy-loads all non-English; `en.json` bundled as fallback. |
| RTL | `src/services/i18n.ts:28,38-46,160-162` | `RTL_LANGUAGES = new Set(['ar'])`; `applyDocumentDirection()` sets `<html dir>`. |
| Locale map | `src/services/i18n.ts:164-168` | `zh → zh-CN`, `en → en-US` for number/date formatting. |
| Picker | `src/services/i18n.ts:170-195` | `LANGUAGES` array (code + native label + flag) for the settings selector. |
| Locale backfill | `scripts/translate-locales.mjs:41` | Fills missing UI keys via **Claude Haiku** (`claude-haiku-4-5`, `ANTHROPIC_API_KEY`); preserves interpolation tokens/HTML/plurals. **REPLACE provider → Ollama** for zero external AI. |

## 2. Native-language feeds (per-source language tagging)

The feed model already carries a language tag and filters by it:

- **Schema:** `src/types/index.ts:69-77` — `interface Feed { name; url; type?; region?; propagandaRisk?; stateAffiliated?; lang?: string }`. `lang` is an ISO code; absent ⇒ shown to all UIs.
- **Catalog:** `server/worldmonitor/news/v1/_feeds.ts` (`VARIANT_FEEDS`) already tags native-language sources — e.g. Tagesschau `de`, ANSA `it`, NOS `nl`, SVT `sv`, BBC Persian `fa`, plus Hungarian/Croatian/Spanish/Hindi clusters.
- **Filtering:** `src/services/rss.ts:357-360` — `feeds.filter(f => !f.lang || f.lang === currentLang)`: a `lang:'de'` feed only surfaces when the UI language is German; untagged feeds show everywhere.
- **Cache scoping:** `src/services/rss.ts:39-50` — feeds cached per `<feedName>::<lang>` so multiple language instances don't collide.

**Implication:** registering CN/RU sources is a *data* change (add feed entries with `lang:'zh'`/`'ru'` + add their domains to `shared/rss-allowed-domains.json`), not an engine change.

## 3. Article-content translation (what exists)

| Mechanism | Evidence | Scope |
|---|---|---|
| On-demand article translate | `src/services/summarization.ts:~326` `translateText(text, targetLang)` via `summarizeArticle()` RPC, `mode:'translate'` | Manual / per-article; routes through the LLM provider chain. |
| OREF Hebrew→English (the precedent) | `src/services/oref-alerts.ts` (regex Hebrew detect `/[֐-׿]/`; `STATIC_TRANSLATIONS` dict + AI fallback; `translationCache`) | **Automatic** translation of incoming alert text — the exact pattern to generalise for CN/RU. |
| Curated bilingual glossaries | `data/israeli-localities-he-en.json`, `data/oref-threat-translations-he-en.json` | Entity/place-name standardisation — the template for `*-zh-en.json` / `*-ru-en.json`. |

## 4. What is missing for CN/RU defense ingestion

1. **No automatic ingest-time translation of feed titles/snippets.** Foreign articles display
   in their original language unless the user manually triggers `translateText`. (OREF is the
   only auto-translated stream.)
2. **No language detection on incoming RSS items** to route/translate by detected language.
3. **No "auto-translate foreign feeds to my language" setting** in the UI.
4. **No CN/RU defense source catalog** — Xinhua/TASS exist as `wire` sources but are *not*
   `lang`-tagged; no PLA-watch / Russian-MoD-adjacent outlets registered.
5. **Locale tool + summarization default to external AI** (Anthropic/OpenRouter) — must be
   pinned to local Ollama for the zero-egress requirement (see `03` §9).

## 5. Plan: curated CN/RU sources + local-LLM translation (Phase 2 work)

**Step 1 — Register sources (data only).**
- Add CN sources (e.g. Xinhua, Global Times, PLA Daily/81.cn, Guancha, China Military Online)
  and RU sources (e.g. TASS, RIA, Interfax, Zvezda, Izvestia defense desk, Avia.pro) to
  `server/worldmonitor/news/v1/_feeds.ts` with `lang:'zh'`/`lang:'ru'`, `type:'wire'|'state'`,
  `stateAffiliated:true`, and `propagandaRisk` flags (the schema already supports all of these,
  `src/types/index.ts:69-77`).
- Add their domains to `shared/rss-allowed-domains.json` (SSRF allowlist) and assign tiers in
  `shared/source-tiers.json`. Add high-value Telegram channels to `data/telegram-channels.json`.

**Step 2 — Auto-translate at ingest via local LLM.**
- Generalise the OREF pattern (`oref-alerts.ts`) into a reusable `translateFeedItem()` that:
  detects source language (use the feed's `lang`, fall back to a script-range heuristic like
  the Hebrew regex), and if `≠ currentLang`, calls `callLlmTool`/`callLlmReasoning`
  (`server/_shared/llm.ts:194-199`) **with the Ollama provider** to translate title + snippet,
  caching by `<itemHash>::<targetLang>` (mirrors `rss.ts:39-50` scoping).
- Hook it in `src/services/rss.ts` `fetchFeedWithClassification()` after parse (or in the
  digest/seed pipeline for server-side translation before caching).
- Add `*-zh-en.json` / `*-ru-en.json` glossaries (entity/rank/unit names, place transliteration)
  following the He→En files, applied pre-LLM for consistent terminology.

**Step 3 — Surface in UI.**
- Add a settings toggle "Translate foreign-language feeds" (default on for the defense build)
  and a per-card "原文 / оригинал / original" affordance to view source text.

**Step 4 — Domain-tune prompts.**
- Extend `shared/brief-llm-core.js` prompts with defense/drone terminology and a translation
  system prompt that preserves named entities, designations (e.g. "J-20", "Su-57", "Geran-2"),
  and units; reuse the existing token/HTML-preservation validators.

**Effort:** Step 1 ≈ 0.5–1 day (data). Step 2 ≈ 3–5 days (reuse OREF + llm.ts; the hard parts —
provider routing, caching, He→En precedent — already exist). Steps 3–4 ≈ 2–3 days.

## 6. Why this favours GO

Adding first-class CN/RU is **assembling existing parts**, not building new infrastructure:
complete `zh`/`ru` UI locales, a `lang`-aware feed catalog with filtering + cache scoping, a
working auto-translation precedent (OREF), curated-bilingual-glossary templates, and a local
LLM provider chain that already lists Ollama first. A greenfield rebuild would have to recreate
all of this. See `05-feasibility-call.md`.
