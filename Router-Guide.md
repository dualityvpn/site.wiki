`/router`: how to put Duality VPN on an OpenWrt router; the apps' "Set up a router" screen opens it
(the [iOS](https://github.com/dualityvpn/ios/wiki) and
[Android](https://github.com/dualityvpn/flutter/wiki) apps).

The router runs podkop, an open-source OpenWrt package built on sing-box.
[`public/router.sh`](https://github.com/dualityvpn/site/blob/main/public/router.sh) (served as
`/router.sh`) installs it, takes the servers of the reader's subscription link, sends all traffic
of the home network through them and refreshes them every 6 hours; it installs itself as
`duality-router` (`update`, `status`, `remove`).

The text is in the private assets repository, `content/router/router.<locale>.json` in every
locale of the site (key `site_router`), read by `src/lib/router/content.ts`; the commands it shows are
code there (`ROUTER_COMMANDS`), and so are the addresses of its buttons (`ROUTER_LINKS`: a step's
`link` with `to: "telegramBot"` opens the bot, `NEXT_PUBLIC_TELEGRAM_BOT_URL`, see
[Configuration](Configuration); without it the step shows its text only). Without the English file
the page answers 404 and is left out of the sitemap; with it, a locale without its file stops the
build. There is no stand-in.
