# DONE_REPORT_TEMPLATE.md

> Subordinado a `docs/FONTE-DA-VERDADE.md` (§8.3, item 8; §9.1; §16). O relatorio fica em `docs/ops/done/<ID>.done.md`, reflete o estado real e nunca declara REMOTE DONE antes da validacao remota.

```markdown
# <ID> - <nome>

**Date:** <AAAA-MM-DD> | **Status:** <REVIEW_READY | LOCAL DONE - PUSH APPROVAL PENDING | REMOTE DONE | BLOCKED>

| Field | Value |
|---|---|
| Sprint | <NN - nome> |
| Jira | <CHAVE BIO> |
| Branch | `<tipo>/<CHAVE>-<slug>`, criada a partir de `develop` em `<SHA>` |
| Commit | `<SHA>` (ou "pendente") |
| PR / merge | `#<n>` / `<SHA do merge>` (ou "pendente") |
| Remote validation | CI pos-merge `<run id>`; deploys novos: nenhum / <lista> (ou "pendente") |

## Owner authorizations
- <data>: <gate> — <citacao curta da autorizacao>

## What was done
- ...

## Files
Created:
- ...

Modified:
- ...

## Validations
| Check | Result |
|---|---|
| Allowed files only | |
| `git diff --check` | |
| `pnpm --filter @bio-loop/api prisma:generate` | exit <n> |
| `pnpm lint` / `pnpm typecheck` / `pnpm test` | exit <n> |
| E2E (quando o fluxo e afetado) | |
| Screenshots 3 larguras (tarefas de interface) | |

## Divergences and risks
- ...

## Gates
| Gate | State |
|---|---|
| Start | |
| REVIEW | |
| Commit | |
| Push / PR | |
| Merge | |
| Remote validation / Jira `Concluído` | |

## Next
- <proximo gate ou tarefa; nada inicia sem autorizacao do Owner>
```
