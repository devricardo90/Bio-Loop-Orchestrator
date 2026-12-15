# STATUS.md

> Estado operacional e objetivo corrente (FdV §8.1, DEC-BIO-004). Subordinado a `docs/FONTE-DA-VERDADE.md`. Fila operacional: Jira, projeto BIO. Roteiro: `docs/ops/LOCAL_FIRST_ROADMAP.md`.

## Objetivo corrente

**Sprint 00 — Recovery & Governance** (Jira sprint 217, épico BIO-1). BIO-11 a BIO-16 concluídas. **G0 aprovado pelo Owner em 13/12/2026 (DEC-BIO-017).** O encerramento definitivo da Sprint 00 depende do REMOTE DONE da BIO-17.

**Atualizado:** 2026-12-15 (G0 / BIO-17)

## Sprint 00

| ID | Jira | Tarefa | Estado | Evidência |
|---|---|---|---|---|
| GOV-01 | BIO-11 | Canonical Source of Truth | REMOTE DONE | PR #1, merge `bb48bf2`, CI `46960145522` |
| CI-02 | BIO-12 | Stabilize GitHub Actions Runner | REMOTE DONE | PR #2, merge `19f7eb2`, CI `46958110918` |
| GOV-03 | BIO-13 | Production Isolation | REMOTE DONE | PR #3, merge `b5ad8cf`, CI `47148188776` |
| GOV-04 | BIO-14 | Jira Governance | REMOTE DONE | PR #4, merge `83f7644`, CI `48412314688` |
| GOV-02 | BIO-15 | Canonical Roadmap and Documentation Reconciliation | REMOTE DONE | PR #5, merge `094bba2`, CI `49115268682` |
| GOV-05 | BIO-16 | README Factual Correction | REMOTE DONE | PR #6, merge `6ebf071`, CI `49117782280` |
| G0 | BIO-17 | Owner Governance Approval | G0 aprovado; LOCAL DONE — push pendente (Jira `Revisar`) | `docs/ops/done/G0.done.md`, DEC-BIO-017 |

## Estado verificado (2026-12-13)

- `main` = `e29cc21`, congelada (`main-freeze`). `develop` = `6ebf071`, baseline anterior ao G0; a baseline definitiva de entrada na Sprint 01 será o merge validado da BIO-17 (`develop-integration` exige `quick` e `heavy`).
- CI verde na `develop`; runners fixados em `ubuntu-24.04` (CI-02).
- Produção isolada (GOV-03), reconfirmado no G0 em 13/12/2026: Vercel sem conexão Git; Railway com 0 gatilhos de deploy no projeto (configuração lida, não só a lista de deploys). Nenhum deploy novo desde 26/05/2026 em Vercel, Railway ou GitHub.
- Produção: Web na Vercel servindo `e29cc21`; API da Railway fora do ar desde 31/07/2026; PostgreSQL de produção em estado desconhecido (Sprint 09).
- Jira BIO configurado (GOV-04): 10 épicos, sprints 217–227, workflow validado. Mapeamento de status em `LOCAL_FIRST_ROADMAP.md` §1.2.

## Próximo passo

Push, PR e merge da BIO-17, com validação remota. Depois do REMOTE DONE da BIO-17 (encerramento da Sprint 00): Sprint 01 (Functional Foundation), conforme `LOCAL_FIRST_ROADMAP.md` §4, mediante nova autorização.

## Pendências não bloqueantes

| Pendência | Destino |
|---|---|
| Nome do board Jira ("BLO board") | Cosmética, sem sprint definida (DEC-BIO-016) |
| Validação das transições de saída de BLOCKED | Primeiro uso real (DEC-BIO-016) |
| Scripts da raiz dependentes de PowerShell (multiplataforma) | Sprint 01 |
| Validação funcional local (stack, E2E local, fluxos) | Sprint 01 |

---

# Histórico (snapshot até 22/05/2026, preservado)

