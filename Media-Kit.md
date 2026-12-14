`/creators`: the page for channels that want a paid integration, a fixed fee per video booked as a
series, rather than the [partner program](Partner-Page)'s share of sales. Its text is in the
private assets repository, `content/creators/creators.en.json` (key `site_creators`), read by
`src/lib/creators/content.ts`: the hero with its series panel, who we are, what we offer, what we ask,
how a booking goes, the questions, the closing call, the Telegram address every call to action
opens, and `fromPartners`, the text of the link to it in the hero of `/partners`. It is English
only and holds no tokens.

The page reuses the layout of `/partners`
(`src/components/PartnersPage/PartnersPage.module.scss`) and adds its own blocks
(`src/components/CreatorsPage`). Without the file it answers 404, is left out of the sitemap, and
`/partners` shows no link to it. There is no stand-in (see [Build](Build#what-a-build-downloads)).
