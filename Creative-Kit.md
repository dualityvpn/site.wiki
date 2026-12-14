The [cabinet](Partner-Cabinet)'s last panel ("Ready to post",
`src/components/PartnerCabinet/KitPanel.tsx`) is what a partner pastes into a video or a post: two
video scripts (about 30 and 60 seconds), a video description, a pinned comment and a Telegram post,
each with a copy button, and the site's pictures to download. The texts are the operator's, in the
private assets (`content/partners/kit.<locale>.json`, key `site_partners`, English only like the
cabinet), read on the server by
[`src/lib/partners/kit.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/partners/kit.ts); without
the file the cabinet has no kit. They write `{code}` and `{link}`, filled in the cabinet with the
partner's code and the link chosen above the texts (the code's page or one of his
[tracked links](Tracked-Links)), and the catalogue's figures as tokens
(`{{partners.followerTrialDays}}`, `{{partners.codeBonusGb}}`).

The program's rules are checked when the file is read, so a text against them stops the build:
every text is labelled as an ad (`#ad` or "sponsored"), names the code, and none promises getting
past blocks, censorship or country restrictions (`FORBIDDEN` in `src/lib/partners/kit.ts`). The rules
that matter for a post are repeated above the texts. The pictures are files the site already
serves (`/assets/images/…`); the site has no official store badges, so the kit has none. In CI
`e2e/partner-kit.mjs` puts a test kit in place (see [Tests](Tests)).

## Partner terms

`/partners/terms`: the program's terms, the agreement the [partner page](Partner-Page) links to.
They are a site document (`content/documents/partner-terms.json`, see
[Texts not in the repository](Texts-Not-in-the-Repository)) in the languages of
`PARTNER_LOCALES`, with an optional `description` for search results. The program's figures are
the catalogue's `{{partners.*}}` tokens, filled like those of the partner page
(`fillPlanFigures`, which every site document goes through). The same rule applies: the page is
published only when the document is there with no placeholder in capitals left. `/partners` does
not wait for it. The cabinet's join note ("By getting a code you accept the terms of the partner
program") links to `/partners/terms` once it is published, and to `/partners` until then. There is
no stand-in.
