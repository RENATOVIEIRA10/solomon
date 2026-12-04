# Solomon docs

Working notes for people changing the product. The contributor entry point is the [root README](../README.md). These files are historical design and audit notes. They are not a public roadmap, and some of them still use placeholder host names from earlier operator docs. Do not copy infrastructure details out of them into new files.

## Start here

| Path | What it is |
| --- | --- |
| [../README.md](../README.md) | What Solomon does and how to run it |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | How to change it |
| [../app/supabase/migrations/README.md](../app/supabase/migrations/README.md) | How schema changes are recorded |
| [../app/eval/ragas/README.md](../app/eval/ragas/README.md) | How the retrieval eval runs |
| [plans/](plans/) | Older planning notes that used to live at the repo root |

## Product and interface

| Path | What it is |
| --- | --- |
| [superpowers/specs/2026-07-01-solomon-ui-redesign-design.md](superpowers/specs/2026-07-01-solomon-ui-redesign-design.md) | UI redesign spec |
| [superpowers/specs/2026-07-02-solomon-piloto-lancamento-design.md](superpowers/specs/2026-07-02-solomon-piloto-lancamento-design.md) | Pilot-launch design |
| [superpowers/specs/2026-07-15-pre-sinistro-retrieval-design.md](superpowers/specs/2026-07-15-pre-sinistro-retrieval-design.md) | Pre-claim retrieval design |
| [superpowers/plans/](superpowers/plans/) | Step-by-step plans that followed those specs |
| [analytics/product-analytics.md](analytics/product-analytics.md) | Product analytics events |

## Retrieval, ingestion, and pre-claim

Notes from the retrieval work (hybrid search, shadow corpus, document parsing). Read them as lab notes. The code in `app/src/services/rag/` is the current behavior.

| Path | What it is |
| --- | --- |
| [rag-current-state-audit.md](rag-current-state-audit.md) | Audit of the retrieval stack at the time it was written |
| [phase-2-ingestion-audit.md](phase-2-ingestion-audit.md) | Ingestion audit |
| [phase-2-azure-di-architecture.md](phase-2-azure-di-architecture.md) | Document-intelligence parsing design |
| [phase-2-pr3-azure-di-shadow.md](phase-2-pr3-azure-di-shadow.md) | Shadow index for that parser |
| [phase-2-promotion-state.md](phase-2-promotion-state.md) | Which corpus was serving at the time |
| [phase-3-agentic-rag-reference.md](phase-3-agentic-rag-reference.md) | Reference notes on agentic retrieval |
| [phase-3-pageindex-agentic-rag-reference.md](phase-3-pageindex-agentic-rag-reference.md) | Page-index variant of those notes |
| [phase-3a-structural-fixes-plan.md](phase-3a-structural-fixes-plan.md) | Structural retrieval fixes |
| [pre-sinistro-hardening-plan-2026-07-14.md](pre-sinistro-hardening-plan-2026-07-14.md) | Pre-claim quality plan |

The other `phase-2-pr3*.md` files are slice notes (token budgets, promotion, preview runbooks) for the same retrieval work.

## QA and saved runs

| Path | What it is |
| --- | --- |
| [qa/](qa/) | Dated QA write-ups (held-out sets, fine-tune reviews) |
| [audit-runs/](audit-runs/) | Saved outputs from shadow evals and readiness checks |

## Operations

| Path | What it is |
| --- | --- |
| [ops/eval-trigger-queue.md](ops/eval-trigger-queue.md) | How eval jobs are queued |

## Repo scripts outside `app/`

`scripts/` at the repository root holds rate-sheet parsers (`parse-mag-rates.py`, `parse-prudential-rates.py`, `parse-mag-dita-dit.py`) and `push-via-api.py`, a maintainer-only helper for pushing when normal `git push` is blocked. Contributors should use ordinary git.
