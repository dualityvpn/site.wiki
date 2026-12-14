Versions are declared in [`package.json`](https://github.com/dualityvpn/site/blob/main/package.json).
How these fit together is on [Architecture](Architecture).

| Component | What it does here | Upstream | Licence |
|---|---|---|---|
| Next.js 16 | Framework, App Router, standalone output | [vercel/next.js](https://github.com/vercel/next.js) | MIT |
| React 19 | UI | [facebook/react](https://github.com/facebook/react) | MIT |
| TypeScript 5 | Language, `strict` | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | Apache-2.0 |
| next-intl | Locale routing and translations | [amannn/next-intl](https://github.com/amannn/next-intl) | MIT |
| Dart Sass | SCSS modules | [sass/dart-sass](https://github.com/sass/dart-sass) | MIT |
| TanStack Query | Client data fetching | [TanStack/query](https://github.com/TanStack/query) | MIT |
| React Hook Form, resolvers | Forms | [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form), [react-hook-form/resolvers](https://github.com/react-hook-form/resolvers) | MIT |
| Zod | Form and environment validation | [colinhacks/zod](https://github.com/colinhacks/zod) | MIT |
| stripe-node | Plan list and Checkout sessions, server side | [stripe/stripe-node](https://github.com/stripe/stripe-node) | MIT |
| Firebase JS SDK | Google and Apple sign-in in the browser | [firebase/firebase-js-sdk](https://github.com/firebase/firebase-js-sdk) | Apache-2.0 |
| unified, remark-parse, remark-rehype, rehype-stringify | Markdown to HTML for the blog | [unifiedjs/unified](https://github.com/unifiedjs/unified), [remarkjs/remark](https://github.com/remarkjs/remark), [remarkjs/remark-rehype](https://github.com/remarkjs/remark-rehype), [rehypejs/rehype](https://github.com/rehypejs/rehype) | MIT |
| gray-matter | Front matter of the blog posts | [jonschlinkert/gray-matter](https://github.com/jonschlinkert/gray-matter) | MIT |
| Motion (`framer-motion`) | Animation of the download button and the account menu | [motiondivision/motion](https://github.com/motiondivision/motion) | MIT |
| Embla Carousel | Plan carousel | [davidjerleke/embla-carousel](https://github.com/davidjerleke/embla-carousel) | MIT |
| Floating UI | Positioning of the account menu | [floating-ui/floating-ui](https://github.com/floating-ui/floating-ui) | MIT |
| qrcode-generator | QR code of the subscription link | [kazuhikoarase/qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) | MIT |
| clsx | Class name composition | [lukeed/clsx](https://github.com/lukeed/clsx) | MIT |
| next-sitemap | Writes `robots.txt` after the build | [iamvishnusankar/next-sitemap](https://github.com/iamvishnusankar/next-sitemap) | MIT |
| duality-config | Reads the product catalogue (prices, plan limits) | [dualityvpn/config](https://github.com/dualityvpn/config/wiki) | GPL-3.0 |
| Outfit, Noto Sans Arabic | Typefaces, self-hosted in `src/app/fonts/` | [Outfitio/Outfit-Fonts](https://github.com/Outfitio/Outfit-Fonts), [notofonts/arabic](https://github.com/notofonts/arabic) | see upstream |
| Playwright | Smoke tests | [microsoft/playwright](https://github.com/microsoft/playwright) | Apache-2.0 |
| ESLint, typescript-eslint, Prettier | Lint and formatting | [eslint/eslint](https://github.com/eslint/eslint), [typescript-eslint/typescript-eslint](https://github.com/typescript-eslint/typescript-eslint), [prettier/prettier](https://github.com/prettier/prettier) | MIT |

The Mini App loads Telegram's `telegram-web-app.js` from `telegram.org` at run time and hands the
subscription link to two third-party clients, [Happ](https://www.happ.su/main) and
[incy](https://incy.cc); neither client is part of this repository.
