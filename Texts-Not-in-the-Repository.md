The policies (privacy policy, terms of service, bandwidth policy), the white paper and
`/llms.txt` name the operating company, its registered address and its jurisdiction, so they are
kept in the private assets repository and are git-ignored here. `deps/fetch.sh` puts them under
`content/` (see [Build](Build#what-a-build-downloads)):

| File | Pages |
|---|---|
| `content/documents/privacy.json` | `/privacy`, `/legal/privacy` |
| `content/documents/terms.json` | `/tos`, `/legal/tos` |
| `content/documents/bandwidth.json` | `/legal/bandwidth` |
| `content/documents/white-paper.json` | `/white-paper` |
| `content/documents/partner-terms.json` | `/partners/terms` (no stand-in, see [Creative kit and partner terms](Creative-Kit#partner-terms)) |
| `content/llms.txt` | `/llms.txt` |

Without the assets repository the script copies the short stand-ins from
`deps/placeholders/content/`, so a clone renders every page, with example text.

A document is JSON validated by `siteDocumentSchema`
([`src/lib/types/blocks.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/types/blocks.ts)) when
it is read (`src/lib/documents/getDocument.ts`):

```
{
  "title":     { "en": "...", "ru": "..." },
  "description": { "en": "the search result description, where the page has none in the messages" },
  "header":    ["lines under the title on /privacy, /tos"],
  "appHeader": ["lines under the title on /legal/..."],
  "items":     { "en": [{ "term": "...", "blocks": [{ "type": "p", "text": "..." }] }] },
  "footer":    { "en": "..." }
}
```

`title`, `items` and `footer` are by locale; a locale that is missing gets English. The site's
pages add the support address, as a link, after `header`. A text writes `{{site.url}}` and
`{{support.email}}` instead of the site's origin and the support address, and `llms.txt` writes
price tokens as the [blog](Blog) does; they are filled from the configuration when the page is
built (see [Configuration](Configuration) and [Prices and plan copy](Prices-and-Plan-Copy)).

The other texts kept outside the repository have their own pages: [Blog](Blog),
[Landing pages](Landing-Pages), [Partner page](Partner-Page), [Media kit](Media-Kit),
[Router guide](Router-Guide), [Creative kit](Creative-Kit).