> O conteúdo abaixo é o STATUS anterior, preservado sem alteração. Itens marcados como "REVIEW", "REVIEW local" ou "commit pendente" (DOCS-01B, UI-01B1, UI-01B2, UI-01C, UI-01D, CI-01D, AUTH-01B) estão desatualizados: o histórico Git da `main` até `e29cc21` contém os commits de 02/05/2026 (`a2ef374`, README do DOCS-01B) e de 22 a 26/05/2026 (`5b9a1f2`, `38ae62c`, `d51ac81`, `db626b0`, `28c237b`, `d99727f`, `bdf4cf3`, `e29cc21`). As mensagens desses commits não trazem os IDs das tarefas, por isso a correspondência tarefa a tarefa não foi reconstruída.

## Milestones
- [x] M0 Foundation (repo + monorepo + CI + env + lint/typecheck)
- [x] M1 Core Trade Slice (Lot Auction Bid Order)
- [x] M2 Ops Slice (Pickup scheduling + POD + no-show)
- [x] M3 Billing Slice (Invoice export + fees + basic reports)
- [x] M4 Admin Slice (buyer approval + disputes)
- [x] M5 Consolidation Slice (login + API docs + jobs + QA/release hardening)
- [x] M6 Post-MVP Hardening (real admin data + RBAC + e2e + observability)
- [x] M7 Runtime Validation & Demo Readiness (local stack + seed + real demo flows + UAT)

- Scaffold note: pnpm+turborepo baseline created for apps/api, apps/web, packages/domain, and packages/shared.
- Foundation gate note: workspace install, root typecheck, and root build validated after fixing the Nest CLI version and API TypeScript config.
- CI gate note: lint, typecheck, and test validated with `pnpm lint`, `pnpm typecheck`, and `pnpm test`.

---

## Contratos travados (Domain)
- [x] LotStatus + transitions
- [x] AuctionStatus + bid rules
- [x] Order + pickup status
- [x] Zod schemas (server+client)
- [x] PickupStatus + pickup flow
- [x] DisputeStatus + dispute minimum flow
- [x] Invoice + fee + export billing contracts
- [x] Buyer approval + dispute resolution contracts
- [x] Admin buyers listing real (API-09)
- [x] RBAC enforcement real for seller/buyer/admin routes (API-10)

---

## API
- [x] Core persistence schema + Prisma migration for lots/auctions/bids/orders
- [x] Auth cookie httpOnly (login/refresh/logout/csrf)
- [x] Core endpoints M1
- [x] Pickup schedule + POD endpoints
- [x] OpenAPI atualizado + Scalar em /reference
- [x] Jobs: end_auction + no_show (M2)
- [x] Invoice export + fee calculation + reports basicos (M3 core)
- [x] Buyer approval + disputes API (API-08)
- [x] Admin buyers listing real (API-09)

---

## Web
- [x] Login (seller/buyer)
- [x] Buyer feed + Auction view (polling)
- [x] Seller lots + Auction results
- [x] Pickup/POD screens (M2)
- [x] Session guards + role-aware routing for buyer/seller/admin (WEB-07)

---

