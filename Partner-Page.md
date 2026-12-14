`/partners`: the partner program for bloggers. Its text is in the private assets repository, one
JSON file per language of `PARTNER_LOCALES`
([`src/data/partners.ts`](https://github.com/dualityvpn/site/blob/main/src/data/partners.ts)),
`content/partners/partners.<locale>.json`, read by `src/lib/partners/content.ts`: the hero, the three
steps, what a partner gets (`whatYouGet`, optional), what a partner earns, the estimate's
assumption, the rules and the questions. Every figure of the terms is a token filled from the
catalogue's `partners` block (`{{partners.fullSharePercent}}`, `{{partners.fullSharePayments}}`,
`{{partners.laterSharePercent}}`, `{{partners.minimumPayoutUsd}}`, `{{partners.payoutDelayDays}}`,
`{{partners.payoutWithinDays}}`, `{{partners.attributionWindowDays}}`,
`{{partners.codeBonusGb}}`, `{{partners.followerTrialDays}}`, the days of Premium a follower gets;
a figure the catalogue lacks stops the build; see [Product catalogue](Product-Catalogue)), and the
page draws them as well: the payment strip of the hero, the facts under it and the earnings
estimate (`src/components/PartnersPage`). The labels around them are `Partners` in
`src/i18n/messages.json`, in English, the one language of the text.

The file also holds the resellers' part (`resellers`), whose terms are still placeholders in
capitals (`{{RESELLER_DISCOUNT}}`, `{{PARTNER_CONTACT}}`, ...). The page does not show it and does
not read it. The page is published when the catalogue has the `partners` terms and every
language's file is there with no such placeholder in the part it shows; otherwise it answers 404
and is left out of the sitemap, the footer and the home page. There are no stand-ins.

The hero leads with the payout terms ("Paid within <payoutWithinDays> days of your payout request,
in USDC on Polygon (PoS), from <minimumPayoutUsd>") and a worked example: one follower on Basic,
payment by payment, their first year, and 20 such followers a month
(`src/components/PartnersPage/WorkedExample.tsx`). The example and the estimate further down share one
piece of arithmetic (`src/lib/partners/earnings.ts`, the 70% net assumption the text states). "What
you get" lists the code's page, tracked links, the creative kit and payouts (`whatYouGet` in the
text, optional) next to a preview of the cabinet: the cabinet's own components (`CodeHero`,
`StatCards`, `LinksTable`) with sample figures worked out from the terms
(`src/lib/partners/sample.ts`), `inert`, in the cabinet's language. The page names no other service.

Every call to action ("Get my partner code") opens the [partner cabinet](Partner-Cabinet). Once
the page is published, the footer links to it ("Start earning with us", `Footer.partners`) and the
home page has a band with the terms (`src/app/[locale]/sections/partners-cta.tsx`, `Home.Partners`),
in every locale.

Related: [Share link](Share-Link), [Tracked links](Tracked-Links),
[Creative kit and partner terms](Creative-Kit), [Media kit](Media-Kit) (`/creators`, linked from
the hero), and the backend side in the
[backend wiki](https://github.com/dualityvpn/backend/wiki/Partners).
