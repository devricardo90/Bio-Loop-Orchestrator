# LOCAL FIRST ROADMAP — BIO-LOOP ORCHESTRATOR

> Guia canônico de execução das 11 sprints aprovadas (DEC-BIO-001), da Sprint 00 até o encerramento do projeto.

**Versão:** 1.0 (GOV-02 / BIO-15) | **Data:** 13/12/2026 | **Status:** APROVADO PELO OWNER em 13/12/2026; integrado na `develop` pela GOV-02 (PR #5, `094bba2`). Aprovação reafirmada no G0 (DEC-BIO-017).
**Subordinado a:** `docs/FONTE-DA-VERDADE.md` (FdV). Em caso de divergência, a FdV prevalece e a divergência é reportada (FdV §8.2).
**Execução operacional:** Jira, projeto BIO, board 266. Este documento define *como* cada sprint é conduzida; o Jira registra *o que* está em execução.

---

## 0. Como usar este documento

1. Antes de iniciar uma sprint, o agente lê a seção da sprint aqui e a FdV. Não há nova rodada de planejamento geral: o planejamento de cada sprint limita-se a transformar as **tarefas previstas** em tarefas Jira e a submetê-las ao Owner.
2. **Tarefas aprovadas** já existem no Jira e foram autorizadas pelo Owner. **Tarefas previstas** derivam da FdV, mas ainda não existem no Jira nem estão aprovadas. **Tarefas dependentes de auditoria** só podem ser definidas depois da auditoria indicada; não são inventadas antes dela.
3. Este roadmap não contém datas nem estimativas. Datas de sprint só são definidas pelo Owner ao iniciar a sprint no Jira.
4. Nenhuma funcionalidade nova entra por este documento (FdV §4). Lacunas encontradas viram decisões do Owner (label `owner-decision`), não expansões automáticas.
5. Mudanças neste roadmap exigem evidência técnica ou decisão do Owner (FdV §13) e são registradas no controle de versões (§14 deste documento).

---

## 1. Regras comuns a todas as sprints

### 1.1 Protocolo de tarefa (FdV §9)

```
FONTE DA VERDADE → JIRA / SPRINT → DISCUSSION GATE → OWNER APPROVAL → READY
→ IMPLEMENTATION → TESTS & EVIDENCE → REVIEW → OWNER APPROVAL → COMMIT
→ PUSH APPROVAL → REMOTE VALIDATION → DONE
```

- Uma tarefa por vez. Início só com "SIM, pode iniciar <ID>".
- Branch por tarefa a partir da `develop`: `<tipo>/<CHAVE>-<slug>`. PR para `develop`. `main` congelada em `e29cc21` até o G8.
- Cada operação tem o seu gate: commit, push, merge, deploy (FdV §15).
- Antes de cada commit: `pnpm --filter @bio-loop/api prisma:generate`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, com código de saída real.
- Limite de 3 tentativas sem progresso verificável no mesmo bloqueio → BLOCKED com causa registrada (FdV §8.3, item 5).
- Relatório `docs/ops/done/<ID>.done.md` em toda tarefa; STATUS e handoff atualizados junto com a tarefa.

### 1.2 Mapeamento de status: FdV ↔ Jira BIO

O workflow do projeto BIO foi configurado pelo Owner e validado na GOV-04 (BIO-14). Os nomes efetivos no Jira estão em português.

| Estado na FdV (§9.2) | Status no Jira BIO | ID | Categoria Jira | Observação |
|---|---|---|---|---|
| (planejada / dependência aberta) | BACKLOG | 10283 | new | Tarefa com dependência aberta permanece aqui (FdV §9.2) |
| READY | Pronto | 10284 | new | Aprovada pelo Owner e sem dependência aberta |
| IN PROGRESS | Em andamento | 10288 | indeterminate | Execução autorizada |
| REVIEW | Revisar | 10285 | indeterminate | Aguardando REVIEW do Owner; permanece aqui até a validação remota |
| BLOCKED | BLOCKED | 10286 | indeterminate | Bloqueio registrado (regra de 3 tentativas) |
| DONE (Remote DONE) | Concluído | 10287 | done | Só após merge, CI pós-merge e validação remota |

Transições verificadas (GOV-04):

| ID | Transição | De → Para |
|---|---|---|
| 2 | Start preparation | BACKLOG → Pronto |
| 3 | Start execution | Pronto → Em andamento |
| 4 | Submit for review | Em andamento → Revisar |
| 5 | Request changes | Revisar → Em andamento |
| 6 | Approve | Revisar → Concluído |
| 7 | Block task | Em andamento → BLOCKED |

Regras aprovadas pelo Owner (REVIEW da GOV-04, 09/12/2026):

- `Concluído` é terminal; não há reabertura nesta fase. Correção depois do Done é uma tarefa nova.
- As transições de saída de BLOCKED existem no workflow, mas **não foram testadas**. A primeira utilização real deve ser registrada no relatório da tarefa.
- O workflow não será alterado novamente sem decisão do Owner.
- Os estados LOCAL DONE e REVIEW_READY usados nos relatórios são estados de relatório, não status Jira: a tarefa fica em `Revisar` do REVIEW até a validação remota.

### 1.3 Labels

`sprint-XX` (toda tarefa), `owner-gate` (gate do Owner), `owner-decision` (decisão do Owner, incluindo inclusão excepcional em sprint, como a CI-02 / BIO-12), `blocker`. Não são criados outros labels sem decisão do Owner.

### 1.4 Validações obrigatórias padrão

| Validação | Quando |
|---|---|
| `prisma:generate`, `pnpm lint`, `pnpm typecheck`, `pnpm test` | Toda tarefa, antes do commit |
| `git diff --check` e conferência dos arquivos permitidos | Toda tarefa, antes do commit |
| CI `quick` e `heavy` verdes no PR e pós-merge | Toda tarefa, antes do Done |
| E2E local (Playwright) | Quando o fluxo é afetado (FdV §16) |
| Screenshots antes/depois em desktop, tablet e mobile + aprovação do Owner | Toda tarefa de interface (FdV §14, §16) |
| Nenhum deploy novo em Vercel, Railway ou GitHub | Toda tarefa até a Sprint 09 |

### 1.5 Definition of Done

A DoD de tarefa é a FdV §16, sem alteração. A DoD de sprint (abaixo, por sprint) exige ainda: todas as tarefas da sprint em `Concluído`, gate de saída aprovado pelo Owner e registrado, STATUS e handoff atualizados.

### 1.6 Stop conditions gerais

Em qualquer sprint, a execução para e o Owner é acionado quando:

- uma ação exigiria custo, mudança de infraestrutura, acesso ao banco de produção ou deploy fora da Sprint 09;
- uma correção exigiria mudar regra de negócio, auth, contrato de API ou arquitetura sem decisão registrada;
- surgir divergência entre FdV, Jira, Git e documentos;
- o limite de 3 tentativas for atingido;
- aparecer segredo exposto ou qualquer alteração inesperada fora dos arquivos permitidos.

---

## 2. Visão geral

| Sprint | Nome | Jira (sprint) | Épico principal | Ambiente | Gate de saída |
|---|---|---|---|---|---|
| 00 | Recovery & Governance | 217 | BIO-1 Governança | Local | G0 — OWNER GOVERNANCE APPROVAL |
| 01 | Functional Foundation | 218 | BIO-2 Base Funcional | Local | FUNCTIONAL FOUNDATION VALIDATION |
| 02 | UX/UI & Design System | 219 | BIO-3 Design System | Local | OWNER VISUAL APPROVAL |
| 03 | Public Experience | 220 | BIO-4 Experiência Pública | Local | Aprovação por interface |
| 04 | Buyer Experience | 221 | BIO-5 Comprador | Local | Aprovação por interface + validação do perfil |
| 05 | Seller Experience | 222 | BIO-6 Vendedor | Local | Aprovação por interface + validação do perfil |
| 06 | Admin Experience | 223 | BIO-7 Admin | Local | Aprovação por interface + validação do perfil |
| 07 | Integration & Security | 224 | BIO-8 Integração & Segurança | Local | INTEGRATION & SECURITY VALIDATION |
| 08 | Owner Final Approval | 225 | BIO-9 Release | Local | G8 — OWNER FINAL APPROVAL |
| 09 | Production Release | 226 | BIO-9 Release | Produção | Aprovação de custo → OWNER LAUNCH APPROVAL → PRODUCTION VALIDATION |
| 10 | Portfolio & Closure | 227 | BIO-10 Portfólio | Publicação | OWNER CLOSURE APPROVAL |

As sprints são sequenciais: uma sprint só começa depois do gate de saída da anterior. Nenhuma sprint tem data definida.

---

## 3. Sprint 00 — Recovery & Governance

**Objetivo.** Recuperar a governança e a rastreabilidade do projeto, isolar a produção e preparar a base para o trabalho no produto.

**Escopo.** Fonte da Verdade, estabilização do CI, isolamento de deploys, governança Jira, roadmap canônico e reconciliação documental, correção factual do README, aprovação da governança.

**Non-goals.** Qualquer mudança funcional ou visual; infraestrutura além do isolamento; acesso ao banco de produção; alteração da `main`.

**Dependências.** Nenhuma anterior. Sequência interna (FdV §13): GOV-01 → GOV-03 → GOV-04 → GOV-02 → GOV-05 → G0, com CI-02 incluída por decisão do Owner.

**Tarefas aprovadas (Jira).**

| ID | Chave | Tarefa | Estado |
|---|---|---|---|
| GOV-01 | BIO-11 | Canonical Source of Truth | REMOTE DONE (PR #1, `bb48bf2`) |
| CI-02 | BIO-12 | Stabilize GitHub Actions Runner (`owner-decision`) | REMOTE DONE (PR #2, `19f7eb2`) |
| GOV-03 | BIO-13 | Production Isolation | REMOTE DONE (PR #3, `b5ad8cf`) |
| GOV-04 | BIO-14 | Jira Governance | REMOTE DONE (PR #4, `83f7644`) |
| GOV-02 | BIO-15 | Canonical Roadmap and Documentation Reconciliation | REMOTE DONE (PR #5, `094bba2`) |
| GOV-05 | BIO-16 | README Factual Correction | REMOTE DONE (PR #6, `6ebf071`) |
| G0 | BIO-17 | Owner Governance Approval (`owner-gate`) | G0 aprovado em 13/12/2026 (DEC-BIO-017); integração remota pendente |

**Entregáveis.** FdV V0.1 aprovada; CI verde com runners fixados; produção isolada (Vercel sem Git, Railway sem auto-deploy, rulesets `main-freeze` e `develop-integration`); projeto Jira BIO configurado; este roadmap; documentação operacional reconciliada; README factual na `develop`.

**Riscos.** Documentação voltar a divergir do Git; README apresentar a demo pública como funcional (DEC-BIO-011).

**Critérios de aceitação.** As 7 tarefas em `Concluído`; nenhuma divergência entre FdV, STATUS, handoff, Jira e Git; produção sem novos deploys desde 26/05/2026.

**Validações obrigatórias.** Padrão (§1.4); verificação de ausência de deploys a cada merge.

**Evidências.** `docs/ops/done/GOV-01`, `CI-02`, `GOV-03`, `GOV-04`, `GOV-02`, `GOV-05` `.done.md`; PRs #1 a #4 e seguintes; runs de CI pós-merge.

**Definition of Done.** A Sprint 00 só é concluída depois de BIO-15, BIO-16 e BIO-17 em `Concluído`.

**Gate de aprovação.** G0 — OWNER GOVERNANCE APPROVAL (BIO-17).

**Stop condition.** Qualquer deploy novo detectado; qualquer necessidade de alterar a `main` ou a infraestrutura.

---

## 4. Sprint 01 — Functional Foundation

**Objetivo.** Provar localmente, no navegador, o que o produto existente faz de fato e eliminar os falsos sucessos (FdV §3, §7).

**Escopo.**
- Stack local (Docker Postgres, API e Web) operacional, preservando os volumes existentes e verificando a configuração do banco local antes de migrations e seeds (FdV §7).
- Auditoria funcional dos três perfis e das 14 rotas, incluindo o ciclo completo lote → leilão → lance → encerramento → pedido → retirada → POD → fatura → disputa → resolução (FdV §3).
- Eliminação do falso sucesso nas mutações de `apps/web/components/auction-store.tsx` (lance, retirada, disputa, POD) (FdV §19).
- Revalidação dos fluxos após as correções; E2E local.

**Non-goals.** Redesign visual; funcionalidades novas; mudança de arquitetura (sessões, jobs, Redis); acesso ao banco de produção.

**Dependências.** G0 aprovado.

**Tarefas previstas (não aprovadas; a criar no Jira com aprovação do Owner).**
1. Execução da stack local e do E2E local (os specs Playwright, `prisma:drift` e `db:verify-clean` ainda não rodaram localmente nesta fase; GOV-01.done.md).
2. Auditoria funcional no navegador por perfil e do ciclo completo.
3. Eliminação do falso sucesso no `auction-store.tsx`.
4. Revalidação dos fluxos e do E2E após as correções.

**Tarefas dependentes de auditoria.** Correções de defeitos encontrados na auditoria; lacunas funcionais (por exemplo, criação de lote pela interface), que viram decisões do Owner (`owner-decision`) e não expansões automáticas (FdV §4, §19).

**Entregáveis.** Relatório de auditoria funcional (o que funciona, o que falha, o que falta); mutações sem falso sucesso; E2E local verde.

**Riscos.** Perda de dados locais por migration/seed sobre volume errado; auditoria revelar lacunas grandes que pressionem o escopo; dependência das sessões em memória ao reiniciar a API.

**Critérios de aceitação.** Ciclo completo validado no navegador localmente, ou cada lacuna registrada com decisão do Owner; nenhuma mutação retorna sucesso quando a API falha.

**Validações obrigatórias.** Padrão (§1.4); E2E local obrigatório; prova de falha visível quando a API está indisponível.

**Evidências.** Relatórios `done/` com comandos, saídas e screenshots dos fluxos; runs de CI.

**Definition of Done.** Tarefas da sprint em `Concluído`; falsos sucessos do `auction-store.tsx` eliminados; gate aprovado.

**Gate de aprovação.** G1 — FUNCTIONAL FOUNDATION VALIDATION.

**Stop condition.** A auditoria exige funcionalidade nova, mudança de regra de negócio ou de arquitetura; qualquer necessidade de acessar dados de produção.

---

## 5. Sprint 02 — UX/UI & Design System

**Objetivo.** Definir o Design System e a identidade visual que guiarão o redesign das 14 rotas (FdV §14).

**Escopo.** Auditoria UX/UI das 14 rotas; Design System evoluído da camada existente (B6-08) e da direção visual `docs/design/bio-loop-visual-baseline.md` (UI-01A); protótipo; tokens e identidade visual definitivos (pendência da FdV §14, §19).

**Non-goals.** Implementar o redesign nas telas (Sprints 03 a 06); reescrever o Design System do zero; alterar regras de negócio, auth ou contratos de API.

**Dependências.** Gate da Sprint 01 aprovado.

**Tarefas previstas.** 1) Auditoria UX/UI. 2) Design System (tokens, componentes, estados de carregamento, vazio e erro). 3) Protótipo para aprovação do Owner.

**Tarefas dependentes de auditoria.** Ajustes de componentes específicos identificados na auditoria UX/UI.

**Entregáveis.** Auditoria UX/UI; Design System documentado; protótipo aprovado.

**Riscos.** Design System divergir do que o código existente suporta; requisitos de acessibilidade declarados sem evidência.

**Critérios de aceitação.** Requisitos mínimos da FdV §14 cobertos no Design System (responsividade, contraste, foco visível, navegação por teclado, estados de carregamento, vazio e erro); Owner aprova identidade e tokens.

**Validações obrigatórias.** Padrão (§1.4); evidências visuais em três larguras. Não declarar conformidade WCAG sem evidência.

**Evidências.** Documento do Design System; protótipo; relatórios `done/`.

**Definition of Done.** Design System e identidade aprovados e registrados (decisão DEC-BIO na FdV).

**Gate de aprovação.** G2 — OWNER VISUAL APPROVAL.

**Stop condition.** Proposta visual que exija mudança de regra de negócio, auth ou contrato de API.

---

## 6. Sprints 03 a 06 — Experiências por interface

### 6.0 Método compartilhado (FdV §14)

Aplica-se às Sprints 03 a 06. Cada sprint tem, abaixo, os seus próprios objetivo, escopo, tarefas, entregáveis, riscos, critérios de aceitação, evidências, DoD, gate e stop condition.

- Redesign por interface, aplicando o Design System aprovado na Sprint 02.
- Aprovação explícita do Owner por interface, com screenshots antes e depois em desktop, tablet e mobile.
- Auth, CSRF, chamadas de API, guards, regras de negócio e contratos de API são preservados (FdV §14).
- **Non-goals comuns:** funcionalidades novas; mudanças de regra de negócio, auth ou contrato de API; rotas de outras sprints.
- **Validações obrigatórias comuns:** padrão (§1.4); E2E do perfil afetado; screenshots em três larguras.
- **Tarefas dependentes de auditoria (comuns):** correções funcionais do perfil identificadas na Sprint 01 que ainda estiverem abertas.
- **Stop condition comum:** o redesign exige alterar regra de negócio, auth ou contrato de API; uma interface é reprovada duas vezes sem direção clara do Owner.

### 6.1 Sprint 03 — Public Experience

**Objetivo.** Redesenhar e validar a experiência pública: landing e login por perfil.

**Escopo.** Rotas `/` e `/login` (FdV §3).

**Non-goals.** Comuns (§6.0); alterar o fluxo de auth, cookies ou CSRF.

**Dependências.** Gate G2 aprovado.

**Tarefas previstas.** 1) Redesign da landing (`/`). 2) Redesign do login (`/login`). Cada uma com aprovação do Owner.

**Entregáveis.** Landing e login redesenhados e aprovados.

**Riscos.** Regressão no login dos três perfis; quebra de seletores E2E (precedente: CI-01D após UI-01C).

**Critérios de aceitação.** As duas interfaces aprovadas pelo Owner; login dos três perfis funcionando no navegador; E2E de auth verde.

**Validações obrigatórias.** Comuns (§6.0); E2E de auth.

**Evidências.** Screenshots antes/depois das duas rotas em três larguras; run de CI com E2E de auth.

**Definition of Done.** `/` e `/login` aprovadas; nenhuma regressão de login.

**Gate de aprovação.** G3 — aprovação por interface.

**Stop condition.** Comum (§6.0); qualquer mudança exigida em auth.

### 6.2 Sprint 04 — Buyer Experience

**Objetivo.** Redesenhar e validar a experiência do comprador.

**Escopo.** Rotas `/buyer/feed`, `/buyer/auctions/[id]`, `/buyer/orders`, `/buyer/orders/[id]`; fluxos de feed, lance (polling), pedidos, agendamento de retirada, POD e abertura de disputa (FdV §3).

**Non-goals.** Comuns (§6.0); trocar o polling por outro mecanismo.

**Dependências.** Gate G3 aprovado.

**Tarefas previstas.** Uma tarefa por interface ou grupo coeso de rotas do comprador; uma tarefa de validação do perfil comprador.

**Entregáveis.** Quatro rotas redesenhadas e aprovadas; validação do perfil registrada.

**Riscos.** Regressão no lance e no agendamento de retirada; seletores E2E do comprador.

**Critérios de aceitação.** As quatro rotas aprovadas; fluxos do comprador validados no navegador (BUYER_ADMIN e BUYER_OPS); E2E do comprador verde.

**Validações obrigatórias.** Comuns (§6.0); E2E do comprador.

**Evidências.** Screenshots das quatro rotas em três larguras; relatório da validação do perfil; runs de CI.

**Definition of Done.** Rotas aprovadas e perfil comprador validado.

**Gate de aprovação.** G4 — aprovação por interface + validação do perfil.

**Stop condition.** Comum (§6.0).

### 6.3 Sprint 05 — Seller Experience

**Objetivo.** Redesenhar e validar a experiência do vendedor.

**Escopo.** Rotas `/seller`, `/seller/lots`, `/seller/lots/[id]`, `/seller/results`, `/seller/reports`; visão geral, lotes, resultados de leilão, relatórios, faturas e exportação (FdV §3).

**Non-goals.** Comuns (§6.0); alterar cálculo de taxas ou regras de cobrança.

**Dependências.** Gate G4 aprovado.

**Tarefas previstas.** Uma tarefa por interface ou grupo coeso de rotas do vendedor; uma tarefa de validação do perfil vendedor.

**Entregáveis.** Cinco rotas redesenhadas e aprovadas; validação do perfil registrada.

**Riscos.** Regressão em faturas e exportação; formatação de valores em SEK.

**Critérios de aceitação.** As cinco rotas aprovadas; fluxos do vendedor validados no navegador (SELLER_ADMIN e SELLER_OPS); E2E do vendedor verde.

**Validações obrigatórias.** Comuns (§6.0); E2E do vendedor.

**Evidências.** Screenshots das cinco rotas em três larguras; relatório da validação do perfil; runs de CI.

**Definition of Done.** Rotas aprovadas e perfil vendedor validado.

**Gate de aprovação.** G5 — aprovação por interface + validação do perfil.

**Stop condition.** Comum (§6.0).

### 6.4 Sprint 06 — Admin Experience

**Objetivo.** Redesenhar e validar a experiência administrativa.

**Escopo.** Rotas `/admin`, `/admin/buyers`, `/admin/disputes`; aprovação de compradores e resolução de disputas (FdV §3).

**Non-goals.** Comuns (§6.0); alterar os estados de aprovação de comprador ou de disputa.

**Dependências.** Gate G5 aprovado.

**Tarefas previstas.** Uma tarefa por interface ou grupo coeso de rotas admin; uma tarefa de validação do perfil admin.

**Entregáveis.** Três rotas redesenhadas e aprovadas; validação do perfil registrada.

**Riscos.** Regressão no RBAC do PLATFORM_ADMIN; seletores E2E do admin.

**Critérios de aceitação.** As três rotas aprovadas; fluxos admin validados no navegador (PLATFORM_ADMIN); E2E do admin verde.

**Validações obrigatórias.** Comuns (§6.0); E2E do admin.

**Evidências.** Screenshots das três rotas em três larguras; relatório da validação do perfil; runs de CI.

**Definition of Done.** Rotas aprovadas e perfil admin validado.

**Gate de aprovação.** G6 — aprovação por interface + validação do perfil.

**Stop condition.** Comum (§6.0).

---

## 7. Sprint 07 — Integration & Security

**Objetivo.** Validar a integração completa e a segurança da aplicação antes da aprovação final.

**Escopo.** Ciclo completo de negócio no navegador, localmente, com E2E do ciclo completo no CI (FdV §17, itens 3 e 5); revisão de segurança (auth por cookies httpOnly, CSRF, RBAC, segredos); confirmação de que não restam falsos sucessos (FdV §17, item 4); avaliação da pendência de arquitetura "papel do Redis e sessões em memória" (FdV §19).

**Non-goals.** Implementar mudança de arquitetura sem decisão do Owner; deploy; infraestrutura de produção.

**Dependências.** Gate G6 aprovado.

**Tarefas previstas.** 1) E2E do ciclo completo no CI. 2) Revisão de segurança. 3) Verificação final de falsos sucessos. 4) Registro da decisão de arquitetura sobre Redis e sessões (decisão do Owner).

