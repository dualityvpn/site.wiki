The products, their USD prices, the Stripe and store ids and the plan limits (`products.json`,
`plans.json`, `paywalls.json`) are the operator's, not code. They are kept in the private assets
repository and `deps/fetch.sh` puts them in `catalog/`, which is git-ignored (see
[Build](Build#what-a-build-downloads)). Nothing in the site reads these files: the
[`duality-config`](https://github.com/dualityvpn/config/wiki/Catalogue) package does, from the
directory named by `DUALITY_CONFIG_CATALOG` (see [Configuration](Configuration)), or its example
catalogue when the variable is unset or empty.

- With the private assets: `DUALITY_CONFIG_CATALOG=catalog` for `npm run dev`, `npm run build`
  and `npm run start` (in `.env.local`, or the shell). The image sets it to `/app/catalog` for the
  build and the server (see [Deployment](Deployment)).
- Without them (a clone): nothing is copied to `catalog/`; there is no stand-in. Leave the
  variable unset and the site runs on the example catalogue of `duality-config`
  (`node_modules/duality-config/examples/minimal`): invented ids and stand-in prices.

The catalogue in use is checked once: `requireCatalog()`
([`src/lib/pricing/catalog.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/pricing/catalog.ts))
reads it when the build first needs a price and when the server starts
([`src/instrumentation.ts`](https://github.com/dualityvpn/site/blob/main/src/instrumentation.ts)), and
prints `Product catalogue: <directory>`, with "the example of duality-config: stand-in prices"
when it is the package's example. A directory that does not exist or lacks `products.json` or
`plans.json` stops the build, and the server exits, with the package's `CatalogNotFound` naming
the directory and the document.

How the figures reach the pages is on [Prices and plan copy](Prices-and-Plan-Copy).
