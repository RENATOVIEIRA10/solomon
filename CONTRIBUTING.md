# Contributing to Solomon

Thanks for looking. Solomon is an early open-source codebase: a Next.js app that helps Brazilian life-insurance brokers read policy wording with citations. Small, precise changes are more useful than large rewrites.

## Before you start

- The app lives in `app/`. Commands below assume that directory unless they say otherwise.
- User-facing copy is Portuguese. Code identifiers, comments that explain machinery, and this file are English.
- Do not commit secrets, `.env` files, customer or broker names, server addresses, SSH details, or Supabase project refs. `.env.example` is placeholders only.
- Do not present Solomon's answer as a legal or claim decision. Pre-claim copy already carries a disclaimer; keep that boundary.

A good first change is a focused bug, a missing test around an existing pure function, or a doc that matches the code. Open an issue before a large retrieval or schema change.

## Local setup

Follow the quickstart in [README.md](README.md). In short:

```bash
cd app
npm ci
cp .env.example .env.local
npm run dev
```

You need Node.js 20.9 or newer and a Postgres database with pgvector. Apply `app/supabase/migrations/` in filename order. Chat and search also need `OPENAI_API_KEY` (embeddings) and `OPENROUTER_API_KEY` (chat), plus documents in the database.

## Checks

There is no single `npm test`. Run lint, and run the script that covers the code you touched:

```bash
cd app
npm run lint
npx tsx src/services/rag/openrouter-sse.test.ts
npx tsx src/services/rag/llm-router.test.ts
npm run phase2:citation:test
```

`npm run lint` already reports errors in `scripts/phase2/strip-insurer-mentions.test.ts` (`no-explicit-any`) and a few unused-var warnings. A change should not add new lint errors.

`app/package.json` lists the other `phase2:*:test` and `ui:*:test` scripts. Many of them set dummy Supabase values and do not call the network. If a script needs a real key, say so in the pull request.

`npm run build` compiles the Next.js app. Run it when you change routes, server components, or dependencies that have broken the build before (`pgvector`, `pdf-parse`).

Retrieval evals (`app/eval/ragas/`) call a running `/api/ask` and spend model tokens. Use `--limit` and `--skip-hub` while developing. Do not treat a local smoke run as a new baseline.

## Pull requests

1. Branch from `master`.
2. Keep the change scoped. Do not reformat unrelated files.
3. Describe what a broker or a developer can do after the change, and how you checked it.
4. New SQL goes in a new file under `app/supabase/migrations/` (`YYYYMMDDHHMMSS_name.sql`). Do not edit the baseline snapshot.
5. If you change a contributor-facing command or environment variable, update `README.md` and `app/.env.example` together.
6. Fill in the pull request template.

## Project areas

| Area | Where to look |
| --- | --- |
| Ask / citations | `app/src/services/rag/answer.ts`, `citation.ts`, `search.ts` |
| Premium fast path | `app/src/services/rag/rate-lookup.ts` |
| Comparison | `app/src/services/rag/compare.ts` |
| Pre-claim | `app/src/services/rag/pre-sinistro.ts` (flag in `src/config/constants.ts`) |
| Models | `app/src/services/rag/llm.ts`, `llm-router.ts` |
| Dashboard | `app/src/app/(app)/`, `app/src/components/` |
| Schema | `app/supabase/migrations/` |
| Evals | `app/eval/ragas/` |

Retrieval changes affect quoting, chat, comparison, and pre-claim, because they share `match_documents`. Call that out in the pull request.

## Conduct

This project uses the [Contributor Covenant](CODE_OF_CONDUCT.md). Security issues go through [SECURITY.md](SECURITY.md), not a public issue.
