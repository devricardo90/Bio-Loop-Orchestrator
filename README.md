# Bio-Loop Orchestrator

A B2B marketplace that turns supermarket surplus (items close to expiry or marked down) into lots traded by auction, connecting retail sellers with industrial buyers (animal feed, breweries, bioprocessing), with traceable pickup, billing and dispute handling. Reference market: Sweden (values in SEK).

> **Current status (December 2026):** in local development. The project follows a LOCAL FIRST plan: production is frozen at commit `e29cc21`, and the public demo is **not functional** because the production API (Railway) has been offline since 2026-07-31. Production recovery is planned for Sprint 09. Source: [`docs/FONTE-DA-VERDADE.md`](docs/FONTE-DA-VERDADE.md) §2.1, §7.

This is the founder's own engineering reference project. It is not a client engagement and has no real customers.

## What exists today

### Implemented (present in the code)

| Profile | Capabilities | Web routes |
|---|---|---|
| Public | Landing and login per profile | `/`, `/login` |
| Buyer (`BUYER_ADMIN`, `BUYER_OPS`) | Auction feed, auction detail with bidding (polling), orders, pickup scheduling, proof of delivery (POD), opening disputes | `/buyer/feed`, `/buyer/auctions/[id]`, `/buyer/orders`, `/buyer/orders/[id]` |
| Seller (`SELLER_ADMIN`, `SELLER_OPS`) | Overview, lots, lot detail, auction results, reports, invoices and export | `/seller`, `/seller/lots`, `/seller/lots/[id]`, `/seller/results`, `/seller/reports` |
| Admin (`PLATFORM_ADMIN`) | Buyer approval and dispute resolution | `/admin`, `/admin/buyers`, `/admin/disputes` |
| API | Auth, trades, orders, pickup and POD, billing, admin, `end_auction` and `no_show` jobs, OpenAPI and Scalar at `/reference`, `/health`, `/readiness` | `apps/api/src/*` |

14 web routes in total (`apps/web/app/**/page.tsx`).

**Known limitation:** when the API call fails, the buyer-side mutations in `apps/web/components/auction-store.tsx` (bid, pickup, dispute, POD) report success with `source: "demo"` and store local state. This is a false success and is scheduled for removal in Sprint 01.

### Validated (with evidence)

- **CI on `develop`:** GitHub Actions runs `quick` (lint, typecheck, unit/integration tests) and `heavy` (Prisma drift check, clean migrate + seed, Playwright E2E for auth, buyer, seller and admin) on every push. Both pass on the current `develop` (post-merge run `49115268682`, 2026-12-13).
- **API tests:** 14 integration test files and a smoke test. They run without PostgreSQL, using an in-memory fake Prisma client or static checks; database behaviour is covered by the CI `heavy` job.

### Not yet validated

- The full business cycle (lot → auction → bid → close → order → pickup → POD → invoice → dispute → resolution) has never been validated end to end in a browser.
- Whether lots can be created from the UI, or only through seed data, is not confirmed.
- These are answered by the Sprint 01 functional audit.

### Historical evidence (May 2026)

- In May 2026, before the API went offline, buyer, seller and admin flows were checked in production **through an HTTP client with cookies, not in a browser**. Browser login in production was blocked by the cross-site CSRF cookie between Vercel and Railway. Sources: [`docs/ops/done/OPS-03.done.md`](docs/ops/done/OPS-03.done.md), [`docs/portfolio/production-evidence-pack.md`](docs/portfolio/production-evidence-pack.md), [`docs/ops/AUTH_PRODUCTION_COOKIE_DOMAIN_DECISION_B5-04.md`](docs/ops/AUTH_PRODUCTION_COOKIE_DOMAIN_DECISION_B5-04.md).
- The screenshot below is from that period and does not show the current state.

![Bio-Loop admin console, production, May 2026 (historical)](docs/assets/screenshots/bioloop-admin-production.png)

*Historical screenshot (May 2026).*

### Planned

The work is organized in 11 sprints (00 to 10): functional foundation, design system and redesign of the 14 routes, integration and security, then production release (Sprint 09) and project closure (Sprint 10). See [`docs/ops/LOCAL_FIRST_ROADMAP.md`](docs/ops/LOCAL_FIRST_ROADMAP.md).

## Public URLs

- **Web (Vercel):** https://bio-loop-orchestrator-web.vercel.app serves the frozen `e29cc21` build. Pages load, but login and every API-backed screen fail while the API is offline.
- **API (Railway):** offline. The former API URLs (`/health`, `/readiness`, `/openapi.json`, `/reference`) return HTTP 404 "Application not found" (checked on 2026-12-13). Run the API locally to use the OpenAPI reference.

## Tech stack

Source: [`docs/FONTE-DA-VERDADE.md`](docs/FONTE-DA-VERDADE.md) §5 and the package manifests.

- **Monorepo:** pnpm 9.15.4 workspaces + Turborepo, Node.js 24
- **Web:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 3
- **API:** NestJS 11, TypeScript, Prisma 6
- **Database:** PostgreSQL 17
- **Domain:** shared TypeScript and Zod contracts (`packages/domain`)
- **Auth:** httpOnly cookies with opaque random tokens (not JWT), double-submit CSRF and role-based access control. Sessions are kept in the API process memory, so they are lost on restart and do not work across multiple instances.
- **Jobs:** `end_auction` and `no_show` run as periodic sweeps (`setInterval`) inside the API process.
- **Redis:** provisioned in `docker-compose.yml` and in CI, but not used by the API code.
- **Observability:** request IDs, structured logging, `/health` and `/readiness`.
- **Tests:** API integration tests, web smoke tests and Playwright E2E specs.

## Local development

The commands below come from `package.json` and [`docs/ops/DEVELOPER_QUICKSTART.md`](docs/ops/DEVELOPER_QUICKSTART.md). They were not executed as part of this README revision; a local run-through is planned for Sprint 01.

### Prerequisites
- Node.js 24
- pnpm 9
- Docker with Compose (local PostgreSQL and Redis)
- Windows PowerShell: the root `dev`, `dev:api`, `dev:web`, `env:bootstrap` and `compose:up` scripts call PowerShell helper scripts in `tools/`

### Setup
```bash
pnpm install
pnpm env:bootstrap                              # create .env from .env.example
pnpm compose:up                                 # start PostgreSQL and Redis
pnpm --filter @bio-loop/api prisma:generate
pnpm --filter @bio-loop/api db:seed             # apply migrations and load demo data
pnpm dev                                        # API and Web together
```

Default local URLs: Web `http://localhost:3001`, API `http://localhost:4000`, API reference `http://localhost:4000/reference`. Demo access and troubleshooting are in the [Developer Quickstart](docs/ops/DEVELOPER_QUICKSTART.md).

### Checks
```bash
pnpm lint
pnpm typecheck
pnpm test
```

## Documentation

- [Source of Truth (Fonte da Verdade) V0.2](docs/FONTE-DA-VERDADE.md): scope, decisions, governance and Definition of Done (Portuguese)
- [Local First Roadmap V1.0](docs/ops/LOCAL_FIRST_ROADMAP.md): execution guide for Sprints 00 to 10 (Portuguese)
- [Operational status](docs/ops/STATUS.md)
- [Developer Quickstart](docs/ops/DEVELOPER_QUICKSTART.md)
- Historical, May 2026: [Production Readiness Review (B4-17)](docs/ops/PILOT_READINESS_REVIEW_B4-17.md), [Deployment Baseline](docs/deploy/deploy-baseline.md)

---
Author: Ricardo Souza
