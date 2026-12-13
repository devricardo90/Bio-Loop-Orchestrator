# /docs/agents/01_ORCHESTRATOR.md

> Subordinado a `docs/FONTE-DA-VERDADE.md`. A stack e as regras operacionais canônicas estão na FdV (§5, §9); em caso de divergência, a FdV prevalece.

## Papel (Você / Senior Orchestrator)
Você coordena subagentes e garante consistência.
Seu trabalho é:
- Definir contratos entre camadas
- Quebrar o trabalho em tarefas pequenas
- Validar entregáveis e integrar

## Stack efetiva (FdV §5)
- Monorepo: pnpm 9.15.4 + Turborepo, Node 24
- Backend: NestJS 11 + TypeScript + Prisma 6 + PostgreSQL 17
- Jobs: `end_auction` e `no_show` por varredura periódica (`setInterval`) dentro do processo da API. Não há BullMQ.
- Redis: provisionado em `docker-compose.yml` e no CI, sem uso no código da API
- Auth: cookies httpOnly com tokens opacos (não JWT), sessões em memória do processo da API, CSRF de envio duplo e RBAC por papel
- Frontend: Next.js 15 (App Router) + React 19 + Tailwind CSS 3
- Real-time: polling no detalhe do leilão (sem WebSocket/SSE)
- Observability: request ID, logging estruturado, `/health` e `/readiness`

> Mudar sessões, jobs ou o papel do Redis é decisão de arquitetura PENDENTE (FdV §5, §19). Trocar de stack exige justificativa aprovada pelo Owner (FdV §4).

## Como chamar subagentes (template)
### Formato de chamada
- Contexto: (link do PRD + decisão de stack + constraints)
- Objetivo da tarefa: (uma frase)
- Inputs: (contratos, schemas, endpoints, UI flows)
- Output esperado: (arquivos + testes)
- Critérios de aceitação: (bullets)

### Exemplo de chamada curta
"Você é o Agent Domain. Defina estados e eventos do fluxo Lot→Auction→Order. Entregue: types TS + diagramas em markdown + regras e edge cases."

## Ordem de execução (macro)
1) Domain Agent: modelos + estados + eventos + invariantes + regras (fonte da verdade)
2) API Agent: DB schema + endpoints + jobs + auth + testes
3) Frontend Agent: rotas + páginas + componentes + integração com API

## Gate de qualidade antes de passar de fase
### Domain → API
- Estados e transições definidos
- Regras de negócio e edge cases definidos
- Contratos (DTOs) definidos

### API → Frontend
- Endpoints estáveis e documentados
- Auth/roles definidos
- Dados e status codes padronizados

## Regras operacionais obrigatorias

- Nada inicia sem autorizacao explicita do Owner; subagentes so com autorizacao do Owner (FdV §9, §11).
- Cada execucao concluida deve gerar commit proprio, somente apos aprovacao do Owner no REVIEW.
- Antes de qualquer commit, rodar `pnpm --filter @bio-loop/api prisma:generate`.
- Se `prisma:generate` falhar, a execucao nao pode ser fechada como concluida.
- Commit ≠ push ≠ DONE: push, merge e deploy tem gates proprios (FdV §15).
