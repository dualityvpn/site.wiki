Every path the site serves. What each feature does in the code is on [Features](Features).

| Path | What it is |
|---|---|
| `/` | Home page |
| `/pricing` | Free, Basic and Premium plans, monthly or yearly |
| `/download` | Links to the App Store, Google Play, the Android APK, the Windows app (beta, a zip), SideQuest and the Telegram bot |
| `/partners` | The partner program; 404 until its text and terms are in place (see [Partner page](Partner-Page)) |
| `/creators` | The media kit for a paid integration (a fixed fee per video); 404 until its text is in place (see [Media kit](Media-Kit)) |
| `/router` | How to put Duality VPN on an OpenWrt router, with the installer `/router.sh`; 404 until its text is in place (see [Router guide](Router-Guide)) |
| `/partner` | The partner cabinet: the code issued in one click, the share link, customers, earnings, wallet and payouts; not indexed (see [Partner cabinet](Partner-Cabinet)) |
| `/r/<CODE>` | A partner's share link: the code, the bonus it gives and the install buttons; not indexed (see [Share link](Share-Link)) |
| `/routing` | The per-country routing feature of the apps |
| `/servers`, `/servers/[country]` | Server locations, one page per country in `src/data/server-locations.ts` |
| `/vpn-for/[slug]`, `/not-working/[slug]`, `/vpn-for-country/[slug]` and their hubs | Landing pages: the app per platform, what to check when an app does not work, using the app in a country. One route per kind, the pages in `src/data/landing-pages.ts`, their text in `content/landing/` in English, Russian, Turkish and Persian (other locales show the English text), not in this repository: see [Landing pages](Landing-Pages) |
| `/blog`, `/blog/[slug]` | Blog |
| `/tools/ip-leak-test` | IP leak test |
| `/contact-us`, `/abuse` | Contact form and abuse report form |
| `/tos`, `/privacy`, `/white-paper`, `/press` | Terms, privacy policy, white paper, press facts |
| `/legal/tos`, `/legal/privacy`, `/legal/bandwidth` | The policies without header and footer, for the apps' web views |
| `/registration`, `/signin`, `/restore-password`, `/auth/verify` | Sign-up, sign-in, password reset, e-mail link verification |
| `/profile`, `/profile/plans`, `/profile/email`, `/profile/password`, `/profile/delete` | Account area: current plan, buying a subscription by card or another listed method, account settings |
| `/delete_account` | Account deletion entry point for app users |
| `/success` | Return page after Stripe Checkout |
| `/telegram`, `/telegram/plans`, `/telegram/open` | Telegram Mini App: the subscription link with a QR code, plans paid with Telegram Stars, hand-off to a VPN client |

All of the above sit under a locale prefix. Also served, without one: `/sitemap.xml`,
`/robots.txt`, `/llms.txt`, `/manifest.webmanifest`, `/.well-known/assetlinks.json` and
`/.well-known/apple-app-site-association`.

`/tos` and `/privacy` have their own text in English and Russian (in the documents of the
operator, see [Texts not in the repository](Texts-Not-in-the-Repository));
`/white-paper`, `/press` and `/tools/ip-leak-test` in English only. Under the other locales they
show the English text and are left out of the sitemap and of hreflang
(`src/i18n/page-text-locales.ts`).
