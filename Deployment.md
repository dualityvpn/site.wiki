[`Dockerfile`](https://github.com/dualityvpn/site/blob/main/Dockerfile) builds the standalone
server on `node:20-alpine` and runs it as a non-root user on port 3000;
[`docker-compose.yml`](https://github.com/dualityvpn/site/blob/main/docker-compose.yml) runs the
image with a `.env` file. The image build takes every `NEXT_PUBLIC_*` value as a build argument
and requires the BuildKit secret `assets_repo_url` (the build runs
`scripts/fetch.sh --require-real`, so the image is never built with stand-ins; see
[Build](Build#what-a-build-downloads)). The secret is not written to a layer. The image copies
`catalog/` next to the server and sets `DUALITY_CONFIG_CATALOG=/app/catalog`, so the build and the
server read the same [catalogue](Product-Catalogue).

| Workflow | Trigger | What it does |
|---|---|---|
| [`.github/workflows/main.yml`](https://github.com/dualityvpn/site/blob/main/.github/workflows/main.yml) | every push and pull request | `npm ci`, `npm run check:prices`, lint and build. On pull requests also the Playwright smoke tests (mock user API; `next dev` and a production build), with traces of failed tests uploaded. Every step blocks. It uses no secret, so a pull request from a fork runs the whole check. |
| [`.github/workflows/deploy.yml`](https://github.com/dualityvpn/site/blob/main/.github/workflows/deploy.yml) | push to `main` only | Reads the production values from the secrets and variables of the `production` environment on GitHub and stops before building if one is missing. Builds the image, copies it with `docker-compose.yml` to the host named by the `SSH_HOST`, `SSH_USER` and `SSH_KEY` secrets, writes the run-time `.env` there and restarts the container. Two deploys never run at the same time. |
| [`.github/workflows/fetch-script.yml`](https://github.com/dualityvpn/site/blob/main/.github/workflows/fetch-script.yml) | push or pull request that changes `scripts/fetch.sh` or the workflow; weekly on Monday | Fails when `scripts/fetch.sh` differs from the copy in [dualityvpn/config](https://github.com/dualityvpn/config/wiki/Fetch-Script). |

Every action in the workflows is pinned to a commit hash, with its version in a comment. The log
of a run is public: what is not public by nature is a secret, so it is masked. The variables
are the `NEXT_PUBLIC_*` values (compiled into the JavaScript the site ships), `ANDROID_CERT_SHA256`
and `APPLE_APP_ID` (served under `/.well-known/`). Each variable and whether `deploy.yml` sets it as
a secret or a variable is on [Configuration](Configuration). The smoke tests are on [Tests](Tests).