## Consolidation Notes
- M1 e M2 estao funcionalmente entregues no repo e publicados no backlog como DONE.
- O M5 consolidou login, API docs, jobs e QA/release verification.
- Existem mudancas operacionais fora do backlog atual (`package.json`, `tools/`, `tsbuildinfo`) que precisam ser tratadas como hygiene task separada.
- INFRA-02 fecha a politica de workspace limpo e o tooling `watch:done`.
- WEB-04 fecha o login seller/buyer e `API-05` fecha o contrato publico da API.
- API-05 fecha o contrato publico da API; o backlog agora aponta `API-06` como proxima `READY`.
- API-06 fecha a automacao de `end_auction` e `no_show`; `QA-01` agora e a proxima task de verificacao.
- QA-01 fechou a verificacao de release do slice M1+M2 com `PASS`.
- API-07 fecha o core de billing com export, fee calculation e reports basicos; WEB-05 fecha as surfaces de seller para esse fluxo.
- M3 Billing Slice foi consolidado com DOM-03, API-07 e WEB-05.
- DOM-04 fecha o contrato de buyer approval e dispute resolution; `API-08` agora e a proxima task `READY`.
- API-08 fecha a API de buyer approval + disputes; WEB-06 fecha a surface admin do web com buyers + disputes, com fallback local apenas para listagem de buyers.
- API-09 fecha a listagem real de buyers no backend admin; a proxima melhoria de hardening e remover o fallback do web quando o consumo real for ligado.
- API-10 fecha o enforcement real de RBAC nas rotas buyer, seller e admin.
- QA-02 fechou a verificacao de smoke flows de buyer, seller e admin; o unico alerta remanescente foi a limitacao de `next build` no ambiente atual (`spawn EPERM`).
- INFRA-03 fechou a base de observabilidade minima com request ids, logging estruturado e health/readiness checks.
- O proximo passo correto e tirar o produto do estado de "repo validado" para "stack local demonstravel", com banco, redis, seed real, remocao de fallbacks residuais e roteiro de UAT.
- WEB-08 fecha a remocao de fallbacks residuais no frontend seller/admin; o proximo foco e documentacao operacional do stack e UAT manual.
- API-11 fechou a base de demo real com buyers, lots, auctions, orders, disputes e dados prontos para billing.
- O proximo passo operacional e remover os fallbacks residuais do frontend em `WEB-08` e documentar o fluxo de demo em `DOCS-01`.
- INFRA-04 fechou a base de runtime local com docker compose, bootstrap de env e runbook para API/Web/Scalar.
- QA-03 fechou o runbook manual de UAT para buyer, seller, admin, pickup, billing e `/reference`.
- DOCS-01 fechou o quickstart do desenvolvedor com stack local, seed data, demo access e guia de uso do Scalar em `/reference`.
- QA-04 fechou a suite Playwright real com browser flows para buyer, seller e admin, usando stack e2e isolado com Postgres/Redis, API e web reais.
- O milestone M7 agora fecha com stack local, seed data, docs, UAT manual e browser e2e principal automatizado.
- A proxima fase correta nao e mais MVP slice; agora o backlog passa a ser orquestrado por especialista (`DB Agent`, `API Agent`, `Frontend Agent`, `Infra Agent`, `QA Agent`) com fila unificada pelo orquestrador.
- DB-03 fechou o seed v2 com catalogo de cenarios gerenciados, limpeza direcionada de IDs legacy e alinhamento dos cenarios-base com buyer live, seller billing e admin disputes.
- `DATA-01` fechou com o pacote real dos supermercados da Suecia anexado em `data/real-data/sweden-supermarkets/incoming/`, mapeamento revisado e checklist de onboarding controlado preenchido.
- `DB-01` fechou a normalizacao minima do schema operacional com `externalId`, metadata estruturada para stores/buyers/lots, labels de categoria e a relacao `BuyerCategoryInterest`, sem quebrar os fluxos atuais.
- `DB-02` fechou a persistencia real de billing com `Invoice`, `InvoiceFee` e `BillingExport`, e o seller reports agora opera sobre artefatos persistidos em vez de calculo efemero puro.
- `API-12` fechou o login real contra usuarios persistidos com `passwordHash` seedado, mantendo cookies httpOnly, refresh e CSRF no mesmo fluxo.
- `API-13` fechou os endpoints reais de buyer feed e auction detail, e o buyer workspace principal agora consome IDs e registros vindos da API em vez do catalogo local inventado.
- `WEB-09` fechou a convergencia do buyer workspace para dados reais no frontend, incluindo pickup queue e order detail sem fallback silencioso no caminho principal.
- `WEB-10` fechou a padronizacao dos estados de loading, API unavailable e empty em buyer, pickup, admin e billing, removendo dead-ends visuais e adicionando CTAs de retry/retorno.
- `WEB-11` fechou o endurecimento do ciclo de sessao no frontend com refresh na reidratacao, refresh agendado antes da expiracao, redirect para login em sessao expirada e UX coerente entre guard, header e tela de login.
- `WEB-12` conectou buyer, pickup, admin e billing ao `/reference` com acesso global no header e callouts contextuais por workspace para facilitar troubleshoot e release review.
- `WEB-13` fechou o polish final de manual ops no web com labels mais claras, navegação mais consistente, limpeza de copy residual de demo/cockpit/hub e um loading padronizado para seller.
- `QA-05` fechou o gate pos-M7 com um checklist unico para auth real, buyer real-data, seller/admin review e docs vivas, alem de endurecer as assertions browser para `source=api`, `/reference` e sessao expirada.
- `QA-06` fechou o browser e2e expandido do buyer real-data com captura de snapshot via `page.request`, validacao do fluxo buyer feed -> auction detail -> pickup detail e gate verde em Chromium.
- `INFRA-05` fechou a previsibilidade operacional do runtime com bootstrap automatico de `.env`, separacao entre `API_PORT` e `WEB_PORT`, script de web dev orientado por env e docs alinhadas ao stack real.
- `DB-05` fechou a hygiene de migracao com gate explicito de drift, verify-clean cross-platform e validacao no pipeline contra Postgres limpo.
- Nao ha task `READY` restante no backlog atual.
- O momento correto para o usuario enviar os dados reais dos supermercados da Suecia e logo apos `DB-03`; os campos/documentos necessarios ficam em [REAL_DATA_ONBOARDING.md](C:/Users/ricardodev/Desktop/Bio-Loop-Orchestrator/docs/ops/REAL_DATA_ONBOARDING.md).
- Em 2026-04-15, o deploy base de vitrine foi registrado como DONE: Web na Vercel, API na Railway, Postgres e Redis ativos, `/health`, `/readiness`, `/openapi.json` e `/reference` validados.
- Em 2026-04-20, a investigacao localizada de CORS/CSRF confirmou CORS correto para `https://bio-loop-orchestrator-web.vercel.app` e handshake CSRF consistente no codigo e via cliente HTTP.
- Auth em producao permanece `BLOCKED` no browser porque o cookie `csrf_token` nao e reenviado no `POST /auth/login` cross-site entre Vercel e Railway; a proxima solucao deve ser operacional de dominio/same-site, nao refactor de aplicacao.
- Nenhuma task `READY` foi criada ou promovida por esse checkpoint.
- Proximas candidatas documentadas: `DEPLOY-02` para setup same-site, `QA-08` para validacao browser, `B4-18` para demo pos-auth, `B6-10` para UX guiado por evidencia e `BACKLOG7` para crescimento de produto/portfolio.
- `B5-04` fechou a decisao minima de auth production cookie/domain: estrategia recomendada e dominio same-site controlado para Web/API, com `COOKIE_SECURE=true`, `COOKIE_SAMESITE=Lax`, `COOKIE_DOMAIN` vazio/host-only e CORS restrito a URL final da Web.
- `DEPLOY-02A - Production Domain Preparation` está `WAITING / BLOCKED` por confirmação externa de domínio/DNS.
- `DOCS-01B - README Product Clarity and Screenshot Polish` é a task de follow-up em `REVIEW`, aguardando autorização de commit. DOCS-01 original já está fechada em `docs/ops/done/DOCS-01.done.md`.
- `DEPLOY-02` permanece candidata futura e depende de novo gatilho explicito.
- Em 2026-05-02, `OPS-02 - Production Demo Data Restore` foi concluído: dados de demo restaurados no banco de produção (Railway) via seed gerenciado, corrigindo o erro 401 INVALID_CREDENTIALS.
- Em 2026-05-02, o **Production Business Smoke (Buyer Flow)** foi validado manualmente: login/sessão PASS, buyer feed PASS com `source=api`, 6 leilões visíveis e status de comprador aprovado confirmado.
- Em 2026-05-20, `OPS-03A - Production API Connectivity Recovery` foi concluído: container da API estava suspenso (`deploymentStopped: true`); Postgres estava vivo sem drift de credencial; redeploy restaurou `/health` e `/readiness` para HTTP 200.
- Em 2026-05-20, `OPS-03 - Production Seller and Admin Smoke` foi concluído: Seller (SELLER_ADMIN) validado em `/seller/reports/summary` e `/seller/reports/export` (HTTP 200, 1 invoice, 3504.54 SEK); Admin (PLATFORM_ADMIN) validado em `/admin/buyers` (4 buyers, mix APPROVED/PENDING/SUSPENDED) e `/admin/disputes` (3 disputes, mix OPEN/RESOLVED); todos `catalog.scope: demo`; nenhum dado alterado.
- Em 2026-05-21, `PORTFOLIO-01 - Production Evidence Pack` criado em `docs/portfolio/production-evidence-pack.md`: documento executivo de portfólio cobrindo problema de produto, arquitetura validada, evidência operacional por role (Buyer/Seller/Admin), incidente OPS-03A, caveats honestos, narrativa de demo e próximos passos recomendados.
- Em 2026-05-21, `UI-01A - Visual Baseline` definida em `docs/design/bio-loop-visual-baseline.md`: direção visual oficial B2B premium, tokens existentes do B6-08 preservados, gaps identificados por tela (tipografia, espaçamento, dados, navegação), mini design system (escala tipográfica, formatação de amounts SEK, status badges, cards, tabelas, estados empty/loading), telas prioritárias por ordem de implementação, critérios de screenshot pronta. Próxima task: UI-01B (aguarda autorização).
- Em 2026-05-21, `UI-01B1 - Landing + Login Visual Redesign` foi concluída: Claude Designer visual design (`bio-loop-screens-v2.jsx`) aplicado a Landing (`/`) e Login (`/login`). Hero zone com green gradient, StatusPanel estático à direita, workspace cards com colored bar + icon + stats chips, role segmented control e centered login card. Auth, CSRF, redirect e session logic preservados sem alterações. Gates: typecheck PASS, build PASS (14 static routes), test PASS. Changed files: `apps/web/app/globals.css` (+474/-1), `apps/web/app/page.tsx` (+148/-102), `apps/web/components/login-panel.tsx` (+75/-53). Commit pendente de autorização.

