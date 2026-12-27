# GoFinances Web

Web frontend for GoFinances, built in 2020 as Desafio 7 of Rocketseat's
GoStack bootcamp. It lists transactions and balance (income, outcome, total)
and imports transactions from a CSV file.

This revival intentionally makes only the minimal changes needed to get the
original code running again on a current Node.js — no modernization, no
redesign, no new features. Migrating off Create React App (e.g. to Vite) is
explicitly out of scope for now.

## Stack (as-is from 2020)

- Create React App 3.4.1 (via react-app-rewired) + React 16
- TypeScript 3.7
- styled-components 5, react-router-dom 5, axios, react-dropzone

## Prerequisite: the backend

This app is frontend-only. It expects the GoFinances API running at
**http://localhost:3333** (hardcoded in `src/services/api.ts`):

- Backend repo: https://github.com/guilhermeinvests-ui/GoFinances
- Start it first, then start this frontend.

Without the backend, the dashboard renders with empty cards/table and the
CSV import fails.

## Running

Full stack with Docker Compose (database + backend + this frontend) is
owned by the backend repo — clone both side by side and run
`docker compose up --build` from `GoFinances`, then open
http://localhost:3000. This repo's `Dockerfile` builds the app and serves
it with nginx (with SPA fallback for the `/import` route).

Directly, with the backend already running:

```bash
yarn          # install dependencies
yarn start    # dev server at http://localhost:3000
yarn build    # production build into build/
yarn test     # test suite (4 tests)
```

## CSV import format

The import page accepts a CSV file with a header row and one transaction per
line:

```csv
title, type, value, category
Loan, income, 1500, Others
Website Hosting, outcome, 50, Others
Ice cream, outcome, 3, Food
```

`type` is `income` or `outcome`; categories are created by the backend when
they don't exist yet.

## Why `--openssl-legacy-provider`?

The `start`, `build`, and `test` scripts set
`NODE_OPTIONS=--openssl-legacy-provider` (via `cross-env`, so it also works
on Windows). Create React App 3 / webpack 4 hash modules with MD4, which
OpenSSL 3 (bundled with Node 17+) removed, so on a current Node the build
otherwise fails with `ERR_OSSL_EVP_UNSUPPORTED`. The flag restores the legacy
algorithms so the 2020 toolchain works unchanged.
