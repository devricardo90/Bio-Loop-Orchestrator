# GOV-04 - Jira Governance

**Date:** 2026-12-09 | **Status:** REMOTE DONE (Jira BIO-14 `Concluído`)

> **Reconciled by GOV-02 (BIO-15) on 2026-12-13.** The header below reflects the final verified state. The original status at writing time was: "LOCAL DONE - PUSH APPROVAL PENDING". The body is preserved as written.

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | [BIO-14](https://ricardodesouzafrancisco.atlassian.net/browse/BIO-14) (`Concluído` on 2026-12-09, after remote validation) |
| Branch | `gov/BIO-14-jira-governance`, created from `develop` at `b5ad8cf`. Commit `7400afe`; merged via PR #4 (merge commit `83f7644`, 2026-12-09T21:43:17Z); post-merge CI run `48412314688` green (`quick`, `heavy`); no new Vercel, Railway or GitHub deployment; `main` unchanged at `e29cc21`. |
| References | `docs/FONTE-DA-VERDADE.md` §8.1, §9, §12, §13; DEC-BIO-005, DEC-BIO-006, DEC-BIO-010 |

## Owner authorization (2026-12-09)

"Workflow do BIO configurado e salvo." The Owner asked for the workflow to be validated (six statuses, categories, PROJECT scope, transitions, work types) and for other projects to be confirmed unchanged. If the validation passed, the Owner authorized the structure approved earlier:
- 10 epics;
- 11 sprints, reusing sprint 217;
- 7 Sprint 00 tasks;
- dependencies, labels and evidence;
- the historical-ID map;
- this report;
- the handoff update.

The task ends in REVIEW_READY.

## 1. Workflow validation (before any write)

Project `BIO` (id 10265, team-managed `software`, board 266 "BLO board", type `simple`).

| Status | ID | Category | Scope | FdV §12 role |
|---|---|---|---|---|
| BACKLOG | 10283 | new | PROJECT | backlog |
| Pronto | 10284 | new | PROJECT | READY |
| Em andamento | 10288 | indeterminate | PROJECT | IN PROGRESS |
| Revisar | 10285 | indeterminate | PROJECT | REVIEW |
| BLOCKED | 10286 | indeterminate | PROJECT | BLOCKED |
| Concluído | 10287 | done | PROJECT | DONE |

- Work types: Epic, Story ("História"), Task ("Tarefa"), Bug and Subtask. All five use the same six statuses.
- Transitions observed on real issues (`listJiraIssueTransitions`, including unavailable ones):

| From | Transition (id) | To |
|---|---|---|
| BACKLOG | Start preparation (2) | Pronto |
| Pronto | Start execution (3) | Em andamento |
| Em andamento | Submit for review (4) | Revisar |
| Em andamento | Block task (7) | BLOCKED |
| Revisar | Request changes (5) | Em andamento |
| Revisar | Approve (6) | Concluído |
| Concluído | none | (terminal) |

- Not exercised: the outgoing transitions from BLOCKED. No issue was blocked just to probe them. They can be checked the first time a real block happens.
- Method note: there was no read-only way to list the workflow's transitions. The first one was therefore checked on BIO-1 right after creating it, before creating anything else.

**Result: PASS.**

## 2. Other projects unchanged

- BIO status IDs 10283 to 10288 are PROJECT-scoped. They do not appear in any other project:
  - RIV: 10250–10252.
  - DAY: 10036–10039.
  - RT: 10108–10111.
  - GOM: 10144–10148.
  - NDERCC: 10181–10184.
  - RIC: 10072–10075.
  - SCRUM: 10000–10003.
  - LOOP: 10217–10219, GLOBAL scope.
- JQL `project != BIO AND updated >= "2026-12-09"` returned 0 issues.
- The last issue updates in other projects date from 2026-11-26 or earlier (`listJiraProjects` insight).
- Limit: no configuration snapshot of the other projects exists from before the Owner's workflow change. This check shows that nothing points to a change. It does not prove byte-level equality.

**Result: PASS (within the limit above).**

## 3. Structure created

### Epics (FdV §12)

| Key | Epic | Status |
|---|---|---|
| BIO-1 | Governança | Em andamento |
| BIO-2 | Base Funcional | BACKLOG |
| BIO-3 | Design System | BACKLOG |
| BIO-4 | Experiência Pública | BACKLOG |
| BIO-5 | Comprador | BACKLOG |
| BIO-6 | Vendedor | BACKLOG |
| BIO-7 | Admin | BACKLOG |
| BIO-8 | Integração & Segurança | BACKLOG |
| BIO-9 | Release (Sprints 08 and 09) | BACKLOG |
| BIO-10 | Portfólio | BACKLOG |

### Sprints (FdV §13, board 266, all `future`)

Each sprint's goal records its exit gate and environment.

| Sprint ID | Name |
|---|---|
| 217 (reused; was "BLO Sprint 1") | BIO Sprint 00 — Recovery & Governance |
| 218 | BIO Sprint 01 — Functional Foundation |
| 219 | BIO Sprint 02 — UX/UI & Design System |
| 220 | BIO Sprint 03 — Public Experience |
| 221 | BIO Sprint 04 — Buyer Experience |
| 222 | BIO Sprint 05 — Seller Experience |
| 223 | BIO Sprint 06 — Admin Experience |
| 224 | BIO Sprint 07 — Integration & Security |
| 225 | BIO Sprint 08 — Owner Final Approval |
| 226 | BIO Sprint 09 — Production Release |
| 227 | BIO Sprint 10 — Portfolio & Closure |

### Sprint 00 tasks: historical ID → BIO key map

All seven are Tasks under epic BIO-1, in sprint 217. Each description follows the FdV §12 format: Objective, Context, Scope, Out of scope, Dependencies, Acceptance criteria, DoD, Evidence and Gate.

| Historical ID | BIO key | Summary | Status | Labels | Evidence |
|---|---|---|---|---|---|
| GOV-01 | BIO-11 | Canonical Source of Truth | Concluído | `sprint-00` | `ef3315c`, PR #1 → `bb48bf2`, CI `46960145522` green |
| CI-02 | BIO-12 | Stabilize GitHub Actions Runner | Concluído | `sprint-00`, `owner-decision` | `3cace19`, PR #2 → `19f7eb2`, CI `46958110918` green |
| GOV-03 | BIO-13 | Production Isolation | Concluído | `sprint-00` | `aa64eab` + `9ca85d5`, PR #3 → `b5ad8cf` (merged by the Owner on 2026-12-03), CI `47148188776` green, no GitHub deployment since 2026-05-26 |
| GOV-04 | BIO-14 | Jira Governance | Revisar | `sprint-00` | this report |
| GOV-02 | BIO-15 | Canonical Roadmap and Documentation Reconciliation | BACKLOG | `sprint-00` | — |
| GOV-05 | BIO-16 | README Factual Correction | BACKLOG | `sprint-00` | — |
| G0 | BIO-17 | Owner Governance Approval | BACKLOG | `sprint-00`, `owner-gate` | — |

The CI-02 `owner-decision` label marks its exceptional inclusion in Sprint 00 by Owner decision.

GOV-01, CI-02 and GOV-03 were walked through the real workflow to `Concluído`: BACKLOG → Pronto → Em andamento → Revisar → Approve. Their Owner approvals happened before Jira existed (see the evidence column).

BIO-15 to BIO-17 stay in BACKLOG, not Pronto, because each still has an open dependency (FdV §9.2).

### Dependencies ("Blocks" links, sequence from FdV §13)

- BIO-11 (GOV-01) blocks BIO-13 (GOV-03).
- BIO-13 (GOV-03) blocks BIO-14 (GOV-04).
- BIO-14 (GOV-04) blocks BIO-15 (GOV-02).
- BIO-15 (GOV-02) blocks BIO-16 (GOV-05).
- BIO-16 (GOV-05) blocks BIO-17 (G0).
- BIO-12 (CI-02) blocks BIO-17 (G0).

### Labels in use

`sprint-00`, `owner-decision`, `owner-gate`. `blocker` is defined in FdV §12 but has no use yet.

## 4. Verification after creation

- JQL `project = BIO`: 17 issues. BIO-1 to BIO-10 are Epics. BIO-11 to BIO-17 are Tasks with parent BIO-1.
- The statuses, labels and the six links are as tabled above.
- `getJiraBoardSprintData` for sprint 217 returns exactly BIO-11 to BIO-17.

## 5. Local files

Created:
- `docs/ops/done/GOV-04.done.md`

Changed:
- `docs/ops/session-handoff.md`

No code, CI, infrastructure or other doc was changed.

Pre-commit gates (2026-12-09, real exit codes):

| Check | Result |
|---|---|
| Only the two authorized files changed | Yes |
| `git diff --check` | Exit 0 |
| `pnpm --filter @bio-loop/api prisma:generate` | Exit 0 |
| `pnpm lint` | Exit 0 (4/4 tasks; turbo cache hit, no code changed) |
| `pnpm typecheck` | Exit 0 (4/4 tasks; turbo cache hit) |
| `pnpm test` | Exit 0 (4/4 tasks; turbo cache hit) |
| Jira links, labels, parents | Re-read from Jira; match §3 |
| PRs #1, #2, #3 and commits `ef3315c`, `3cace19`, `9ca85d5` | Merged / present in `origin/develop` |

E2E does not apply: no flow is affected.

## 6. Divergences and notes for the Owner

1. **Status names.** FdV §12 and DEC-BIO-006 name the statuses READY and REVIEW. The configured names are `Pronto` and `Revisar`. The mapping is in §1. GOV-02 should record it in the FdV. This is a naming difference, not a behaviour difference.
2. **No reopen path.** `Concluído` is terminal. If the Owner wants a way to reopen issues, that needs a workflow change by the Owner.
3. **Board name.** Board 266 is still called "BLO board". Renaming it was not in the approved scope.
4. **Sprint 00 not started.** Sprint 217 is still `future`. Starting it in Jira was not in scope.
5. **Stale docs.** `session-handoff.md` said GOV-03 was "not pushed", and the `GOV-03.done.md` header still says REVIEW_READY. In fact, PR #3 was merged into `develop` on 2026-12-03 (`b5ad8cf`) with green CI. The handoff is corrected here. The GOV-03 report header and the `STATUS.md` / `execution-log.md` reconciliation belong to GOV-02 (BIO-15).
6. **Local `develop`.** The local `develop` branch was stale at `e29cc21` and had no upstream. It was fast-forwarded to `origin/develop` (`b5ad8cf`) before branching. No remote change.
7. **FdV updates for GOV-02.** DEC-BIO-005, 006 and 010 and FdV §12 ("configuration PENDING") can be updated to "configured" there.
8. **Pre-commit check.** `prisma:generate` ran at the commit gate with exit 0 (see §5).

## 7. Owner decisions at REVIEW (2026-12-09)

1. The Jira structure (10 epics, 11 sprints, 7 initial tasks) is approved.
2. The mapping READY = `Pronto` and REVIEW = `Revisar` is approved. GOV-02 records it in the FdV.
3. The workflow is not changed again.
4. No reopen path for `Concluído` issues in this phase.
5. The transitions out of BLOCKED are recorded as **not tested**.
6. The board name "BLO board" is a non-blocking cosmetic pending item.
7. Sprint 00 is not started with invented dates.
8. **BIO-12 label.** The REVIEW checklist asked for an `exceptional-inclusion` label on BIO-12. That label is not in FdV §12 and was never applied. Option A was approved: BIO-12 keeps `owner-decision` as the marker of its exceptional Sprint 00 inclusion, and `exceptional-inclusion` is not created. The divergence is closed by explicit Owner decision.
9. BIO-14 stays in `Revisar` until the remote validation is complete.

## 8. Gates

| Gate | State |
|---|---|
| Start | Approved by the Owner on 2026-12-09 |
| REVIEW | Approved by the Owner on 2026-12-09 (Option A for the BIO-12 label) |
| Commit | Approved; local commit on `gov/BIO-14-jira-governance` |
| Push / PR into `develop` | Approved by the Owner; PR #4 |
| Merge | Approved by the Owner; merge commit `83f7644`; BIO-14 moved to `Concluído` after remote validation |

## Next

After GOV-04 reaches REMOTE DONE, the next task is GOV-02 (BIO-15). It needs "SIM, pode iniciar GOV-02".