- Em 2026-05-22, `UI-01B2 - Buyer Priority Screens Visual Baseline` entrou em REVIEW local: visual baseline aplicado a buyer feed, auction detail, pickup queue e pickup detail sem alterar auth, CSRF, API calls, route guard, IDs ou mutacoes. Commit pendente de autorizacao do Trigger.
- Em 2026-05-22, `UI-01B3 - Seller/Admin/Billing Screens Visual Baseline` foi concluido em producao: commit 5b9a1f2, visual baseline aplicado a seller lots/results, seller reports/billing, admin buyers e admin disputes sem alterar auth, CSRF, API calls, mutations, route guard, IDs ou backend.
- Em 2026-05-22, `UI-01C - Mobile and Product Copy Polish` entrou em REVIEW local: polish responsivo aplicado ao header/nav/CTAs/mobile hero, role badges encurtados para linguagem de workspace, termos tecnicos visiveis convertidos para linguagem de produto, e assertions web/e2e alinhadas ao novo copy. Auth, rotas, credenciais demo, backend, API, DB, env, deploy e README nao foram alterados. Commit pendente de autorizacao do Trigger.
- Em 2026-05-22, `UI-01D - Login Desktop Layout Polish` entrou em REVIEW local: login compartilhado ganhou uma composicao desktop mais larga em duas colunas, painel contextual secundario e skip action integrada como link discreto. Tabs Buyer/Seller/Admin, credenciais demo, auth/session/redirects, backend, API, DB, env, deploy e README nao foram alterados. Typecheck, lint e test PASS. Commit pendente de autorizacao.
- Em 2026-05-22, `CI-01D - Stabilize Browser E2E after UI-01C Copy Polish` entrou em REVIEW local: 6 assertions E2E alinhadas ao copy humanizado de UI-01C. buyer-real-data.e2e.spec.ts linhas 39-41 e 53 passaram a usar `formatEnumLabel(pickupStatus)` em vez do enum raw. admin.e2e.spec.ts substituiu PENDING/APPROVED/OPEN/RESOLVED por Pending/Approved/Open/Resolved. `formatEnumLabel` adicionado a helpers.ts. Typecheck, lint e test PASS. Browser E2E nao rodou localmente (stack 3101/4101 down). Commit pendente de autorizacao.
- Em 2026-05-22, `AUTH-01B - Stabilize Demo Auth, E2E Login, and Role-Based Fetch Noise` entrou em REVIEW local: helper Browser E2E atualizado para tabs `buyer`/`seller`/`admin`, assertion de login expirada alinhada ao copy atual, fetch global de buyer feed limitado a sessao buyer e demo local documentada como Web `http://localhost:3002` + API `http://localhost:4000`. README e UI polish fino seguem bloqueados ate commit/autorizacao desta correcao.

## Nota historica

- este snapshot fecha o recorte ate o fim de `M8`
- o fechamento validado de `M9` foi consolidado depois em `docs/ops/BACKLOG2.md` e nos relatórios de `docs/ops/done/`
