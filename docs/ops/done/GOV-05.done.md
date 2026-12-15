# GOV-05 - README Factual Correction

**Date:** 2026-12-13 | **Status:** REMOTE DONE (Jira BIO-16 `Concluído`)

> **Updated by G0 (BIO-17) on 2026-12-13.** The original status at writing time was "LOCAL DONE - PUSH APPROVAL PENDING". The body is preserved as written.

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | [BIO-16](https://ricardodesouzafrancisco.atlassian.net/browse/BIO-16) (`Concluído` on 2026-12-13, after remote validation) |
| Branch | `docs/BIO-16-readme-factual`, created from `develop` at `094bba2`. Commit `8a0b5f3`; merged via PR #6 (merge commit `6ebf071`, 2026-12-13T13:51:17Z); PR CI runs `49117211190` and `49117221835` and post-merge CI run `49117782280` green; no new Vercel, Railway or GitHub deployment; `main` unchanged at `e29cc21`. |
| References | `docs/FONTE-DA-VERDADE.md` §1, §2.1, §3, §5, §7; DEC-BIO-011 |

## Owner authorization (2026-12-13)

"CONTRATO APROVADO. INÍCIO AUTORIZADO." Complementary guidelines:
- keep the README in English;
- separate implemented, validated and planned;
- do not present the demo as functional;
- mark May 2026 screenshots and evidence as historical;
- separate HTTP-client validation from real browser validation;
- check the stack against the manifests and code, not only the FdV;
- check the local commands, and do not claim they were run if they were only inspected;
- expose no credentials;
- link FdV V0.2 and roadmap V1.0;
- include the GOV-02 post-merge doc updates.

Jira: BIO-16 moved BACKLOG → `Pronto` → `Em andamento` → `Revisar`.

## Corrected claims

| # | Previous README claim | Correction | Evidence |
|---|---|---|---|
| 1 | "production-oriented showcase… validated foundation" (no status) | Status banner: local development, production frozen at `e29cc21`, public demo not functional, API offline since 2026-07-31 | FdV §2.1, §7; `curl` on 2026-12-13: API `/health` and `/reference` → 404 "Application not found" |
| 2 | "Live Demo" with Web and API reference links | "Public URLs": Web serves the frozen build (pages load, login and API screens fail); API offline, URLs return 404 | `curl` on 2026-12-13: Web `/` and `/login` → 200; API → 404 |
| 3 | "Technical Evidence" with four API links | Removed as live links; the OpenAPI reference is available only when the API runs locally | Same as above |
| 4 | "Key Validated Milestones (Production Smoke): PASS" as current | Moved to "Historical evidence (May 2026)"; states the checks were made **through an HTTP client with cookies, not in a browser**, and that browser login was blocked by the cross-site CSRF cookie | FdV §2.1; `OPS-03.done.md`; `production-evidence-pack.md`; B5-04 decision |
| 5 | "Buyer Feed: PASS (real-time visibility…)" | Auction detail uses **polling**; no real-time claim | FdV §3, §5 |
| 6 | "Seller and Admin workflows are still under validation" | Replaced by Implemented / Validated / Not yet validated: the full business cycle was never validated end to end in a browser; lot creation from the UI is unconfirmed | FdV §3 |
| 7 | Screenshot presented as the current console | Captioned "Historical screenshot (May 2026)" | File `bioloop-admin-production.png`, added in `a2ef374` (2026-05-02) |
| 8 | Stack: "NestJS", "PostgreSQL", "CSRF-aware auth, httpOnly session cookies" | Versions and effective design: NestJS 11, Prisma 6, PostgreSQL 17, Next.js 15, React 19, Tailwind 3, pnpm 9.15.4, Node 24; opaque tokens (not JWT), in-memory sessions; `setInterval` jobs; Redis provisioned but unused | `package.json` files (`engines`, `packageManager`, dependency ranges); `docker-compose.yml` (`postgres:17-alpine`, `redis:7-alpine`); FdV §5 |
| 9 | "Docker (for local database and cache)" | Docker for PostgreSQL and Redis; Redis is not used by the API | FdV §5 |
| 10 | Setup: `pnpm --filter @bio-loop/web dev` and `… api dev` only | Full sequence from the root scripts and the quickstart: `env:bootstrap`, `compose:up`, `prisma:generate`, `db:seed`, `dev`; notes that the root scripts use PowerShell helpers; states the commands were **not executed** in this task | Root `package.json` scripts; `tools/bootstrap-local-env.ps1`; `tools/run-next-dev.mjs` (`WEB_PORT` default 3001); `.env.example` (`API_PORT=4000`); `DEVELOPER_QUICKSTART.md` |
| 11 | "Documentation" pointed to the B4-17 review as "Production Readiness Review" | Links FdV V0.2 and roadmap V1.0 first; B4-17 and the deploy baseline are labelled historical (May 2026) | FdV §8.4 |
| 12 | Product description: "B2B marketplace prototype… feed of active auctions or offers" | Aligned with FdV §1: supermarket surplus traded by auction, industrial buyers, pickup, billing, disputes, Sweden/SEK; own reference project, no real customers | FdV §1 |

New "Validated" content (each with evidence): CI `quick` and `heavy`, including Playwright E2E for auth, buyer, seller and admin, green on `develop` (post-merge run `49115268682`).

No credentials, tokens or secrets are in the README. The local database URL from the quickstart was not copied.

## GOV-02 post-merge updates (authorized for this task)

- `docs/ops/done/GOV-02.done.md`: header updated to REMOTE DONE, with the merge `094bba2` and the CI runs. The body is preserved, with a note.
- `docs/ops/STATUS.md`: BIO-15 is REMOTE DONE and BIO-16 is REVIEW_READY; `develop` = `094bba2`; next step is the G0, with the Railway reconfirmation.
- `docs/ops/session-handoff.md`: same state, with the next steps.
- `docs/ops/execution-log.md`: GOV-02 merge and GOV-05 start entries.

## Files

Created:
- `docs/ops/done/GOV-05.done.md`

Modified:
- `README.md`
- `docs/ops/STATUS.md`
- `docs/ops/execution-log.md`
- `docs/ops/session-handoff.md`
- `docs/ops/done/GOV-02.done.md`

No code, CI, infrastructure or `main` change. No new Jira task.

## Validations

| Check | Result |
|---|---|
| Only the 6 authorized files changed | PASS (5 modified, 1 new; all documentation) |
| `git diff --check` | PASS (exit 0) |
| `pnpm --filter @bio-loop/api prisma:generate` | PASS (exit 0, real run) |
| `pnpm lint` / `pnpm typecheck` / `pnpm test` | PASS (exit 0 each; 4/4 tasks from turbo cache, no code changed) |
| README internal links | PASS: all 10 relative paths exist |
| README external URLs | Checked 2026-12-13: Web `/` and `/login` 200; API `/health` and `/reference` 404 (described as offline) |
| Secrets in README | None (scan for password/secret/token/dev DB credentials: no matches) |
| Consistency with FdV | Product, scope, stack and state match FdV §1, §2.1, §3, §5, §7; one count divergence (below) |
| `main` | `e29cc21` (local and remote); base `develop` = `094bba2` |

## Divergences

1. **API test count in FdV §5.** The FdV says "16 API integration tests". `apps/api/test` has 16 files: 14 `*.integration.test.mjs`, one `smoke.test.mjs` and the `run.mjs` runner. The README says "14 integration test files and a smoke test". The FdV wording is not changed in this task.
2. **Local commands need PowerShell.** The root `dev`, `dev:api`, `dev:web`, `env:bootstrap` and `compose:up` scripts call `powershell -ExecutionPolicy Bypass -File tools/*.ps1`, so they are Windows-oriented. The README states this; making them cross-platform is out of scope.
3. **Local execution was not validated.** The commands were inspected against the manifests and scripts only; the local run belongs to Sprint 01.
4. **Railway auto-deploy setting.** Only the deployment list was rechecked (no new deployment). The effective auto-deploy configuration should be reconfirmed at the G0, as you asked.

## Gates

| Gate | State |
|---|---|
| Start | Approved by the Owner on 2026-12-13 |
| REVIEW | Approved by the Owner on 2026-12-13 |
| Commit | Approved; local commit on `docs/BIO-16-readme-factual` |
| Push / PR into `develop` | Approved by the Owner; PR #6 |
| Merge | Approved by the Owner; merge commit `6ebf071`; BIO-16 moved to `Concluído` after remote validation |

## Next

After REVIEW approval: commit, push, PR, merge, remote validation, BIO-16 → `Concluído`. Then G0 (BIO-17) on authorization.
