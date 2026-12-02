# GOV-03 - Production Isolation

**Date:** 2026-12-02 | **Status:** ISOLATION VERIFIED - LOCAL DONE - PUSH APPROVAL PENDING

| Field | Value |
|---|---|
| Sprint | 00 - Recovery & Governance |
| Jira | N/A (project BIO is not created yet; GOV-04) |
| Branch | `gov/gov-03-production-isolation` (local only), created from `ef3315c` (GOV-01) |
| References | `docs/FONTE-DA-VERDADE.md`: DEC-BIO-007, DEC-BIO-009, DEC-BIO-014 |

## Owner authorizations (2026-12-02)

1. "SIM, pode iniciar GOV-03": read-only diagnosis plus proposal.
2. "GOV-03 - OWNER CONFIGURATION APPROVAL":
   - Vercel `createDeployments=disabled` via CLI/API;
   - the `main-freeze` and `develop-integration` rulesets;
   - Railway: disable automatic deployments while keeping the GitHub connection.
3. "OPTION A APPROVED": deletion of trigger `966f78d2…` only, conditioned on proof that only the trigger is affected. **Not executed.** The proof was not possible, and a native operation was found instead.
4. "A2 aprovada": `serviceInstanceAutoDeployUpdate(enabled:false)` for the API service only.
5. "Ciente do desvio, aprovo o commit local da GOV-03": the Owner acknowledged the trigger-removal deviation described below and approved the local commit only.

## Changes applied (remote configuration only; no code, DB, deploy or push)

### Vercel - project `bio-loop-orchestrator-web` (`prj_DYIidsuhwlyxkye0qsOLZoCSWF5O`)

| Setting | Before | After |
|---|---|---|
| `gitProviderOptions.createDeployments` | `enabled` | `disabled` |

- **Evidence.** An independent GET after the PATCH, compared field by field with the snapshot taken before, shows that `gitProviderOptions` is the only top-level key that changed. Unchanged:
  - `rootDirectory: apps/web`
  - `link.productionBranch: main`
  - the GitHub link
  - SSO protection
- **Production preserved:** `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge` (`e29cc21`, READY). The site still returns HTTP 200.
- **Effect:** pushes to any branch create no production or preview deployment.

### Railway - project `bio-loop-production` (`5ddd7be4-72f0-46f0-9e1b-e93c517ede38`), environment `production` (`216fc3e9-9e6e-4e6d-b2e3-85cbfa08ba04`)

| Setting | Before | After |
|---|---|---|
| Auto-deploy, service `Bio-Loop-Orchestrator` (`778498a7-88d8-453f-9da8-5d1623187db3`) | Enabled: trigger `966f78d2-0b1c-4f7f-8554-9f8b818e60ed`, branch `main`, `checkSuites=false`, provider `github`, repository `devricardo90/Bio-Loop-Orchestrator` | **Disabled**: the mutation returned `enabled: false`; the project has no deployment trigger |

- **Deviation from the stated expectation.** Before execution I said the trigger record would remain. It did not: Railway's native disable (`serviceInstanceAutoDeployUpdate`, which is the documented "Disable" button) removes the trigger record internally.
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

- **CI compatibility:** `.github/workflows/ci.yml` runs on `push` and `pull_request` with jobs `quick` and `heavy`, which are exactly the required check names. The CI itself is unchanged.
- `do_not_enforce_on_create` exists so that creating `develop` is not blocked by checks that have not run yet. This will be confirmed at the first push.
- **`main` preserved:** `e29cc2135a59f1697c08431c719e08c408985462` locally, on `origin` and on the remote. It is the only remote branch.

## Isolation gate

| Criterion | Result |
|---|---|
| Vercel automatic deployments and previews disabled, effective configuration verified | PASS |
| Railway automatic deployments disabled, with evidence | PASS (`enabled:false`, no triggers) |
| Rulesets active, effective rules verified (`rules/branches/main`, `rules/branches/develop`) | PASS |
| `main` preserved at `e29cc21` | PASS |
| No new deployment (Vercel `dpl_AaPx…`; GitHub `4823025100` / `4823016639`; Railway newest `46ed7bdf…`) | PASS |
| Production DB untouched, no cost, no deploy, no push | PASS |

## Reference IDs for post-push comparison

- Vercel latest deployment: `dpl_AaPxsvuSX7nRVGpto6B4yV5aoCge`
- GitHub deployments: `4823025100` (Vercel), `4823016639` (Railway)
- Railway newest deployment: `46ed7bdf-8762-41a0-9dce-6b0c62b5d124`

## Reversal procedure (Sprint 09, only with Owner authorization)

1. **Vercel:** `vercel api /v9/projects/prj_DYIidsuhwlyxkye0qsOLZoCSWF5O -X PATCH --input <file containing {"gitProviderOptions":{"createDeployments":"enabled"}}> --scope devricardo90s-projects`. Then GET to confirm.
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

## Not done (by design)

- No push, merge, deploy, DB change or GOV-04 work.
- `docs/FONTE-DA-VERDADE.md` was not changed. DEC-BIO-007 and DEC-BIO-009 still say "configuração PENDENTE"; they get updated in GOV-02, and this report is the evidence.

## Next authorization needed

Push approval:
1. create `develop` on the remote from `e29cc21`;
2. push `gov/gov-01-source-of-truth` and open a PR into `develop`;
3. after CI is green and the Owner approves the merge, GOV-01 reaches Remote DONE.

GOV-03 follows the same path after its commit is approved. After the first push, re-run the reference ID comparison above.
