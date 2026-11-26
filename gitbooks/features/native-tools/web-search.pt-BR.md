> 🇧🇷 Traduçêo pt-BR. Original: [web-search.md](web-search.md)

---
description: Uma tool de busca nativa que o agente pode chamar diretamente — sem API key.
icon: magnifying-glass
---

# Web Search

O agente pode buscar a web ao vivo por conta própria. Por padrêo isto é apoiado por um proxy server-side (Parallel) para você nêo carregar uma API key de busca. Se você roda sua própria instância [SearXNG](https://docs.searxng.org/), pode habilitar `searxng_search` como tool de busca privada, self-hosted.

## Para que serve

* Pesquisa — "qual é o último sobre X".
* Caça de citações — "me acha três fontes para Y".
* Fact-checking antes de responder — o agente roda uma busca rápida se nêo está confiante.

## SearXNG self-hosted

A busca SearXNG é opt-in. Quando habilitada, o OpenHuman registra `searxng_search` para agentes e MCP clients. A tool chama seu endpoint SearXNG configurado `/search?format=json` e retorna resultados normalizados `{ title, url, snippet, source }`.

Habilite em `config.toml`:

```toml
[searxng]
enabled = true
base_url = "http://localhost:8080"
max_results = 10
default_language = "en"
timeout_seconds = 10
```

Ou via ambiente:

```bash
OPENHUMAN_SEARXNG_ENABLED=true
OPENHUMAN_SEARXNG_BASE_URL=http://localhost:8080
OPENHUMAN_SEARXNG_MAX_RESULTS=10
OPENHUMAN_SEARXNG_DEFAULT_LANGUAGE=en
OPENHUMAN_SEARXNG_TIMEOUT_SECONDS=10
```

Por chamada, a tool aceita `query`, `categories` opcional (`web`, `news`, `images`), `language` opcional e `max_results` opcional até 50. Queries vazias, categorias nêo suportadas, respostas SearXNG nêo-2xx e falhas de timeout retornam erros estruturados da tool em vez de cair silenciosamente em um provider de busca em cloud.

## Como difere de HTTP genérico

Uma tool `http_request` pura pode buscar uma URL mas nêo pode *achar* uma. Web Search é a camada de descoberta: escolhe as URLs certas para o agente, que entêo as repassa ao [Web Scraper](web-scraper.md) para a leitura propriamente dita.

## Veja também

* [MCP Server](../../developing/mcp-server.md) — como `searxng_search` aparece para MCP clients.
* [Web Scraper](web-scraper.md) — fetch e clean de uma URL específica.
* [Smart Token Compression](../token-compression.md) — snippets de busca sêo comprimidos antes de chegarem ao modelo.
