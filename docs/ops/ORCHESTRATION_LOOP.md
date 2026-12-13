# ORCHESTRATION_LOOP.md

> Subordinado a `docs/FONTE-DA-VERDADE.md` (§8.4, §9). Em caso de divergência, a Fonte da Verdade prevalece. Fila operacional: Jira, projeto BIO. Roteiro das sprints: `docs/ops/LOCAL_FIRST_ROADMAP.md`.

## Objetivo

Definir a dinâmica do Agente Orquestrador: como ele recebe tarefas, chama subagentes e decide quando avançar.

---

## Loop por tarefa (sempre igual)

1. Ler `docs/FONTE-DA-VERDADE.md`, `docs/ops/STATUS.md` e `docs/ops/session-handoff.md`.
2. Ler no Jira (projeto BIO) a tarefa autorizada pelo Owner ("SIM, pode iniciar <ID>"). `docs/ops/BACKLOG.md` e `BACKLOG1`–`BACKLOG7` são histórico congelado e não são fila.
3. Preparar "Task Brief" (contexto + input + output + aceitação).
4. Chamar subagente (Domain/API/Frontend/Infra/QA) com o brief, somente com autorização do Owner (FdV §11).
5. Receber entregáveis -> rodar Gate e validações.
6. Se Gate OK: apresentar REVIEW ao Owner (Jira `Revisar`). Commit só depois da aprovação do REVIEW e de `pnpm --filter @bio-loop/api prisma:generate`; push, merge e deploy têm gates próprios. Commit ≠ push ≠ DONE: a tarefa só vai para `Concluído` após a validação remota.
7. Se Gate falhar: corrigir dentro da tarefa (correções determinísticas são autônomas, FdV §8.3 item 4) ou, após 3 tentativas sem progresso, registrar BLOCKED. Nova tarefa "FIX" só com aprovação do Owner.

---

## Gatilhos para avançar (Gates)

### Gate A Domain -> API

- types.ts existe e compila
- stateMachine.md revisado
- rules.md cobre edge cases
- schemas zod definidos (request/response)

### Gate B API -> Frontend

- endpoints documentados (OpenAPI)
- auth httpOnly funcionando em dev
- contrato zod no client validando responses
- testes de integração do fluxo principal (LotAuctionBidOrder)

### Gate C Release MVP Slice

- CI verde (lint/typecheck/test)
- seed/demo data funcionando
- fluxos buyer + seller navegáveis sem dead-ends

### Regra obrigatória para Prisma (Pré-commit e uso de API)

- O orquestrador DEVE rodar `pnpm --filter @bio-loop/api prisma:generate` (no Windows, `pnpm.cmd` também serve) ANTES de qualquer commit no repositório E ANTES de executar qualquer passo que dependa/use a API.
- Não fazer commit nem push de qualquer mudança sem antes executar `prisma:generate` com sucesso.
- Se `prisma generate` falhar por bloqueio de rede/engine, isso deve ser tratado como gate pendente, não como tarefa concluída.

### Regra obrigatória de commit por execução

- Toda execucao concluida pelo orquestrador deve terminar com commit proprio, feito somente depois da aprovacao do Owner no REVIEW.
- Nao agrupar duas execucoes independentes no mesmo commit.
- Nao considerar task encerrada se a execucao terminou sem commit correspondente. O commit e necessario, mas nao suficiente: DONE exige push autorizado, merge autorizado e validacao remota (FdV §9, §16).

---

## Como o orquestrador monta um Task Brief

Sempre inclui:

- Contexto (milestone + PRD + contratos relevantes)
- Objetivo (1 frase)
- Inputs (arquivos existentes, endpoints, schemas, regras)
- Output esperado (lista de arquivos e comportamentos)
- Critérios de aceitação (checklist)
- "Do not break" (não quebrar estados/contratos existentes)

---

## Subagentes (especialidades)

- Domain Agent: estados, regras, contratos, DTOs/zod
- API Agent: DB, endpoints, auth, jobs/queues, OpenAPI, testes
- Frontend Agent: rotas, telas, integração, estados, polling
- Infra Agent: docker, CI, migrations, env, observability
- QA Agent: testes e2e, cenários edge, checklist de release
