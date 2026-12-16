# AGENTS.md - SOLOMON

Fonte única de instruções de agentes: leia `CLAUDE.md` na raiz antes de
qualquer trabalho. Este arquivo é só o ponteiro para Codex, OpenCode e outros
agentes que procuram `AGENTS.md`; em divergência, `CLAUDE.md` manda.

Resumo que não substitui a fonte:

- Branch principal: `master`. Não criar `main`.
- Três trilhos: cotação determinística sem LLM, oráculo RAG com citação e
  pré-sinistro de alta consequência jurídica.
- Provider OpenRouter-first; modelos e fallbacks atuais estão em `CLAUDE.md`.
  Não trocar provider ou modelo sem combinar com o Renato.
- Mudanças em RAG, embeddings, schema ou pré-sinistro exigem revisão
  adversarial. Embeddings locais atuais: `nomic-embed-text`; trocar o modelo
  invalida a base e exige re-baseline.
- Rodar build antes de push. Nunca commitar segredo, credencial ou dado
  pessoal; este repositório é público.
