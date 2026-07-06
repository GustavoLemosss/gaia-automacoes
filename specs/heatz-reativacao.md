# Spec — Heatz | Projeto 2: Reativação de Inativos

Campanha inteligente de reativação de ~7.000 compradores inativos via WhatsApp.
Contexto do cliente em `docs/clientes/heatz.md`.

## Objetivo
Reengajar clientes que compraram e pararam, gerando recompra, com disparo personalizado por WhatsApp — respeitando opt-in/opt-out e sem queimar o número.

## Fonte da base
**Nuvemshop** (`GET /customers`, paginado). Preferida sobre a edrone porque expõe os campos de segmentação direto via API. Materializar no Supabase.

Campos usados: `id`, `name`, `email`, `phone`, `total_spent`, `last_order_id`, `accepts_marketing`, `updated_at`.

## Arquitetura do fluxo (n8n)
```
[1. Ingestão — 1x no setup]
   GET /customers?per_page=200 (paginar até esgotar; respeitar 2 req/s)
   → para cada last_order_id: GET /orders/{id} → data da última compra (created_at/paid_at)
   → resolver telefone: Customer.phone || Order.contact_phone (normalizar E.164)
   → gravar em Supabase (tabela heatz_clientes)

[2. Segmentação]
   → inatividade: sem compra há > X meses (definir X)
   → accepts_marketing = true (compliance — obrigatório)
   → telefone válido presente
   → faixa de total_spent (priorizar maior valor primeiro)

[3. Montagem da mensagem]
   → template por segmento (recência + valor)
   → (fase 2, opcional) Recommend API edrone para sugerir produto

[4. Disparo]
   → UazAPI/Evolution, em LOTES com delay (nunca 7k de uma vez)
   → registrar status de envio no Supabase

[5. Resposta / opt-out]
   → quem responder → rotear (interessado = humano/SAC; sair = opt-out)
   → opt-out: marcar no Supabase + refletir na edrone (subscribe status=0)

[6. Manutenção]
   → webhooks Nuvemshop (customer/updated, order/paid) mantêm a base viva
```

## Tabelas Supabase (mínimo)
```sql
heatz_clientes (
  id, nome, email, telefone_e164, total_spent numeric,
  last_order_id, ultima_compra timestamptz, accepts_marketing bool,
  segmento text, opt_out bool default false,
  created_at timestamptz, updated_at timestamptz
)

heatz_disparos (
  id, cliente_id, template text, status text,   -- enviado/entregue/respondido/erro
  enviado_em timestamptz, respondido_em timestamptz, created_at timestamptz
)

processed_events (chave text primary key, created_at timestamptz)  -- idempotência webhook
```

## Regras (não negociáveis)
- **Compliance:** só dispara para `accepts_marketing = true`. Opt-out respeitado na hora e refletido na edrone.
- **Anti-ban:** lotes + delay entre disparos; aquecer ritmo; nunca disparar a base inteira de uma vez.
- **Idempotência:** dedupe de webhook por `event+id`; buscar estado atual via GET.
- **Telefone:** sempre E.164 (`+55DDDNUMERO`); descartar registro sem telefone válido.
- **Erro/timeout:** todo passo com tratamento + log no Supabase; falha de envio não pode travar o lote.

## Decisões em aberto (resolver no kickoff)
- [ ] **X meses** que define "inativo" (sugestão inicial: 6 meses — validar com a Heatz).
- [ ] Disparo roda **no nosso n8n** (preferido) ou **dentro da edrone**? Confirmar.
- [ ] Número de WhatsApp: usa o de atendimento atual ou número novo/dedicado pra campanha?
- [ ] Volume/ritmo diário de disparo aceitável pro número (define duração da campanha).
- [ ] Oferta/gatilho da mensagem (desconto? novidade? frete?) — alinhar com o comercial da Heatz.
- [ ] Confirmar se `GET /customers` retorna ~7.000 (`x-total-count`) e qualidade dos telefones.

## Sequência de execução
1. Acessos (Nuvemshop token+store_id, número WhatsApp, equipe de transferência)
2. Ingestão da base → Supabase + auditar qualidade (quantos têm telefone/aceite)
3. Definir segmentos e templates com a Heatz
4. Piloto com um lote pequeno (ex: 100-200) e medir resposta/entrega
5. Escalar em lotes até cobrir a base
6. Acompanhar métricas (entrega, resposta, recompra) no Supabase
