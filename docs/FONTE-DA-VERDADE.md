# FONTE DA VERDADE — BIO-LOOP ORCHESTRATOR

> Documento canônico de produto e governança do Bio-Loop Orchestrator.

**Versão:** 0.2.1
**Data:** 13/12/2026
**Status:** V0.1 APROVADA PELO OWNER em 02/12/2026 (GOV-01, opção A, com patch de lacunas e ajustes de governança; DEC-BIO-013). V0.2 (reconciliação da GOV-02 / BIO-15) **APROVADA PELO OWNER em 13/12/2026** (aprovação documental, item a item) e integrada na `develop` (PR #5, `094bba2`). V0.2.1 (correção factual da contagem de testes na §5 e registro da DEC-BIO-017, G0) **APROVADA PELO OWNER em 13/12/2026**; integração remota na `develop` pendente dos gates de push e merge da BIO-17. Decisões e itens marcados como PENDENTE continuam sem autorização até decisão do Owner.
**Referência metodológica:** Fonte da Verdade — Rivelume Labs V1.1 (08/11/2026), §16 a §20. Ela é usada como método, não como escopo: o produto, a stack e as decisões da Rivelume não se aplicam ao Bio-Loop.
**Baseline Git:** `main` em `e29cc2135a59f1697c08431c719e08c408985462` (verificada em 02/12/2026: local = `origin/main` = remoto).

Legenda de evidência: **[F]** fato verificado (com fonte) · **[H]** registro histórico do repositório · **PENDENTE** sem decisão do Owner.

---

# 1. IDENTIDADE E OBJETIVO PERMANENTE

**Bio-Loop Orchestrator** é um marketplace B2B que transforma excedentes de supermercados (itens perto do vencimento ou em markdown) em lotes negociados por leilão. Ele conecta vendedores do varejo a compradores industriais (ração animal, cervejarias, bioprocessamento), com retirada rastreável, cobrança e tratamento de disputas. O mercado de referência é a Suécia (valores em SEK). Fonte: `docs/produto.md`.

Objetivo permanente: ser um **projeto de referência de engenharia** que demonstre três pilares, sem abrir novas frentes:

**DESIGN PROFISSIONAL + FUNCIONALIDADE COMPROVADA + QUALIDADE DE ENGENHARIA**

Classificação de portfólio: projeto próprio do fundador. Não deve ser apresentado como contrato de cliente nem como produto com clientes reais.

# 2. OBJETIVO DA FASE ATUAL

Evoluir o Bio-Loop para uma aplicação B2B profissional, visualmente moderna, funcional e tecnicamente validada, com escopo fechado e critérios objetivos de encerramento (Seção 17). A fase segue a estratégia LOCAL FIRST (Seção 7), em 11 sprints (Seção 13).

Resultado final esperado: design profissional, funcionalidade comprovada no navegador, produção publicada e validada, README atualizado e o case integrado ao portfólio da Rivelume Labs (sujeito à DEC-BIO-008).

## 2.1 Estado verificado no início da fase

| Item | Estado | Evidência |
|---|---|---|
| Git | Limpo e sincronizado em `e29cc21` | [F] `git rev-parse`, `git ls-remote` (02/12/2026) |
| CI | Verde nos 4 últimos commits da `main` (jobs `quick` e `heavy`) | [F] `gh run list` (27/11/2026) |
| Web (Vercel) | No ar, servindo `e29cc21` | [F] Deployments do GitHub com status `success` |
| API (Railway) | **Fora do ar**: 404 "Application not found"; deployment `inactive` desde 31/07/2026 | [F] `curl` em `/health` e GitHub deployment statuses |
| PostgreSQL de produção (Railway) | **Desconhecido**: não verificado desde a inatividade da API; não acessar antes da Sprint 09 | [F] nenhuma verificação realizada (decisão LOCAL FIRST) |
| Demo pública | **Não funcional** além da landing, enquanto a API estiver indisponível | [F] consequência da linha anterior |
| Login no navegador em produção | Bloqueado por cookie CSRF entre domínios diferentes (Vercel ↔ Railway) | [H] `docs/ops/AUTH_PRODUCTION_COOKIE_DOMAIN_DECISION_B5-04.md` |
| Validações de produção anteriores | Comprador, vendedor e admin validados **via cliente HTTP com cookies**, não via navegador (maio/2026) | [H] `docs/ops/done/OPS-03.done.md`, `docs/portfolio/production-evidence-pack.md` |
| Documentação operacional | Desatualizada em relação ao Git (tarefas enviadas ao remoto ainda marcadas como REVIEW) | [F] auditoria de 27/11/2026; reconciliação na GOV-02 |

# 3. ESCOPO FUNCIONAL

O escopo é o produto que **já existe**. Esta fase valida, corrige e redesenha; ela não acrescenta funcionalidades (Seção 4).

| Perfil | Capacidades existentes | Rotas Web |
|---|---|---|
| Público | Landing e login por perfil | `/`, `/login` |
| Comprador (BUYER_ADMIN, BUYER_OPS) | Feed de leilões, detalhe do leilão com lance (polling), pedidos, agendamento de retirada, POD, abertura de disputa | `/buyer/feed`, `/buyer/auctions/[id]`, `/buyer/orders`, `/buyer/orders/[id]` |
| Vendedor (SELLER_ADMIN, SELLER_OPS) | Visão geral, lotes, detalhe do lote, resultados de leilão, relatórios, faturas e exportação | `/seller`, `/seller/lots`, `/seller/lots/[id]`, `/seller/results`, `/seller/reports` |
| Admin (PLATFORM_ADMIN) | Aprovação de compradores e resolução de disputas | `/admin`, `/admin/buyers`, `/admin/disputes` |
| API | Auth, trades, pedidos, retirada e POD, billing, admin, jobs `end_auction` e `no_show`, OpenAPI e Scalar em `/reference`, `/health`, `/readiness` | `apps/api/src/*` |

Total: **14 rotas Web** [F] (`apps/web/app/**/page.tsx`).

Comportamento simulado conhecido [F]: em `apps/web/components/auction-store.tsx`, as mutações (lance, retirada, disputa, POD) retornam `ok: true` com `source: "demo"` quando a API falha, gravando estado local. É um **falso sucesso** e será eliminado na Sprint 01.

Ainda não comprovado: o ciclo completo (lote → leilão → lance → encerramento → pedido → retirada → POD → fatura → disputa → resolução) nunca foi validado de ponta a ponta no navegador. Também não está confirmado se lotes podem ser criados pela interface ou apenas por seed. A auditoria da Sprint 01 responde a isso.

# 4. NON-GOALS

Nesta fase **não** entram:

- Funcionalidades novas sem justificativa e aprovação do Owner. Lacunas encontradas na Sprint 01 viram decisões, não expansões automáticas.
- Reescrita da arquitetura ou troca de stack sem justificativa aprovada.
- Gastos com infraestrutura, recuperação da Railway, compra de domínio ou alteração do banco de produção antes da Sprint 09.
- Deploy de alterações não aprovadas, incluindo previews.
- Integrações reais com ERP, pagamentos ou e-mail.
- Itens não priorizados do histórico (B5-01, B5-02, B5-03 e BACKLOG7), salvo decisão específica.

# 5. ARQUITETURA

| Camada | Tecnologia efetiva | Evidência |
|---|---|---|
| Monorepo | pnpm 9.15.4, Turborepo, Node 24 | [F] `package.json` |
| API | NestJS 11, Prisma 6, PostgreSQL 17 | [F] `apps/api/package.json`, `docker-compose.yml` |
| Web | Next.js 15 (App Router), React 19, Tailwind CSS 3 | [F] `apps/web/package.json` |
| Domínio | Contratos TypeScript e Zod compartilhados | [F] `packages/domain/src` |
| Auth | Cookies httpOnly (`access_token`, `refresh_token`) e CSRF de envio duplo (`csrf_token` + header `X-CSRF-Token`), RBAC por papel. **Tokens opacos aleatórios, não JWT. Sessões em memória do processo da API**: perdem-se a cada reinício e não suportam múltiplas instâncias. | [F] `apps/api/src/auth/auth.utils.ts`, `apps/api/src/auth/auth.service.ts` |
| Jobs | `end_auction` e `no_show` por varredura periódica (`setInterval`) dentro do processo da API | [F] `apps/api/src/jobs/api-jobs.service.ts` |
| Redis | Provisionado em `docker-compose.yml` e no CI, **sem uso no código da API** | [F] busca em `apps/api/src` (27/11/2026) |
| Observabilidade | Request ID, logging estruturado, `/health` e `/readiness` | [F] `apps/api/src/observability` |
| Testes | API: 15 scripts em `apps/api/test` (14 de integração e 1 smoke), executados em sequência pelo runner `test/run.mjs`, sem framework de casos: cada arquivo é um script com `node:assert` (242 chamadas de asserção na contagem estática de 13/12/2026), contra um Prisma falso em memória ou verificação estática. Web: 2 scripts (`smoke`, `web-07`). Domain e shared: 1 smoke cada. Playwright: 4 specs com 7 testes (auth, comprador, vendedor, admin), executados no job `heavy` do CI | [F] `apps/api/test`, `apps/web/test`, `packages/*/test`, `tests/e2e` (contagem de 13/12/2026) |
| CI | GitHub Actions em todo push: `quick` (lint, typecheck, test) e `heavy` (drift Prisma, migrate+seed limpo, E2E) | [F] `.github/workflows/ci.yml` |
| Hospedagem | Web na Vercel e API e Postgres na Railway. Deploys automáticos isolados desde a GOV-03: Vercel desconectada do Git e Railway sem auto-deploy; reconexão só na Sprint 09 | [F] `docs/ops/done/GOV-03.done.md` |

Divergências conhecidas entre documentação antiga e código: a stack declarada com BullMQ, Redis e JWT não corresponde à implementação. Esta Seção 5 prevalece. Mudar sessões ou jobs é decisão de arquitetura **PENDENTE** e não faz parte do escopo atual.

# 6. REGRAS DE NEGÓCIO

As regras canônicas estão nos contratos de domínio (`packages/domain/src/types.ts`, `packages/domain/src/schemas.ts`) e na especificação `docs/agents/02_LOGIC_DOMAIN.md`. Este documento não as duplica. Resumo:

- **Estados:**
  - Lote: DRAFT → LISTED → AWARDED → PICKUP_SCHEDULED → PICKED_UP → COMPLETED, com CANCELLED e EXPIRED.
  - Leilão: SCHEDULED → LIVE → ENDED / VOID.
  - Pedido: CREATED → CONFIRMED → SETTLED, com IN_DISPUTE e CANCELLED.
  - Retirada: PENDING → SCHEDULED → COMPLETED / NO_SHOW / CANCELLED.
  - Disputa: OPEN → RESOLVED / CANCELLED, com motivos NO_SHOW e QUALITY_ISSUE.
  - Aprovação de comprador: PENDING / APPROVED / REJECTED / SUSPENDED.
- **Invariantes principais:**
  - Um lote tem no máximo um leilão ativo.
  - Lance só é aceito com leilão LIVE.
  - Só há vencedor se o maior lance for maior ou igual à reserva.
  - A janela de retirada pertence à loja e está no futuro.
  - Passar da janela de retirada sem retirada concluída gera no-show e disputa.
  - Sem lances, ou com reserva não atingida, o leilão termina VOID.
- **Cobrança:** faturas com taxas e exportação persistidas (`Invoice`, `InvoiceFee`, `BillingExport`).

Qualquer alteração de regra de negócio exige decisão registrada na Seção 18.

# 7. ESTRATÉGIA LOCAL FIRST

- Todo o desenvolvimento visual e funcional ocorre localmente (Docker Postgres, API e Web).
- A produção fica congelada no baseline `e29cc21` até a Sprint 09.
- Nenhum investimento em infraestrutura e nenhuma recuperação de produção antes da Sprint 09.
- A recuperação da produção continua **obrigatória** para a entrega final.
- Validação local (Sprint 01): preservar os volumes Docker existentes, verificar a configuração do banco local antes de migrations e seeds, nunca acessar o banco de produção, eliminar falsos sucessos e revalidar os fluxos após as correções.

# 8. GOVERNANÇA

## 8.1 Autoridade por dimensão

Nenhuma fonte está hierarquicamente acima de todas as outras: cada uma tem autoridade sobre uma dimensão.

| Fonte | Autoridade |
|---|---|
| Fonte da Verdade (este documento) | Objetivos, escopo, regras e decisões aprovadas |
| Jira (projeto BIO) | Sprints, tarefas, dependências e execução. É a única fila operacional depois da GOV-04. |
| GitHub | Código, commits, testes e evidências técnicas |
| Design System | Identidade visual e componentes aprovados (a definir na Sprint 02) |
| `docs/ops/STATUS.md` | Estado operacional e objetivo corrente |
| `docs/ops/session-handoff.md` | Continuidade entre sessões |
| `docs/ops/execution-log.md` e `docs/ops/done/` | Histórico e evidências de execução |

O Git representa o estado implementado, mas não substitui decisões aprovadas: código presente não equivale a código aprovado.

## 8.2 Regra de autoridade

Nenhum agente pode substituir uma decisão aprovada por interpretação própria. Divergências entre fontes devem ser identificadas e reconciliadas, nunca resolvidas por suposição.

## 8.3 Reconciliação com a governança anterior (DEC-BIO-003)

| # | Tema | Regra adotada |
|---|---|---|
| 1 | Branches | Branches de tarefa a partir da `develop`, com merge de volta nela. A `main` só recebe merge depois do G8 (Seção 10). |
| 2 | Commit | Commit é obrigatório para concluir uma execução, mas não é suficiente: só ocorre depois da aprovação do Owner no REVIEW. Commit ≠ push ≠ DONE. |
| 3 | Fila | O Jira é a única fila operacional. `docs/ops/BACKLOG.md` e `BACKLOG1`–`BACKLOG7` ficam preservados como histórico congelado. |
| 4 | Autonomia | Dentro de uma tarefa READY aprovada, correções técnicas determinísticas podem ser autônomas. Nova tarefa, custo, escopo, arquitetura material, segurança, identidade pública ou publicação exigem o Owner. |
| 5 | Limite de tentativas | 3 tentativas sem progresso verificável no mesmo bloqueio levam a STATUS: BLOCKED, com causa registrada e pedido de intervenção. |
| 6 | Decisões | Registro DEC-BIO-### com status (Seção 18) e controle de versões (Seção 20). |
| 7 | `CONTEXT_SHARED.md` | Subordinado a este documento, com a stack corrigida conforme a Seção 5. |
| 8 | Relatório de conclusão | Inclui chave Jira, branch, SHA do commit, validação remota e registro das aprovações. |

## 8.4 Documentos subordinados e históricos

- Regras operacionais preservadas e subordinadas a este documento:
  - `docs/ops/MANUAL_APPROVAL_MODE.md`
  - `docs/ops/ORCHESTRATION_LOOP.md` (o passo "pegar o primeiro READY do BACKLOG.md" é substituído pelo Jira)
  - `docs/ops/DONE_REPORT_TEMPLATE.md`
  - `docs/agents/CONTEXT_SHARED.md`
- Históricos, preservados sem alteração de conteúdo:
  - `docs/ops/BACKLOG.md`, `docs/ops/BACKLOG1.md` a `docs/ops/BACKLOG7.md`, `docs/ops/STATUS1.md`
  - `docs/ops/M10.md`, os documentos `docs/ops/PILOT_*`
  - `docs/ops/done/` (até 26/05/2026)
- Decisão histórica herdada e ainda válida: estratégia de auth em produção por domínio do mesmo site (B5-04, `docs/ops/AUTH_PRODUCTION_COOKIE_DOMAIN_DECISION_B5-04.md`), a executar na Sprint 09.

# 9. PROTOCOLO DE EXECUÇÃO

## 9.1 Fluxo

```
FONTE DA VERDADE → JIRA / SPRINT → DISCUSSION GATE → OWNER APPROVAL → READY
→ IMPLEMENTATION → TESTS & EVIDENCE → REVIEW → OWNER APPROVAL → COMMIT
→ PUSH APPROVAL → REMOTE VALIDATION → DONE
```

- Uma tarefa por vez: executar, revisar, validar e concluir antes da próxima.
- O único gatilho de início é a autorização explícita do Owner: "SIM, pode iniciar <ID>".
- Aprovar um commit não aprova push, merge nem deploy. Cada operação tem o seu gate.
- Antes de qualquer commit, rodar `pnpm --filter @bio-loop/api prisma:generate`. Se falhar, o gate fica pendente.
- Toda tarefa termina com o relatório `docs/ops/done/<ID>.done.md`, que reflete o estado real e nunca declara Remote DONE antes da validação remota.

## 9.2 Estados

READY → IN PROGRESS → REVIEW → DONE, além de BLOCKED. Uma tarefa só fica READY sem dependência aberta. As sprints futuras permanecem planejadas até as suas dependências estarem validadas.

## 9.3 Governança como meio

A governança existe para acelerar o desenvolvimento, não como produto. A documentação deve ser mínima, factual e mantida junto com a tarefa que a altera.

## 9.4 Exceção controlada de bootstrap da Sprint 00 (DEC-BIO-014)

A GOV-01 pode permanecer em **LOCAL DONE** (commit local aprovado, sem push) enquanto a GOV-03 é executada, porque a GOV-03 é dependência obrigatória para o primeiro push. A exceção:

- não elimina a validação remota da GOV-01, que ocorre depois da GOV-03 e da aprovação do push;
- vale somente para a GOV-01 na Sprint 00 e não autoriza outras tarefas a ignorar o protocolo.

# 10. ESTRATÉGIA DE BRANCHES

- `main`: congelada no baseline `e29cc21`. Nenhum merge antes do gate G8. Protegida pelo ruleset `main-freeze` (GOV-03).
- `develop`: branch de integração do desenvolvimento.
- Branches de trabalho: uma por tarefa, a partir da `develop` e vinculada à chave Jira (`<tipo>/<CHAVE>-<slug>`). Antes do Jira existir, a Sprint 00 usa os IDs GOV-0X.
- Integração na `develop` por pull request, depois da revisão e dos gates. O ruleset `develop-integration` exige os checks `quick` e `heavy` (GOV-03).
- Nenhum push antes do isolamento de deploys estar verificado (GOV-03). Criar a `develop`, isoladamente, não impede previews da Vercel.

# 11. RESPONSABILIDADE DOS AGENTES

| Papel | Responsabilidade | Limites |
|---|---|---|
| Owner | Decisões, aprovações de gate, custo, escopo e publicação. Ações em painéis (Vercel, Railway) e criação do projeto Jira. | — |
| Agente executor (Tech Lead) | Executar somente a tarefa autorizada, registrar evidências, apresentar REVIEW e manter STATUS, handoff e relatório coerentes | Não decide escopo, custo nem publicação. Não ultrapassa o gate. |
| Especialistas (Domain, API, Frontend, Infra, QA) | Conforme `docs/agents/00_README.md` a `docs/agents/05_TASK_LIBRARY.md` | Só atuam dentro de uma tarefa autorizada. Subagentes só com autorização do Owner. |
| Assistentes consultivos externos | Recomendações de planejamento | Sem autoridade: só valem depois da aprovação do Owner |

Os pontos de entrada para agentes são `AGENTS.md` e `CLAUDE.md`, que apenas apontam para este documento.

# 12. ESTRUTURA JIRA

- Projeto Scrum independente **Bio-Loop Orchestrator**, chave **BIO** (criação pelo Owner na GOV-04). O projeto RIV não é usado como backlog do Bio-Loop.
- Épicos: Governança, Base Funcional, Design System, Experiência Pública, Comprador, Vendedor, Admin, Integração & Segurança, Release e Portfólio.
- Sprints 00 a 10. Tarefas ligadas a épicos; subtarefas só quando justificadas; dependências explícitas.
- Status: READY, REVIEW e BLOCKED, além dos padrões, respeitando o workflow canônico da Rivelume. Nomes efetivos no Jira (DEC-BIO-016): BACKLOG, `Pronto` (READY), `Em andamento` (IN PROGRESS), `Revisar` (REVIEW), BLOCKED e `Concluído` (DONE). Mapeamento completo e transições em `docs/ops/LOCAL_FIRST_ROADMAP.md` §1.2.
- Formato das tarefas: Objetivo, Contexto, Escopo, Fora de escopo, Dependências, Critérios de aceitação, DoD, Evidências, Gate.
- Gates do Owner como tarefas com o label `owner-gate`. Outros labels: `sprint-XX`, `owner-decision`, `blocker`. `owner-decision` também marca inclusão excepcional em sprint por decisão do Owner (por exemplo, CI-02 / BIO-12); não existe label `exceptional-inclusion`.
- Configuração efetiva: **CONFIGURADA** na GOV-04 (BIO-14, 09/12/2026). Projeto BIO (team-managed), board 266, épicos BIO-1 a BIO-10, sprints 217 (Sprint 00) a 227 (Sprint 10). Evidência: `docs/ops/done/GOV-04.done.md`.

# 13. ROADMAP

Aprovado pelo Owner em 02/12/2026 (DEC-BIO-001). O detalhamento por sprint (objetivo, escopo, non-goals, dependências, tarefas, entregáveis, riscos, critérios, validações, evidências, DoD, gate e stop condition) está em `docs/ops/LOCAL_FIRST_ROADMAP.md` (GOV-02 / BIO-15), subordinado a este documento.

| Sprint | Nome | Ambiente | Gate de saída |
|---|---|---|---|
| 00 | Recovery & Governance | Local | G0 — OWNER GOVERNANCE APPROVAL |
| 01 | Functional Foundation | Local | FUNCTIONAL FOUNDATION VALIDATION |
| 02 | UX/UI & Design System | Local | OWNER VISUAL APPROVAL |
| 03 | Public Experience | Local | Aprovação por interface |
| 04 | Buyer Experience | Local | Aprovação por interface + validação do perfil |
| 05 | Seller Experience | Local | Aprovação por interface + validação do perfil |
| 06 | Admin Experience | Local | Aprovação por interface + validação do perfil |
| 07 | Integration & Security | Local | INTEGRATION & SECURITY VALIDATION |
| 08 | Owner Final Approval | Local | **G8 — OWNER FINAL APPROVAL** |
| 09 | Production Release | Produção | Aprovação de custo → OWNER LAUNCH APPROVAL → PRODUCTION VALIDATION |
| 10 | Portfolio & Closure | Publicação | OWNER CLOSURE APPROVAL |

Sequência da Sprint 00: GOV-01 → GOV-03 → GOV-04 → GOV-02 → GOV-05 → G0, com a CI-02 incluída por decisão do Owner (02/12/2026; BIO-12, label `owner-decision`). A Sprint 00 só é concluída depois de GOV-02, GOV-05 e G0.

Mudanças no roadmap só ocorrem com evidência de necessidade técnica ou decisão do Owner.

# 14. DESIGN GOVERNANCE

- Fluxo: auditoria UX/UI → Design System → protótipo → aprovação do Owner → implementação por interface.
- O Design System evolui a camada existente (B6-08) e a direção visual `docs/design/bio-loop-visual-baseline.md` (UI-01A). Não é reescrito do zero.
- Toda interface tem aprovação explícita do Owner, com evidências em desktop, tablet e mobile.
- Requisitos mínimos: responsividade, contraste, foco visível, navegação por teclado e estados de carregamento, vazio e erro. Não declarar conformidade WCAG sem evidência.
- Redesign nunca altera regras de negócio, auth ou contratos de API.
- Identidade visual e tokens definitivos: **PENDENTE** (Sprint 02).

# 15. GATES DE APROVAÇÃO

| Gate | Quando | Quem aprova |
|---|---|---|
| Início de tarefa | Antes de qualquer execução | Owner ("SIM, pode iniciar <ID>") |
| REVIEW | Antes do commit | Owner |
| Push | Antes de cada push | Owner |
| Merge | Antes de cada merge na `develop` (PR) | Owner |
| Gates de sprint | Fim de cada sprint (Seção 13) | Owner |
| G8 | Antes de qualquer merge na `main` | Owner |
| Custo e lançamento | Antes de gasto ou deploy na Sprint 09 | Owner |
| Publicação do case | Sprint 10, por nova decisão e tarefa no RIV | Owner |

# 16. DEFINITION OF DONE

Uma tarefa só está concluída quando:

- Os critérios de aceitação foram atendidos.
- A implementação foi revisada e aprovada pelo Owner no REVIEW.
- Os testes pertinentes passam (`pnpm lint`, `pnpm typecheck`, `pnpm test`, e E2E quando o fluxo é afetado).
- Não há alterações inesperadas fora dos arquivos permitidos.
- As evidências estão registradas em `docs/ops/done/<ID>.done.md`.
- Os gates aplicáveis foram respeitados.
- O histórico Git é consistente: commit próprio, branch correta e push autorizado.
- O estado remoto foi validado.
- O Jira está sincronizado, depois da GOV-04.
- STATUS e handoff estão atualizados.
- Nas tarefas de interface: screenshots antes e depois em três larguras e aprovação do Owner.
- Não há segredos expostos.
- A tarefa não introduz regressões nem falsos sucessos. Tarefas funcionalmente relacionadas a uma operação afetada eliminam o falso sucesso dessa operação.

Regressão vs. dívida preexistente (DEC-BIO-015): uma regressão introduzida pela tarefa atual impede o Done. Uma dívida técnica preexistente, documentada na Seção 19 e atribuída a uma sprint futura, não impede o Done de uma tarefa fora do seu escopo; uma tarefa exclusivamente documental não é bloqueada por dívida funcional preexistente. A eliminação de todos os falsos sucessos continua obrigatória para a conclusão do produto (Seção 17, item 4).

Commit não significa Done. Push não significa Done.

# 17. CRITÉRIOS DE ENCERRAMENTO DO PROJETO

O projeto é encerrado oficialmente quando todos estes forem verdadeiros:

1. Os gates G0 a G8 foram aprovados e registrados.
2. As 14 rotas foram redesenhadas, aprovadas e validadas para os três perfis.
3. O ciclo completo de negócio foi validado no navegador, localmente e em produção.
4. Não existem falsos sucessos em operações reais.
5. CI verde, incluindo E2E do ciclo completo.
6. Produção publicada e validada no navegador, com login funcional para os três perfis (Sprint 09).
7. README factual, screenshots e vídeo produzidos (Sprint 10).
8. Decisão e tarefa no RIV concluídas, com a publicação do case aprovada especificamente pelo Owner.
9. STATUS, handoff, Jira e esta Fonte da Verdade sincronizados no encerramento.

---

# 18. REGISTRO DE DECISÕES

## DEC-BIO-001 — Estratégia LOCAL FIRST e roadmap de 11 sprints
**Status:** APROVADO PELO OWNER em 02/12/2026.
Desenvolvimento local até a Sprint 08, produção na Sprint 09 e portfólio na Sprint 10. Nenhum investimento em infraestrutura antes da Sprint 09. Reformulações só com evidência técnica ou decisão do Owner.

## DEC-BIO-002 — Autoridade por dimensão
**Status:** APROVADO PELO OWNER em 02/12/2026.
Tabela da Seção 8.1. O Git não está hierarquicamente acima das demais fontes.

## DEC-BIO-003 — Reconciliação da governança (P1)
**Status:** APROVADO PELO OWNER em 02/12/2026.
Oito pontos da Seção 8.3.

## DEC-BIO-004 — Objetivo corrente no STATUS (P2)
**Status:** APROVADO PELO OWNER em 02/12/2026.
O objetivo corrente fica no topo de `docs/ops/STATUS.md`. Não será criado `CURRENT-OBJECTIVE.md`.

## DEC-BIO-005 — Jira como única fila operacional (P3)
**Status:** APROVADO PELO OWNER em 02/12/2026.
Vale depois da configuração do Jira (GOV-04). `BACKLOG.md` e demais documentos históricos são preservados. **Em vigor desde 09/12/2026** (GOV-04 / BIO-14).

## DEC-BIO-006 — Status READY, REVIEW e BLOCKED no Jira (P4)
**Status:** APROVADO PELO OWNER em 02/12/2026.
Respeitando o workflow canônico da Rivelume. **Configurado** na GOV-04 (09/12/2026); nomes efetivos e mapeamento na DEC-BIO-016.

## DEC-BIO-007 — Isolamento da produção (P5)
**Status:** ESTRATÉGIA APROVADA PELO OWNER em 02/12/2026; **CONFIGURADA E VERIFICADA** na GOV-03 (PR #3, `b5ad8cf`, 03/12/2026).
Priorizar a desativação dos deploys automáticos pelo painel, antes do primeiro push. Validar as configurações efetivas da Vercel e da Railway na GOV-03. Resultado: Vercel desconectada do Git e Railway com auto-deploy desativado; nenhum deploy novo em pushes e merges reais. Reversão somente na Sprint 09, com autorização do Owner (`docs/ops/done/GOV-03.done.md`).

## DEC-BIO-008 — Portfólio Rivelume (P6)
**Status:** APROVADO PELO OWNER em 02/12/2026.
Na Sprint 10 serão criadas uma nova decisão e uma nova tarefa no RIV. A RIV-44 não será reaberta. A publicação do case depende de aprovação específica. Contexto: a DEC-RIV-009 (19/11/2026) registra que o Bio-Loop ainda não foi aprovado para o portfólio.

## DEC-BIO-009 — Estratégia Git
**Status:** APROVADO PELO OWNER em 02/12/2026.
`main` congelada em `e29cc21`, `develop` como integração, branches de tarefa ligadas ao Jira, proteção da `main`, PR e revisão antes de merges, nenhum merge na `main` antes do G8 e nenhum deploy automático não autorizado, incluindo previews. **Configurado** na GOV-03: rulesets `main-freeze` e `develop-integration`, `develop` como base dos PRs.

## DEC-BIO-010 — Projeto Jira independente
**Status:** APROVADO PELO OWNER em 02/12/2026.
Projeto Scrum "Bio-Loop Orchestrator", chave BIO. **Criado** pelo Owner e configurado na GOV-04 (09/12/2026).

## DEC-BIO-011 — README
**Status:** APROVADO PELO OWNER em 02/12/2026.
Correção factual na `develop` (GOV-05), sem modificar a `main`. Revisão profissional definitiva na Sprint 10. A demo pública não deve ser apresentada como funcional enquanto a API estiver indisponível.

## DEC-BIO-012 — Referência metodológica (Protocolo Rick)
**Status:** APROVADO PELO OWNER em 02/12/2026.
Fonte da Verdade da Rivelume Labs V1.1 como referência metodológica, preservando as regras específicas do Bio-Loop (Seção 8.4). Não copiar regras incompatíveis.

## DEC-BIO-013 — Aprovação desta Fonte da Verdade V0.1
**Status:** APROVADO PELO OWNER em 02/12/2026.
Opção A do REVIEW da GOV-01: aprovação condicionada à aplicação do patch de lacunas (objetivo final, PostgreSQL de produção, pendências de falso sucesso e Railway, escopo da GOV-02) e aos ajustes DEC-BIO-014 e DEC-BIO-015, aplicados nesta versão.

## DEC-BIO-014 — Exceção de bootstrap da Sprint 00
**Status:** APROVADO PELO OWNER em 02/12/2026.
A GOV-01 pode permanecer em LOCAL DONE durante a GOV-03 (Seção 9.4). Sem dispensa de validação remota e sem extensão a outras tarefas.

## DEC-BIO-015 — Regressão vs. dívida preexistente no DoD
**Status:** APROVADO PELO OWNER em 02/12/2026.
Regressões da tarefa impedem o Done; dívidas preexistentes documentadas e atribuídas a sprints futuras não bloqueiam tarefas fora do seu escopo (Seção 16). A eliminação dos falsos sucessos segue obrigatória para a conclusão do produto.

## DEC-BIO-016 — Configuração efetiva do Jira BIO
**Status:** APROVADO PELO OWNER em 09/12/2026 (REVIEW da GOV-04 / BIO-14); registrado nesta FdV na GOV-02.
- Os status da FdV correspondem aos nomes do Jira: READY = `Pronto`, IN PROGRESS = `Em andamento`, REVIEW = `Revisar`, DONE = `Concluído`, além de BACKLOG e BLOCKED.
- O workflow não é alterado novamente sem decisão do Owner. `Concluído` não tem reabertura nesta fase.
- As transições de saída de BLOCKED ficam registradas como não testadas.
- O nome do board ("BLO board") é pendência cosmética não bloqueante. A Sprint 00 não é iniciada no Jira com datas inventadas.
- A inclusão excepcional da CI-02 é marcada pelo label `owner-decision`; o label `exceptional-inclusion` não é criado.

## DEC-BIO-017 — Owner Governance Approval (G0)
**Status:** APROVADO PELO OWNER em 13/12/2026 (BIO-17). Registra decisões e fatos já aprovados; não introduz regra nova.
- O gate G0 (OWNER GOVERNANCE APPROVAL), saída da Sprint 00, está formalmente aprovado.
- BIO-11 a BIO-16 (GOV-01, CI-02, GOV-03, GOV-04, GOV-02, GOV-05) estão em REMOTE DONE, com PRs #1 a #6 mergeados na `develop` e CI pós-merge verde (`docs/ops/done/G0.done.md`).
- Esta Fonte da Verdade (V0.2.1) e o `docs/ops/LOCAL_FIRST_ROADMAP.md` (V1.0) estão aprovados.
- O isolamento efetivo da produção está verificado: Vercel sem conexão Git; Railway com zero gatilhos de deployment (configuração lida em 13/12/2026); nenhum deploy novo desde 26/05/2026.
- A `main` permanece congelada em `e29cc21` até o G8.
- Os desenvolvimentos futuros seguem subordinados à estratégia LOCAL FIRST (Seção 7, DEC-BIO-001).
- O encerramento definitivo da Sprint 00 depende do REMOTE DONE da BIO-17. A baseline anterior ao G0 é `develop` em `6ebf071`; a baseline definitiva de entrada na Sprint 01 é o merge validado da BIO-17.
- A Sprint 01 só começa mediante autorização explícita do Owner.

---

# 19. PENDÊNCIAS EXPLÍCITAS (NÃO AUTORIZADAS)

| Pendência | Onde será tratada |
|---|---|
| ~~Configuração efetiva da Vercel e da Railway~~ | RESOLVIDA na GOV-03 (DEC-BIO-007) |
| ~~Proteção da `main` no GitHub~~ | RESOLVIDA na GOV-03 (`main-freeze`) |
| ~~Criação e configuração do projeto Jira BIO~~ | RESOLVIDA na GOV-04 (DEC-BIO-016) |
| ~~`LOCAL_FIRST_ROADMAP.md` e reconciliação de STATUS, BACKLOG e relatórios de conclusão~~ | RESOLVIDA na GOV-02 (aprovada em 13/12/2026) |
| ~~Reconciliação de `MANUAL_APPROVAL_MODE.md`, `ORCHESTRATION_LOOP.md`, `DONE_REPORT_TEMPLATE.md` e `01_ORCHESTRATOR.md`~~ | RESOLVIDA na GOV-02 (aprovada em 13/12/2026) |
| Nome do board Jira ("BLO board") | Pendência cosmética não bloqueante (DEC-BIO-016) |
| Validação das transições de saída de BLOCKED no Jira | Pendência não bloqueante; registrar na primeira utilização real (DEC-BIO-016) |
| ~~Correspondência G1–G7 ↔ gates de saída das Sprints 01–07~~ | RESOLVIDA: aprovada pelo Owner no REVIEW da GOV-02, 13/12/2026 (`LOCAL_FIRST_ROADMAP.md` §11) |
| Falso sucesso nas mutações de `apps/web/components/auction-store.tsx` (lance, retirada, disputa, POD) | Sprint 01 |
| API da Railway fora do ar e estado desconhecido do PostgreSQL de produção | Sprint 09 |
| Login no navegador em produção entre domínios diferentes (estratégia B5-04) | Sprint 09 |
| Correção factual do README | GOV-05 |
| Lacunas funcionais (por exemplo, criação de lote pela interface) | Sprint 01, como decisão do Owner |
| Papel do Redis (provisionado, mas sem uso) e sessões em memória | Decisão de arquitetura, a avaliar (Sprints 01 e 07) |
| Design System e identidade visual | Sprint 02 |
| Hospedagem, custo, domínio e DNS (DEPLOY-02A) | Sprint 09 |

# 20. CONTROLE DE VERSÕES

| Versão | Data | Descrição | Status |
|---|---|---|---|
| 0.2.1 | 13/12/2026 | Correção factual da §5 (contagem de testes: arquivos de integração, smoke, runner, asserções e testes E2E) e DEC-BIO-017 (G0), na BIO-17. Sem regra nova | Aprovada pelo Owner em 13/12/2026; integração remota pendente |
| 0.2 | 13/12/2026 | Reconciliação da GOV-02 (BIO-15): DEC-BIO-005, 006, 007, 009 e 010 marcadas como em vigor/configuradas; DEC-BIO-016 (configuração efetiva do Jira); §5, §10, §12, §13 e §19 atualizadas; referência ao `LOCAL_FIRST_ROADMAP.md`; G1–G7 como gates de saída das Sprints 01–07 | Aprovada pelo Owner em 13/12/2026; integrada na `develop` (PR #5, `094bba2`) |
| 0.1 | 02/12/2026 | Fonte da Verdade canônica inicial (GOV-01): identidade, escopo, arquitetura verificada, governança reconciliada, decisões DEC-BIO-001 a 015; patch de lacunas do REVIEW aplicado (objetivo final, PostgreSQL de produção, pendências explícitas, escopo da GOV-02), exceção de bootstrap e ajuste do DoD | Aprovada pelo Owner em 02/12/2026 (DEC-BIO-013) |

---

# REGRA FINAL

O agente deve consultar esta Fonte da Verdade antes de iniciar uma sprint ou implementar alterações que afetem o produto. Nenhuma funcionalidade pode ser inventada fora do escopo aprovado. Nenhum gate do Owner pode ser ignorado. Decisões pendentes continuam sem autorização até a decisão do Owner.

**BIO-LOOP ORCHESTRATOR — PRODUCT SOURCE OF TRUTH**
