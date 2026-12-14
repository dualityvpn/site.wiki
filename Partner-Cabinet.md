`/partner` (`src/app/[locale]/partner`, `src/components/PartnerCabinet`) is where a blogger becomes a
partner and runs it. The partner is the site account (the backend's
[Partners](https://github.com/dualityvpn/backend/wiki/Partners) page, "The partner cabinet");
signing in with Telegram is one way into that account. It is its own route, so it works whether
[`/partners`](Partner-Page) is published or not, and it is not indexed. It is English; another
locale opens `/en/partner`.

- Signed out (no `access_token` cookie, the profile's guard): sign in or create an account. The
  sign-in page goes to the profile afterwards, so the page says to come back.
- Signed in, no partner yet: "Get my partner code". One click issues the code
  (`POST /v1/partner/signup`), and the cabinet shows it. When the catalogue names a Partner Terms
  version (`partners.termsVersion`, read in `src/lib/pricing/catalog.ts`), a required checkbox "I
  accept the Partner Terms v<version>" (linking `/partners/terms`, in a new tab, see
  [Creative kit and partner terms](Creative-Kit#partner-terms)) comes first, and the signup sends
  the version; user-api records the acceptance. Without it there is no checkbox, only the note.
- A partner who has not accepted the current version (`terms_accepted` false in
  `GET /v1/partner`: he signed up before the terms, or before a new version): a banner with the
  same checkbox and "Accept" (`POST /v1/partner/terms`).
- A partner: the code and the [share link](Share-Link) `/r/<CODE>` with copy, share (where the
  browser can), Telegram share and "Open your page"; the display name the share page names the
  partner by ("How your page names you", `PUT /v1/partner/profile`, empty puts the code back);
  customers, earned, balance and the next payout; the recent sales; the wallet, an address for
  USDC on Polygon (PoS) (react-hook-form and zod, `PUT /v1/partner/wallet`; a USDT TRC-20 address
  saved before the move comes back as none with `wallet_outdated`, and the cabinet asks for a USDC
  address; a paid payout links to Polygonscan, or Tronscan for one paid before) and the payout by
  state: below the minimum (how far), no wallet, available ("Request", `POST /v1/partner/payout`),
  requested (the day it is paid by); the payouts so far.

The cabinet also holds the [tracked links](Tracked-Links) and the [creative kit](Creative-Kit).

The calls go through server actions
([`src/app/actions/partner.ts`](https://github.com/dualityvpn/site/blob/main/src/app/actions/partner.ts))
with the access token, as the profile's route handlers do (`src/lib/utils/backend-proxy.ts`). The
Telegram bot's `/partner` commands call the same use cases in user-api. `e2e/mock-api.mjs` stands
in for the endpoints (`POST /__mock/partner` sets the account's state) and
`e2e/partner-cabinet.spec.ts` covers the cabinet (see [Tests](Tests)).
