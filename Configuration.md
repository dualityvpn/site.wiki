[`.env.example`](https://github.com/dualityvpn/site/blob/main/.env.example) lists every variable
the code reads, with an example value and one line on each.
[`src/lib/config/env.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/config/env.ts) and
[`src/lib/config/env.server.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/config/env.server.ts)
validate the values once with zod; a malformed value stops the build or the server with the name
of the variable.

None is needed for `npm run build` or `npm run start` to work. A feature whose value is missing
is left out: no download button without a link, no tag manager without an id, and
`/.well-known/assetlinks.json` and `/.well-known/apple-app-site-association` answer 404.

The last column says how [`deploy.yml`](Deployment) sets each value.

## Run time

Read by the server when it handles a request, never sent to the browser.

| Variable | What it is | In `deploy.yml` |
|---|---|---|
| `API_BASE_URL` | Base URL of the user API ([backend](https://github.com/dualityvpn/backend/wiki)), version prefix included (ends with `/v1`) | secret |
| `NEXT_PUBLIC_API_BASE_URL` | Fallback, read only when `API_BASE_URL` is empty | not set |
| `STRIPE_SECRET_KEY` | Stripe secret key: lists the plans and creates Checkout sessions | secret |
| `SUPPORT_CONTACT_WEBHOOK` | Full URL of the support desk intake: receives the contact form and the abuse report form | secret, required to deploy |
| `ANDROID_CERT_SHA256` | SHA-256 fingerprints of the Android signing certificates, comma-separated, for `assetlinks.json` | variable |
| `APPLE_APP_ID` | Apple appID (team id, a dot, bundle id), for `apple-app-site-association` | variable |
| `INDEXNOW_KEY` | The IndexNow key, served at `/indexnow.txt`; after each deploy `.github/scripts/indexnow.mjs` submits the pages whose lastmod is in the last two days. Unset, both are skipped | variable |

## Build time

Compiled into the bundle by `next build`; the Dockerfile takes each one as a build argument, and
changing one means building again.

| Variable | What it is | In `deploy.yml` |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | Public origin of the site: canonical links, sitemap, `robots.txt`, the return address of Stripe Checkout. Default `https://dualityvpn.io`. | variable |
| `NEXT_PUBLIC_GTM_ID` | Google Tag Manager container id | variable |
| `NEXT_PUBLIC_APP_STORE_ID` | Numeric App Store id: store listing link and Safari's app banner | variable |
| `NEXT_PUBLIC_ANDROID_PACKAGE` | Android package name: Google Play link and `assetlinks.json` | variable |
| `NEXT_PUBLIC_IOS_DOWNLOAD_URL` | Link behind the iOS and macOS download buttons (an attribution link); unset, the App Store listing | variable |
| `NEXT_PUBLIC_APP_ONELINK_URL` | AppsFlyer OneLink template the apps read `code` from (`https://<onelink domain>/<template id>` in production); the store buttons of `/r/<CODE>` go through it with the code (see [Share link](Share-Link)). Optional: unset, they are plain store links | variable |
| `NEXT_PUBLIC_ANDROID_APK_URL` | Direct download of the Android APK | variable |
| `NEXT_PUBLIC_WINDOWS_ZIP_URL` | Direct download of the Windows app (beta), a zip; `<url>.sha256` next to it is linked as its checksum. Unset, nothing on the site offers or names Windows | variable, optional |
| `NEXT_PUBLIC_SIDEQUEST_URL` | SideQuest listing of the app | variable |
| `NEXT_PUBLIC_TELEGRAM_BOT_URL` | Address of the Telegram bot | variable |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Support address: the policy pages, and `{{support.email}}` in the texts under `content/` | variable |
| `NEXT_PUBLIC_APP_DEVELOPER` | Developer of the apps as the stores name it, on the account deletion page; unset, not named | variable |
| `NEXT_PUBLIC_FIREBASE_API_KEY`, `_AUTH_DOMAIN`, `_PROJECT_ID`, `_STORAGE_BUCKET`, `_MESSAGING_SENDER_ID`, `_APP_ID` | Firebase web app, for Google and Apple sign-in | secrets |

## Development and build inputs

| Variable | What it is |
|---|---|
| `NEXT_PUBLIC_TELEGRAM_DEV_MOCK` | Set to `1` with `next dev` to run the Mini App pages outside Telegram on mock data. Read in `src/lib/telegram/dev-mock-loader.ts`; production builds drop the mock. |
| `DUALITY_ASSETS_DIR`, `ASSETS_REPO_URL` | Where `deps/fetch.sh` finds the real images, texts and product catalogue (see [Build](Build#what-a-build-downloads)). |
| `DUALITY_CONFIG_CATALOG` | Directory of the product catalogue, read by `duality-config` only, at build time and run time: `catalog` with the private assets, unset or empty for the package's example. See [Product catalogue](Product-Catalogue). |

Also read outside `src/lib/config/`: `NODE_ENV`, the site origin in `next-sitemap.config.js`, and
`DUALITY_CONFIG_CATALOG` (by `duality-config`).

## What is and is not in the source

The operating company's name, registered address and registration numbers are only in the
operator's texts (see [Texts not in the repository](Texts-Not-in-the-Repository)). What is
written in the source: the default of `NEXT_PUBLIC_SITE_URL`, the jurisdiction named on `/press`
and in the FAQ, and the download links of the third-party VPN clients the Mini App hands off to
(`src/lib/telegram/vpn-clients.ts`). Prices are not in the source either: see
[Prices and plan copy](Prices-and-Plan-Copy).
