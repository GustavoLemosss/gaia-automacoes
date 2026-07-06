# Cliente: Heatz

Contexto do cliente e resumo técnico das integrações. Os guias completos de API estão no Drive
(pasta `GAIA - Projeto Heatz / 03_Escopo_Tecnico`): `Guia_API_edrone_Heatz` e `Guia_API_Nuvemshop_Heatz`.

## Visão geral
- **Negócio:** e-commerce (loja Nuvemshop).
- **CRM/Marketing:** edrone.
- **Contratado (2 projetos):**
  1. **SAC 24/7 no WhatsApp** — agente responde pedido, frete/status, estoque/preço; transfere casos quentes/reclamações para humano.
  2. **Reativação de ~7.000 inativos** — campanha inteligente de disparo no WhatsApp (ver `specs/heatz-reativacao.md`).
- **Comercial:** R$ 7.500 setup (Projeto 1: R$ 3.000 · Projeto 2: R$ 4.500) + R$ 1.200/mês manutenção. Tokens de IA por repasse; mensagens Meta por conta da Heatz.

## Stack de integração
```
Nuvemshop (loja) ──sync nativo──> edrone (CRM/marketing)
        │                              │
        └──── API REST ────> n8n (GAIA) <──── API/automação ────┘
                                 │
                    Supabase + Redis + OpenAI + UazAPI (WhatsApp)
```

## edrone — pontos que importam
- API principal: **Trace API** (`POST https://api.edrone.me/trace`, form-urlencoded, snake_case) — serve para **enviar** eventos (order, subscribe, order_cancel), não para ler base.
- Autenticação por `app_id` (pegar no Mission Control).
- Webhook `subscription_status_changed` (edrone → nós) para refletir opt-out.
- ⚠️ **Lacuna:** a doc pública de dev **não** expõe endpoint REST para LER/exportar a base de clientes. Saída provável: export CSV do Mission Control OU disparo rodando dentro da própria edrone.
- ⚠️ **Nuvemshop sincroniza automático com a edrone** (produtos e pedidos via webhook nativo) — sem feed manual.

## Nuvemshop — pontos que importam
- Base URL: `https://api.tiendanube.com/2025-03/{store_id}` — REST, JSON, snake_case.
- Auth: OAuth2, **token não expira**. Guardar `access_token` + `store_id` (user_id).
- **Header `User-Agent` é obrigatório** em toda request (sem ele = 400).
- Rate limit: 2 req/s (×10 em planos Next/Evolution). Tratar 429 e 402 (loja inadimplente).
- Recursos-chave:
  - **Order** — SAC: `GET /orders?q={numero|email}` + `GET /orders/{id}?aggregates=fulfillment_orders` (rastreio).
  - **Customer** — reativação: `GET /customers` traz `total_spent`, `last_order_id`, `accepts_marketing`, `updated_at`.
  - **Product** — estoque/preço em `variants[].stock` / `variants[].price` (nome é objeto por idioma → usar `.pt`).
- Webhooks (Nuvemshop → n8n): `order/paid`, `order/fulfilled`, `customer/updated`, etc. Payload traz só `{store_id, event, id}` → buscar detalhe via GET. Validar HMAC `x-linkedstore-hmac-sha256`. Ser idempotente.
- ⚠️ **`Customer.phone` costuma vir null** → telefone confiável está no pedido (`Order.contact_phone`). Cruzar Customer + último Order.
- ⚠️ **LGPD obrigatório:** se guardarmos dados no Supabase, honrar webhooks `store/redact`, `customers/redact`, `customers/data_request`.

## Decisão de arquitetura (a Nuvemshop resolve a lacuna da edrone)
A base de 7k pode sair direto da **Nuvemshop** (`GET /customers`), que entrega os campos de segmentação de inatividade — sem depender de export da edrone. Isso torna o **n8n (GAIA) a fonte de verdade** da reativação. Confirmar no kickoff, mas é o caminho preferido.

## Acessos necessários (kickoff)
Ver checklists nos dois guias do Drive. Resumo:
- Nuvemshop: app (`client_id`/`client_secret`), scopes `read_orders`+`read_customers`+`read_products`, `access_token`+`store_id`, plano da loja (define rate limit).
- edrone: `app_id`, acesso ao Mission Control.
- WhatsApp: número oficial confirmado, definição da equipe que recebe transferências.

## Links
- Guias completos: Drive → `GAIA - Projeto Heatz / 03_Escopo_Tecnico`
- Nuvemshop API: https://tiendanube.github.io/api-documentation/resources
- edrone dev docs: https://docs.edrone.me/
