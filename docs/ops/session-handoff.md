# Session Handoff

**Updated:** 2026-12-02 | **Phase:** LOCAL FIRST, Sprint 00 (Recovery & Governance)

## Read first
- `docs/FONTE-DA-VERDADE.md` (V0.1, approved by the Owner on 2026-12-02; DEC-BIO-013)

## Task state
- `GOV-01 — Canonical Source of Truth`: **LOCAL DONE, REMOTE VALIDATION PENDING**. Commit `ef3315c1b9c5e7e0eb061f9fac2215bc7510ae24` on the local branch `gov/gov-01-source-of-truth`, not pushed. Bootstrap exception: DEC-BIO-014.
- `GOV-03 — Production Isolation`: **ISOLATION VERIFIED, LOCAL DONE, PUSH APPROVAL PENDING**. Committed locally on `gov/gov-03-production-isolation` (from `ef3315c`), not pushed. The Owner acknowledged the Railway trigger-removal deviation.
  - Vercel `createDeployments=disabled`.
  - Railway auto-deploy disabled (no deployment trigger; repository still connected).
  - GitHub rulesets active: `main-freeze` (28596833) and `develop-integration` (28596836).

## Verified state
- `main` = `origin/main` = `e29cc21`, frozen by `main-freeze`. No other remote branch exists.
- Vercel production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`) is live. The Railway API is offline and the production PostgreSQL state is unknown (FdV §2.1). The public demo is not functional.
- Ops docs (`STATUS.md`, `BACKLOG.md`, `execution-log.md`) still lag git. They get reconciled in GOV-02.

## Next (each step needs explicit Owner authorization)
1. Push approval:
   - create `develop` from `e29cc21`;
   - push `gov/gov-01-source-of-truth` and open a PR into `develop`;
   - after CI is green and the merge is approved, GOV-01 reaches Remote DONE;
   - then the same path for GOV-03.
   - After the push, compare the reference deployment IDs in `docs/ops/done/GOV-03.done.md`.
2. GOV-04: Jira Governance (the Owner creates project BIO).
3. GOV-02: Canonical Roadmap and Documentation Reconciliation. It includes updating DEC-BIO-007 and DEC-BIO-009 to "configured".
4. GOV-05: README Factual Correction (on `develop`).
5. G0: Owner Governance Approval.

## Hard stops
- No push, merge or deploy without explicit Owner approval. `main` stays frozen until G8.
- No Jira, infrastructure or production DB changes without specific authorization.
