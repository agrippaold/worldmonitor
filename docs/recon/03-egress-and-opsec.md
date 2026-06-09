# 03 — Egress & Opsec

> Every outbound call, telemetry sink, phone-home, and third-party relay, with concrete
> call sites. Then the bottom-line question: **can this run fully self-hosted with
> AI synthesis/translation 100% local via Ollama and ZERO external AI/telemetry calls?**
> Answer: **Yes**, with a small, enumerated change set (§9). The architecture is already
> egress-conservative — most telemetry is env-gated *off* by default.

## 1. Telemetry & analytics

| Sink | Call site(s) | Default state | Disposition |
|---|---|---|---|
| **Sentry (client)** | `src/main.ts:3` import; `:35` `Sentry.init`; `:41` `enabled: Boolean(sentryDsn) && !localhost && !Tauri`; `:821` `captureMessage` (CSP). Also `src/services/clerk.ts:306-308`, `billing.ts:12,87,218`, `checkout.ts:14`. | **OFF** — `VITE_SENTRY_DSN` empty by default (`.env.example:299`) ⇒ `enabled:false`, no events. | Remove import + init for cleanliness; CUT the Clerk/billing/checkout modules anyway. |
| **Sentry (server)** | `api/_sentry-common.js:19` (`VITE_SENTRY_DSN`), `api/_sentry-edge.js`, `api/_sentry-node.js`. | OFF without DSN. | CUT `_sentry-*.js`. |
| **Vercel Analytics** | `src/main.ts:4` `import { inject }`; `:850` `inject({ beforeSend: 10% sample })`. `track()` in `src/app/event-handlers.ts:356-364`, `src/services/webmcp.ts:75-157`. | **FIRES unconditionally**, but beacons **same-origin** `/_vercel/insights/*` → on self-host nginx these 404 (no third-party leak, but dead weight + log noise). | **Remove** `inject()` + `track()` calls; drop `@vercel/analytics`. |
| **Axiom usage telemetry** | `server/_shared/usage.ts:20` `AXIOM_INGEST_URL = https://api.axiom.co/...`; `:461-470` `sendToAxiom` returns early unless `USAGE_TELEMETRY==='1'` (`:28-30`) **and** `AXIOM_API_TOKEN` set (`:464`); `:481` the actual `fetch`. | **OFF** — both vars unset ⇒ "zero network calls" (`docs/architecture/usage-telemetry.md:121-122`). | Leave gated off, or delete `usage.ts` wiring. |
| **Umami analytics** | `index.html:185` `<script async src="https://abacus.worldmonitor.app/script.js" data-website-id="e8800335-…">`; events `server/_shared/brief-render.js:1256` `window.umami.track(...)`. | **FIRES unconditionally** on every page load → pageview egress to project infra (`abacus.worldmonitor.app`). Not env-gated. | **Remove the `<script>` tag** (highest-priority egress fix). `umami.track` is a guarded no-op once script is gone. |
| **MCP telemetry** | `api/mcp/telemetry.ts:11-20` gated by `MCP_TELEMETRY`. | OFF by default; MCP is a CUT subsystem. | CUT with MCP. |

## 2. Hardcoded project endpoints & connection warm-ups (`index.html`)

These open connections to project/3rd-party infra on first paint regardless of config:

- `index.html:185` — **Umami** (see §1; remove).
- `:274` `<link rel="preconnect" href="https://api.worldmonitor.app" crossorigin="use-credentials">` — warms project API.
- `:275` `<link rel="preconnect" href="https://o4509927897890816.ingest.us.sentry.io">` — Sentry ingest.
- `:276` `<link rel="dns-prefetch" href="https://clerk.worldmonitor.app">` — Clerk.
- `:279` `<link rel="preconnect" href="https://maps.worldmonitor.app">` — project tiles.
- `:280` `<link rel="dns-prefetch" href="https://protomaps.github.io">` — PMTiles demo.
- `:283-284` Google Fonts preconnect; `:285` **`<link href="https://fonts.googleapis.com/css2?family=Nunito…&family=Tajawal…">`** — **third-party font fetch on every load** (Tajawal = Arabic face). PWA SW caches it post-first-load (`vite.config.ts:900`), but first hit is external.

