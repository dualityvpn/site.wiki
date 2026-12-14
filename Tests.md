```
npx playwright install chromium     # once
npm run test:e2e
```

The smoke tests start `next dev` and the mock API themselves, with the example configuration in
[`e2e/env.ts`](https://github.com/dualityvpn/site/blob/main/e2e/env.ts) and the Telegram dev mock
switched on. They cover the public pages, sign-up and sign-in, the account area, the Telegram Mini
App and the configured links and ids. There are no unit tests.

`e2e/production.spec.ts` (the `production` project) runs against a production build
(`next build` + `next start` on port 3938), because some failures exist only there: every
[landing hub and page](Landing-Pages) in every language answers 200 when its text is published and
404 otherwise, never 500. Without the private assets the landing pages have no text; in CI
`e2e/landing-texts.mjs` then puts the test texts of `e2e/landing-texts/` in `content/landing`, so
that a hub and a page of every kind are rendered. It does nothing outside CI or over the real
texts.

The partner pages have their own specs: `e2e/partner-cabinet.spec.ts` for the
[partner cabinet](Partner-Cabinet) and `e2e/share-link.spec.ts` for the [share link](Share-Link)
and [tracked links](Tracked-Links), both against `e2e/mock-api.mjs`; in CI `e2e/partner-kit.mjs`
puts a test [creative kit](Creative-Kit) in place.

CI runs the smoke tests on every pull request (see [Deployment](Deployment)). Setting up the
project is on [Build](Build).