**Tarefas dependentes de auditoria.** Correções de segurança e integração encontradas nas tarefas 1 a 3.

**Entregáveis.** E2E do ciclo completo verde; relatório de segurança; decisão DEC-BIO sobre Redis e sessões.

**Riscos.** Sessões em memória limitarem a produção a uma instância; achados de segurança exigirem mudanças de auth (decisão do Owner).

**Critérios de aceitação.** Ciclo completo validado localmente no navegador e no CI; nenhum falso sucesso; nenhum achado de segurança aberto sem decisão.

**Validações obrigatórias.** Padrão (§1.4); E2E completo; verificação de segredos.

**Evidências.** Relatórios `done/`; runs de CI com E2E completo.

**Definition of Done.** Critérios de aceitação atendidos e gate aprovado.

**Gate de aprovação.** G7 — INTEGRATION & SECURITY VALIDATION.

**Stop condition.** Achado de segurança que exija mudança de arquitetura ou de auth sem decisão registrada.

---

## 8. Sprint 08 — Owner Final Approval

**Objetivo.** Obter a aprovação final do Owner sobre o produto local, condição para qualquer merge na `main`.

**Escopo.** Revisão consolidada do produto local (rotas, ciclo completo, CI); verificação dos gates anteriores; preparação do pacote de decisão para a Sprint 09.