**Disposition:** strip all project/Sentry/Clerk/Umami preconnects; **self-host Nunito + Tajawal** and replace the Google Fonts `<link>` with a local `@font-face`. JSON-LD/SEO blocks (`:71-150`) reference `worldmonitor.app`/author → re-brand.

## 3. Web-API redirect logic — the load-bearing opsec finding

`src/services/runtime.ts` decides whether the browser sends `/api/*` to a *remote* host:

- `getConfiguredWebApiBaseUrl()` (`:129-148`): returns `VITE_WS_API_URL` if set; else if the
  current hostname is **not** a `*.worldmonitor.app` host (`isWorldMonitorWebHost`, `:123-127`)
  it returns **`''`** (empty) ⇒ no redirect, fetches stay same-origin.
- `installWebApiRedirect()` (`:752-915`): only rewrites to a remote base when
  `getConfiguredWebApiBaseUrl()` is non-empty **and** passes the `*.worldmonitor.app`
  allowlist (`ALLOWED_REDIRECT_HOSTS`, `:741`). Otherwise it only injects premium auth headers
  for same-origin `/api/*`.
- `installRuntimeFetchPatch()` (`:608-611`): **no-ops unless `isDesktopRuntime()`**.

**Conclusion:** deployed on a self-hosted domain (e.g. `monitor.mgi.internal`) with
`VITE_WS_API_URL` unset, the SPA makes **no calls to `api.worldmonitor.app`** — all `/api/*`
hits your own server. The literal `DEFAULT_WEB_API_URL='https://api.worldmonitor.app'`
(`:13`) and `getRemoteApiBaseUrl()`'s desktop fallback `'https://worldmonitor.app'` (`:169`)
are only reachable in cloud/desktop modes (both out of scope). Minor hardening: delete those
literals to make accidental phone-home impossible.

## 4. Railway relay — optional and self-hostable

`api/_relay.js`: `getRelayBaseUrl()` (`:7-11`) returns **null** when `WS_RELAY_URL` is unset →
relay-backed endpoints return 503 or use a `fallback` (`:86-90`). Auth via `RELAY_SHARED_SECRET`
(`:13-24`). The relay runs as the self-hostable `ais-relay` container
(`docker-compose.yml:61-70`, `Dockerfile.relay`). **No dependency on the project's hosted
relay.** It proxies: AIS WebSocket (aisstream.io), OpenSky, OREF sirens, RSS for WAF-blocked
domains, Telegram OSINT, plus inline seed loops.

## 5. Desktop phone-home (CUT subsystem)

- `src/app/desktop-updater.ts` polls `worldmonitor.app/api/version` at startup + every 6h
  (`docs/desktop-app.mdx:218-222`); links to GitHub Releases (`e2e/runtime-fetch.spec.ts:381`).
- `api/version.js` reads the latest GitHub Release tag; `api/download.js` redirects to GitHub
  release assets.
- All desktop-only (Tauri). **Removed entirely when `src-tauri/` is CUT.**

## 6. External AI hosts (key-gated)

`api.groq.com` (`llm.ts:65`), `openrouter.ai` (`llm.ts:78`), `api.anthropic.com`
(`translate-locales.mjs:41`). All require keys that are **unset by default** → no calls.
Local path: `OLLAMA_API_URL`/`LLM_API_URL` (`llm.ts:31-100`). **Exception:**
`scripts/lib/brief-llm.mjs:97` hardcodes `skipProviders=['ollama','groq']`, forcing OpenRouter
for digest prose even when a local model exists — must be patched for local-only (§9).

## 7. Third-party static assets

- Google Fonts (§2, `index.html:285`) — **only** unconditional 3rd-party asset egress.
- Map tiles: `tiles.openfreemap.org` fallback (`basemap.ts:18-19`) and CARTO
  (`basemaps.cartocdn.com`) are used **only if** PMTiles (`VITE_PMTILES_URL`) is not configured.
  Set `VITE_PMTILES_URL` to a self-hosted PMTiles file for zero external tile egress.
- Weather radar: `api.rainviewer.com` (suppressed-host list `main.ts:20`) — optional map layer;
  disable for a defense build if undesired.

## 8. Upstream data egress (inherent, by design)

