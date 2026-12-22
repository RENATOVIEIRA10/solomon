<p align="center">
  <img src="assets/hero.svg" alt="Solomon, copiloto para corretores de seguro de vida, com estrela de quatro pontas entre dois pilares" width="100%">
</p>

<p align="center">
  <a href="https://solomon-tau.vercel.app"><img alt="Demo" src="https://img.shields.io/badge/demo-abrir-B8933A?style=flat-square"></a>
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-0A0A0A?style=flat-square">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-app-0A0A0A?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="Postgres com pgvector" src="https://img.shields.io/badge/Postgres-pgvector-0A0A0A?style=flat-square&logo=postgresql&logoColor=white">
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#project-status">Status</a> ·
  <a href="#em-português">Português</a>
</p>

# Solomon

Solomon is an AI copilot for **life-insurance brokers in Brazil**. A broker asks, in everyday Portuguese, whether a coverage exists, what a clause excludes, or what a premium looks like. Solomon answers from the insurer's own general conditions (condições gerais), and it shows the clause it used.

The product is a [Next.js](https://nextjs.org/) app: a broker dashboard, a WhatsApp webhook, and a retrieval pipeline over Postgres with [pgvector](https://github.com/pgvector/pgvector). It is a laboratory-stage project from [Aurios](https://aurios.dev).

A hosted demo is at [solomon-tau.vercel.app](https://solomon-tau.vercel.app). The app's default public site URL in code is [app-atalaia.vercel.app](https://app-atalaia.vercel.app).

Author: [Renato Vieira](https://www.linkedin.com/in/reenato-vieiraa).

## The problem

General conditions for Brazilian life products are long PDFs. The useful answer is usually one clause: a waiting period (carência), an exclusion, a definition of disability, or a row in a premium table. Brokers need that answer while they are with a client, and they need to check the source before they repeat it.

Solomon is built for that moment. It is not a consumer quote engine and it does not replace the insurer's claim decision.

## What it does

| Path | What happens | Model call |
| --- | --- | --- |
| Premium question | Reads the insurer rate table and returns the figure with its source page | No |
| Coverage question | Hybrid retrieval over general conditions, then an answer with clause citations | Yes |
| Comparison | Two or three insurers side by side: coverages, exclusions, waiting periods | Yes |
| Pre-claim | Covered, not covered, or risk, with a document checklist. Off by default | Yes |
| WhatsApp | Same ask pipeline through a webhook, with deduplication | Depends on the question |

These are the paths that exist in this repository.

**Quoting from rate tables.** When a question is about a premium, rate, or price, `rate-lookup.ts` reads `insurer_rate_tables` and returns the figure with the source page. That path does not call a language model. Checked-in parsers load sheets for MAG and Prudential; any other insurer answers this way only after its rows are loaded.

**Coverage questions, with citations.** Other questions go through hybrid retrieval: an embedding search (`match_documents` on pgvector) plus a lexical search, an optional [Cohere](https://cohere.com/) rerank, then a model. The answer cites sources as `[N]` and ends with a "fontes e limitações" section. A glossary rewrites broker slang (IPA, DIT, majorada, and so on) before search. If `GEMINI_API_KEY` is set, a second step rewrites the question into formal policy language.

**Side-by-side comparison.** `/comparador` and `POST /api/compare` take two or three insurers and a product type, retrieve conditions for each, and return a structured comparison (coverages, exclusions, waiting periods).

**Pre-claim support.** `/pre-sinistro` and `POST /api/pre-sinistro` read an event against the policy wording and return a verdict (`COBERTO`, `NAO_COBERTO`, or `RISCO`), a rationale, a document checklist, and citations checked against the retrieved text. The route stays **off** unless `PRE_SINISTRO_ENABLED=true`. The screen is still linked in the app; with the flag off the API responds `503`.

**Broker workspace.** Signed-in brokers get chat (including a streaming route), clients, a searchable knowledge base, alerts, profile, plans, and a WhatsApp page. Signup and checkout can go through Asaas. Privacy and terms pages record LGPD consent. The app is a PWA (manifest, icons, offline page).

**WhatsApp.** `POST /api/webhook/whatsapp` accepts messages from Kapso or Evolution, deduplicates them, and answers through the same ask pipeline.

**Ingestion.** `app/scripts/ingest-opin.ts` pulls Open Insurance Brazil participants. `crawl-sites.ts` and `crawl-pdfs-playwright.ts` collect PDFs from insurer sites that are not fully covered there (including MAG, MetLife, and Azos). `crawl-news.ts` indexes articles from CQCS, Segs, and Sonho Seguro. `generate-missing-embeddings.ts` backfills vectors.

A domain guard refuses questions that are clearly about auto, home, or travel insurance. A claim guard keeps concrete "is this loss covered?" verdicts off the general chat path.

## Architecture

<p align="center">
  <img src="assets/architecture.svg" alt="Fluxo do Solomon: pergunta, guardas, tabela ou busca híbrida e resposta com fonte citada" width="100%">
</p>

Chat and streaming use **Claude Haiku 4.5** through OpenRouter (`anthropic/claude-haiku-4.5`). If that call fails, the code tries the Anthropic SDK, then Gemini 2.5 Flash, then GPT-4o-mini. Comparison defaults to **Gemini 2.5 Flash**. Pre-claim defaults to **Claude Sonnet 4.6** (`PRE_SINISTRO_MODEL`). Embeddings are **OpenAI `text-embedding-3-small`**, 1536 dimensions. Langfuse tracing is optional and fails open.

## Repository layout

```text
app/                  Next.js 16 app (this is what you run)
  src/app/            Routes: dashboard, chat, API, webhooks
  src/services/rag/   Ask, compare, pre-claim, retrieval, models
  scripts/            Ingestion, audits, and most unit scripts
  eval/ragas/         Ragas harness and the question set
  supabase/migrations SQL, applied in filename order
docs/                 Design notes, audits, and older plans
scripts/              Rate-sheet parsers and a maintainer push helper
```

`AGENTS.md` and `CLAUDE.md` are notes for coding agents. Where they disagree with the code, trust the code. A map of `docs/` is in [docs/README.md](docs/README.md).

## Quickstart

You need **Node.js 20.9 or newer** (CI uses Node 24), npm, and a Postgres database with pgvector. Supabase is what the app is written against. This repo does not ship a local Supabase config, so create a project (or a local Postgres) and apply the SQL yourself.

```bash
cd app
npm ci
cp .env.example .env.local
```

Fill `.env.local` with your own keys. Placeholders in `.env.example` are not credentials.

1. Set `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`.
2. Apply every file in `app/supabase/migrations/` in filename order. Do not edit `20260422180000_baseline_snapshot.sql`; add a new migration instead. See [app/supabase/migrations/README.md](app/supabase/migrations/README.md).
3. Set `OPENAI_API_KEY` (embeddings) and `OPENROUTER_API_KEY` (chat). The other model keys are fallbacks.
4. Start the app:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Sign-up uses Supabase Auth. Chat returns answers only after documents and embeddings exist. An empty database loads the UI and searches nothing.

Useful optional keys, all documented in [app/.env.example](app/.env.example):

| Key | Role |
| --- | --- |
| `COHERE_API_KEY` | Rerank retrieved clauses |
| `GEMINI_API_KEY` | Enables LLM query expansion; also a JSON fallback |
| `PRE_SINISTRO_ENABLED` | Must be `true` to turn the pre-claim API on |
| `ANTHROPIC_API_KEY` | Direct fallback when OpenRouter fails |
| `WHATSAPP_*` | Inbound WhatsApp webhook |
| `ASAAS_*` | Plan checkout. Defaults to the Asaas sandbox URL |
| `LANGFUSE_*` | Tracing |

To run the dev server under PM2 the way the ops file describes, from the repo root: `pm2 start ecosystem.config.js` (port 3004).

Loading a corpus is a separate step and needs network access to insurers or Open Insurance:

```bash
npx tsx scripts/ingest-opin.ts --dry-run
npx tsx scripts/crawl-sites.ts --dry-run
```

Drop `--dry-run` only against a database you are allowed to write.

## Tests and evals

There is no `npm test` script. Unit checks are small TypeScript scripts. They do not need a live database. From `app/`:

```bash
npm run lint
npx tsx src/services/rag/openrouter-sse.test.ts
npx tsx src/services/rag/llm-router.test.ts
npm run phase2:citation:test
npm run phase2:rate-intent:test
npm run phase2:query-transforms:test
npm run phase2:pre-sinistro-flag:test
npx tsx --tsconfig scripts/tsconfig.json scripts/phase2/domain-guard.test.ts
```

Other `phase2:*:test` scripts are listed in `app/package.json`. Rate-intent and query-transforms record some mismatches as findings and still exit 0. `npm run build` is the production compile (`next build`).

The retrieval eval lives in `app/eval/ragas/`. It scores faithfulness, answer correctness, context precision, context recall, and noise sensitivity against `questions.jsonl`, by calling a running `/api/ask`. It needs model keys and a loaded database. A small local run:

```bash
cd app/eval/ragas
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python run_eval.py --limit 3 --skip-hub --endpoint http://localhost:3000/api/ask
```

Details and the question mix are in [app/eval/ragas/README.md](app/eval/ragas/README.md). Pre-claim scoring against a frozen answer key is `npm run phase2:pre-sinistro-correctness` from `app/`.

`npm run e2e:operational` is Playwright against a deployed URL (`SOLOMON_E2E_BASE_URL`, defaulting to the public app). It is not the local unit suite.

## Project status

Solomon is usable as a broker workspace and as a retrieval codebase. It is not a finished hosted product with a versioned release.

In the tree today:

- The dashboard, chat, comparison, clients, knowledge search, billing hooks, and WhatsApp webhook are implemented.
- Pre-claim analysis is implemented and **disabled by default**.
- Quality is measured by the Ragas harness and the pre-claim answer key. This README does not publish a score. Scores depend on the corpus, the model, and the judge, and they belong to a specific run.
- SUSEP process numbers are format-checked only. The crawler does not yet read live registration status.
- Shadow-corpus routing exists behind `SHADOW_CORPUS_ALLOWLIST` and `SHADOW_PREVIEW_INSURERS`. With those unset, search stays on the main `match_documents` path.

Near-term work that the code already points at:

- One command that runs the offline unit scripts.
- Query expansion that follows the OpenRouter-first setup when no direct Gemini key is present.
- A local database bootstrap so contributors do not need a hosted project on day one.
- Pre-claim kept behind its flag until the answer-key harness is the gate for turning it on.
- SUSEP enrichment past format validation.

Older plans under [docs/plans/](docs/plans/) and `.planning/` are working notes. They are not a commitment.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Issues use the templates in `.github/ISSUE_TEMPLATE/`. Please report vulnerabilities in private, via [GitHub security advisories](https://github.com/RENATOVIEIRA10/solomon/security/advisories/new), as described in [SECURITY.md](SECURITY.md).

By participating you agree to the [code of conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE). Copyright 2026 Renato Aurelio Vieira.

## Em português

Solomon é um copiloto para **corretores de seguro de vida** no Brasil. O corretor pergunta, em português de balcão, sobre cobertura, exclusão, carência ou prêmio. A resposta sai das condições gerais da seguradora, com a cláusula citada.

Há três caminhos no código: cotação lida direto da tabela de prêmio, sem modelo de linguagem; perguntas conceituais por busca híbrida (vetor e texto) com citação; e pré-sinistro, que devolve coberto, não coberto ou risco. O pré-sinistro só responde quando `PRE_SINISTRO_ENABLED=true`.

A interface e as respostas são em português. Este guia está em inglês para quem chega de fora. O app sobe com `cd app && npm ci && cp .env.example .env.local && npm run dev`, depois de aplicar as migrations num Postgres com pgvector. Licença MIT.
