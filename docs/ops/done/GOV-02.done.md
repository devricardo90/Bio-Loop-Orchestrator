# GOV-02 - Canonical Roadmap and Documentation Reconciliation

**Date:** 2026-12-13 | **Status:** REMOTE DONE (Jira BIO-15 `Concluído`)

> **Updated by GOV-05 (BIO-16) on 2026-12-13.** The original status at writing time was "LOCAL DONE - PUSH APPROVAL PENDING". The body is preserved as written.

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | [BIO-15](https://ricardodesouzafrancisco.atlassian.net/browse/BIO-15) (`Concluído` on 2026-12-13, after remote validation) |
| Branch | `gov/BIO-15-roadmap-reconciliation`, created from `develop` at `83f7644`. Commit `36781fd`; merged via PR #5 (merge commit `094bba2`, 2026-12-13T13:26:16Z); PR CI runs `49113739727` and `49113746003` and post-merge CI run `49115268682` green; no new Vercel, Railway or GitHub deployment; `main` unchanged at `e29cc21`. |
| References | `docs/FONTE-DA-VERDADE.md` §8.4, §12, §13, §18, §19; DEC-BIO-001, 004, 005, 006, 007, 009, 010 |

## Owner authorizations

1. 2026-12-09: contract proposed at the end of GOV-04.
2. 2026-12-13: start authorized, with a complementary scope:
   - `MANUAL_APPROVAL_MODE.md`, `ORCHESTRATION_LOOP.md`, `DONE_REPORT_TEMPLATE.md`, `docs/agents/01_ORCHESTRATOR.md`, `GOV-01.done.md`;
   - `LOCAL_FIRST_ROADMAP.md` as the official guide for the 11 sprints, with 13 required items per sprint;
   - no invented requirements, dates, estimates or features;
   - approved tasks distinguished from future and audit-dependent tasks;
   - full FdV ↔ Jira status mapping;
   - history preserved;
   - Sprint 00 complete only after BIO-15, BIO-16 and BIO-17;
   - end in REVIEW_READY, with no commit or push.
3. Jira: BIO-15 moved BACKLOG → `Pronto` → `Em andamento` under this authorization.

## What was done

- **Created `docs/ops/LOCAL_FIRST_ROADMAP.md` (v1.0):**
  - common rules, the status mapping, labels, standard validations, DoD and stop conditions;
  - one section per sprint with all 13 items (Sprints 03–06 share one section with a per-sprint table, since FdV §14 gives them the same method);
  - G0–G8 table, FdV §19 pending items per sprint, preserved history;
  - only Sprint 00 tasks are marked as approved. Every other task is "prevista" (derived from the FdV) or "dependente de auditoria".
- **FdV V0.2 (in REVIEW).** Each change is listed below for item-by-item approval.
- **Reconciled the subordinate docs:**
  - `MANUAL_APPROVAL_MODE.md`: Jira queue, per-operation gates, Jira status per agent state, report format with real exit codes.
  - `ORCHESTRATION_LOOP.md`: step 2 reads the authorized Jira task (BACKLOG.md is history); step 6 is REVIEW → commit → push → remote validation, commit ≠ DONE; step 7 follows the 3-attempt rule; commit rule needs REVIEW approval.
  - `DONE_REPORT_TEMPLATE.md`: rewritten to FdV §8.3 item 8 (Jira key, branch, commit SHA, remote validation, approvals).
  - `docs/agents/01_ORCHESTRATOR.md`: the outdated "recommended stack" (BullMQ, JWT, WebSocket, OpenTelemetry) replaced by the effective stack from FdV §5; operational rules aligned.
- **Reconciled the report headers** (GOV-01, CI-02, GOV-03, GOV-04) to REMOTE DONE with Jira key, commit, PR, merge SHA and post-merge CI run. Each keeps a note with its original status; bodies are unchanged.
- **`STATUS.md`:** new top section with the current objective (DEC-BIO-004), the Sprint 00 table and the verified state. The previous content is kept below as a historical snapshot, with a note on stale entries.
- **`execution-log.md`:** Sprint 00 log added on top. The DOCS-01B log is kept below as history, with a note.
- **`session-handoff.md`:** GOV-04 REMOTE DONE, GOV-02 REVIEW_READY, `develop` = `83f7644`, next steps.

## FdV changes for item-by-item approval (V0.1 → V0.2)

| # | Section | Change |
|---|---|---|
| 1 | Header | Version 0.2, date 13/12/2026, V0.2 in REVIEW |
| 2 | §5 Hosting | "to verify in GOV-03" → isolation in place since GOV-03 |
| 3 | §10 | `main` protected by `main-freeze`; `develop-integration` requires `quick` and `heavy` |
| 4 | §12 | Effective Jira status names; `owner-decision` also marks exceptional inclusion, no `exceptional-inclusion` label; configuration CONFIGURED in GOV-04 |
| 5 | §13 | Points to `LOCAL_FIRST_ROADMAP.md`; CI-02 in the Sprint 00 sequence; Sprint 00 ends only after GOV-02, GOV-05 and G0 |
| 6 | DEC-BIO-005, 006, 007, 009, 010 | Marked in force / configured / created, with evidence |
| 7 | **DEC-BIO-016 (new)** | Records the Owner's GOV-04 REVIEW decisions (status mapping, no workflow change, no reopen, BLOCKED exit not tested, board name cosmetic, Sprint 00 not started with invented dates, `owner-decision` label) |
| 8 | §19 | Resolved rows struck through; new rows: board name, G1–G7 confirmation |
| 9 | §20 | Version 0.2 row |

## Files

Created:
- `docs/ops/LOCAL_FIRST_ROADMAP.md`
- `docs/ops/done/GOV-02.done.md`

Modified:
- `docs/FONTE-DA-VERDADE.md`
- `docs/agents/01_ORCHESTRATOR.md`
- `docs/ops/DONE_REPORT_TEMPLATE.md`
- `docs/ops/MANUAL_APPROVAL_MODE.md`
- `docs/ops/ORCHESTRATION_LOOP.md`
- `docs/ops/STATUS.md`
- `docs/ops/execution-log.md`
- `docs/ops/session-handoff.md`
- `docs/ops/done/GOV-01.done.md`, `CI-02.done.md`, `GOV-03.done.md`, `GOV-04.done.md` (headers only)

Not modified (history, FdV §8.4): `BACKLOG.md`, `BACKLOG1`–`BACKLOG7.md`, `STATUS1.md`, `M10.md`, `PILOT_*`. No code, CI, README or infrastructure change.

## Validations

| Check | Result |
|---|---|
| Only the files listed above changed | PASS: 14 paths (2 new, 12 modified), all documentation; diffs are minimal (no line-ending churn) |
| `git diff --check` | PASS (exit 0) |
| `pnpm --filter @bio-loop/api prisma:generate` | PASS (exit 0) |
| `pnpm lint` / `pnpm typecheck` / `pnpm test` | PASS (exit 0 each; turbo cache hit, no code changed) |
| Roadmap completeness | 13 items per sprint section; Sprints 03–06 keep their objectives in the shared table |
| E2E | Not applicable: no flow affected (DEC-BIO-015) |

## Divergences and points for the Owner

1. **G1–G7.** FdV §17 requires "gates G0 to G8", but §13 only names G0 and G8. The roadmap maps G1–G7 to the exit gates of Sprints 01–07. This is an interpretation that needs your confirmation.
2. **DEC-BIO-016.** It is a new decision entry. It records decisions you already made at the GOV-04 REVIEW; it adds nothing new.
3. **`BACKLOG.md` "reconciliation".** The FdV says it is preserved without content change (§8.4), so it was not edited. The reconciliation is that STATUS, the roadmap and the loop now point to Jira.
4. **Stale May 2026 entries.** STATUS and the execution log marked DOCS-01B, UI-01B1/B2, UI-01C, UI-01D, CI-01D and AUTH-01B as "REVIEW / commit pending". Git shows commits for that period inside the `e29cc21` baseline (`a2ef374` is the DOCS-01B README; `5b9a1f2` to `e29cc21` from 22–26/05). The commit messages carry no task IDs, so the task-to-commit mapping was not rebuilt. The old text is preserved with a note.
5. **Sprint 03 name.** Your summary called it "Landing & Login"; the FdV and Jira call it "Public Experience". The roadmap keeps the FdV name.
6. **Jira description of BIO-15.** It lists the original scope. The complementary scope is recorded here, not in the Jira description.

## Owner decisions at the partial REVIEW (2026-12-13)

1. G1–G7 approved as the exit gates of Sprints 01–07. G0 and G8 stay as in the FdV. No G9/G10: Sprints 09 and 10 have their own closure criteria. Recorded in the roadmap §11 and FdV §19.
2. Sprint 03 keeps the official name "Public Experience".
3. May 2026 records preserved, with no invented commit-to-task mapping.
4. DEC-BIO-016 approved in principle, only to formalize decisions the Owner already made.
5. Sprints 03–06 keep the shared method, and each now has its own objective, scope, tasks, deliverables, risks, acceptance criteria, evidence, DoD, gate and stop condition (roadmap §6.1–§6.4).
6. The BIO-15 Jira description now carries the complementary scope, below the preserved original text.
7. BACKLOG and the other historical documents stay frozen.
8. Pending: item-by-item approval of the nine FdV V0.2 changes, and commit authorization. No new tasks are authorized.

## Owner final REVIEW and commit approval (2026-12-13)

- All nine FdV V0.2 changes approved individually; DEC-BIO-016 approved in full.
- Canonical roadmap (11 sprints) and gates G0–G8 approved.
- Reconciliation of the 14 documentation files, preservation of historical documents and the complementary BIO-15 Jira update approved.
- FdV V0.2 and roadmap v1.0 headers now say APPROVED on 2026-12-13, as a documentary approval; remote integration into `develop` still needs the push and merge gates.
- The BLOCKED-exit validation stays a non-blocking pending item (FdV §19).
- Local commit authorized; BIO-15 stays in `Revisar`.

## Gates

| Gate | State |
|---|---|
| Start | Approved by the Owner on 2026-12-13 |
| REVIEW | Fully approved by the Owner on 2026-12-13 (FdV V0.2 item by item) |
| Commit | Approved; local commit on `gov/BIO-15-roadmap-reconciliation` |
| Push / PR into `develop` | Approved by the Owner; PR #5 |
| Merge | Approved by the Owner; merge commit `094bba2`; BIO-15 moved to `Concluído` after remote validation |

## Next

After REVIEW approval: commit, push, PR, merge, remote validation, then BIO-15 → `Concluído`. Then GOV-05 (BIO-16) on authorization.
