# white-label-proxy-server

Local test harness for Yuno's white-label hosting. It emulates a merchant's own origin/sub-path in front of the
Yuno checkout stack, so both white-label surfaces can be exercised end-to-end from a **non-Yuno origin**
(`localhost:9090`):

1. **Payment Link white-label checkout ([CORECM-18149](https://yuno.atlassian.net/browse/CORECM-18149)).** The
   `sdk-checkout` React app (normally `checkout.<env>.y.uno`) is served through this proxy so a merchant can map
   `checkout.y.uno/payment?session=…` onto `their.host/<base-path>/payment?session=…`. The proxy serves the SPA
   routes (`/payment`, `/payment/status`, `/enroll`), rewrites the CRA bundle origin back to itself, and forwards
   the checkout BFF (`/checkout-bff/*`) and notification WebSocket upstream.
2. **SDK white-label rename ([sdk-web PR #2086](https://github.com/yuno-payments/sdk-web/pull/2086)).**
   `window.SdkPayments`, `sdk-payments-ready` event, no `yuno-*` DOM tokens leaked to the merchant page. Partner
   test pages point their `<script src>` at this origin so the SDK loads from `localhost:9090` (no `*.y.uno`
   hostname).

The server hosts a minimal landing page and transparently proxies all checkout, SDK asset, API, and WebSocket
traffic upstream, which is what exercises the white-label code paths end-to-end.

## What it does

| Request                                                | Routed to                              |
| ------------------------------------------------------ | -------------------------------------- |
| `/`                                                    | Landing page (`pages/index.html`)      |
| `/static/*` (proxy's own page assets)                  | Local assets (`static/*`)              |
| `/whitelabel-info`                                     | JSON describing current upstream config |
| `/payment`, `/payment/status`, `/enroll`               | `CHECKOUT_UPSTREAM` index.html (SPA)   |
| `/static/(js\|css\|media)/*`, `/favicon.ico`, `/manifest.json`, `/robots.txt`, `/asset-manifest.json` | `CHECKOUT_UPSTREAM` (checkout CRA bundle) |
| `/checkout-bff/*` (HTTP)                               | `CHECKOUT_BFF_UPSTREAM`                |
| `/checkout-websocket-notification-ms/ws/{payment,enrollment}` (WS) | `BACKEND_WS_URL`          |
| `/v1/*`, `/v2/*` (HTTP + WS)                           | `BACKEND_URL` / `BACKEND_WS_URL`       |
| `/challenge.html`, `/redirect.html`, `/session-id.html`, `/assets/(challenge\|redirect\|session-id\|validate-url)*` | `SDK_3DS_UPSTREAM` |
| `/v<semver>/pages/*`, `/v<semver>/assets/*`            | `SDK_CARD_UPSTREAM`                    |
| `/icons/*`, `/css/*`, `/brands/*`, `/c2p/*`, `/wallets/*`, `/fonts/*` | `SDK_STATIC_UPSTREAM` (`sdk.prod.y.uno`)  |
| `/sdk-web/*`, `/flags/*`, bare brand images (`/Visa.png`, …) | `SDK_ICONS_UPSTREAM` (`icons.prod.y.uno`) |
| `/sdk-static-bundles-ms/*` (SDK font stylesheet and files, Forter / Riskified SRI scripts) | `SDK_STATIC_BUNDLES_UPSTREAM` (`prod.y.uno`) |
| `/braintree-webhook/v1/three-d-secure/*`, `/orbital-webhook/v1/threeds/*`, `/opayo-webhook/v1/3ds/*`, `/chasemob-webhook/v1/threeds/*` (GET and form POST) | `PROVIDER_3DS_UPSTREAM` (`prod.y.uno`) |
| Everything else (GET/HEAD)                             | `SDK_UPSTREAM`                         |

> **Checkout CRA bundle vs. SDK bare images:** the checkout app's `/static/(js|css|media)/*` and root public
> files (`/favicon.ico`, `/manifest.json`, …) are matched **before** the SDK icon rules so they route to
> `CHECKOUT_UPSTREAM` and don't fall through to `icons.prod.y.uno`.

> **Static assets (CORECM-17664):** the SDK used to load icons/logos/fonts directly from `icons.prod.y.uno` /
> `sdk.prod.y.uno`, bypassing the white-label host. It now host-swaps them to this proxy (path preserved), so the
> proxy forwards them by path prefix to the two asset CDNs. Requires an SDK build that includes the fix
> (sdk-web + `@yuno/sdk-web-core` ≥ 7.5.0) and a partner page that inits with `{ apiUrl: '<this proxy origin>' }`.

> **Fonts (SDK 1.10.9+, CORECM-20102):** from 1.10.9 the SDK loads its font stylesheet from
> `prod.y.uno/sdk-static-bundles-ms/v1/static/css/sdk_payments_inter_font_v2.css`, host-swapped onto the
> white-label host like the icons. The stylesheet loads its Inter `woff2` files with relative `../fonts/` URLs,
> so they arrive under the same prefix. Without the `/sdk-static-bundles-ms/*` route those requests fell through
> to `SDK_UPSTREAM` and returned 404, and the SDK fell back to the system font.

### Routes a partner proxy must forward

A partner's own gateway needs the same split. Give this list to white-label merchants (for example Zuora)
before they upgrade. Every path arrives under the partner's base path, prefixed exactly as `apiUrl` / `assetUrl`
carry it.

**Match the rules in this order, first match wins.** Several shapes overlap (`/v1/*` vs `/v<major.minor>/*` vs
`/v<card-semver>/pages/*`), so an unordered prefix or regex set sends card pages or API calls to the wrong host.

| # | Path | Forward to | Needed from |
| - | ---- | ---------- | ----------- |
| 1 | `/v1/*`, `/v2/*` (HTTP + WebSocket) | `api[-<env>].y.uno` | always |
| 2 | `/checkout-websocket-notification-ms/ws/*` (WebSocket) | `<env>.y.uno` (`prod.y.uno` in production) | always |
| 3 | `/payment`, `/payment/status`, `/enroll`, `/static/*`, `/checkout-bff/*` | `checkout[.<env>].y.uno` / `<env>.y.uno` | Payment Link white-label |
| 4 | `/challenge.html`, `/redirect.html`, `/session-id.html`, `/assets/(challenge\|redirect\|session-id\|validate-url)*` | `sdk-3ds[.<env>].y.uno` | 3DS; popup return page (**SDK 1.11.25+**) |
| 5 | `/v<card-semver>/pages/*`, `/v<card-semver>/assets/*` | `sdk-web-card[.<env>].y.uno` | always |
| 6 | `/sdk-static-bundles-ms/*` (keep the query string) | `prod.y.uno` (`staging.y.uno` for sandbox/staging Riskified SRI) | **SDK 1.10.9+** (fonts); Forter / Riskified SRI on builds with CORECM-20136 |
| 7 | `/icons/*`, `/css/*`, `/brands/*`, `/c2p/*` | `sdk.prod.y.uno` | always |
| 8 | `/wallets/*` (Samsung Pay PT button), `/fonts/*` (Checkout Builder custom fonts) | `sdk.prod.y.uno` | SDK builds with CORECM-20136 |
| 9 | `/sdk-web/*`, `/flags/*`, bare brand images (`/Visa.png`, …) | `icons.prod.y.uno` | always |
| 10 | `/braintree-webhook/v1/three-d-secure/*`, `/orbital-webhook/v1/threeds/*`, `/opayo-webhook/v1/3ds/*`, `/chasemob-webhook/v1/threeds/*` (GET and form POST) | `<env>.y.uno` (`prod.y.uno` in production) | provider 3DS, SDK builds with SDF13-020 |
| 11 | `/v<major.minor>/*` (SDK bundle and chunks) and anything else | `sdk-web[.<env>].y.uno` | always |

- **CORS:** fonts (`/sdk-static-bundles-ms/*`, `/fonts/*`) and the SRI scripts are fetched in CORS mode from the
  merchant page. The gateway must return `Access-Control-Allow-Origin` for the merchant origin:
  `sdk.prod.y.uno/fonts/*` sends none, so forwarding it untouched is not enough. This proxy adds CORS itself.
- **Regions:** with an `apiUrl` override the SDK no longer adds the key's region to hosts, so a gateway serving
  EU / MENA keys must route them to the regional hosts itself (`api.eu.y.uno`, `prod.eu.y.uno`, …).
- **Versioned `assetUrl`** (`…/orchestrator/v1.10`): chunks are requested under that version segment, so the
  gateway must map it to a published `sdk-web` path (this proxy normalizes it to `versions.json` latest).
- **Payment Link:** also forward the checkout root files (`/favicon.ico`, `/manifest.json`, `/robots.txt`,
  `/asset-manifest.json`), and rewrite the absolute `checkout.<env>.y.uno` origin in `index.html` to the base
  path, as this proxy does, or the bundle loads from Yuno.
- **Popup return page (SDK 1.11.25+):** when a redirect payment method opens in a popup, the provider sends the
  shopper back to the page that closes the window. The merchant must send `<base>/redirect.html?popup=true` in
  the `sdk_payments_popup_return_url` metadata; without it the provider returns to the Yuno host
  (`sdk-3ds[.<env>].y.uno`), which breaks the white-label promise. Rule 4 already serves it: forward the GET
  with the query string unchanged (the page reads `popup=true`), and let the same rule serve the two files it
  loads, `/assets/redirectUrl-*.js` and `/assets/validate-url-*.js`. Do not add a
  `Cross-Origin-Opener-Policy` header to that response or to the merchant page, or the page cannot tell the SDK
  the shopper is back. Only GET reaches the page: it is static (the Yuno host answers 405 to a POST, this proxy
  404); providers that return with POST are bounced to a GET by the Yuno integration.
- **Provider 3DS pages (SDK builds with SDF13-020):** for some providers Yuno hosts the page that opens the bank's
  challenge, and the SDK now loads it through the partner base. Without rule 10 it falls to rule 11 and the
  challenge does not open, so add the rule before upgrading the SDK.
  - Forward GET and POST. The bank returns with an `application/x-www-form-urlencoded` POST: send the body as it
    comes.
  - Pass redirects (`302`, `303`) back to the browser. Do not follow them in the gateway.
  - Keep the response headers, `Content-Security-Policy` and `Cache-Control: no-store` included, and never cache.
  - Forward the shopper's `User-Agent`, `Accept` and `X-Forwarded-For`: the authentication uses the browser data.
  - Forward only these paths, not the whole service.
  - Known limit: this rule covers the page that opens the challenge. The way back still uses a Yuno host, and a
    gateway mounted under a sub-path needs an update of the Braintree page first. Check with Yuno before you
    upgrade the SDK.
- **Reject `.` / `..` path segments** before forwarding (this proxy returns 400). Otherwise
  `/sdk-static-bundles-ms/../…` resolves to any path on the upstream, including the production API gateway.
- **Fallback:** SDK builds with CORECM-20136 load the fraud scripts, the Samsung Pay PT button and Builder fonts
  from Yuno again if the gateway can't serve them, so a missing rule degrades instead of breaking. The white-label
  promise (no `*.y.uno` requests) still needs every rule above.

### Payment Link checkout white-label (CORECM-18149)

A merchant white-labels the hosted checkout by mapping `checkout.<env>.y.uno/payment?session=…` onto their own
`host/<BASE_PATH>/payment?session=…`. Emulate it locally with `CHECKOUT_UPSTREAM` (the `sdk-checkout` app shell)
and `CHECKOUT_BFF_UPSTREAM` (the BFF it calls):

- **SPA routes** (`/payment`, `/payment/status`, `/enroll`) fetch `CHECKOUT_UPSTREAM/index.html`; the proxy
  rewrites the absolute `PUBLIC_URL` origin (`checkout.<env>.y.uno`) to `BASE_PATH` so the CRA bundle, favicon
  and manifest load back through this proxy instead of leaking to the Yuno host. react-router resolves the actual
  route client-side from `window.location`.
- **BFF calls** — the checkout app's axios `baseURL` is the white-labeled `apiUrl`
  (`host/<BASE_PATH>/checkout-bff/v1`). After the `BASE_PATH` strip the proxy sees `/checkout-bff/*` and forwards
  it to `CHECKOUT_BFF_UPSTREAM` (`GET /checkout-bff/v1/checkout-info/{session}`,
  `POST /checkout-bff/v1/checkout/payment`).
- **Payment/enrollment status WebSocket** — `/checkout-websocket-notification-ms/ws/{payment,enrollment}` is
  forwarded to `BACKEND_WS_URL`.

The allowlist that gates `apiUrl`/`assetUrl` (`REACT_APP_WHITE_LABEL_ALLOWED_HOSTS`) lives in `sdk-checkout`;
add `localhost` to the dev env there to test through this proxy. See `sdk-checkout/CLAUDE.md` and its `README.md`
for the app-side wiring.

To try it: point a browser at `http://localhost:9090<BASE_PATH>/payment?session=<checkout-session>` with a
matching `CHECKOUT_UPSTREAM`/`CHECKOUT_BFF_UPSTREAM` env for the session's environment.

### Sub-path mounting (`BASE_PATH`)

A partner gateway is often **mounted under a sub-path** rather than at the origin root — e.g. Zuora serves the
SDK from `https://host/hosted-payment-methods/hosted-payment-form/orchestrator`. Since CORECM-17664 the SDK
preserves that prefix on **every** asset/API/WS request (it carries `apiUrl`/`assetUrl`), so the proxy must strip
it before routing.

Set `BASE_PATH` to emulate this. The proxy strips it from every incoming request (local routes, `/v1`–`/v2`
backend, the asset catch-all, and WebSocket upgrades) so the existing root-level routing matches. Empty = root
mount (default, unchanged). When set, the partner page must:

- load the SDK from `http://localhost:9090<BASE_PATH>/v<ver>/main.js`, and
- initialize with `apiUrl`/`assetUrl` = `http://localhost:9090<BASE_PATH>`.

```bash
BASE_PATH=/hosted-payment-methods/hosted-payment-form/orchestrator
# icon → http://localhost:9090/hosted-payment-methods/.../orchestrator/sdk-web/foo.svg
#      → strip BASE_PATH → /sdk-web/foo.svg → SDK_ICONS_UPSTREAM
```

> **Versioned `assetUrl`:** you can pin a bundle version on `assetUrl`
> (`…/orchestrator/v1.0`). The SDK uses that path for the JS chunks but **strips the trailing `/v<semver>`** when
> resolving host-swapped CDN assets (icons/fonts aren't versioned), so both `assetUrl = …/orchestrator` and
> `assetUrl = …/orchestrator/v1.0` route icons correctly. Needs `@yuno/sdk-web-core` ≥ 7.5.0.

Additional behaviour worth knowing:

- The injected `main.js` path is resolved at boot from `<SDK_UPSTREAM>/versions.json` (`latest.version`).
  Override with `SDK_MAIN_JS=/v1.10/main.js` in `.env`.
- Partners can reference any version (e.g. `/v1.100/main.js`); requests are normalized to the version the
  upstream actually publishes.
- Permissive CORS — caller origin is echoed back, upstream CORS headers are stripped so they can't override.

## Setup

```bash
cp .env.example .env       # then edit upstream URLs if needed
npm install
npm start                  # listens on :9090
```

For the default backend (`BACKEND_URL=http://localhost:8080`), also run the root server so `/v1/*` and `/v2/*`
calls succeed:

```bash
cd .. && npm run start:dev
```

Then open http://localhost:9090/ for the landing page (shows current proxy config). Two ways to exercise it:

- **Payment Link checkout:** open `http://localhost:9090<BASE_PATH>/payment?session=<checkout-session>` with
  `CHECKOUT_UPSTREAM`/`CHECKOUT_BFF_UPSTREAM` set to the session's environment. The checkout SPA renders under the
  non-Yuno origin and calls the BFF back through the proxy.
- **SDK:** point your own partner test pages at `http://localhost:9090` — e.g. load the SDK via
  `<script src="http://localhost:9090/v1.10/main.js">` — and the proxy fetches it from `SDK_UPSTREAM` on your
  behalf so the SDK runs against a non-Yuno origin.

## Environment variables

Copy `.env.example` to `.env` and adjust. Yuno hostnames follow two conventions:

- **SDK services** use `<service>[.<env>].y.uno` — e.g. `sdk-web.y.uno`, `sdk-web.staging.y.uno`, `sdk-web.dev.y.uno`.
- **API surface** uses an `api[-<env>].y.uno` prefix — e.g. `api.y.uno`, `api-staging.y.uno`, `api-dev.y.uno`.
- **WebSocket service** has NO `api-` prefix — it's `<env>.y.uno` directly (`prod.y.uno`, `staging.y.uno`, `dev.y.uno`).
- **Sandbox:** every `<service>.<env>.y.uno` host also exists with `sandbox` (`sdk-web.sandbox.y.uno`,
  `sdk-web-card.sandbox.y.uno`, `sdk-3ds.sandbox.y.uno`), for merchants testing with sandbox keys. The popup
  return page is served from `sdk-3ds.sandbox.y.uno` there.

| Var                  | Purpose                                       | Production                       | Staging                                  | Dev                                  |
| -------------------- | --------------------------------------------- | -------------------------------- | ---------------------------------------- | ------------------------------------ |
| `PORT`               | Proxy listen port                             | `9090`                           | `9090`                                   | `9090`                               |
| `BASE_PATH`          | Sub-path the proxy is mounted under (stripped before routing); empty = root | _(empty)_ | _(empty)_ | `/hosted-payment-methods/.../orchestrator` |
| `CHECKOUT_UPSTREAM`  | sdk-checkout app shell (`/payment`, `/enroll`, CRA bundle) | `https://checkout.y.uno` | `https://checkout.staging.y.uno`         | `https://checkout.dev.y.uno`         |
| `CHECKOUT_BFF_UPSTREAM` | Checkout BFF (`/checkout-bff/*`); NO `api-` prefix      | `https://prod.y.uno`    | `https://staging.y.uno`                  | `https://dev.y.uno`                  |
| `SDK_UPSTREAM`       | Main SDK bundle                               | `https://sdk-web.y.uno`          | `https://sdk-web.staging.y.uno`          | `https://sdk-web.dev.y.uno`          |
| `SDK_CARD_UPSTREAM`  | Card-form / secure-fields micro-app           | `https://sdk-web-card.y.uno`     | `https://sdk-web-card.staging.y.uno`     | `https://sdk-web-card.dev.y.uno`     |
| `SDK_3DS_UPSTREAM`   | 3DS challenge / redirect / session-id pages   | `https://sdk-3ds.y.uno`          | `https://sdk-3ds.staging.y.uno`          | `https://sdk-3ds.dev.y.uno`          |
| `SDK_STATIC_UPSTREAM`| Static assets (`/icons`, `/css`, `/brands`, `/c2p`, `/wallets`, `/fonts`) | `https://sdk.prod.y.uno`   | `https://sdk.prod.y.uno`                 | `https://sdk.prod.y.uno`             |
| `SDK_ICONS_UPSTREAM` | Icon assets (`/sdk-web`, `/flags`, `/*.png`)  | `https://icons.prod.y.uno`       | `https://icons.prod.y.uno`               | `https://icons.prod.y.uno`           |
| `SDK_STATIC_BUNDLES_UPSTREAM` | Fonts, Forter, Riskified SRI (`/sdk-static-bundles-ms/*`) | `https://prod.y.uno`    | `https://staging.y.uno`                  | `https://staging.y.uno`              |
| `PROVIDER_3DS_UPSTREAM` | Provider 3DS pages (Braintree, Orbital, Opayo, Chase); NO `api-` prefix | `https://prod.y.uno` | `https://staging.y.uno` | `https://dev.y.uno` |
| `BACKEND_URL`        | SDK API (`/v1/*`, `/v2/*`)                    | `https://api.y.uno`              | `https://api-staging.y.uno`              | `https://api-dev.y.uno`              |
| `BACKEND_WS_URL`     | WebSocket upgrades                            | `https://prod.y.uno`             | `https://staging.y.uno`                  | `https://dev.y.uno`                  |
| `SDK_MAIN_JS`        | Override the injected main.js path (leave unset) | `/v1.10/main.js`              | `/v1.10/main.js`                         | `/v1.10/main.js`                     |

Defaults:

- `SDK_CARD_UPSTREAM`, `SDK_3DS_UPSTREAM`, `BACKEND_WS_URL` fall back to `SDK_UPSTREAM` / `BACKEND_URL` when unset.
- `SDK_STATIC_UPSTREAM` and `SDK_ICONS_UPSTREAM` default to the fixed `sdk.prod.y.uno` / `icons.prod.y.uno`
  hosts: the SDK host-swaps those from `*.prod.y.uno` regardless of environment. `SDK_STATIC_BUNDLES_UPSTREAM`
  defaults to `prod.y.uno`; only the Riskified SRI beacon differs per environment (`staging.y.uno` outside
  production).
- `CHECKOUT_UPSTREAM` and `CHECKOUT_BFF_UPSTREAM` default to sandbox (`https://checkout.sandbox.y.uno`,
  `https://sandbox.y.uno`) — set both to the environment matching your checkout session.
- `SDK_MAIN_JS` is auto-resolved from `<SDK_UPSTREAM>/versions.json` (`latest.version`), falling back to `/v1.10/main.js`.
- `BACKEND_URL` can also point at a local backend (`http://localhost:8080`) — run `cd .. && npm run start:dev`.

## Layout

```
white-label-proxy-server/
├── server.js              # Express + http-proxy server (single file)
├── pages/                 # Landing page (index.html)
├── static/                # Page JS/CSS (api.js, styles.css)
├── .env.example
└── package.json
```
