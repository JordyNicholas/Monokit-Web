# Monokit-Web

**A Next.js console for exercising the paired TypeScript monolith API — status, auth, users, and reports.**

App Router · generated OpenAPI types · direct or httpOnly-cookie BFF · tenant-scoped demo UI

[![CI](https://github.com/JordyNicholas/Monokit-Web/actions/workflows/ci.yml/badge.svg)](https://github.com/JordyNicholas/Monokit-Web/actions/workflows/ci.yml)
[![Node.js >=22](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

## Overview

Monokit-Web is a starter frontend, not a product app. The GitHub repository is
`Monokit-Web`; the npm package is still [`nextjs-boilerplate`](package.json)
(`0.1.0`, `"private": true`). The UI title is **TS Monolith Console**. It talks
to [Monokit-API](https://github.com/JordyNicholas/Monokit-API) (GitHub rename of
`ts-monolith`). This tree still names that backend `ts-monolith` in the OpenAPI
snapshot, cookie names, `localStorage` keys, sibling sync path, and
[`.github/workflows/upstream-contract.yml`](.github/workflows/upstream-contract.yml).

Five App Router pages consume the committed contract
[`openapi/ts-monolith.json`](openapi/ts-monolith.json) through
[`lib/api/generated.ts`](lib/api/generated.ts):

| Route | API |
| --- | --- |
| [`/`](app/page.tsx) | `GET /health`, `GET /ready`, `GET /metrics` |
| [`/register`](app/register/page.tsx) | `POST /users/` |
| [`/login`](app/login/page.tsx) | `POST /auth/login`, `POST /auth/refresh` |
| [`/profile`](app/profile/page.tsx) | `GET /users/me` (behind [`RequireAuth`](components/auth/RequireAuth.tsx)) |
| [`/reports`](app/reports/page.tsx) | `GET /reports/`, `POST /reports/` (same guard) |

Logout is a header action when authenticated (`POST /auth/logout`). This repo
does not implement the API, host a public demo, or publish to npm.

**Current scope (honest):**

- **Boilerplate console.** Routes are labeled with the HTTP methods they call.
  Replace them when forking ([docs/FORKING.md](docs/FORKING.md)).
- **Demo tenancy.** The header tenant field is a free-form UUID sent as
  `x-tenant-id` on register/login. Default
  `00000000-0000-4000-8000-000000000001`. It is context, not membership
  authorization ([docs/SECURITY.md](docs/SECURITY.md)).
- **Two session models, chosen at build time.** `NEXT_PUBLIC_AUTH_MODE=direct`
  (default in development) stores JWTs in `localStorage`. `bff` (default in
  production) keeps tokens in `httpOnly` cookies via `/api/bff/*`
  ([`lib/constants.ts`](lib/constants.ts)).
- **Client-side route guards only.** `RequireAuth` redirects to `/login` in the
  browser. There is no Next.js middleware auth check.
- **No LICENSE file.** GitHub reports no SPDX license for this repository.

## System Design

Pages render inside [`AppShell`](components/layout/AppShell.tsx) (sticky header,
desktop nav, mobile bottom nav with safe-area insets).
[`Providers`](components/Providers.tsx) wraps `next-themes`, tenant state, auth
state, and `sonner` toasts. [`apiFetch`](lib/api/client.ts) is the only HTTP
client: in `direct` mode it calls `NEXT_PUBLIC_API_URL` with a Bearer token; in
`bff` mode it calls same-origin `/api/bff${path}` and never puts
`Authorization` on the browser request.

```mermaid
flowchart TB
  subgraph pages [App Router]
    STATUS["/ Status"]
    REG["/register"]
    LOGIN["/login"]
    PROFILE["/profile"]
    REPORTS["/reports"]
  end

  subgraph shell [Client shell]
    APP["AppShell"]
    AUTH["AuthProvider"]
    TENANT["TenantProvider"]
    THEME["next-themes + sonner"]
  end

  subgraph client [lib/api]
    FETCH["apiFetch"]
    TYPES["generated.ts from OpenAPI snapshot"]
  end

  subgraph bff [Next.js route handlers]
    AUTHAPI["POST /api/bff/auth/login, refresh, logout"]
    PROXY["/api/bff/[...path]"]
    CSRF["Origin allowlist"]
    COOKIES["httpOnly ts-monolith-access / refresh"]
  end

  subgraph backend [Monokit-API]
    API["NEXT_PUBLIC_API_URL or BACKEND_API_URL"]
  end

  pages --> APP
  APP --> AUTH
  APP --> TENANT
  APP --> THEME
  AUTH --> FETCH
  TYPES --> FETCH
  FETCH -->|AUTH_MODE=direct| API
  FETCH -->|AUTH_MODE=bff| AUTHAPI
  FETCH -->|AUTH_MODE=bff| PROXY
  AUTHAPI --> CSRF
  PROXY --> CSRF
  AUTHAPI --> COOKIES
  PROXY --> COOKIES
  AUTHAPI --> API
  PROXY --> API
```

**Design choices in this tree:**

- **Committed contract, separate repos.** Types come from
  `openapi-typescript` over a snapshot, not from a runtime OpenAPI fetch.
  `npm run api:check` fails CI if `lib/api/generated.ts` is stale
  ([docs/CONTRACTS.md](docs/CONTRACTS.md)).
- **`NEXT_PUBLIC_*` is build-time.** A production `next build` defaults to BFF
  even if a later runtime env sets `direct`
  ([docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md)).
- **BFF is an allowlist, not a generic proxy.** Catch-all paths must match
  `BFF_ALLOWED_ROUTES` (`METHOD:/path`, optional trailing `/*`). Disallowed
  routes return `404`. Mutations need a trusted `Origin`
  ([`lib/auth/csrf.ts`](lib/auth/csrf.ts)). Upstream calls use a 10s timeout
  and return `504` when the API is down.
- **Session rotation.** Direct mode retries one protected request after a
  `401` using `POST /auth/refresh`. The BFF proxy does the same with the
  refresh cookie and rewrites `ts-monolith-access` / `ts-monolith-refresh`
  (15 minutes / 7 days).
- **Status and reports poll.** `/` refreshes health/ready/metrics every 30s
  and shows round-trip latency. `/reports` polls every 2s while any row is
  `PENDING` or `PROCESSING`.

## Tech Stack

Verified from [`package.json`](package.json) and the files under `app/`,
`components/`, and `lib/`.

| Layer | Technology |
| --- | --- |
| Runtime | Node.js `>=22` ([`.nvmrc`](.nvmrc) `22`), TypeScript `^5`, path alias `@/*` |
| App | Next.js `16.2.10` (App Router), React `19.2.7` |
| Styling | Tailwind CSS `^4` via `@tailwindcss/postcss`, Geist / Geist Mono (`next/font/google`) |
| Theme / toasts | `next-themes` `^0.4.6` (`defaultTheme="system"`), `sonner` `^2.0.7` |
| API contract | `openapi-typescript` `^7.13.0` → [`lib/api/generated.ts`](lib/api/generated.ts) |
| Quality | Vitest `^4` + jsdom, Testing Library, ESLint 9 + `eslint-config-next` `16.2.10` |

There is no UI component library beyond the local kit under `components/ui/`
(Alert, Badge, Button, Card, EmptyState, Input, LoadingState, PageError).
`PageError` is not mounted on a route. `next.config.ts` has no extra options.

## Quick Start

**Prerequisites:** Node.js 22 and npm, plus a running
[Monokit-API](https://github.com/JordyNicholas/Monokit-API) on
`http://localhost:3333` (its `CORS_ORIGIN` should include
`http://localhost:3000` for `direct` mode).

The committed OpenAPI snapshot is already in git. Copy env and start:

```bash
npm install
cp .env.example .env.local
npm run dev
```

PowerShell:

```powershell
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open `http://localhost:3000`. With the API up, the Status page loads `GET /health`
and `GET /ready` and auto-refreshes every 30s. If the API is down, the page shows
the client error string (or `Failed to reach API`).

`npm run setup` is optional. It writes `.env.local` when missing, then runs
`api:sync` and `api:generate`. Sync reads `OPENAPI_SOURCE`, else a sibling
`../ts-monolith/openapi/openapi.json`, else `http://localhost:3333/docs/json`.
That command fails if neither the sibling file nor the live `/docs/json` exists.

Longer first-day notes: [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md).

## Usage

### Status

`/` calls `GET /health`, `GET /ready`, and `GET /metrics` in parallel and
renders `health.status`, `ready.status` (plus `ready.message` when present),
and metrics `service`, `totalRequests`, `totalErrors`, `uptimeSeconds`. The
committed schema also has `startedAt`; this page does not display it.

### Register, login, profile, reports

1. `/register` — `POST /users/` with `name`, `email`, `password` (input
   `minLength={8}`) and header `x-tenant-id` from the tenant field. On success
   it toasts and navigates to `/login` after 1.2s.
2. `/login` — `POST /auth/login`. Direct mode stores
   `ts-monolith:accessToken` / `ts-monolith:refreshToken`. BFF mode stores
   cookies and returns `{ user }` only. Then `/profile`.
3. `/profile` — `GET /users/me` (name, email, tenant id, user id).
4. `/reports` — create with `POST /reports/` `{ title }`; list with
   `GET /reports/?page=&limit=10`. Status badges:
   `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`.

The login page also exposes **Refresh session** (`POST /auth/refresh`). Header
**Logout** calls `POST /auth/logout`.

### Authentication modes

| Mode | Browser storage | Request target |
| --- | --- | --- |
| `direct` | `localStorage` keys `ts-monolith:accessToken`, `ts-monolith:refreshToken` | `{NEXT_PUBLIC_API_URL}{path}` with `Authorization: Bearer` |
| `bff` | `httpOnly` cookies `ts-monolith-access`, `ts-monolith-refresh` | `/api/bff/auth/*` and `/api/bff/[...path]` |

Dedicated BFF auth handlers: `POST /api/bff/auth/login`,
`POST /api/bff/auth/refresh`, `POST /api/bff/auth/logout`. The catch-all
forwards allowlisted methods/paths, `x-tenant-id`, and `x-request-id` (generated
when missing). Cookie flags: `httpOnly`, `SameSite=lax`, `path=/`, `secure` in
production. Do not mix the two modes in one production session
([docs/SECURITY.md](docs/SECURITY.md)).

### UX that is actually wired

- Theme follows the OS until the header toggle overrides it (`next-themes`
  `enableSystem`). The toggle writes `theme-color` to `#020617` (dark) or
  `#f8fafc` (light).
- Layout uses `viewportFit: "cover"` and `env(safe-area-inset-*)` for notches.
- Toasts: `Toaster richColors position="bottom-right"`.

## Configuration

Values from [`.env.example`](.env.example), with defaults from
[`lib/constants.ts`](lib/constants.ts) and
[`lib/api/serverConfig.ts`](lib/api/serverConfig.ts). `NEXT_PUBLIC_*` is
embedded in the browser bundle at `next build`.

| Variable | Default | Role |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | `http://localhost:3333` | Browser API base in `direct` mode (no trailing slash) |
| `BACKEND_API_URL` | public API URL | Server-only BFF upstream |
| `NEXT_PUBLIC_DEFAULT_TENANT_ID` | `00000000-0000-4000-8000-000000000001` | Seeded demo tenant |
| `NEXT_PUBLIC_AUTH_MODE` | `direct` in development, `bff` in production | `direct` or `bff` |
| `BFF_ALLOWED_ORIGINS` | current `nextUrl.origin` plus this list | Comma-separated extra origins for BFF mutations |
| `BFF_ALLOWED_ROUTES` | `GET:/health,GET:/ready,GET:/metrics,POST:/users,GET:/users/me,GET:/reports,POST:/reports` | Catch-all allowlist (`METHOD:/path`) |
| `OPENAPI_SOURCE` | sibling `../ts-monolith/openapi/openapi.json` | File path or HTTP(S) URL for `npm run api:sync` |

`scripts/sync-openapi.mjs` also reads `OPENAPI_URL` if `OPENAPI_SOURCE` is
unset. Production mutations without an `Origin` header are rejected (`403`).
Non-browser clients of the BFF must send one. Matrix:
[docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md).

## Project Structure

```text
app/                 # App Router pages + BFF route handlers
  api/bff/           # login, refresh, logout, catch-all proxy
components/          # AppShell, RequireAuth, theme toggle, UI kit
lib/
  api/               # apiFetch, resource helpers, generated types, BFF policy
  auth/              # AuthProvider, localStorage, cookies, CSRF origin check
  tenant/            # Demo tenant UUID in localStorage
openapi/             # Committed backend contract snapshot
docs/                # Setup, fork, security, env, contracts, testing
scripts/             # setup.mjs, sync-openapi.mjs
```

## Development and Testing

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) uses Node 22,
`npm ci`, `npm audit --omit=dev --audit-level=high`, then:

```bash
npm run api:check
npm run typecheck
npm run lint
npm test
npm run build
```

Vitest (`jsdom`, [`test/setup.ts`](test/setup.ts)) covers API mode switching,
BFF allowlist parsing, CSRF origin checks, Button, Input, and ThemeToggle.
There is no Playwright/browser job in this workflow. Docs describe a manual
smoke path in [docs/TESTING.md](docs/TESTING.md).

| Script | What it runs |
| --- | --- |
| `npm run setup` | Create `.env.local` if missing, `api:sync`, `api:generate` |
| `npm run dev` | `next dev` (port 3000) |
| `npm run build` | `next build` |
| `npm start` | `next start` |
| `npm test` | `vitest run` |
| `npm run test:watch` | `vitest` |
| `npm run lint` | `eslint` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run api:sync` | Write `openapi/ts-monolith.json` from `OPENAPI_SOURCE` |
| `npm run api:generate` | `openapi-typescript` → `lib/api/generated.ts` |
| `npm run api:check` | Regenerate types and `git diff --exit-code` |

When the backend contract changes, export it in Monokit-API
(`npm run openapi:export`), then here:

```bash
npm run api:sync
npm run api:generate
```

A Monday 09:00 UTC workflow
([`.github/workflows/upstream-contract.yml`](.github/workflows/upstream-contract.yml))
pulls
`https://raw.githubusercontent.com/JordyNicholas/ts-monolith/main/openapi/openapi.json`
and fails if this repo’s snapshot or generated types drifted. Dependabot groups
weekly npm and GitHub Actions updates
([`.github/dependabot.yml`](.github/dependabot.yml)).

## Documentation

| Document | What it is |
| --- | --- |
| [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) | Prerequisites and local run |
| [docs/FORKING.md](docs/FORKING.md) | Rename `nextjs-boilerplate` / `ts-monolith` identifiers |
| [docs/SECURITY.md](docs/SECURITY.md) | Direct vs BFF, CSRF, tenant field, production checklist |
| [docs/ENVIRONMENTS.md](docs/ENVIRONMENTS.md) | Public vs server-only variables |
| [docs/CONTRACTS.md](docs/CONTRACTS.md) | OpenAPI snapshot and codegen |
| [docs/TESTING.md](docs/TESTING.md) | Unit/component layers and intended browser smoke |

[`AGENTS.md`](AGENTS.md) is the Next.js dist-docs notice, not a contributor
guide. There is no root `CONTRIBUTING.md`, `LICENSE`, or `SECURITY.md`.

## Contributing

Issues and pull requests are welcome. Keep the change to what you verified, and
run the same checks as CI before opening a PR:

```bash
npm run api:check
npm run typecheck
npm run lint
npm test
npm run build
```

If you change the committed contract, update both `openapi/ts-monolith.json` and
`lib/api/generated.ts`. Fork checklist: [docs/FORKING.md](docs/FORKING.md).

## License

This repository has no `LICENSE` file, and GitHub reports no SPDX license.
Do not assume the MIT terms used by
[Monokit-API](https://github.com/JordyNicholas/Monokit-API).
