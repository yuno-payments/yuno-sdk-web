# AGENTS.md — white-label-proxy-server

Read the root `AGENTS.md` first; this file adds what is specific to this
sub-project. `CLAUDE.md` here only imports it.

## Purpose

A standalone Express proxy that hosts a minimal landing page on `localhost:9090` and forwards SDK assets, API
calls, and WebSocket upgrades to configurable upstreams. Partner test pages (your own or another subproject)
point their `<script src>` at this origin so the SDK runs against a non-Yuno host. Built to exercise the
white-label rename in [sdk-web PR #2086](https://github.com/yuno-payments/sdk-web/pull/2086):

- `window.SdkPayments` (new) vs `window.Yuno` (legacy alias)
- `sdk-payments-ready` event vs `yuno-sdk-ready`
- No `yuno-*` / `Yuno-*` DOM tokens leaking to the merchant page

This subproject is **independent** of the rest of `yuno-sdk-web` — own `package.json`, own lockfile, own
dependencies. Do not try to share modules with the parent.

## Running

```bash
cp .env.example .env
npm install
npm start    # → http://localhost:9090 (PORT overrides it)
```

`BACKEND_URL` defaults to `http://localhost:8080`, so for the default config also run the root server
(`cd .. && npm run start:dev`) so `/v1/*` and `/v2/*` succeed. `.env.example` documents every variable
and the host of each upstream per environment.

There are no tests and no lint script. Verify a change by running the proxy and loading a partner page
through it; watch the console for unrouted 404s. The root CI pin check (`npm run check:pins` at the repo
root) also scans this directory.

## Architecture

Single file: `server.js`. Routes are registered in this order (order matters):

0. **`BASE_PATH` strip** (only when set), then a guard that rejects `.` / `..` path segments with 400 (they
   would escape a prefix rule once the upstream URL is resolved). The strip rewrites
   `req.url`/`req.originalUrl` so every downstream match and forward sees root-relative paths. It emulates a
   partner gateway mounted under a sub-path (e.g. `…/orchestrator`); the SDK preserves that prefix on all
   asset/API/WS requests. Empty = root mount. Applied to WS upgrades too. The injected `__SDK_MAIN_JS__` is
   prefixed with `BASE_PATH`.
1. **Provider 3DS pages**: `app.get` / `app.post(PROVIDER_3DS_RE, forwardToProvider3ds)` → `PROVIDER_3DS_UPSTREAM`
   for the 3DS paths of `braintree-webhook`, `orbital-webhook`, `opayo-webhook` and `chasemob-webhook`. Uses
   `http-proxy`, so the bank's form POST is streamed and redirects go back to the browser. Must stay before the
   JSON parser. Then the JSON body parser + permissive CORS middleware (echoes caller origin, strips upstream CORS).
2. Local routes: `/` (landing), `/static/*`, `/whitelabel-info`.
3. **Backend pass-through**: `app.all('/v1/*' | '/v2/*', forwardToBackend)` → `BACKEND_URL`, and
   `app.all('/checkout-bff/*', forwardToCheckoutBff)` → `CHECKOUT_BFF_UPSTREAM`. Both share `forwardHttp`
   (node-fetch, re-serializes the body since `express.json()` consumed it, strips `cookie`).
   The checkout BFF is what the sdk-checkout app hits via its white-labeled `apiUrl`
   (`host/<BASE_PATH>/checkout-bff/v1/{checkout-info/{session},checkout/payment}`).
4. **Checkout SPA routes** (GET, before the SDK catch-all): `app.get(CHECKOUT_ROUTE_RE, proxyCheckoutHtml)`
   for `/payment`, `/payment/status`, `/enroll` → fetches `CHECKOUT_UPSTREAM/index.html` and rewrites the
   absolute `PUBLIC_URL` origin (`checkout.<env>.y.uno`) to `BASE_PATH` so the bundle/favicon/manifest load
   back through this proxy instead of leaking to the Yuno host. react-router resolves the actual route
   client-side from `window.location`.
5. **SDK/asset upstream catch-all** (GET/HEAD): `proxyToUpstream` picks one upstream via `pickSdkUpstream`:
   - `CHECKOUT_UPSTREAM` for the checkout CRA bundle (`/static/(js|css|media)/*`) and root public files
     (`/favicon.ico`, `/manifest.json`, `/robots.txt`, `/asset-manifest.json`) — checked first so they don't
     fall through to the SDK icon upstream.
   - `SDK_3DS_UPSTREAM` for `/challenge.html`, `/redirect.html`, `/session-id.html`, and
     `/assets/(challenge|redirect|session-id|validate-url)*`.
   - `SDK_CARD_UPSTREAM` for `/v<semver>/pages/*` and `/v<semver>/assets/*`.
   - `SDK_STATIC_BUNDLES_UPSTREAM` (`prod.y.uno`) for `/sdk-static-bundles-ms/*`: the font stylesheet the SDK
     loads since 1.10.9, the woff2 files it references with relative `../fonts/` URLs, the Forter script and the
     Riskified SRI beacon. Checked before the static rule below.
   - `SDK_STATIC_UPSTREAM` for `/icons/*`, `/css/*`, `/brands/*`, `/c2p/*`, `/wallets/*` (Samsung Pay PT button) and
     `/fonts/*` (Checkout Builder custom fonts).
   - `SDK_ICONS_UPSTREAM` for `/sdk-web/*`, `/flags/*`, and bare root brand images (`/Visa.png`, …).
   - `SDK_UPSTREAM` otherwise.
   For the main SDK upstream, the version segment is normalized to whatever `versions.json` says is `latest`,
   so partners can request any `/v<x>/main.js` and still hit the published build.
6. 404 fallback. Upstream 404s are logged with the route label and upstream, so a path without a rule of its
   own shows up in the console instead of failing silently.
7. WebSocket upgrades on the underlying `http.Server` (Express middleware never sees `Upgrade`).
   Uses `http-proxy`. `/checkout-websocket-notification-ms/ws/{payment,enrollment}` → `BACKEND_WS_URL`;
   everything else follows the same SDK/card/3DS split as HTTP (`pickWsTarget`).

The injected `main.js` path is resolved once at boot:
- If `process.env.SDK_MAIN_JS` is set, use it.
- Else fetch `<SDK_UPSTREAM>/versions.json` and use `latest.version` (`/v<x.y>/main.js`).
- Else fall back to `/v1.10/main.js`.

Leave `SDK_MAIN_JS` unset: an exact version freezes the proxy on one build and fails the root pin check.

Template tag `__SDK_MAIN_JS__` in `pages/index.html` is replaced server-side per request, in case a future
landing page wants to embed the resolved main.js path. There are no checkout test pages here anymore — point
your own partner pages (or another subproject in this repo) at `http://localhost:9090` to exercise the SDK
against a non-Yuno origin.

## Things to watch when editing

- **Route order matters.** The SDK upstream catch-all is `app.use((req, res, next) => ...)` registered after
  every explicit route; anything you add after it will be unreachable unless you guard the catch-all.
- **CORS headers must come from this server, not upstream.** The CORS middleware (the `app.use` that sets
  `access-control-allow-origin`) is what makes credentialed cross-origin requests work from the merchant page.
  For the same reason `forwardHttp` drops every `access-control-*` header from backend responses and
  `proxyToUpstream` copies only an allowlist (`content-type`, `cache-control`, `etag`, `last-modified`) — don't
  pass upstream CORS headers through.
- **Never follow a redirect of a provider 3DS page** (and don't use node-fetch there: with `redirect: 'manual'` it
  turns a relative `Location` into an absolute `*.y.uno` one). Add a provider by its exact 3DS prefix in
  `PROVIDER_3DS_RE`, never the whole service.
- **`HOP_BY_HOP` headers** are filtered both ways. Don't add `content-length` to a manual copy without
  re-stripping it — node-fetch sets it itself.
- **The version normalizer** only touches `SDK_UPSTREAM` paths. Card and 3DS upstreams handle their own
  versioning (or don't version at all). If you broaden it, make sure card paths still resolve.
- **WebSocket auth** is whatever `http-proxy` sees in the upstream-bound request headers. Do not strip
  `cookie` or `authorization` from WS upgrades.
- **Partner cookies never reach the Yuno API**: `forwardHttp` strips `cookie` on HTTP forwards. Keep it.
- **The 3DS popup return page** (`/redirect.html?popup=…`) must be forwarded with its query string and never
  given a `Cross-Origin-Opener-Policy` header.
- **`.env` is gitignored**, `.env.example` is the source of truth for available knobs. Keep them in sync.

## Out of scope for this server

- No build step — plain Node + ES modules in the browser. Don't introduce a bundler.
- No tests yet. If you add some, they should hit real upstream HTML/JS responses (mocking the proxy defeats its
  purpose).
- Don't add backwards-compat shims for `window.Yuno` here — that's the SDK's responsibility (and it already
  exposes it as a legacy alias).
