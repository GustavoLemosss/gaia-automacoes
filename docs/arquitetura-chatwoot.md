# Arquitetura de Integração — Chatwoot + n8n (referência GAIA)

> Padrão de referência para agentes de IA que atendem via Chatwoot, extraído da engenharia reversa
> de dois conjuntos de fluxos reais: o agente **Bia** (By K, via UazAPI direta) e os **templates EA**
> (Atendimento/Suporte, SDR, Vendedor — via Chatwoot direto).
> Para o SAC Heatz, a arquitetura escolhida é **Chatwoot-first** (ver `heatz-plano-geral.md`).

---

## Decisão: Chatwoot-first (não UazAPI direta)

A Heatz vai operar o atendimento **dentro do Chatwoot** (é a plataforma que fica pra ela usar). Então:

```
[WhatsApp] ↔ [UazAPI] ←(integração nativa)→ [Chatwoot] ←(webhook automação)→ [n8n + IA]
```

- **UazAPI ↔ Chatwoot:** integração nativa da UazAPI (configurada uma vez no painel da UazAPI). Toda msg do WhatsApp vira conversa no Chatwoot; toda resposta enviada via API do Chatwoot sai no WhatsApp. **Não passa pelo n8n.**
- **Chatwoot → n8n:** via **Regra de Automação** do Chatwoot (a que o Gustavo já usa), não via Agent Bot. Dispara webhook em "Mensagem Criada" + "Tipo = Mensagem Recebida".
- **n8n → Chatwoot:** o agente responde chamando a **API do Chatwoot** (`Create Message`), não a UazAPI direto.

> Vantagem: todo recurso nativo do Chatwoot (etiquetas, atribuição, nota privada, prioridade) continua
> disponível pra equipe da Heatz, porque o bot age como mais um ator dentro do Chatwoot.

---

## Payload do webhook do Chatwoot — campos que importam

A Regra de Automação manda o corpo do evento. Campos usados (confirmados no template EA Atendimento):

| Variável | Caminho no payload | Uso |
| -------- | ------------------ | --- |
| ClienteNome | `body.messages[0].sender.name` | Nome do contato |
| ClienteTelefone | `body.meta.sender.phone_number` | Telefone (E.164) |
| ClienteEmail | `body.meta.sender.email` | E-mail (pode vir vazio) |
| CW-ContactID | `body.contact_inbox.contact_id` | ID do contato |
| CW-ConversationID | `body.messages[0].conversation_id` | ID da conversa (para responder/atualizar) |
| CW-MessageID | `body.messages[0].id` | ID da mensagem |
| CW-Inbox | `body.messages[0].inbox_id` | Inbox |
| CW-Account | `body.messages[0].account_id` | Conta |
| Mensagem | `body.messages[0].content` | Texto da mensagem |
| MessageType/URL-Arquivo | `body.messages[0].attachments[0].file_type` / `data_url` | Multimodal (áudio/imagem/doc) |
| **assignee** | `body.meta.assignee.id` | **Gate de estado — ver abaixo** |

---

## O gate de estado (handoff) — padrão elegante do template EA

**Este é o mecanismo mais importante e resolve a dúvida do handoff sem Redis nem chamada extra.**

O `Filtro_Inicial` barra o fluxo logo na entrada com duas condições (combinador AND):

1. `body.messages[0].sender.identifier` **notContains** `@g.us` → ignora mensagens de **grupo**.
2. `body.meta.assignee.id` **empty** → só segue se **nenhum humano está atribuído** à conversa.

**Tradução:** se um atendente humano já assumiu (assignee preenchido), o bot **não responde**. Se ninguém
assumiu (assignee vazio), o bot responde. E isso vem **de graça no próprio payload** — não precisa de
GET extra no Chatwoot.

> Isso substitui o mecanismo de Redis/pausa que o fluxo Bia (UazAPI direta) usava. É mais simples e o
> estado fica visível pra equipe na própria tela do Chatwoot.

---

## Handoff (tool `redirect_human`) — como o template EA faz

`redirect_human` é um `httpRequestTool` que faz **POST na conversa do Chatwoot** aplicando etiqueta:

```
POST {CW-Host}/api/v1/accounts/{CW-Account}/conversations/{CW-ConversationID}/labels
Body: { "labels": ["atendimento-humano", ...labels existentes] }
```

toolDescription: *"Transfere imediatamente o atendimento para um especialista humano quando necessário."*

A etiqueta `atendimento-humano` (variável `CW-EtiquetaRH`) marca a conversa. A partir daí:
- A equipe vê a etiqueta e assume (ao atribuir-se, o `assignee` preenche → o gate de estado pausa o bot).
- Dá pra combinar com atribuição direta a um time (ex.: Vendas) e nota privada com o resumo.

> **Para Heatz:** além da etiqueta, vale (a) atribuir ao time certo e (b) deixar **nota privada**
> (`Create Message` com `private: true`) com o resumo do atendimento — assim o atendente não pergunta tudo de novo.

