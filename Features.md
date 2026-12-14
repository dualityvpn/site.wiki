What the site does, and where in the code. The paths are listed on [Routes](Routes); how the
pieces connect is on [Architecture](Architecture).

| Capability | Mechanism in the code |
|---|---|
| Eight locales | `en`, `es`, `pt`, `ru`, `tr`, `id`, `ar`, `fa` (`src/i18n/locales.ts`), every page under a locale prefix through `next-intl`; Arabic and Persian are rendered right to left. `/` redirects to `/en`. |
| Sign-up and sign-in by e-mail and password | `src/app/api/auth/sign-up`, `src/app/api/auth/login` forward to the user API; password reset and e-mail link verification through `src/app/api/auth/restore` and `src/app/api/auth/verify`. |
| Sign-in with Google or Apple | Firebase `signInWithPopup` in the browser (`src/lib/hooks/useSocialAuth.ts`); the ID token goes to the user API through `src/app/api/auth/firebase`. |
| Sign-in from Telegram | The Mini App posts `Telegram.WebApp.initData` to `src/app/api/auth/telegram`; the user API checks its signature. |
| Session | The token pair returned by the user API is kept in httpOnly cookies (`src/lib/utils/auth.ts`); the browser never reads it. |
| Account area | Current plan, e-mail change, password change, account deletion: `src/app/api/profile/*` forwards each call with the access token (`src/lib/utils/backend-proxy.ts`). |
| Card payment | Stripe Checkout in `subscription` mode only (`src/app/api/checkout_sessions`); the plan list is read from Stripe (`src/app/api/products`); `/success` checks the session (`src/app/api/checkout/verify`). |
| A partner's code on the web | An account that holds the follower discount (user-api's `GET /v1/code/discount`, see [Partners in the backend wiki](https://github.com/dualityvpn/backend/wiki/Partners), "The follower discount") gets its Stripe coupon as the session's discount; the server reads it with the access token, the browser has no say (`src/lib/checkout/`). The plans show the same answer (`src/app/api/checkout/discount`): the first payment less the percent, the full price struck through. The session takes no promotion codes. |
| Telegram Stars payment | `src/app/api/telegram/stars/*` gets the products and an invoice link from the user API; the Mini App opens it with `Telegram.WebApp.openInvoice`. |
| Enter a code in the Mini App | One field for a voucher key, a referral code or a promo code (`src/components/RedeemCode`): `src/app/api/code/redeem` forwards it as typed to the user API's `POST /v1/code/redeem`, then the subscription is read again. Its copy is the apps' `Code.*` strings of [duality-config](https://github.com/dualityvpn/config/wiki). |
| Subscription link in the Mini App | The xray JSON subscription URL with a QR code (`src/components/QrCode`), a regenerate action (`src/app/api/profile/subscription/rotate`), and hand-off to the Happ and incy clients by deep link through `/telegram/open` (`src/lib/telegram/vpn-clients.ts`). |
| Blog | Markdown under `content/blog/<locale>/`, parsed with `gray-matter` and `unified`; a locale without a folder shows the English posts. The posts are not in this repository, see [Blog](Blog). |
| IP leak test | `/tools/ip-leak-test` shows the visitor's public IP address (`src/app/api/whoami`) and the addresses WebRTC exposes. |
| Contact and abuse forms | A server action (`src/app/actions/send-form.ts`) sends each form to the support desk intake (`SUPPORT_CONTACT_WEBHOOK`) |
| App links | `/.well-known/assetlinks.json` and `/.well-known/apple-app-site-association` are built from the environment. |
| Prices | No price is written in this repository; all come from the product catalogue, read through the `duality-config` package (see [Prices and plan copy](Prices-and-Plan-Copy)). |
