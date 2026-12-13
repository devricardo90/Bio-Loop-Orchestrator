# GOV-03 - Production Isolation

**Date:** 2026-12-02 | **Status:** REMOTE DONE (Jira BIO-13 `Concluído`)

> **Reconciled by GOV-02 (BIO-15) on 2026-12-13.** The header below reflects the final verified state. The original status at writing time was: "ISOLATION VERIFIED BY REAL PUSHES - REVIEW_READY (report correction; commit and push pending Owner approval)". The body is preserved as written.

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | [BIO-13](https://ricardodesouzafrancisco.atlassian.net/browse/BIO-13) (`Concluído`; created in GOV-04) |
| Branch | `gov/gov-03-production-isolation`. Created from `ef3315c` (GOV-01); local commit `aa64eab`; `develop` merged in at `12eadf8` (after GOV-01 integration `bb48bf2`). Not pushed at writing time. Final commit `9ca85d5`; merged by the Owner via PR #3 (merge commit `b5ad8cf`, 2026-12-03); post-merge CI run `47148188776` green; no new deployment. |
| References | `docs/FONTE-DA-VERDADE.md`: DEC-BIO-007, DEC-BIO-009, DEC-BIO-014 |

## Owner authorizations (2026-12-02)

1. "SIM, pode iniciar GOV-03": read-only diagnosis plus proposal.
2. "GOV-03 - OWNER CONFIGURATION APPROVAL":
   - Vercel `createDeployments=disabled` via CLI/API;
   - the `main-freeze` and `develop-integration` rulesets;
   - Railway: disable automatic deployments while keeping the GitHub connection.
3. "OPTION A APPROVED": deletion of trigger `966f78d2…` only, conditioned on proof that only the trigger is affected. **Not executed.** The proof was not possible, and a native operation was found instead.
4. "A2 aprovada": `serviceInstanceAutoDeployUpdate(enabled:false)` for the API service only.
5. "Ciente do desvio, aprovo o commit local da GOV-03": the Owner acknowledged the trigger-removal deviation described below and approved the local commit only (`aa64eab`).
6. "OWNER PUSH APPROVAL": controlled publication of GOV-01 and GOV-03. Execution stopped (BLOCKED) when the Vercel incident below was found.
7. "OWNER DECISION - BLOCKER RESOLUTION": V1 (disconnect Git from the Vercel project), deletion of the unauthorized preview only, CI-02, and correction of this report.
8. "OWNER MERGE APPROVAL - GOV-01": after GOV-01 REMOTE DONE, resume GOV-03 (update the branch with `develop`, correct this report and the handoff). No further infrastructure change.

## Changes applied (remote configuration only; no code, DB or deploy)

### Vercel - project `bio-loop-orchestrator-web` (`prj_DYIidsuhwlyxkye0qsOLZoCSWF5O`)

| Step | Setting | Before | After |
|---|---|---|---|
| 1 (authorization 2) | `gitProviderOptions.createDeployments` | `enabled` | `disabled` |
| 2 (authorization 7, V1) | Git link (`link`) | `github: devricardo90/Bio-Loop-Orchestrator`, production branch `main` | **none** (disconnected) |

**Step 1 evidence.** An independent GET after the PATCH, compared field by field with the snapshot taken before, showed that `gitProviderOptions` was the only top-level key that changed. Production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`, READY) was preserved.

**Original claim (incorrect, kept for history):** "pushes to any branch create no production or preview deployment."

#### Incident: unauthorized preview deployment

- **What happened.** The first authorized push (`gov/gov-01-source-of-truth`, `ef3315c`, PR #1) produced the preview deployment `dpl_ExGgve96f4yeqGx78aP4eTqk3B6Y`:
  - target `preview`, state READY, source `git`;
  - created 2026-12-02T19:34:13Z;
  - URL `bio-loop-orchestrator-3pvm6av5u-devricardo90s-projects.vercel.app`.
- It was not public: an unauthenticated GET returned 302 to Vercel login. Production was not affected. No GitHub Deployment record was created.
- **Cause.** `gitProviderOptions.createDeployments=disabled` does not stop Git-triggered builds. In practice it only stopped GitHub Deployment records. I declared isolation from the configuration instead of a real push test.
- **Correction (V1).**
  - Evidence was recorded before any change: the deployment details above plus a project snapshot.
  - `DELETE /v9/projects/prj_DYIidsuhwlyxkye0qsOLZoCSWF5O/link` responded `link: null`.
  - A field-by-field comparison shows `link` is the only top-level key that changed.
  - Preserved: the project, `rootDirectory: apps/web`, framework `nextjs`, domain `bio-loop-orchestrator-web.vercel.app`, environment variables (1; count plus hash `b807ab0e…` identical, values never printed), and production `dpl_AaPx…` (READY).
- **Preview deletion.** Only `dpl_ExGgve96f4yeqGx78aP4eTqk3B6Y` was deleted. A GET now returns 404, and no other deployment was affected.
- **Production after the correction:** `/` and `/login` both return HTTP 200.

### Railway - project `bio-loop-production` (`5ddd7be4-72f0-46f0-9e1b-e93c517ede38`), environment `production` (`216fc3e9-9e6e-4e6d-b2e3-85cbfa08ba04`)

| Setting | Before | After |
|---|---|---|
| Auto-deploy, service `Bio-Loop-Orchestrator` (`778498a7-88d8-453f-9da8-5d1623187db3`) | Enabled: trigger `966f78d2-0b1c-4f7f-8554-9f8b818e60ed`, branch `main`, `checkSuites=false`, provider `github`, repository `devricardo90/Bio-Loop-Orchestrator` | **Disabled**: the mutation returned `enabled: false`; the project has no deployment trigger |

- **Deviation from the stated expectation (acknowledged by the Owner).** Before execution I said the trigger record would remain. It did not: Railway's native disable (`serviceInstanceAutoDeployUpdate`, which is the documented "Disable" button) removes the trigger record internally.
- The end state matches the intent of Option A (no trigger, repository still connected). It was reached through the documented, reversible native operation, not through a direct deletion call.
- **Preservation evidence** (snapshot before vs. after, same read-only script). All of these are IDENTICAL:
  - services and their IDs;
  - `source.repo` (`devricardo90/Bio-Loop-Orchestrator`) and the root directory;
  - variables, compared as count plus SHA-256 hash per service with values never printed: Postgres 24, API 27, Redis 18;
  - volumes (`postgres-volume`, `redis-volume`);
  - the deployments list, with no new deployment (newest is still `46ed7bdf…`, REMOVED, 2026-05-26).
- Not touched:
  - Postgres (`ghcr.io/railwayapp-templates/postgres-ssl:18`)
  - Redis (`redis:8.2.1`)
  - service state: nothing was reactivated
  - plan and billing

### GitHub - repository `devricardo90/Bio-Loop-Orchestrator`

| Ruleset | ID | Target | Rules | Bypass |
|---|---|---|---|---|
| `main-freeze` | 28596833 | `refs/heads/main` | `update` (`update_allows_fetch_and_merge=false`), `non_fast_forward`, `deletion` | none |
| `develop-integration` | 28596836 | `refs/heads/develop` | `deletion`, `non_fast_forward`, `pull_request` (0 approvals), `required_status_checks` = `quick` + `heavy` (GitHub Actions, integration 15368, `do_not_enforce_on_create=true`) | none |

- **CI compatibility:** `.github/workflows/ci.yml` runs on `push` and `pull_request` with jobs `quick` and `heavy`, which are exactly the required check names. The runners were later pinned to `ubuntu-24.04` by CI-02 (`3cace19`), with no change to check names.
- **`do_not_enforce_on_create` confirmed:** `develop` was created from `e29cc21` and pushed without being blocked.
- **Rulesets confirmed in practice:**
  - PR #1 was `BLOCKED` while `heavy` failed. The merge only became possible after CI-02 turned the check green.
  - `rules/branches/develop` reports `deletion`, `non_fast_forward`, `pull_request` and `required_status_checks`.

## Isolation validation with real pushes (after the Vercel correction)

| # | Event | CI runs | New Vercel deployment | New Railway deployment | New GitHub deployment |
|---|---|---|---|---|---|
| 1 | Push of `ci/ci-02-pin-ubuntu-runner` `3cace19` plus PR #2 | `46955768080`, `46955824192` | none | none | none |
| 2 | Merge of PR #2 into `develop` (`19f7eb2`) | `46958110918` | none | none | none |
| 3 | Push of `gov/gov-01-source-of-truth` `279782d` (`develop` merged in) | `46958180707`, `46958197024` | none | none | none |
| 4 | Merge of PR #1 into `develop` (`bb48bf2`) | `46960145522` | none | none | none |

Reference IDs were unchanged after every event:
- Vercel production `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge`;
- Railway newest `46ed7bdf-8762-41a0-9dce-6b0c62b5d124` (REMOVED, 2026-05-26), with no triggers;
- GitHub deployments `4823025100` / `4823016639`.

Production web `/` returns HTTP 200. `main` stays at `e29cc21`.

## Isolation gate

| Criterion | Result |
|---|---|
| Vercel Git builds stopped (Git disconnected), proven by real pushes | PASS (4 events, 0 deployments) |
| Unauthorized preview removed, with evidence recorded first | PASS |
| Railway automatic deployments disabled, proven by real pushes | PASS (`enabled:false`, no triggers, 0 deployments) |
| Rulesets active and enforced (merge blocked on a failing required check) | PASS |
| `main` preserved at `e29cc21` | PASS |
| Production DB untouched, no cost, no deploy | PASS |

**Final confirmation still pending:** the push and merge of this GOV-03 branch must also produce no deployment.

## Reversal procedure (Sprint 09, only with Owner authorization)

1. **Vercel:**
   - Reconnect the repository `devricardo90/Bio-Loop-Orchestrator` to project `bio-loop-orchestrator-web` with production branch `main`: Dashboard → Settings → Git → Connect, or `vercel git connect`. Confirm `rootDirectory: apps/web` is unchanged.
   - Optionally set `createDeployments` back to `enabled` with `vercel api /v9/projects/prj_DYIidsuhwlyxkye0qsOLZoCSWF5O -X PATCH --input <file containing {"gitProviderOptions":{"createDeployments":"enabled"}}> --scope devricardo90s-projects`.
   - Then GET to confirm.
2. **Railway:**
   - Click **Enable** in Service Settings, or call `serviceInstanceAutoDeployUpdate` with `enabled: true` and the same project, environment and service IDs.
   - If no trigger comes back, recreate it with `deploymentTriggerCreate` using: `projectId 5ddd7be4-72f0-46f0-9e1b-e93c517ede38`, `environmentId 216fc3e9-9e6e-4e6d-b2e3-85cbfa08ba04`, `serviceId 778498a7-88d8-453f-9da8-5d1623187db3`, `provider github`, `repository devricardo90/Bio-Loop-Orchestrator`, `branch main`.
   - Recommended at reactivation: `checkSuites: true` (Wait for CI).
3. **GitHub:**
   - After G8, remove the `update` rule from `main-freeze` (keep `deletion` and `non_fast_forward`; add PR plus `quick`/`heavy`).
   - Leave `develop-integration` as is.

## Attempts log (3-attempt rule)

- **Vercel read:** attempt 1 failed because Git Bash converted the API path into a Windows path. Attempt 2 succeeded with `MSYS_NO_PATHCONV=1`.
- **Railway read:**
  - Attempt 1 (`me.projects`) returned an empty list.
  - Attempt 2 (`projects`) returned "Not Authorized".
  - Attempt 3 (`project(id)`) succeeded.
- **Railway CLI login:** it cannot run non-interactively, so the Owner logged in from an external terminal.
- **Vercel disconnect and preview deletion:** each succeeded on attempt 1.

## Lessons

- Declare isolation only after a real push test, not from configuration alone.
- On Vercel, `createDeployments` governs GitHub Deployment records, not builds. Stopping Git builds requires a Git disconnect, `git.deploymentEnabled`, or an Ignored Build Step.

## Not done (by design)

- No deploy, DB change, `main` change, branch deletion or GOV-04 work.
- `docs/FONTE-DA-VERDADE.md` was not changed. DEC-BIO-007 and DEC-BIO-009 still say "configuração PENDENTE"; they get updated in GOV-02, and this report is the evidence.

## Next authorization needed

1. Commit of this correction on `gov/gov-03-production-isolation`.
2. Push and PR into `develop`. Then validate `quick`/`heavy` and absence of new deployments.
3. Owner merge approval. After that, GOV-03 reaches REMOTE DONE.
