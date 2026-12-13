# GOV-01 - Canonical Source of Truth

**Date:** 2026-12-02 | **Status:** REMOTE DONE (Jira BIO-11 `Concluído`)

> **Reconciled by GOV-02 (BIO-15) on 2026-12-13.** The header below reflects the final verified state. The original status at writing time was: "LOCAL DONE - REMOTE VALIDATION PENDING". The body is preserved as written on 2026-12-02.

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | [BIO-11](https://ricardodesouzafrancisco.atlassian.net/browse/BIO-11) (`Concluído`; created in GOV-04) |
| Branch | `gov/gov-01-source-of-truth`, created from `main` at `e29cc2135a59f1697c08431c719e08c408985462` (local only at writing time; pushed later with Owner approval) |
| Commit | `ef3315c`. At writing time: the local commit that introduces this report, `docs(governance): establish Bio-Loop canonical source of truth`. A file cannot contain its own commit SHA, so the SHA goes into the next handoff update (GOV-03) and into Jira (after GOV-04). |
| Remote validation | DONE. Merged into `develop` via PR #1 (merge commit `bb48bf2`, 2026-12-02); post-merge CI run `46960145522` green (`quick`, `heavy`). Isolation verified by GOV-03. Controlled bootstrap exception used: DEC-BIO-014, FdV §9.4. |

## Owner authorizations (2026-12-02)

1. "SIM, pode iniciar GOV-01": start of execution.
2. "GOV-01 - FINAL REVIEW GATE": verification-only review, with no changes.
3. "GOV-01 - OWNER FINAL APPROVAL - OPÇÃO A APROVADA": approval of Fonte da Verdade V0.1, conditioned on:
   - the review patch;
   - the bootstrap exception;
   - the DoD adjustment.
   It authorizes **only the local commit**.

---

## What was done

- Confirmed the Git baseline before starting: clean tree, and `HEAD` = `origin/main` = remote `refs/heads/main` = `e29cc21`.
- Created `docs/FONTE-DA-VERDADE.md` V0.1, now **APPROVED** (DEC-BIO-013). It has the 17 required sections, a decision register (DEC-BIO-001 to DEC-BIO-015), explicit pending items, version control and a final rule.
- Used the Fonte da Verdade - Rivelume Labs V1.1 (§16-§20) as the methodological reference. It was read in full (1,066 lines).
- Applied the review patch:
  - final expected result in §2;
  - production PostgreSQL state recorded as unknown in §2.1;
  - explicit §19 rows for the false-success debt (Sprint 01), Railway API down plus production PostgreSQL (Sprint 09) and cross-site browser auth (Sprint 09);
  - the GOV-02 scope now includes `MANUAL_APPROVAL_MODE.md`, `ORCHESTRATION_LOOP.md`, `DONE_REPORT_TEMPLATE.md` and `01_ORCHESTRATOR.md`.
- Applied the governance adjustments:
  - §9.4 bootstrap exception (DEC-BIO-014);
  - DoD distinction between regression and pre-existing debt (§16, DEC-BIO-015).
- Created `AGENTS.md` (pointer only) and `CLAUDE.md` (imports `AGENTS.md`). They contain no duplicated rules.
- Reconciled `docs/agents/CONTEXT_SHARED.md`:
  - it is now subordinate to the Fonte da Verdade;
  - the post-M9 state is marked as historical;
  - the stack is corrected;
  - the "Fontes de verdade" section points to §8.1.
- Replaced the stale DOCS-01B content of `docs/ops/session-handoff.md` with the current state and the next step.

## Files

Created:
- `docs/FONTE-DA-VERDADE.md`
- `AGENTS.md`
- `CLAUDE.md`
- `docs/ops/done/GOV-01.done.md`

Modified:
- `docs/agents/CONTEXT_SHARED.md`
- `docs/ops/session-handoff.md`

## Findings recorded (not fixed: out of scope, assigned in FdV §19)

- Auth uses opaque tokens, not JWT. Sessions live in an in-memory `Map` (`apps/api/src/auth/auth.service.ts:17`), so they are lost on restart and do not work across multiple instances.
- Jobs run on `setInterval` inside the API process. BullMQ is not used, and Redis is provisioned but not used by the API.
- False success in `apps/web/components/auction-store.tsx` mutations: assigned to Sprint 01.
- Railway API offline since 2026-07-31; production PostgreSQL state unknown: assigned to Sprint 09.

## Validations (final, after patch)

| Gate | Result |
|---|---|
| Allowed files | PASS: only the 6 authorized paths |
| `git diff --check` | PASS (exit 0) |
| Document consistency | PASS: 17 sections, DEC-BIO-001 to 015 sequential, referenced paths classified (existing, historical, or individually justified) |
| `prisma:generate` (real exit code) | PASS (exit 0) |
| `pnpm lint` / `typecheck` / `test` | PASS: 4/4 tasks each |

Test coverage note:
- The API tests (smoke plus 14 integration files) run against an in-memory fake Prisma.
- `db-04` checks schema and source statically, and `data-02` reads the dataset file. None of them touches PostgreSQL, and none was skipped.
- Not run locally, because they need PostgreSQL: the Playwright E2E specs, `prisma:drift` and `db:verify-clean`. They run in the CI `heavy` job, and the local run is planned for Sprint 01.

## Not done (by design)

- No push, merge or deploy.
- No Jira, GitHub settings, Vercel, Railway or database changes.
- No functional or visual change.
- GOV-02, GOV-03, GOV-04 and GOV-05 were not started.

## Pending for Remote DONE

1. GOV-03 verifies deploy isolation (Vercel, Railway, `main` protection).
2. The Owner approves the push.
3. Push, then remote validation: the branch exists on the remote, CI is green, and **no new Vercel or Railway deployment** was created.
4. Jira is synced once GOV-04 exists.