**Non-goals.** Novas mudanças de produto; deploy; merge na `main` antes da aprovação.

**Dependências.** Sprint 07 aprovada.

**Tarefas previstas.** 1) Pacote de revisão final (evidências consolidadas). 2) Gate G8 (`owner-gate`).

**Tarefas dependentes de auditoria.** Correções pedidas pelo Owner na revisão final.

**Entregáveis.** Pacote de revisão; decisão G8 registrada.

**Riscos.** Pedidos de mudança tardios reabrirem sprints anteriores.

**Critérios de aceitação.** Gates G0 e das Sprints 01 a 07 registrados; G8 aprovado.

**Validações obrigatórias.** Padrão (§1.4); CI verde na `develop`.

**Evidências.** Relatório da revisão final; registro do G8.

**Definition of Done.** G8 aprovado e registrado na FdV.

**Gate de aprovação.** G8 — OWNER FINAL APPROVAL. Só depois dele a `main` pode receber merge.

**Stop condition.** Qualquer gate anterior sem registro.

---

## 9. Sprint 09 — Production Release

**Objetivo.** Publicar e validar o produto em produção, com login funcional no navegador para os três perfis (FdV §17, item 6).

**Escopo.**
- Aprovação de custo (hospedagem, domínio, DNS; DEPLOY-02A) antes de qualquer gasto.
- Recuperação da API na Railway e verificação do estado do PostgreSQL de produção (FdV §2.1, §19).
- Estratégia de auth same-site da B5-04 (`docs/ops/AUTH_PRODUCTION_COOKIE_DOMAIN_DECISION_B5-04.md`).
- Reversão controlada do isolamento (GOV-03, "Reversal procedure"): reconexão Git da Vercel e auto-deploy da Railway, só com autorização do Owner.
- Merge `develop` → `main` (após G8) e validação de produção no navegador.

