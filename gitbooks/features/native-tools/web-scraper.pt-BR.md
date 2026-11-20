> 🇧🇷 Tradução pt-BR. Original: [web-scraper.md](web-scraper.md)

---
description: Uma ferramenta "GET-and-read" feita sob medida que retorna texto limpo, não HTML cru.
icon: globe
---

# Web Scraper

Uma ferramenta de fetch feita sob medida, separada do `http_request` / `curl` genéricos. Existe porque o agente não quer HTML cru — quer o *artigo*.

## O que faz

* Busca uma URL.
* Tira o boilerplate (nav, anúncios, footer, scripts).
* Retorna texto limpo sobre o qual o agente pode raciocinar.

## Guardrails

* Limita a resposta a 1 MB — páginas grandes são truncadas, não descartadas silenciosamente.
* Timeout de 20 segundos — servidores lentos não travam a conversa.
* Sujeito às mesmas regras de proxy e URL-guard que outras ferramentas de rede.

## Para que serve

* Ler artigos, posts de blog, páginas de docs, READMEs do GitHub sem o ruído.
* Dar seguimento a um resultado de [Web Search](web-search.md).
* Resumir uma única página sob demanda.

## Veja também

* [Web Search](web-search.md) — encontre URLs para alimentar o scraper.
* [Smart Token Compression](../token-compression.md) — o que enxuga páginas longas antes de chegarem ao modelo.
