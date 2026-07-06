# GAIA Automações — Contexto do Projeto

Repositório de automações e agentes de IA da GAIA Automações (Gustavo & Ana).
Este arquivo é o índice. Regras profundas ficam em `.claude/rules/`. Specs por projeto em `specs/`.

## O que é
Automações e agentes SDR de WhatsApp, com foco em **concessionárias de veículos** e **clínicas estéticas**.
Produto core: agente SDR de WhatsApp para o setor automotivo.

## Stack
- **Orquestração:** n8n (self-hosted em `n8n.gaiaautomacoes.com.br`), Make.com
- **Dados:** Supabase (Postgres), Redis (cache/fila/memória de conversa)
- **WhatsApp:** UazAPI / Evolution API
- **IA:** OpenAI (GPT-4o / GPT-4.1)
- **Apoio:** Airtable, Google Sheets, ClickUp, Notion, GitHub

## Onde as coisas ficam
- `.claude/rules/` — convenções técnicas (n8n, Supabase, WhatsApp)
- `docs/` — stack detalhada e contexto por cliente (`docs/clientes/`)
- `specs/` — o que construir por projeto (um arquivo por projeto)
- `CLAUDE.local.md` — secrets e URLs locais (NÃO versionado)

## Regras invariáveis
- **Idioma:** respostas, comentários de código e documentação em **PT-BR**.
- **Direto ao ponto:** sem enrolação, sem teoria genérica. Exemplo prático > explicação longa.
- **Plano antes de executar:** para qualquer tarefa complexa (novo workflow, migração, mudança em produção), mostre o plano e espere OK antes de tocar em algo.
- **Toda automação n8n:** tem tratamento de erro explícito + log de execução no Supabase. Nunca deixar fluxo sem catch.
- **Idempotência:** todo webhook/trigger externo deve ser idempotente (dedupe por ID). Assuma que mensagens chegam duplicadas e fora de ordem.
- **Secrets:** nunca hardcode token, API key ou senha em workflow, código ou arquivo versionado. Usar credenciais do n8n / variáveis de ambiente / `CLAUDE.local.md`.
- **LGPD:** dados de cliente final (concessionária/clínica) são sensíveis. Não expor em log em texto puro além do necessário; respeitar opt-out.
- **Antes de mudar produção:** confirmar em qual ambiente está (dev vs prod) e quem é o cliente afetado.

## Quem está falando
- **Gustavo** — execução técnica, automações, calls de venda. Contexto técnico (n8n, código, arquitetura).
- **Ana** — prospecção, comercial, conteúdo de Instagram. Quando for ela, o contexto muda para **marketing e vendas**, não técnico.