**Non-goals.** Funcionalidades novas; mudanças não aprovadas no G8.

**Dependências.** G8 aprovado.

**Tarefas previstas.** 1) Pacote de custo para aprovação. 2) Recuperação da Railway e verificação do Postgres. 3) Domínio e auth same-site. 4) Reversão do isolamento. 5) Release na `main`. 6) Validação de produção no navegador.

**Tarefas dependentes de auditoria.** Ações sobre o PostgreSQL de produção dependem da verificação do seu estado (tarefa 2).

**Entregáveis.** Produção publicada; login funcional para os três perfis; validação registrada.

**Riscos.** Perda ou inconsistência de dados no Postgres de produção; custo; DNS e cookies entre domínios.

**Critérios de aceitação.** Produção validada no navegador para os três perfis e o ciclo completo (FdV §17, itens 3 e 6).

**Validações obrigatórias.** Padrão (§1.4); smoke de produção no navegador; verificação dos deploys efetivamente criados.

**Evidências.** Relatórios `done/`; IDs de deploy; screenshots de produção.

**Definition of Done.** PRODUCTION VALIDATION aprovada.

**Gate de aprovação.** Aprovação de custo → OWNER LAUNCH APPROVAL → PRODUCTION VALIDATION.

**Stop condition.** Qualquer gasto sem aprovação; qualquer operação destrutiva no banco de produção sem autorização específica.

