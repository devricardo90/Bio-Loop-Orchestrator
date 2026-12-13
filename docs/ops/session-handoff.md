# Session Handoff

**Updated:** 2026-12-13 (GOV-05) | **Phase:** LOCAL FIRST, Sprint 00 (Recovery & Governance)

## Read first
- `docs/FONTE-DA-VERDADE.md` (V0.1, approved by the Owner on 2026-12-02; DEC-BIO-013)
- `docs/ops/LOCAL_FIRST_ROADMAP.md`: canonical execution guide for Sprints 00–10 (approved and integrated on 2026-12-13).
- `docs/ops/STATUS.md`: current objective and verified state.
- Jira project **BIO**: the operational queue from GOV-04 on. Board 266, Sprint 00 = sprint 217.

## Historical ID → Jira key
| ID | Key | State |
|---|---|---|
| GOV-01 | BIO-11 | REMOTE DONE (Concluído) |
| CI-02 | BIO-12 | REMOTE DONE (Concluído) |
| GOV-03 | BIO-13 | REMOTE DONE (Concluído) |
| GOV-04 | BIO-14 | REMOTE DONE (Concluído) |
| GOV-02 | BIO-15 | REMOTE DONE (Concluído) |
| GOV-05 | BIO-16 | LOCAL DONE - PUSH APPROVAL PENDING (Revisar) |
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
  - The `GOV-03.done.md` header is reconciled in GOV-02.
- `GOV-04 — Jira Governance` (BIO-14): **REMOTE DONE**.
  - Commit `7400afe`, merged via PR #4 (`83f7644`, 2026-12-09).
  - Post-merge CI run `48412314688` is green. No new deployment. BIO-14 is `Concluído`.
- `GOV-02 — Canonical Roadmap and Documentation Reconciliation` (BIO-15): **REMOTE DONE**.
  - Commit `36781fd`, merged via PR #5 (`094bba2`, 2026-12-13).
  - Post-merge CI run `49115268682` is green. No new deployment. BIO-15 is `Concluído`.
  - FdV V0.2 (DEC-BIO-016) and `LOCAL_FIRST_ROADMAP.md` v1.0 are the integrated canonical references.
- `GOV-05 — README Factual Correction` (BIO-16): **LOCAL DONE - PUSH APPROVAL PENDING**.
  - REVIEW approved on 2026-12-13. Branch `docs/BIO-16-readme-factual` (from `develop` `094bba2`). Committed locally, not pushed. BIO-16 stays in `Revisar`.
  - README corrected (implemented / validated / historical / planned); GOV-02 post-merge doc updates included. Details: `docs/ops/done/GOV-05.done.md`.

## Verified state
- `main` = `e29cc21`, frozen by `main-freeze`. `develop` = `094bba2`.
- Isolation from GOV-03 is in place:
  - Vercel: Git disconnected, `createDeployments=disabled`.
  - Railway: auto-deploy disabled.
  - Rulesets: `main-freeze` and `develop-integration`.
- Vercel production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`) is live. The Railway API is offline and the production PostgreSQL state is unknown (FdV §2.1).
- CI is green on `develop`. Required checks are `quick` and `heavy`.
- Ops docs reconciled in GOV-02 (merged 2026-12-13). `BACKLOG*.md`, `STATUS1.md`, `M10.md` and `PILOT_*` stay frozen as history (FdV §8.4).
- Jira workflow facts:
  - READY = `Pronto`, REVIEW = `Revisar`.
  - `Concluído` is terminal (there is no reopen transition).
  - The transitions out of BLOCKED are recorded as not tested (non-blocking pending item; record on first real use).
  - The workflow is not changed again. No reopen path in this phase.
  - Board name "BLO board": non-blocking cosmetic pending item. Sprint 00 is not started with invented dates.

## Next (each step needs explicit Owner authorization)
1. GOV-05 (BIO-16): push and PR into `develop` (pending Owner approval) → merge → remote validation → `Concluído`.
2. G0 (BIO-17): Owner Governance Approval. Reconfirm the Railway auto-deploy configuration there. Sprint 00 ends after BIO-15, BIO-16 and BIO-17.
3. Sprint 01 per `docs/ops/LOCAL_FIRST_ROADMAP.md` §4.

## Hard stops
- No push, merge or deploy without explicit Owner approval. `main` stays frozen until G8.
- No force push. No branch deletion without authorization.
- No infrastructure or production DB changes without specific authorization.
- Jira changes happen only inside an authorized task. Do not change other Jira projects.
