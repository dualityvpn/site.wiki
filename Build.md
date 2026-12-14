Node 20 is what the Dockerfile and CI use.

```
npm ci
cp .env.example .env.local
npm run dev
```

The site is then at `http://localhost:3000`.

What a clone does not contain, and how each input is supplied:

| Input | How it is supplied |
|---|---|
| `duality-config` | A git dependency pinned in `package.json` (a release tag, or a commit until the release it needs is tagged). The repository, [dualityvpn/config](https://github.com/dualityvpn/config/wiki), is public: `npm ci` fetches it without a token. |
| Product catalogue | `deps/fetch.sh` puts it in `catalog/` from the private assets; `DUALITY_CONFIG_CATALOG=catalog` makes the build and the server read it. A clone runs on the catalogue of `duality-config`; see [Product catalogue](Product-Catalogue). |
| Environment | [`.env.example`](https://github.com/dualityvpn/site/blob/main/.env.example) lists every variable with an example value. None is required to build or start. See [Configuration](Configuration). |
| Icons and marketing images | `deps/fetch.sh`, which runs before `npm run dev` and `npm run build`; see [What a build downloads](#what-a-build-downloads). |
| Blog, landing pages, policies, white paper, `llms.txt` | The same script; see [Blog](Blog), [Landing pages](Landing-Pages) and [Texts not in the repository](Texts-Not-in-the-Repository). |
| Fonts | Outfit and Noto Sans Arabic are in `src/app/fonts/` and served from the site itself (`src/app/fonts.scss`). |
| User API | `node e2e/mock-api.mjs` listens on port 4010; `API_BASE_URL=http://127.0.0.1:4010/v1` is the value in `.env.example`. The real one is the [backend](https://github.com/dualityvpn/backend/wiki). |

Other commands:

```
npx tsc --noEmit         # type check
npm run lint             # price check, then ESLint
npm run build            # production build, then robots.txt
npm run start            # serve the build
```

The tests are on [Tests](Tests), the image and the deploy on [Deployment](Deployment).

## What a build downloads

[`deps/fetch.sh`](https://github.com/dualityvpn/site/blob/main/deps/fetch.sh) is a copy of
`fetch/fetch.sh` in [dualityvpn/config](https://github.com/dualityvpn/config/wiki/Fetch-Script),
the same in every repository that has it: edit it there and copy it here. The workflow `fetch.sh`
fails when the two differ.

[`deps/downloads.lock`](https://github.com/dualityvpn/site/blob/main/deps/downloads.lock) is the list,
written in blocks described at the top of `deps/fetch.sh`. It has one block,
`[private assets]`: the operator's private assets repository (`platform = site`) at a tag
(`tag = ...`), which holds the images, the blog, the texts and the product catalogue described in
this wiki. `deps/fetch.sh` puts them in place before `npm run dev` and `npm run build`:

- the real files, when the assets repository is available: a checkout named by
  `DUALITY_ASSETS_DIR`, a checkout at `../assets` or `../duality-assets`, or, in CI, a clone of
  `ASSETS_REPO_URL` at that tag into `.assets-cache/`. The copy is done by that repository's
  `sync.py` and needs `python3`;
- otherwise the neutral stand-ins from `deps/placeholders/`, with a warning.

`sh deps/fetch.sh --require-real` fails instead of falling back. With the files in place
nothing is downloaded.

## Images that are not in the repository

Seventeen images are made from artwork licensed from a third party; the licence does not allow
the files to be redistributed. They are the site's icons (`src/app/icon.png`, `src/app/apple-icon.png`,
`src/app/favicon.ico`, `src/app/safari-pinned-tab.svg`, `public/icon-192.png`) and the marketing images
that show the artwork on app screens (the social-preview images under `public/assets/images/og/`,
and phone mock-ups under `public/assets/images/sections/` and `public/assets/routing/`). They are
kept in a private repository and are git-ignored here; `.gitignore` lists each one. A clone still
builds, with the stand-ins (see [What a build downloads](#what-a-build-downloads)).
