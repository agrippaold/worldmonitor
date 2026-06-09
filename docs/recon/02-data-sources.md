# 02 — Data Sources Inventory

> Built from `.env.example`, `scripts/seed-*.mjs`, `server/worldmonitor/*/handler.ts`,
> `shared/*.json`, `data/telegram-channels.json`, `scripts/ais-relay.cjs`, and
> `docs/data-sources.mdx`. Columns: **Type** (RSS/REST/WebSocket/dataset/scrape),
> **Key?** (env var that gates it), **Path** (Direct upstream / via self-hostable **Relay** /
> via project **own-API**), **No-key?** (works with zero credentials).
>
> Headline: **~65–80 distinct providers; ~45 work with NO keys.** The dashboard boots and
> shows real data key-free (`README.md:76`, `SELF_HOSTING.md:35`). Every keyed source
> *degrades gracefully* — the feature disappears, the app still runs.

## A. Defense / drone-relevant sources (already present — the reason GO is viable)

| Source | Category | Type | Key? (env) | Path | No-key? | Evidence |
|---|---|---|---|---|---|---|
| OpenSky Network | Military aviation / ADS-B | REST | optional `OPENSKY_CLIENT_ID/SECRET` | Relay | partial | `scripts/seed-military-flights.mjs:510`; `api/opensky.js` |
| Wingbits | Aircraft owner/operator enrichment | REST | `WINGBITS_API_KEY` | Relay | no | `scripts/seed-military-flights.mjs:511` |
| ACLED | Armed conflict events | REST | `ACLED_EMAIL/PASSWORD` or `ACLED_ACCESS_TOKEN` | Direct | no | `scripts/seed-conflict-intel.mjs:46`; `.env.example:144` |
| UCDP | State-based conflict events | REST | `UCDP_ACCESS_TOKEN` | Direct | no | `.env.example:154` |
| GDELT | Global events + tone | REST | none | Direct | **yes** | `scripts/_gdelt-fetch.mjs:63`; `scripts/seed-gdelt-intel.mjs:11` |
| PizzINT | Conflict tension pairs | REST | none | Direct | **yes** | `scripts/seed-conflict-intel.mjs:225` |
| OREF (Israel HFC) | Rocket/UAV siren alerts | HTTP poll | optional `OREF_PROXY_AUTH` | Relay | partial | `scripts/ais-relay.cjs:111-112` |
| Tzeva Adom | Siren alerts | REST | none | Relay | **yes** | `scripts/ais-relay.cjs:109` |
| AISStream | Maritime vessel AIS | WebSocket | `AISSTREAM_API_KEY` | Relay | no | `scripts/ais-relay.cjs:46`; `.env.example:196` |
| MIRTA / military bases | Military infrastructure | ArcGIS REST | none | Direct | **yes** | `scripts/fetch-mirta-bases.mjs:22` |
| PIZZINT bases (Supabase) | Military bases dataset | REST | `SUPABASE_ANON_KEY` (read-only) | Direct | partial | `.env.example:642`; `scripts/fetch-pizzint-bases.mjs` |
| CelesTrak | Satellite TLE (recon/SIGINT) | REST | none | Direct | **yes** | `docs/data-sources.mdx:37` |
| PortWatch (IMF) | Maritime chokepoints | ArcGIS REST | none | Direct | **yes** | `scripts/seed-portwatch-disruptions.mjs:11` |
| Submarine Cable Map | Undersea cable infra | REST+JSON | none | Direct | **yes** | `docs/data-sources.mdx:44` |
| GPS jamming (derived) | EW / interference zones | derived (OpenSky) | (OpenSky) | Relay | partial | `api/gpsjam.js`; `docs/data-sources.mdx:126` |
| PatentsView | Defense/dual-use patents | REST | none | Direct | **yes** | `scripts/seed-defense-patents.mjs:11` |
| Defense RSS (Defense One, USNI, Bellingcat) | Defense/OSINT news | RSS | none | Relay/proxy | **yes** | `shared/rss-allowed-domains.json`; `docs/data-sources.mdx:343` |
| Telegram OSINT channels | Conflict/breaking OSINT | MTProto | `TELEGRAM_API_ID/HASH/SESSION` | Relay | no | `data/telegram-channels.json`; `.env.example:222` |
| USNI fleet tracker | Naval deployments | parsed | none | own-API | **yes** | `api/usni-fleet.ts` (in `test:sidecar`) |
| Nuclear / gamma irradiators | Static reference | dataset | none | bundled | **yes** | `data/gamma-irradiators.json` |
| OFAC SDN | Sanctions list | REST/XML | none | Direct | **yes** | `scripts/seed-sanctions-pressure.mjs:32` |

## B. No-key baseline set (free out of the box — verified against seed code)

USGS earthquakes (`seed-earthquakes.mjs:7`), GDACS + NASA EONET natural events
(`seed-natural-events.mjs:7-8`), Open-Meteo climate (`_open-meteo-archive.mjs:88`), UNHCR
displacement (`seed-displacement-summary.mjs:37`), GDELT, Yahoo Finance quotes
(`_yahoo-fetch.mjs:68`), Polymarket + Kalshi prediction markets, BIS / World Bank / Eurostat /
ECB / US-Treasury economics, NOAA/NSIDC/GISS climate, Ember electricity, JODI oil, CFTC COT,
FAO food index, WHO/CDC/ECDC health RSS, HAPI humanitarian, Feodo/URLhaus-public/Ransomware.live/
C2IntelFeeds cyber, ArXiv/HackerNews/GitHub research, FAA airport status, CelesTrak,
Submarine Cable Map, MIRTA bases, PortWatch, PizzINT, OFAC, FATF, and all RSS news feeds via
the proxy. **→ ~45 sources, no credentials.**

