# Session Handoff

**Updated:** 2026-12-09 | **Phase:** LOCAL FIRST, Sprint 00 (Recovery & Governance)

## Read first
- `docs/FONTE-DA-VERDADE.md` (V0.1, approved by the Owner on 2026-12-02; DEC-BIO-013)
- Jira project **BIO**: the operational queue from GOV-04 on. Board 266, Sprint 00 = sprint 217.

## Historical ID → Jira key
| ID | Key | State |
|---|---|---|
| GOV-01 | BIO-11 | REMOTE DONE (Concluído) |
| CI-02 | BIO-12 | REMOTE DONE (Concluído) |
| GOV-03 | BIO-13 | REMOTE DONE (Concluído) |
| GOV-04 | BIO-14 | LOCAL DONE - PUSH APPROVAL PENDING (Revisar) |
| GOV-02 | BIO-15 | BACKLOG (blocked by BIO-14) |
| GOV-05 | BIO-16 | BACKLOG (blocked by BIO-15) |
| G0 | BIO-17 | BACKLOG (`owner-gate`; blocked by BIO-16 and BIO-12) |

Epics BIO-1 to BIO-10. Sprints 00–10 have IDs 217–227. Details: `docs/ops/done/GOV-04.done.md`.

## Task state
- `GOV-01 — Canonical Source of Truth` (BIO-11): **REMOTE DONE**.
  - Commit `ef3315c`, merged via PR #1 (`bb48bf2`).
  - Post-merge CI run `46960145522` is green.
- `CI-02 — Stabilize GitHub Actions Runner` (BIO-12): **REMOTE DONE**.
  - Runners pinned to `ubuntu-24.04` (`3cace19`), merged via PR #2 (`19f7eb2`).
  - Post-merge run `46958110918` is green.
- `GOV-03 — Production Isolation` (BIO-13): **REMOTE DONE**.
  - PR #3 was merged by the Owner on 2026-12-03 (`b5ad8cf`).
  - Post-merge CI run `47148188776` is green.
  - No GitHub deployment since 2026-05-26 (checked on 2026-12-09).
  - The `GOV-03.done.md` header still says REVIEW_READY. It gets reconciled in GOV-02.
- `GOV-04 — Jira Governance` (BIO-14): **LOCAL DONE - PUSH APPROVAL PENDING**.
  - Workflow validated.
  - 10 epics, 11 sprints, 7 Sprint 00 tasks, dependencies and labels created in Jira.
  - REVIEW approved by the Owner on 2026-12-09. Owner decisions are in `GOV-04.done.md` §7 (including Option A: BIO-12 keeps `owner-decision`; no `exceptional-inclusion` label).
  - Committed locally on branch `gov/BIO-14-jira-governance` (from `develop` `b5ad8cf`). Not pushed.
  - BIO-14 stays in `Revisar` until the remote validation is complete.

## Verified state
- `main` = `e29cc21`, frozen by `main-freeze`. `develop` = `b5ad8cf`.
- Isolation from GOV-03 is in place:
  - Vercel: Git disconnected, `createDeployments=disabled`.
  - Railway: auto-deploy disabled.
  - Rulesets: `main-freeze` and `develop-integration`.
- Vercel production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`) is live. The Railway API is offline and the production PostgreSQL state is unknown (FdV §2.1).
- CI is green on `develop`. Required checks are `quick` and `heavy`.
- Ops docs (`STATUS.md`, `BACKLOG.md`, `execution-log.md`, the `GOV-03.done.md` header) still lag git. They get reconciled in GOV-02.
- Jira workflow facts:
  - READY = `Pronto`, REVIEW = `Revisar`.
  - `Concluído` is terminal (there is no reopen transition).
  - The transitions out of BLOCKED are recorded as not tested.
  - The workflow is not changed again. No reopen path in this phase.
  - Board name "BLO board": non-blocking cosmetic pending item. Sprint 00 is not started with invented dates.

## Next (each step needs explicit Owner authorization)
1. GOV-04 (BIO-14):
   - push and PR into `develop` (pending Owner approval);
   - merge;
   - then move BIO-14 to Concluído.
2. GOV-02 (BIO-15): Canonical Roadmap and Documentation Reconciliation. It includes:
   - `LOCAL_FIRST_ROADMAP.md` with CI-02;
   - setting DEC-BIO-005/006/007/009/010 to "configured" and recording the status-name mapping;
   - correcting the `CI-02.done.md` and `GOV-03.done.md` headers;
   - reconciling STATUS and the execution log.
3. GOV-05 (BIO-16): README Factual Correction (on `develop`).
4. G0 (BIO-17): Owner Governance Approval.

## Hard stops
- No push, merge or deploy without explicit Owner approval. `main` stays frozen until G8.
- No force push. No branch deletion without authorization.
- No infrastructure or production DB changes without specific authorization.
- Jira changes happen only inside an authorized task. Do not change other Jira projects.
