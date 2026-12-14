`/vpn-for/<platform>`, `/not-working/<app>`, `/vpn-for-country/<country>` and their hubs (see
[Routes](Routes)). Which pages there are, their kind, platform and links are code, in
[`src/data/landing-pages.ts`](https://github.com/dualityvpn/site/blob/main/src/data/landing-pages.ts).
Their text is the operator's content and is kept in the private assets repository: one JSON file
per page and language, `content/landing/<kind>/<slug>.<locale>.json`, and
`content/landing/ui.<locale>.json` for the hub pages and the headings around the text, in each
language of `LANDING_LOCALES`. The directory is git-ignored and `deps/fetch.sh` fills it (see
[Build](Build#what-a-build-downloads)). There are no stand-ins.

A page is published when its English file is there (`src/lib/landing/content.ts`), and a hub when it
has a published page. A page written for one market lists its languages in `locales` (the US bank
and payment pages: English and Spanish); under the other locales it shows the English text with
the English page as canonical, and the hubs of those languages leave it out. Without the assets
repository none is: the landing routes and hubs answer 404, the sitemap has no entries for them
and the footer has no links to the hubs. A file of a published page that is missing or does not
match its schema stops the build.

The texts write device limits, the free gift and a partner code's bonus as tokens
(`{{devices.basic}}`, `{{free.welcomeGb}}`, `{{partners.codeBonusGb}}`,
`{{partners.followerTrialDays}}`), see [Prices and plan copy](Prices-and-Plan-Copy).

How the production build is tested over every landing page is on [Tests](Tests).
