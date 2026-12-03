# Session Handoff

**Updated:** 2026-12-02 | **Phase:** LOCAL FIRST, Sprint 00 (Recovery & Governance)

## Read first
- `docs/FONTE-DA-VERDADE.md` (V0.1, approved by the Owner on 2026-12-02; DEC-BIO-013)

## Task state
- `GOV-01 — Canonical Source of Truth`: **REMOTE DONE**. Commit `ef3315c` merged into `develop` via PR #1 (merge commit `bb48bf2`). Post-merge CI run `46960145522`: `quick` and `heavy` green, E2E 7/7.
- `CI-02 — Stabilize GitHub Actions Runner` (exceptional Sprint 00 inclusion, to be registered in Jira and in the roadmap): **REMOTE DONE**.
  - Runners pinned to `ubuntu-24.04` (`3cace19`), merged via PR #2 (`19f7eb2`).
  - Post-merge run `46958110918` is green.
  - The "local only" note in `CI-02.done.md` gets corrected in GOV-02.
- `GOV-03 — Production Isolation`: **REVIEW_READY** (report correction). Branch `gov/gov-03-production-isolation` (`aa64eab`, plus `develop` merged in at `12eadf8`), not pushed.
  - Vercel: Git disconnected (V1). The unauthorized preview `dpl_ExGg…` was deleted. `createDeployments=disabled`.
  - Railway: auto-deploy disabled (no deployment trigger; repository still connected).
  - GitHub rulesets active: `main-freeze` (28596833) and `develop-integration` (28596836).
  - Isolation proven by 4 real push and merge events with 0 deployments. See `docs/ops/done/GOV-03.done.md`.

## Verified state
- `main` = `e29cc21`, frozen by `main-freeze`. `develop` = `bb48bf2`.
- Remote branches: `main`, `develop`, `gov/gov-01-source-of-truth`, `ci/ci-02-pin-ubuntu-runner`. The last two are merged and kept until the Owner authorizes deletion.
- Vercel production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`) is live (HTTP 200). The Railway API is offline and the production PostgreSQL state is unknown (FdV §2.1). The public demo is not functional.
- CI (`.github/workflows/ci.yml`, `ubuntu-24.04`) is green. Required checks on `develop` are `quick` and `heavy`.
- Ops docs (`STATUS.md`, `BACKLOG.md`, `execution-log.md`) still lag git. They get reconciled in GOV-02.

## Next (each step needs explicit Owner authorization)
1. GOV-03:
   - commit approval;
   - push and PR into `develop`;
   - validate CI and absence of deployments;
   - merge approval, then REMOTE DONE.
2. GOV-04: Jira Governance (the Owner creates project BIO; also register CI-02).
3. GOV-02: Canonical Roadmap and Documentation Reconciliation. It includes:
   - updating DEC-BIO-007 and DEC-BIO-009 to "configured";
   - the CI-02 "local only" correction;
   - adding CI-02 to the roadmap.
4. GOV-05: README Factual Correction (on `develop`).
5. G0: Owner Governance Approval.

## Hard stops
- No push, merge or deploy without explicit Owner approval. `main` stays frozen until G8.
- No force push. No branch deletion without authorization.
- No Jira, infrastructure or production DB changes without specific authorization.
