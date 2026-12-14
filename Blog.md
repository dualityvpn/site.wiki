The posts (`content/blog/<locale>/<slug>.md`) and their images (`public/assets/images/blog/`)
are the operator's content, not code, and are kept in the private assets repository. Both
directories are git-ignored and `deps/fetch.sh` fills them (see
[Build](Build#what-a-build-downloads)). There are no stand-ins: without the assets repository
`/blog` renders an empty list and the sitemap has no post entries.

A post is a Markdown file with front matter read by
[`src/lib/blog/getPostBySlug.ts`](https://github.com/dualityvpn/site/blob/main/src/lib/blog/getPostBySlug.ts):

```
---
title: "..."
date: "2026-01-31"
excerpt: "..."
coverImage: "/assets/images/blog/<slug>/hero.jpg"
---
```

Optional keys: `description`, `updated`, `lastReviewed`, `author`. A price is written as a token
such as `{{price.basic.month}}`, see [Prices and plan copy](Prices-and-Plan-Copy).

A locale without a folder shows the English posts. The posts are parsed with `gray-matter` and
`unified` (see [Built on](Built-On)).
