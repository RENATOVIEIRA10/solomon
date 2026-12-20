# AGENTS.md - SOLOMON

## Identidade do projeto

- **Nome:** SOLOMON - oráculo de seguros de vida para corretores
- **Stack:** Next.js 16 + TypeScript + Postgres/pgvector (Supabase) + Claude API
- **Deploy:** Vercel (branch `master` -> `app/`) + PM2 VPS dev
- **Repo:** github.com/RENATOVIEIRA10/solomon (branch `master`)

## Estrutura

```text
app/
├── src/
│   ├── app/api/       - API routes Next.js (ask, compare, pre-sinistro)
│   └── services/rag/  - pipeline RAG: answer.ts, compare.ts, llm.ts, rate-lookup.ts
├── scripts/           - crawlers, ingestão, dedup
└── supabase/          - migrations, functions
```

## Comandos importantes

```bash
cd app && npm run dev    # Next.js dev
cd app && npm run build  # build produção
cd app && eslint .       # lint
```

## Arquitetura dos 3 trilhos

1. **Cotação determinística** (`rate-lookup.ts`) - fast-path zero LLM, F=1.00
2. **Oráculo conceitual** (`answer.ts` + `llm.ts`) - RAG pgvector + Claude Haiku 4.5
3. **Pré-sinistro** (`pre-sinistro.ts`) - Claude Sonnet 4.6, alta consequência jurídica

## Áreas críticas

- **RAG pipeline:** qualquer mudança em `match_documents()` RPC afeta todos os 3 trilhos
- **Embeddings:** `nomic-embed-text` local - mudança de modelo invalida base de 16k+ chunks
- **Schema migrations:** seguir SSoT `supabase migration new` com timestamp - nunca editar baseline
- **rag_exclude flag:** 65 chunks cod1645 marcados `rag_exclude`; o RPC `match_documents` JÁ filtra `metadata->>'rag_exclude' <> 'true'` (migration 20260423180000 — nota antiga de "bug conhecido" estava desatualizada)
- **Baseline Ragas:** F=0.717 / AC=0.414 / CP=0.531 - não trocar stack LLM sem re-baseline

## LLMs em uso

- Haiku 4.5 -> oráculo (latência, custo)
- Sonnet 4.6 -> pré-sinistro (qualidade, jurídico)
- `nomic-embed-text` -> embeddings (local, gratuito)

## Regras de revisão

- Mudanças em RAG/embeddings/schema -> adversarial-review obrigatório
- Mudanças em `pre-sinistro.ts` -> adversarial-review (consequência jurídica)
- Novos crawlers/ingestão -> review normal + verificar dedup
- Mudanças no frontend -> review normal

## Publica primeiro, sempre (regra global do Renato, 20/12/2026)

Vale para **todos os produtos e agentes**, inclusive **tela nova** e **mudança de banco** (fica removida qualquer exceção antiga que exigia suíte completa de testes antes de publicar tela nova ou banco):

- **Publica primeiro, sempre:** nenhuma suíte completa de testes trava a publicação antes. Revisão da versão exata (SHA) e teste rápido podem continuar, mas sem travar a publicação.
- **Validação na conta demo:** a conta demo / de demonstração existe para isso — depois de publicado, entre na conta demo e confira se deu certo fazendo smoke na tela real.
- **Teste completo só depois:** teste completo roda só depois de publicado, se precisar; se der problema, corrige/refaz (ou volta pelo caminho de rollback).
- **Segurança em produção:** produção mantém cópia/backup do banco antes da mudança e caminho de volta (rollback) conhecido.

## Notas operacionais e de produto (consolidado do CLAUDE.md)

- **Deploy e webhook:** Vercel (`app-atalaia.vercel.app`) a partir de `app/` na branch `master` (não criar `main`) — webhook SEMPRE Vercel, nunca VPS. PM2 dev na VPS: `solomon-web` (`next dev -p 3004`).
- **API routes principais:** `POST /api/ask`, `POST /api/ask/stream` (SSE), `POST /api/pre-sinistro`, `POST /api/webhook/whatsapp`, `POST /api/compare`.
- **Provider LLM (OpenRouter-first):** OpenRouter é a chave primária em `app/src/services/rag/llm.ts` (guardrail `[CREDIT-ALERT]` para 402/créditos); chat/oráculo/stream usa `anthropic/claude-haiku-4.5` (fallback Anthropic direto -> Gemini 2.5 Flash -> GPT-4o-mini); compare e pré-sinistro usam `google/gemini-2.5-flash` via OpenRouter (env-overridable).
- **Dependências sensíveis:** `pgvector`, `pdf-parse` e `react-pdf` exigem atenção em atualizações; teste rápido/build pode rodar sem travar a publicação, e eval Ragas (`app/eval/ragas/run_eval.py`, 49 perguntas) roda depois de publicado quando precisar (na VPS).
- **Migrations Supabase:** criar em `app/supabase/migrations/<YYYYMMDDHHMMSS>_<nome>.sql`, aplicar e versionar, mantendo cópia/backup do banco antes e caminho de volta conhecido em produção.
- **Scoreboard e ingestão:** `STATUS.md` na raiz é o scoreboard canônico; scripts de ingestão em `app/scripts/` (`ingest-opin.ts`, `crawl-pdfs-playwright.ts`, `crawl-sites.ts`, `generate-missing-embeddings.ts`, `crawl-news.ts`).
- **Idioma:** português (código e termos técnicos em inglês).

## Homologação não é etapa de rotina (regra global do Renato, 20/12/2026)

Com produção e conta demo, **homologação não é etapa de rotina**: publicar em homologação e depois em produção só atrasa e gasta token.

- **Fluxo de rotina:** publicar direto em produção, com revisão da versão exata (SHA) e teste rápido (sem travar a publicação), cópia/backup do banco antes e caminho de volta (rollback). Depois de publicado, smoke na tela real com a conta demo; se quebrar, corrige e republica. Teste completo só depois, se precisar.
- **Homologação só como exceção:** mudança arriscada de banco ou migração, ou quando o risco justificar de verdade. **Não duplicar prova nos dois ambientes sem motivo.**
- **Continuam valendo as regras anteriores:** publica primeiro, sempre (inclusive tela nova e mudança de banco); smoke na conta demo depois de publicado; e CI do GitHub nos repositórios privados desligado até janeiro (billing bloqueado).