---

## 10. Sprint 10 — Portfolio & Closure

**Objetivo.** Encerrar o projeto e preparar o case de portfólio (DEC-BIO-008).

**Escopo.** Revisão profissional do README (DEC-BIO-011), screenshots e vídeo (FdV §17, item 7); nova decisão e nova tarefa no projeto RIV para o case, sem reabrir a RIV-44; sincronização final de STATUS, handoff, Jira e FdV (FdV §17, item 9).

**Non-goals.** Publicar o case sem aprovação específica do Owner; apresentar o projeto como contrato de cliente ou produto com clientes reais (FdV §1).

**Dependências.** Sprint 09 aprovada.

**Tarefas previstas.** 1) README profissional. 2) Screenshots e vídeo. 3) Decisão e tarefa no RIV. 4) Sincronização final e encerramento.

**Tarefas dependentes de auditoria.** Nenhuma.

**Entregáveis.** README final; material visual; registro do encerramento.

**Riscos.** Afirmações no README não suportadas por evidência.

**Critérios de aceitação.** Os nove critérios de encerramento da FdV §17 verdadeiros.

**Validações obrigatórias.** Padrão (§1.4); conferência factual do README contra as evidências.

**Evidências.** Relatórios `done/`; registro da decisão RIV.

**Definition of Done.** FdV §17 integralmente atendida.