---

## Envio de resposta (tool/nó `[CW] Envia Mensagem`)

```
POST {CW-Host}/api/v1/accounts/{CW-Account}/conversations/{CW-ConversationID}/messages
Body: { "content": "<texto da resposta>" }
```

Cuidado herdado do template: sanitizar o texto antes de enviar (escapar `\n`, trocar aspas/chaves que
quebram o JSON). O template faz `.replace` de `"`→`*` e `{`/`}`→`(`/`)` como proteção rústica — no nosso,
melhor montar o JSON com o próprio n8n (campo estruturado) em vez de string manual.

---

## Anatomia completa dos templates (o que reaproveitar)

Os 3 templates EA compartilham a mesma espinha e são **muito mais avançados** que um MVP:

| Recurso | Como aparece | Reaproveitar pra Heatz? |
| ------- | ------------ | ----------------------- |
| **RAG / base de conhecimento** | `vectorStoreSupabase` + `embeddingsOpenAi` (Supabase pgvector) | **Sim** — ideal pra FAQ da Heatz: em vez de enfiar tudo no prompt (como o Bia fez), indexar a FAQ como vetores e o agente busca. Escala melhor. |
| **Memória** | `memoryRedisChat` (Redis) | Sim |
| **Buffer/debounce** | variável `BufferDelay` (7s no atendimento, 1s no SDR/vendedor) + `Wait` | Sim — agrupa várias bolhas do cliente antes de responder |
| **Output estruturado** | `outputParserStructured` + `outputParserAutofixing` | Sim — resposta do agente vem em JSON validado (ex.: `output.mensagens`), com autocorreção se vier malformado |
| **Multimodal** | `extractFromFile`, `openAi` (transcrição/visão) | Sim |
| **Gate de estado (assignee)** | `Filtro_Inicial` | **Sim — peça central do handoff** |
| **Handoff por etiqueta** | `redirect_human` | Sim |
| **Envio via Chatwoot API** | `[CW] Envia Mensagem` | Sim |
| **Tools de CRM** | `crm_novolead`, `crm_qualificado`, etc. (SDR/Vendedor) | **Não no SAC** — são de fluxo de vendas. Guardar pra quando/se a Heatz quiser SDR. |
| **Google Calendar / MCP** | SDR template | Não no SAC |

---

## Arquitetura final do SAC Heatz (síntese)

```
[Chatwoot Regra de Automação: Msg Criada + Recebida] → webhook n8n
   ↓
[Fluxo_Variaveis: extrai CW-*, Cliente*, Mensagem, assignee]
   ↓
[Filtro_Inicial]
   ├── sender.identifier contém @g.us (grupo) → PARA
   ├── meta.assignee.id preenchido (humano assumiu) → PARA
   └── senão → segue
   ↓
[Buffer/debounce (Wait + BufferDelay)] — agrupa bolhas
   ↓
[MessageType → texto / áudio(transcrição) / imagem(visão)] → Merge
   ↓
[Agente IA (GPT-4o)]
   ├── Memória: Redis
   ├── Conhecimento: Supabase pgvector (FAQ Heatz indexada)  ← decisão nova vs Bia
   ├── Output: parser estruturado (JSON validado)
   └── Tools:
        • verificar_pedido (Nuvemshop GET /orders, API 2025-03)
        • buscar_produto (Nuvemshop GET /products)
        • redirect_human (Chatwoot: label atendimento-humano + assign time + nota privada)
   ↓
[Split em bolhas] → [Wait] → [CW] Envia Mensagem (Chatwoot API)
```

---

## Diferenças-chave vs o spec anterior (fase1-agente-tools-spec.md)

O spec anterior foi feito só com o fluxo Bia (UazAPI direta). Com os templates EA, muda:

1. **Handoff:** de "flag de pausa no Redis" → para **gate `assignee` + etiqueta** (nativo Chatwoot). Mais robusto.
2. **Entrada/saída:** de "webhook UazAPI + UAZAPI Envia" → para **webhook Chatwoot + Chatwoot API**.
3. **Conhecimento:** de "FAQ embutida no prompt" (Bia) → para **RAG com Supabase pgvector** (templates EA). Escala melhor pra FAQ grande.
4. **Output:** adicionar **parser estruturado** (mais confiável que texto solto).

## Pendências (mesmas de antes, + específicas de Chatwoot)
- [ ] FAQ da Heatz (agora: indexar como vetores no Supabase, não só colar no prompt)
- [ ] Confirmar acesso à API do Chatwoot da Heatz (host, account_id, token de agente/bot)
- [ ] Definir etiquetas de handoff (ex.: `atendimento-humano`, `venda-quente`, `reclamacao`)
- [ ] Definir time/inbox de destino da transferência (ex.: time Vendas)
- [ ] Atualizar URL Nuvemshop pra API 2025-03 (templates ainda usariam v1)
- [ ] Confirmar UazAPI↔Chatwoot nativa ativa no número SAC da Heatz
