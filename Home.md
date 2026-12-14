The source of the Duality VPN website: the public pages and blog, the account area, the checkout,
and the Mini App that the Telegram bot opens.

This repository is the site served at [dualityvpn.io](https://dualityvpn.io/), one of the six
repositories the running service is built from: a Next.js application (App Router) built as a
standalone Node server with no database of its own; accounts, subscriptions and VPN access live in
the [backend](https://github.com/dualityvpn/backend/wiki). Prices and plan limits come from the
product catalogue, read through the [config](https://github.com/dualityvpn/config/wiki) package.
The [iOS and macOS app](https://github.com/dualityvpn/ios/wiki) and the
[Android and Windows app](https://github.com/dualityvpn/flutter/wiki) share the site's account and
open some of its pages; the VPN servers themselves are the [node](https://github.com/dualityvpn/node/wiki).

## Pages

**The site**
- [Features](Features): what the site does and where in the code
- [Routes](Routes): every path the site serves
- [Architecture](Architecture): request flow, directory layout, rules the code follows

**Working on it**
- [Build](Build): running it locally, what a build downloads, images that are not in the repository
- [Configuration](Configuration): environment variables
- [Tests](Tests): Playwright smoke tests
- [Deployment](Deployment): Docker image and the GitHub workflows
- [Code style](https://github.com/dualityvpn/site/blob/main/docs/CODESTYLE.md): the TypeScript and Next.js conventions (kept in the repository)

**Content kept outside the repository**
- [Blog](Blog)
- [Landing pages](Landing-Pages)
- [Texts not in the repository](Texts-Not-in-the-Repository): policies, white paper, `llms.txt`
- [Product catalogue](Product-Catalogue)
- [Prices and plan copy](Prices-and-Plan-Copy)

**Partners and creators**
- [Partner page](Partner-Page): `/partners`
- [Partner cabinet](Partner-Cabinet): `/partner`
- [Share link](Share-Link): `/r/<CODE>`
- [Tracked links](Tracked-Links): `/r/<CODE>/<slug>`
- [Creative kit](Creative-Kit) and the partner terms
- [Media kit](Media-Kit): `/creators`
- [Router guide](Router-Guide): `/router`

**Reference**
- [Built on](Built-On): the libraries and their licences
- [Privacy and security facts](Privacy-and-Security-Facts)

## Licence

[GPL-3.0](https://github.com/dualityvpn/site/blob/main/LICENSE). Copyright (C) 2026 Duality VPN.

The licence covers the code. The Duality VPN name, logo and artwork are not licensed under it;
the illustrations are licensed from a third party and are not in this repository.
