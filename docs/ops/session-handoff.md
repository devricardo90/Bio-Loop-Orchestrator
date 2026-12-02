# Session Handoff

**Updated:** 2026-12-02 | **Phase:** LOCAL FIRST, Sprint 00 (Recovery & Governance)

## Read first
- `docs/FONTE-DA-VERDADE.md` (V0.1, approved by the Owner on 2026-12-02; DEC-BIO-013)

## Current task
- `GOV-01 — Canonical Source of Truth`: **LOCAL DONE, REMOTE VALIDATION PENDING**. There is a local commit on `gov/gov-01-source-of-truth` (from `main` at `e29cc21`) and nothing has been pushed. The bootstrap exception DEC-BIO-014 (FdV §9.4) applies.
- Execution report: `docs/ops/done/GOV-01.done.md`.
- Next: GOV-03 waits for explicit Owner authorization ("SIM, pode iniciar GOV-03").

## Verified state (see `docs/FONTE-DA-VERDADE.md` §2.1)
- `main` = `origin/main` = `e29cc21`. CI was green on the last 4 commits.
- Web on Vercel is live at `e29cc21`. The Railway API has been offline since 2026-07-31 (404 "Application not found"). The public demo is not functional.
- Ops docs (`STATUS.md`, `BACKLOG.md`, `execution-log.md`, some `done/` reports) still lag git. They get reconciled in GOV-02.

## Next (Sprint 00 order, each needs explicit Owner authorization)
1. GOV-01: local commit done. Push and remote validation come after GOV-03.
2. GOV-03: Production Isolation. Blockers: Vercel team access authorization; Owner check of the Railway dashboard (trigger branch, auto-deploy).
3. GOV-04: Jira Governance (Owner creates project BIO).
4. GOV-02: Canonical Roadmap and Documentation Reconciliation.
5. GOV-05: README Factual Correction (on `develop`).
6. G0: Owner Governance Approval.

## Hard stops
- No push, merge or deploy until GOV-03 has verified deploy isolation and the Owner approves the push.
- No Jira, infrastructure or production DB changes. No remote configuration changes without specific authorization.
