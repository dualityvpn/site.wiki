```
browser ──> proxy.ts ──> app/[locale]/…     pages (server and client components)
browser ──> app/api/…  ──────────────────>  user API (API_BASE_URL, Bearer access token)
                       └─────────────────>  Stripe API (plan list, Checkout sessions)
browser ──> app/actions/send-form ───────>  support desk intake
```

The user API is the [backend](https://github.com/dualityvpn/backend/wiki); the variables named
here are on [Configuration](Configuration).

- [`src/proxy.ts`](https://github.com/dualityvpn/site/blob/main/src/proxy.ts) runs before page requests,
  not before `/api`: it redirects `www.` to the bare host, `/` to `/en`, and content paths without
  a locale (`/blog`, `/servers`, `/tools`, `/white-paper`, `/routing`, `/press`, the landing pages)
  to the default locale, all with 308; everything else goes to the `next-intl` middleware, which
  detects the language from `Accept-Language` and the `NEXT_LOCALE` cookie.
- The browser never calls the user API. The route handlers under `src/app/api/` forward to it and
  pass its status and JSON body back; the tokens stay in cookies set by the handlers.
- [`next.config.ts`](https://github.com/dualityvpn/site/blob/main/next.config.ts) sets
  `output: 'standalone'`, the security headers (HSTS, `nosniff`, `X-Frame-Options: SAMEORIGIN`,
  `Referrer-Policy`, `Permissions-Policy`) and, for the Mini App paths only,
  `Content-Security-Policy: frame-ancestors 'self' https://web.telegram.org`, so that Telegram Web
  can show them in an iframe.

## Directory layout

```
.
├── app/
│   ├── [locale]/     pages
│   ├── api/          route handlers: auth, profile, payments, Telegram, whoami
│   └── actions/      server action behind the contact and abuse forms
├── components/       page components, one folder each with its SCSS module
├── ui/               Button, Card, Checkbox, Input, SectionWithHeader
├── lib/              API clients, hooks, types, config, pricing, blog, SEO, Telegram helpers
├── data/             server locations, landing pages, partner locales
├── content/          blog posts, policies, white paper, llms.txt (not in the repository)
├── i18n/             locales, routing, messages.json
├── styles/           SCSS variables, mixins, typography
├── scripts/          price check, fetch.sh, IndexNow submission
├── deps/placeholders/     stand-ins for the images and texts that are not in the repository
├── e2e/              Playwright smoke tests and a mock of the user API
├── catalog/          the product catalogue (not in the repository)
├── instrumentation.ts  start-up check of the server: the product catalogue
└── proxy.ts          redirects (www, `/`, unprefixed content pages) and locale routing
```

What `content/`, `catalog/` and `deps/placeholders/` hold, and how a build fills them, is on
[Build](Build#what-a-build-downloads).

## Rules the code follows

See [`docs/CODESTYLE.md`](https://github.com/dualityvpn/site/blob/main/docs/CODESTYLE.md).

- The environment is read in two modules, `src/lib/config/env.ts` (public values) and
  `src/lib/config/env.server.ts` (server values); everything else imports typed values from
  `src/lib/config/`.
- `src/lib/pricing/catalog.ts` is the only module of the site that reads the
  [duality-config](https://github.com/dualityvpn/config/wiki) catalogue;
  `src/lib/i18n/app-strings.ts` the only one that reads its app strings (the copy the site shares with
  the [iOS](https://github.com/dualityvpn/ios/wiki) and
  [Android](https://github.com/dualityvpn/flutter/wiki) apps, added to the `next-intl` messages in
  `src/i18n/request.ts`; a site locale the apps do not have, `fa`, reads English).
- Forms are `react-hook-form` with `zod` schemas kept next to the types in `src/lib/types/`.
- Styling is SCSS modules; TypeScript is `strict`.
