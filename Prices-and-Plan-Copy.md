No price, data allowance or device limit is written in this repository. They come from the
product catalogue, read through the [`duality-config`](https://github.com/dualityvpn/config/wiki)
package (see [Product catalogue](Product-Catalogue)).

- [`src/lib/pricing/catalog.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/pricing/catalog.ts)
  reads the subscription prices and the plan figures on the server; client components get them
  through `PricingProvider`.
- [Blog](Blog) posts and `content/llms.txt` write a token such as `{{price.basic.month}}` and
  `src/lib/pricing/fillPrices.ts` replaces it with the current figure when the text is read.
- `/press` is filled from the same catalog.
- The plan copy (`Home.Plans` in `src/i18n/messages.json`, every locale) is written by hand and
  names each figure as a message parameter, with ICU plural forms where the noun follows the
  number. The free plan's allowance is what the [backend](https://github.com/dualityvpn/backend/wiki)
  grants: `{freeWelcomeGb}` once at sign-up (`plans.free.welcomeGb`), then `{freeRecurringMb}`
  (`plans.free.recurringMb`) every `{freeRecurringDays}` days (`plans.free.recurringTtlDays`; the
  messages say "every day" when it is 1). Device limits are `{maxDevices}`
  (`plans.<plan>.maxDevices`). `getPricingCatalog()` gives these values per plan (`planCopy`), and
  `usePlanCopy()` (`src/lib/hooks/usePlanCopy.ts`) formats the subtitles and points with them for the
  plans section, `/profile/plans` and `/telegram/plans`. The FAQ (`Home.FAQ`) takes the same
  free-plan values, in the FAQ section and in its structured data (`getFaqJsonLd`). A new figure in
  the copy is a new parameter there, not a number in the text.
- `npm run check:prices`
  ([`.github/scripts/check-no-hardcoded-prices.mjs`](https://github.com/dualityvpn/site/blob/main/.github/scripts/check-no-hardcoded-prices.mjs))
  fails if a file, `messages.json` included, contains something that looks like a price, a data
  amount, a device limit or the period of the free grant ("every 3 days", "every week"). CI runs it
  on every push (see [Deployment](Deployment)).

To change a price, change the catalogue in the private assets repository, tag it, and move the
tag in [`deps/downloads.lock`](https://github.com/dualityvpn/site/blob/main/deps/downloads.lock) (see
[Build](Build#what-a-build-downloads)).

The landing pages, the partner page and the creative kit use the same tokens for device limits
and partner figures: see [Landing pages](Landing-Pages), [Partner page](Partner-Page) and
[Creative kit](Creative-Kit).
