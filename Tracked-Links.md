A partner makes one link per placement in the [cabinet](Partner-Cabinet) ("Tracked links",
`GET`/`POST /v1/partner/links`, `DELETE /v1/partner/links/<slug>`), named by him, for example
"YouTube video 12 Dec". Each gets a slug of 5 symbols and the address
`https://dualityvpn.io/r/<CODE>/<slug>` (`src/app/[locale]/r/[code]/[slug]`). The page is the
[share page](Share-Link) of the code, with the slug carried further:

- The Telegram button starts the bot with `<CODE>-<slug>`: the bot enters the code and counts the
  entry for the link.
- The OneLink adds `af_sub1=<slug>` and `utm_content=<slug>`; without the OneLink the Google Play
  referrer gets `utm_content=<slug>`.
- The visit is counted for the link (`src/components/InvitePage/ClickBeacon.tsx`, the server action
  `src/app/actions/partner-click.ts`, `POST /v1/partner/public/<CODE>/links/<slug>/click`): in the
  browser, so link previews and crawlers that run no scripts are not counted, and once per tab
  session. Nothing about the visitor is sent. user-api answers the same whether the link exists or
  not and caps what a link can count in an hour, so the page renders the same for an unknown slug.
  A slug not of a slug's form (`[A-Za-z0-9]{3,12}`) goes to `/r/<CODE>`.

The cabinet shows per link: clicks, code entries and paying customers, and a line "Not through a
link" for the code's entries and customers no link is credited with. What a link can see, as the
cabinet says: a code entry counts for a link only when the follower opens the Telegram bot from its
page; a code the app applies (OneLink) or the follower types counts for the code alone. Payments
and the partner's share are counted by code, whichever way a customer came.
`e2e/share-link.spec.ts` and `e2e/partner-cabinet.spec.ts` cover both sides against
`e2e/mock-api.mjs` (see [Tests](Tests)).

The backend side is on the backend's
[Partners](https://github.com/dualityvpn/backend/wiki/Partners) page.