## C. Credential-gated sources (optional; feature degrades if unset)

| Source | env var | Category | Endpoint host |
|---|---|---|---|
| Finnhub | `FINNHUB_API_KEY` | markets | finnhub.io |
| FRED | `FRED_API_KEY` | econ | fred.stlouisfed.org |
| EIA | `EIA_API_KEY` | energy | api.eia.gov |
| NASA FIRMS | `NASA_FIRMS_API_KEY` | wildfire (**required** for that seed) | firms.modaps.eosdis.nasa.gov |
| AviationStack | `AVIATIONSTACK_API` | aviation | api.aviationstack.com |
| ICAO | `ICAO_API_KEY` | NOTAM | dataservices.icao.int |
| AISStream | `AISSTREAM_API_KEY` | maritime | stream.aisstream.io |
| ACLED | `ACLED_*` | conflict | acleddata.com |
| UCDP | `UCDP_ACCESS_TOKEN` | conflict | ucdp.uu.se |
| Cloudflare Radar | `CLOUDFLARE_API_TOKEN` | outages (**paid**) | api.cloudflare.com |
| ReliefWeb | `RELIEFWEB_APPNAME` | disaster news | reliefweb.int |
| OpenAQ / WAQI | `OPENAQ_API_KEY` / `WAQI_API_KEY` | air quality | api.openaq.org / aqicn.org |
| GIE AGSI+ / ENTSO-E | `GIE_API_KEY` / `ENTSO_E_TOKEN` | EU energy | agsi.gie.eu / transparency.entsoe.eu |
| UN Comtrade / WTO | `COMTRADE_API_KEYS` / `WTO_API_KEY` | trade | comtradeapi.un.org / api.wto.org |
| AbuseIPDB / OTX / URLhaus | `ABUSEIPDB_API_KEY` / `OTX_API_KEY` / `URLHAUS_AUTH_KEY` | cyber | abuseipdb.com / otx.alienvault.com / urlhaus.abuse.ch |
| Brave Search | `BRAVE_API_KEYS` | news/search (relay) | api.search.brave.com |
| Reddit | `SCRAPECREATORS_API_KEY` or `REDDIT_*` | social (relay) | reddit.com |
| Exa / Firecrawl | `EXA_API_KEYS` / `FIRECRAWL_API_KEY` | scraping (non-defense) | exa.ai / firecrawl.dev |
| CoinGecko / AlphaVantage | optional | crypto/markets (non-defense) | coingecko.com / alphavantage.co |

## D. AI/LLM "sources" (egress-sensitive — see `03` and `04`)

| Provider | env var | Host | Local? |
|---|---|---|---|
| **Ollama** | `OLLAMA_API_URL` / `OLLAMA_MODEL` (or `LLM_API_URL`) | localhost:11434 (yours) | **YES — target default** |
| Generic OpenAI-compat | `LLM_API_URL` / `LLM_API_KEY` / `LLM_MODEL` | yours (vLLM/llama.cpp) | YES |
| Groq | `GROQ_API_KEY` | api.groq.com | no (external) |
| OpenRouter | `OPENROUTER_API_KEY` | openrouter.ai | no (external) |
| Anthropic | `ANTHROPIC_API_KEY` | api.anthropic.com (used by `translate-locales.mjs:41`) | no (external) |

`server/_shared/llm.ts:127` already orders **ollama → groq → openrouter → generic**, so with
only `OLLAMA_API_URL`/`LLM_API_URL` set and Groq/OpenRouter keys absent, **all synthesis +
translation run locally with zero external AI**. (One exception to patch:
`scripts/lib/brief-llm.mjs:97` skips ollama/groq → see `01`/`03`.)

## E. Source-routing notes

- **Direct**: browser/server hits upstream (most public APIs). On self-host these go out from
  your server's egress IP — document/allowlist per client policy.
- **Relay** (`scripts/ais-relay.cjs`): used for stateful/WAF-blocked sources (AIS WebSocket,
  OpenSky OAuth, OREF/Akamai, some RSS). **Self-hostable** as the `ais-relay` container
  (`docker-compose.yml:61`). Optional — `api/_relay.js:8` returns null without `WS_RELAY_URL`.
- **own-API**: a few endpoints fetch `api.worldmonitor.app` in *cloud* mode only; on a
  self-hosted domain with `VITE_WS_API_URL` unset this is a no-op (`runtime.ts:143-145`). See `03`.

## F. Feed catalog (where defense + CN/RU sources get registered — see `04`)

- `src/config/feeds.ts` — client feed catalog, variant-keyed, with `SOURCE_TYPES` /
  `SOURCE_PROPAGANDA_RISK` metadata.
- `server/worldmonitor/news/v1/_feeds.ts` — `VARIANT_FEEDS`, per-feed `{name,url,lang}`.
- `shared/rss-allowed-domains.json` — SSRF allowlist (any new feed domain must be added).
- `shared/source-tiers.json` — editorial tier (T1–T4) used by importance scoring.
- `data/telegram-channels.json` — OSINT Telegram channels (handle/tier/region/topic).

INVESTIGATE: Xinhua/TASS exist as `wire` sources but are **not** `lang`-tagged `zh`/`ru` yet —
a quick win for CN/RU coverage (`04`).
