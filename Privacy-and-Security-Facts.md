What the site stores:

- Nothing in a database; it has none. Accounts live in the
  [backend](https://github.com/dualityvpn/backend/wiki).
- Two httpOnly cookies, `access_token` (2 hours) and `refresh_token` (30 days), `SameSite=Lax`,
  `Secure` in production. For the Mini App session in production they are
  `SameSite=None; Secure; Partitioned`, because Telegram Web shows the Mini App in an iframe.
- `next-intl` uses the `NEXT_LOCALE` cookie to remember the language.

Which services the code talks to, and what is sent:

| Service | When | What is sent |
|---|---|---|
| Duality user API | Every account, subscription and non-card payment action | The form fields, the access token, and on Google, Apple and Telegram sign-in a client fingerprint |
| Stripe | Plan list; creating and checking a Checkout session | Price id, quantity, the customer's e-mail and user id (as `client_reference_id` and metadata), and the follower coupon id when the account holds one. Card data is entered on Stripe's page, not on this site. |
| Firebase Authentication | Google or Apple sign-in | The sign-in runs in a popup of the Firebase SDK; the resulting ID token is forwarded to the user API |
| Google Tag Manager | Public pages, only when `NEXT_PUBLIC_GTM_ID` is set | The script is not loaded on the `/legal` pages or in the Mini App; the `<noscript>` iframe is in every page. Which tags the container runs is configured outside this repository. |
| Support desk intake | Contact form and abuse form, when `SUPPORT_CONTACT_WEBHOOK` is set | Name, e-mail, message, `User-Agent`, `Referer`, locale. For the abuse form the name is first and last name, the message carries the other fields as labelled lines, and `form` is `abuse`. |
| Telegram | Mini App pages | The browser loads `telegram-web-app.js` from `telegram.org` |
| Google STUN server | `/tools/ip-leak-test` | The browser opens a WebRTC connection to `stun.l.google.com:19302` to find the addresses WebRTC exposes |

The variables named here are on [Configuration](Configuration).

Other facts:

- The client fingerprint
  ([`src/lib/utils/fingerprint.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/utils/fingerprint.ts))
  is the base64 encoding of the user agent, the browser language, the screen width and height and
  the time zone offset. It is not hashed.
- `src/app/api/whoami` returns the visitor's IP address, the country, region and city headers set by
  the proxy in front of the site, the user agent and `Accept-Language`. The handler writes nothing.
- The `refresh_token` cookie is set and cleared, but no handler uses it to renew the access token;
  after the access token expires the user signs in again.
- The only `Content-Security-Policy` header is the `frame-ancestors` directive on the Mini App
  paths; there is no script or connect policy (see [Architecture](Architecture)).
- The site has no CAPTCHA and no rate limiting of its own on the forms or the route handlers.
- Route handlers and the form action log failures with `console.error`: the step that failed,
  the HTTP status or the kind of error (`src/lib/utils/log.ts`). They do not log the user API
  address, webhook URLs, tokens, e-mail addresses, form contents or request and response
  bodies.
- The Mini App pages are marked `noindex`.