Seed scripts + relay + edge handlers fetch ~65 upstream providers (full list in `02`). On a
self-host these originate from your server. This is the *purpose* of the tool, not a leak —
but for opsec: (a) the **defense feed set** narrows egress to a curated allowlist
(`shared/rss-allowed-domains.json` is already an SSRF allowlist), (b) `PROXY_URL`/
`YOUTUBE_PROXY_URL` (`.env.example:744-745`) allow a fixed egress IP, (c) any source can be
dropped from the seed set to eliminate its egress.

## 9. Can it be fully self-hosted, local-AI, zero external AI/telemetry? — YES. Exact change set

**Already satisfied (no work):** self-host stack (`docker-compose.yml`, `SELF_HOSTING.md`);
local LLM first in chain (`llm.ts:127`); Sentry/Axiom/MCP telemetry off by default; relay
self-hostable; web-API redirect no-ops off `*.worldmonitor.app`; maps self-hostable via PMTiles.

**Must change for guaranteed zero external egress:**

1. **Remove Umami** — delete `index.html:185` script tag. *(unconditional egress)*
2. **Remove Vercel Analytics** — delete `src/main.ts:4` import + `:850` `inject()`; remove
   `track()` calls (`event-handlers.ts:356-364`, `webmcp.ts:75-157`); drop `@vercel/analytics`.
3. **Self-host fonts** — replace `index.html:285` Google Fonts link with local `@font-face`
   (Nunito + Tajawal); remove `vite.config.ts:900` SW rule; remove font preconnects (`:283-284`).
4. **Strip project preconnects** — `index.html:274-280` (api/sentry/clerk/maps/protomaps).
5. **Remove Sentry** — `src/main.ts:3,35`; delete `api/_sentry-*.js`; (Clerk/billing modules CUT anyway).
6. **Pin local LLM** — set `OLLAMA_API_URL`/`OLLAMA_MODEL` (or `LLM_API_URL`), leave
   `GROQ_API_KEY`/`OPENROUTER_API_KEY`/`ANTHROPIC_API_KEY` unset; **patch
   `scripts/lib/brief-llm.mjs:97`** to not skip ollama; re-point `translate-locales.mjs` to Ollama.
7. **Configure self-hosted tiles** — set `VITE_PMTILES_URL` to a local PMTiles file (drops
   OpenFreeMap/CARTO/protomaps egress). Optionally disable the rainviewer radar layer.
8. **Leave telemetry gates unset** — `USAGE_TELEMETRY`, `AXIOM_API_TOKEN`, `MCP_TELEMETRY`,
   `VITE_SENTRY_DSN` all empty (already default).
9. **Deploy off `*.worldmonitor.app`** with `VITE_WS_API_URL` unset (keeps `/api/*` same-origin).
10. **(If self-hosted alerts wanted)** decouple `notification-relay.cjs:126-159` from Convex
    entitlements; Slack/Telegram/email destinations are still external by nature of the channel.

**Net:** after items 1–9, a defense build serves entirely from your infra; the only outbound
traffic is to the **curated upstream data sources you choose to enable** (§8) + your **local**
Ollama. No analytics, no error tracking, no AI API, no project phone-home.

## 10. Opsec quick-reference (call sites)

```
Umami            index.html:185
Vercel inject    src/main.ts:850            (+ track: event-handlers.ts:356-364, webmcp.ts:75-157)
Sentry init      src/main.ts:35  (enabled gate :41)   server: api/_sentry-common.js:19
Axiom fetch      server/_shared/usage.ts:481 (gate :28-30,:462-464)
Google Fonts     index.html:285  (SW: vite.config.ts:900)
Project preconns index.html:274-280
Web API redirect runtime.ts:129-148 (host-gated), installWebApiRedirect :752, fetchPatch :608
Relay base       api/_relay.js:7-11 (null w/o WS_RELAY_URL)
Desktop update   src/app/desktop-updater.ts → worldmonitor.app/api/version (CUT)
LLM hosts        llm.ts:65 groq, :78 openrouter; translate-locales.mjs:41 anthropic
LLM local-skip   scripts/lib/brief-llm.mjs:97  (skipProviders=['ollama','groq'] — patch)
```