**Gate de aprovação.** OWNER CLOSURE APPROVAL; publicação do case por aprovação específica.

**Stop condition.** Qualquer publicação externa sem aprovação específica.

---

## 11. Gates G0 a G8

A FdV §17 exige que os gates G0 a G8 estejam aprovados. G0 e G8 são nomeados na FdV §13. G1 a G7 são os gates de saída das Sprints 01 a 07, conforme decisão do Owner no REVIEW da GOV-02 (13/12/2026). As Sprints 09 e 10 têm os seus próprios critérios de encerramento, sem gates G9 e G10.

| Gate | Sprint | Nome na FdV §13 | Significado |
|---|---|---|---|
| G0 | 00 — Recovery & Governance | OWNER GOVERNANCE APPROVAL | Encerramento da governança |
| G1 | 01 — Functional Foundation | FUNCTIONAL FOUNDATION VALIDATION | Base funcional local validada |
| G2 | 02 — UX/UI & Design System | OWNER VISUAL APPROVAL | Sistema visual aprovado |
| G3 | 03 — Public Experience | Aprovação por interface | Experiência pública validada |
| G4 | 04 — Buyer Experience | Aprovação por interface + validação do perfil | Fluxos do comprador validados |
| G5 | 05 — Seller Experience | Aprovação por interface + validação do perfil | Fluxos do vendedor validados |
| G6 | 06 — Admin Experience | Aprovação por interface + validação do perfil | Fluxos administrativos validados |
| G7 | 07 — Integration & Security | INTEGRATION & SECURITY VALIDATION | Integração e segurança validadas |
| G8 | 08 — Owner Final Approval | OWNER FINAL APPROVAL | Autorização final para produção (merge na `main`) |

