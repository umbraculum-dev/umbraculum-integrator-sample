# umbraculum-integrator-sample

Minimal **public** sample for external integrators: install published `@umbraculum/*` npm packages, authenticate with bearer token, call platform HTTP APIs via typed facades. **No Umbraculum monorepo clone required.**

## Why this repo (not umbraculum-dev)?

| | **This repo** | **[Umbraculum monorepo](https://github.com/umbraculum-dev/umbraculum-dev)** |
|--|--|--|
| **Who** | External integrators, ISVs, automation authors | Platform contributors building the product |
| **Setup** | `npm install` + one script | Docker Compose, Postgres, Redis, full workspace |
| **Dependencies** | Published npm semver (`@umbraculum/contracts`, `@umbraculum/api-client`) | In-tree workspace / `file:` links |
| **Goal** | Call a **running** Umbraculum API from **your** project | Build and run Umbraculum itself |

You do **not** need to clone the monorepo to integrate. The monorepo is the **product source tree**; this repo is the **smallest external consumer** — the same dependency style third-party modules should use ([`third-party-module.md`](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/modules/contribute/third-party-module.md)).

Platform-only: **no brewery vertical module required**. See [`BUILDING-YOUR-VERTICAL.md`](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/BUILDING-YOUR-VERTICAL.md).

## Quick start

**Prerequisites:** Node 20+, a reachable Umbraculum API (your deployment or a dev stack someone runs for you).

```bash
git clone https://github.com/umbraculum-dev/umbraculum-integrator-sample.git
cd umbraculum-integrator-sample
npm install

export UMBRACULUM_BASE_URL=http://localhost:18080   # origin, not /api
export UMBRACULUM_EMAIL=e2e-admin@brewery.local      # or your user
export UMBRACULUM_PASSWORD='e2e-admin-pw!'

npm start
```

Expected output includes `OK: integrator bearer smoke passed (platform-only)`.

**Local dev stack:** if you run [`umbraculum-dev`](https://github.com/umbraculum-dev/umbraculum-dev) with Docker Compose, seed E2E data first: `docker compose exec api npm run seed:e2e`.

## What the script does

`quickstart.mjs` mirrors [`scripts/integrator-bearer-smoke.mjs`](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/scripts/integrator-bearer-smoke.mjs) in the monorepo:

1. Wait for `GET /api/health`
2. `POST /api/auth/login/native` via `loginNative`
3. `GET /api/auth/me`, `GET /api/workspaces`, `GET /api/health` via typed facades (contracts parsers on every response)

Browse API paths: [openapi-platform](https://docs.umbraculum.dev/openapi-platform).

## Optional — brewery add-on

If your deployment includes the reference brewery vertical, add `@umbraculum/api-client/brewery` and call brewery facades — see [openapi-brewery](https://docs.umbraculum.dev/openapi-brewery). Not required for platform integrators.

## Docs

- [INTEGRATOR-QUICKSTART](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/docs/INTEGRATOR-QUICKSTART.md)
- [@umbraculum/api-client README](https://github.com/umbraculum-dev/umbraculum-dev/blob/master/packages/api-client/README.md)

## Sync note (maintainers)

When `@umbraculum/api-client` semver bumps, update `package.json` pins and sync `quickstart.mjs` from umbraculum-dev `scripts/integrator-bearer-smoke.mjs`.

## License

MIT — see [LICENSE](LICENSE).
