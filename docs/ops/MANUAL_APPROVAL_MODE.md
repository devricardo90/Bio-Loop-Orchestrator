# MANUAL_APPROVAL_MODE.md

> Subordinado a `docs/FONTE-DA-VERDADE.md` (§8.4, §9, §15). Em caso de divergência, a Fonte da Verdade prevalece.

## Regra
O agente NAO inicia nenhuma tarefa sem aprovacao explicita do Owner. A fila operacional e o Jira (projeto BIO).

### Estados do agente
- IDLE: aguardando selecao/aprovacao
- EXECUTING: executando a tarefa atual (Jira: `Em andamento`)
- REPORTING: tarefa em REVIEW, aguardando decisao do Owner (Jira: `Revisar`)
- BLOCKED: impedimento tecnico apos 3 tentativas sem progresso; registrar causa e pedir intervencao (Jira: `BLOCKED`)

### Regra de avanco (gatilho)
O unico gatilho para iniciar uma tarefa e:
- Owner responde: "SIM, pode iniciar <ID ou chave BIO>" (ou equivalente explicito)

Cada operacao posterior tem o seu proprio gate (FdV §15): REVIEW, commit, push, merge e deploy. Aprovar uma nao aprova a seguinte.

### Formato obrigatorio de mensagem ao final de cada etapa
**[<ESTADO>] <CHAVE BIO> / <ID> <nome curto>** — estados: REVIEW_READY, LOCAL DONE, REMOTE DONE, BLOCKED
- Resumo (3-6 bullets)
- Arquivos criados/modificados
- Validacoes executadas, com codigo de saida real
- Gate aplicado e resultado
- Riscos / pendencias
- Branch, SHA e `git status` (quando houver commit)

Pergunta final: o proximo gate pendente, nomeado explicitamente (por exemplo, "Aprova o commit local de <arquivos> na branch <branch>?").