---

## 12. Pendências da FdV §19 por sprint

| Pendência | Sprint |
|---|---|
| Falso sucesso no `auction-store.tsx` | 01 |
| Lacunas funcionais (por exemplo, criação de lote pela interface) | 01, como decisão do Owner |
| Papel do Redis e sessões em memória | Avaliação nas Sprints 01 e 07; decisão do Owner |
| Design System e identidade visual | 02 |
| API da Railway e PostgreSQL de produção | 09 |
| Login no navegador em produção (B5-04) | 09 |
| Hospedagem, custo, domínio e DNS (DEPLOY-02A) | 09 |
| Correção factual do README | 00 (GOV-05) |

---

## 13. Histórico preservado

- Decisões: FdV §18 (DEC-BIO-001 a 015 e seguintes).
- Relatórios: `docs/ops/done/` (histórico até 26/05/2026 e relatórios da Sprint 00).
- Filas antigas, congeladas sem alteração de conteúdo: `docs/ops/BACKLOG.md`, `BACKLOG1.md` a `BACKLOG7.md`, `STATUS1.md`, `M10.md`, `PILOT_*` (FdV §8.4).

## 14. Controle de versões

| Versão | Data | Descrição | Status |
|---|---|---|---|
| 1.0 | 13/12/2026 | Roadmap canônico inicial das 11 sprints (GOV-02 / BIO-15). Ajustes do REVIEW parcial: G1–G7 aprovados; Sprints 03–06 com itens individuais | Aprovado pelo Owner em 13/12/2026 |
