# SOLOMON

Copiloto de IA para corretores de seguros de vida. Responde dúvidas sobre condições gerais, coberturas e exclusões de qualquer seguradora, sempre mostrando a fonte.

## Três trilhos

1. **Cotação determinística:** o prêmio sai direto da base, sem LLM.
2. **Oráculo conceitual:** RAG com citação exata da cláusula.
3. **Pré-sinistro:** analisa o evento e a apólice e devolve um veredicto: coberto, não coberto ou risco.

## Como funciona

- RAG híbrido (busca semântica e lexical) sobre as condições gerais das seguradoras
- Query expansion (HyDE) para traduzir o jargão do corretor em termos das condições gerais
- Rerank das cláusulas recuperadas
- Respostas com citação, para que o corretor confira a fonte
- Avaliação contínua com Ragas

## Stack

Next.js, TypeScript e Python. Postgres com pgvector. Modelos de linguagem da Anthropic, com embeddings e rerank de provedores especializados.

## Sobre este repositório

Produto em estágio de laboratório do estúdio [Aurios](https://aurios.dev). Demo: [solomon-tau.vercel.app](https://solomon-tau.vercel.app)

Autor: [Renato Vieira](https://www.linkedin.com/in/reenato-vieiraa)
