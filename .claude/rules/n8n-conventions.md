# Convenções n8n — GAIA Automações

Padrões para construir e revisar workflows n8n. Aplica quando o trabalho envolve n8n.

## Nomenclatura
- **Workflow:** `[Cliente] Função - Ambiente` → ex: `Heatz SAC - PROD`, `VT Multinaves SDR - DEV`.
- **Nó:** verbo + objeto, em PT-BR → `Buscar Pedido Nuvemshop`, `Validar Telefone`, `Enviar WhatsApp`. Nunca deixar `HTTP Request1`, `Set2`.
- **Tag:** por cliente (`heatz`, `vt-multinaves`) e por tipo (`sac`, `sdr`, `reativacao`, `relatorio`).

## Estrutura padrão de workflow
1. **Trigger** (Webhook / Cron / n8n Trigger)
2. **Validação de entrada** — checar campos obrigatórios; se faltar, sair cedo com erro tratado.
3. **Idempotência** — dedupe por ID antes de processar (ver seção abaixo).
4. **Lógica principal**
5. **Log no Supabase** — sempre registrar resultado (sucesso E erro).
6. **Resposta / ação final**

## Tratamento de erro (obrigatório)
- Ativar **Error Workflow** global ou usar nó **Error Trigger** dedicado por cliente.
- Em cada `HTTP Request` crítico: configurar **Retry On Fail** (ex: 3 tentativas, 2s de intervalo) e **Continue On Fail** quando fizer sentido, tratando o erro no ramo seguinte.
- Nunca deixar um ramo de erro silencioso: sempre logar no Supabase + notificar (ex: mensagem no WhatsApp interno / ClickUp).

Exemplo de padrão num nó Code após um HTTP que pode falhar:
```javascript
// Trata resposta de API externa com fallback
const res = $input.first().json;
if (!res || res.error || $input.first().json.statusCode >= 400) {
  return [{ json: {
    status: 'erro',
    origem: 'nuvemshop_get_order',
    detalhe: res?.error ?? 'sem resposta',
    ts: new Date().toISOString()
  }}];
}
return [{ json: { status: 'ok', data: res } }];
```

## Idempotência de webhook
Assumir que o mesmo evento chega mais de uma vez e fora de ordem.
- Extrair um ID único do payload (ex: `event + id` da Nuvemshop, `messageId` da UazAPI).
- Checar no Supabase (ou Redis) se já foi processado; se sim, responder 2XX e sair.
- Só então processar. Sempre buscar o estado atual via GET em vez de confiar no conteúdo do webhook.

```javascript
// Chave de idempotência
const evt = $json.event;          // ex: "order/paid"
const id  = $json.id;             // id do recurso
const chave = `${evt}:${id}`;
// -> consultar tabela processed_events no Supabase antes de seguir
```

## WhatsApp (UazAPI / Evolution)
- **Responder rápido ao webhook** (2XX em segundos); processar pesado de forma assíncrona.
- Normalizar telefone para E.164 (`+55DDDNUMERO`) antes de enviar.
- Respeitar **janela de conversa** e **opt-out**: se o contato pediu para sair, marcar no Supabase e não disparar mais.
- Memória de conversa: usar Redis com TTL por `sessionId` (telefone), não estado em memória do nó.
- Rate: espaçar disparos em massa (reativação) para não queimar o número. Nunca disparar 7k de uma vez — usar lote + delay.

## Supabase
- Toda tabela com `created_at` / `updated_at` (timestamptz) e `cliente` (para multi-tenant).
- Tabela mínima de log: `execution_logs (id, workflow, cliente, status, payload jsonb, erro text, created_at)`.
- Tabela de idempotência: `processed_events (chave text primary key, created_at)`.
- Usar a credencial Supabase do n8n; nunca colar a service_role key no nó.

## OpenAI
- Modelo padrão: **GPT-4o** para conversa/SDR; **GPT-4.1** quando precisar de mais raciocínio/contexto longo.
- Sempre setar `temperature` explícito (SDR: 0.3–0.6; criativo: 0.7–0.9).
- Prompt do agente vive em arquivo versionado (`docs/clientes/<cliente>.md` ou nó fixo documentado), não espalhado.
- Tratar timeout e resposta vazia com fallback (mensagem genérica + transferência para humano).

## Segurança e ambiente
- Nunca versionar export de workflow com credencial embutida — limpar antes de commitar.
- Prefixar workflows de teste com `DEV`; não apontar `DEV` para número/base de produção.
- Antes de ativar em PROD: confirmar cliente, número, base de dados e destinatário das transferências.

## Ao me pedir um workflow novo
1. Mostrar o **desenho do fluxo** (nós na ordem) antes de gerar o JSON.
2. Listar credenciais/variáveis necessárias.
3. Só então gerar o JSON de import do n8n, já com nós nomeados em PT-BR e tratamento de erro.
