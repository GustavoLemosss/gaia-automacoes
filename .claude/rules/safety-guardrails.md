# Guardrails de Segurança — GAIA Automações

Regras de proteção para qualquer integração com sistemas de cliente (Nuvemshop, edrone, WhatsApp, etc).
Objetivo: impedir alteração indevida de estoque/produto, disparo indesejado e dano a dado de produção —
tanto por erro humano quanto por decisão autônoma de agente de IA.

Aplica-se sempre que o trabalho envolver: credenciais de API de cliente, workflows em produção, ou disparo em massa.

## Princípio geral
Existem dois riscos diferentes, e cada um exige defesa própria:
1. **Build-time** — erro nosso enquanto construímos/testamos.
2. **Runtime** — o agente já em produção, decidindo sozinho, sem ninguém olhando na hora.

Toda proteção abaixo pensa nos dois.

## Camada 1 — Permissão na origem (mais forte que qualquer prompt)
- Todo token de API de cliente é criado com o **menor escopo possível** para a função.
- Agentes de atendimento (SAC) recebem **só leitura**: `read_orders`, `read_customers`, `read_products`.
- **Nunca** conceder `write_products`, `write_orders` a um agente conversacional. Se a origem não permite escrever, não existe cenário de acidente.
- Antes de criar qualquer credencial nova, perguntar: "o que este token faz no pior cenário?" — não só "o que ele precisa fazer no caso normal?".
- Escritas que existirem (ex: refletir opt-out na edrone) usam credencial própria, com escopo mínimo dedicado só àquela ação.

## Camada 2 — Limite de decisão do agente em produção
- O agente **nunca** chama endpoint de escrita, mesmo que o token permitisse por engano — isso fica reforçado no prompt de sistema como regra explícita, não implícita.
- Toda ação do agente é consulta (pedido, estoque, preço). Nenhuma "ação corretiva automática" (cancelar, editar, reembolsar).
- Pedido de alteração pelo cliente (cancelamento, troca, etc.) → **handoff humano**. O agente não tenta resolver sozinho.
- Se a intenção da mensagem não bate com nenhuma ação permitida, o agente não improvisa chamada de API — transfere para humano.

## Camada 3 — Disparo em massa (maior risco do projeto)
- **Nenhum lote sai sem gatilho humano explícito.** Sem cron autônomo disparando para toda a base sozinho, especialmente nas primeiras rodadas.
- **Teto de lote e ritmo é hardcoded no workflow** (ex.: máx. 200 contatos por lote, com delay entre lotes) — não é sugestão pro agente, é limite técnico que ele não ultrapassa.
- **Checar opt-out e dedupe imediatamente antes de cada envio individual**, não só na segmentação inicial (alguém pode ter saído entre a montagem da lista e o disparo).
- **Modo dry-run obrigatório antes do primeiro disparo real:** o workflow tem uma chave que faz logar o que seria enviado, sem enviar de fato.
- **Kill switch:** variável de ambiente / toggle no n8n que pausa qualquer disparo em andamento se algo parecer errado no meio do lote.

## Camada 4 — Separação build vs. produção

**Confirmado: Nuvemshop e edrone da Heatz NÃO têm sandbox.** Estratégia adotada: **"consulta apenas em produção"**.

- **GET é sempre seguro de testar direto na conta real** — leitura não altera nada. Toda a Fase 1 (SAC) é validável assim, porque o agente só consulta (pedido, estoque, preço).
- **Qualquer escrita (POST/PUT/PATCH) é bloqueada até homologação explícita.** No projeto, isso se resume ao reflexo de opt-out na edrone (Fase 2) e ao disparo em si — nenhuma dessas ações roda em teste automático solto; sempre com aprovação manual antes.
- **Nunca colar token/credencial de produção em texto puro numa sessão do Claude Code.** Usar variável de ambiente/referência (ver `CLAUDE.local.md`).
- Antes da primeira operação de escrita em lote: **exportar o estado atual** (ex.: lista de produtos/estoque, base de clientes) como backup, para comparação/rollback se algo sair errado.
- Workflow de desenvolvimento e workflow de produção são **separados e nomeados como tal** (`[Cliente] Função - DEV` vs `- PROD`, ver `n8n-conventions.md`), mesmo que ambos apontem pra mesma conta real (sem sandbox, o que muda é a permissão de escrita, não o ambiente).

## Camada 5 — Auditoria (para quando, não se, algo passar)
- Toda escrita real (mesmo as poucas permitidas, ex.: opt-out) grava **antes/depois** no Supabase — permite reverter ou explicar ao cliente o que aconteceu.
- Todo disparo grava status por contato (enviado/erro/opt-out/duplicado) — nunca "mandei pra N contatos e não sei quem recebeu o quê".

## MCP do n8n — regra específica
- Habilitar acesso MCP **só em workflows de desenvolvimento/teste**, nunca no workflow de produção do SAC ou de disparo.
- Debug de produção via MCP é **leitura de execução/erro**, nunca edição ao vivo.
- Mudança em workflow: sempre via **modo manual/unpublished** do MCP — só publica depois de revisão humana.
- Alterações que afetem produção seguem o fluxo: editar JSON no repo → revisar diff → importar manualmente no n8n (ver `n8n-conventions.md`).

## Créditos e custos reais (self-anneal com trava)
- Ao corrigir um erro sozinho (self-anneal), **nunca re-tentar automaticamente uma ação que gasta dinheiro real** sem confirmar antes: chamada OpenAI em escala, template Meta pago por conversa, disparo de WhatsApp em massa.
- Se o erro exigir retry que implica custo, parar e perguntar — não assumir que "tentar de novo" é seguro.

## Checklist antes de conectar qualquer API de cliente
- [ ] Token criado com escopo mínimo necessário (conferir se algum `write_*` desnecessário foi concedido)
- [ ] Ambiente de teste/sandbox identificado (ou definido como "consulta apenas em produção")
- [ ] Workflow marcado como DEV até homologação
- [ ] Dry-run testado antes de qualquer disparo real
- [ ] Kill switch existe e foi testado
- [ ] Backup do estado atual (estoque/produtos/base) feito antes da primeira operação em lote

## Onde vivem as chaves de API (3 camadas)

1. **Gerenciador de senha (Bitwarden)** — fonte da verdade. Único lugar atualizado ao trocar/revogar uma chave.
2. **Credencial do n8n** (Settings > Credentials) — onde os workflows de produção consomem a chave. O workflow referencia a credencial por nome/ID; o valor NÃO vai junto quando o JSON é exportado pro repo. Por isso é seguro versionar workflow JSON no Git.
3. **`.env` local** (gitignored, nunca committed) — só para testes/scripts do Claude Code fora do n8n (ex.: curl de teste numa API antes de montar o nó). Template em `.env.example`, sem valores reais.

Regra: `CLAUDE.local.md` aponta ("onde está a senha"), nunca guarda o valor. Quem guarda valor real pra uso local é o `.env`. Nenhum dos dois vai pro Git.
