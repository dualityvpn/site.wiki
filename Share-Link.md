`/r/<CODE>` (`src/app/[locale]/r/[code]`, `src/components/InvitePage`, `src/lib/partners/share.ts`) is the
link a partner shares, `https://dualityvpn.io/r/<CODE>`, shown in the
[partner cabinet](Partner-Cabinet) (and by the bot's `/partner`). Without a locale it goes to the
visitor's language like the other app pages; the text is `Invite` in `src/i18n/messages.json`, every
locale, and "Enter a code" is the apps' own `Code.Title`.

- The page is co-branded: "<Name> recommends Duality VPN", where the name is the display name the
  partner set in the cabinet (`PUT /v1/partner/profile`), or the code when there is none. Under it
  the offer: "get <N> days of Premium free", N being `partners.followerPremiumTrial.days` (assets
  v22; user-api grants the trial once per account). A catalogue without that block falls back to
  "get <N> GB of traffic", N being the GB of the one-time product whose `internalPackageId` is
  `partners.codeBonusPackage` (duality-config 8.0.0), and one with neither names no amount. The
  cabinet's join text and pitch, and the facts of `/partners`, follow the same choice
  (`partnerFollowerOffer` in `src/lib/pricing/catalog.ts`; see [Product catalogue](Product-Catalogue)).
- The code is on a black ticket with "Code applied", a copy button and "enter it under Enter a
  code".
- The buttons: the App Store; Google Play with the code in the install referrer
  (`utm_source=<site>&utm_medium=partner&utm_campaign=<CODE>`); the Telegram bot with
  `?start=<CODE>`, which enters the code for the follower's account.
- Under them the home page's own points (`Home.Trust.features`) and a short FAQ: how to use the
  code (`Invite`), then the home FAQ's platforms and logging answers (`Home.FAQ.items`). Nothing on
  the page is written for it beyond the code's instructions, so it makes no claim the site does not
  make already. The site shows no store ratings, so neither does this page.
- The one lookup is the display name (`src/lib/partners/public.ts`, `GET /v1/partner/public/<CODE>`,
  kept 5 minutes). user-api answers `display_name: null` alike for an unknown code, a code that is
  no partner's and a partner without a name, so the page renders those three the same way and
  reveals nothing about which codes exist. If user-api does not answer within 2 seconds the page
  shows the code. Every code of a code's form (`[A-Za-z0-9_-]{3,50}`, shown in capitals) gets the
  page. Anything else goes to `/download`. The page is `noindex` and is not in the sitemap.
- The store buttons go through the AppsFlyer OneLink the apps already handle
  (`NEXT_PUBLIC_APP_ONELINK_URL`, production `https://<onelink domain>/<template id>`), with
  `code=<CODE>`, `pid=partner`, `c=<CODE>` and
  `utm_source=<site>&utm_medium=partner&utm_campaign=<CODE>`. On a phone the OneLink opens the
  installed app or sends the phone to its own store, whichever button was pressed; a computer goes
  to the button's store (`af_web_dp`). Both apps ([dualityvpn/ios](https://github.com/dualityvpn/ios/wiki)
  and [dualityvpn/flutter](https://github.com/dualityvpn/flutter/wiki), `develop`) read `code`
  from AppsFlyer's conversion and deep-link data, keep it until the follower signs in and apply it
  for the account (`POST /v1/referral/apply`, or with the sign-up), the same entry "Enter a code"
  makes, so the partner's sale is attributed as for a typed code. The ticket then says the app
  applies the code itself, and to enter it under "Enter a code" if it does not (an iPhone install
  is matched without the advertising id, so not every install carries it).
- Without `NEXT_PUBLIC_APP_ONELINK_URL` the buttons are the plain store links (the App Store link
  of the site, and Google Play with the code in the install referrer, which the apps do not read),
  and the ticket says to type the code. See [Configuration](Configuration).

A link per placement, `/r/<CODE>/<slug>`, is on [Tracked links](Tracked-Links).
