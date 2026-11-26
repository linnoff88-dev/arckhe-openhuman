> 🇧🇷 Traduçêo pt-BR. Original: [mcp-server.md](mcp-server.md)

---
description: Rode o OpenHuman Core como um Model Context Protocol server stdio read-only.
icon: plug
---

# MCP Server

OpenHuman Core pode rodar como um MCP server stdio opt-in para clients MCP locais como
Claude Desktop, Cursor ou Zed.

```bash
openhuman-core mcp
```

O comando nêo inicia o HTTP JSON-RPC server. Lê mensagens JSON-RPC 2.0 delimitadas por newline
do stdin e escreve respostas MCP no stdout. Logs vêo para
stderr; adicione `--verbose` para output de debug.

## Proveniência do client

Durante `initialize`, o MCP server captura `params.clientInfo.name` para a
sessêo stdio. O nome é normalizado removendo whitespace à frente e atrás,
convertendo para lowercase, substituindo cada sequência de
caracteres nêo-ASCII-alfanuméricos por um único hífen, e depois removendo hífens à frente
e atrás. Por exemplo, `Claude Desktop` vira `claude-desktop`,
`Cursor` vira `cursor`, e `Windsurf` vira `windsurf`.

Se o client omite `clientInfo.name`, manda valor vazio ou manda um nome
que normaliza para nada, a sessêo cai no label de source bare `mcp`.
Tools MCP write-capable devem usar este label de source da sessêo para proveniência
de memória para clients antigos manterem o comportamento `mcp` existente e clients
identificáveis poderem escrever como `mcp:<client>`.

## Tools

A superfície MCP é deliberadamente read-only e roteia pela registry de controllers existente
mais o read gate da policy de segurança do core:

| MCP tool | RPC backing | Propósito |
| --- | --- | --- |
| `searxng_search`* | `openhuman.tools_searxng_search` | Busca uma instância SearXNG self-hosted configurada. |
| `memory.search` | `openhuman.memory_tree_search` | Busca keyword sobre chunks da memory-tree. |
| `memory.recall` | `openhuman.memory_tree_recall` | Recall semântico sobre summaries/chunks da memory-tree. |
| `tree.read_chunk` | `openhuman.memory_tree_get_chunk` | Lê um chunk retornado por search ou recall. |
| `tree.browse` | `openhuman.memory_tree_list_chunks` | Listagem paginada de chunks com filtros source / entity / time. |
| `tree.top_entities` | `openhuman.memory_tree_top_entities` | Entidades canônicas mais referenciadas, opcionalmente filtradas por kind. |
| `tree.list_sources` | `openhuman.memory_tree_list_sources` | Sources de ingest distintas com contagens de chunk e timestamps de last-activity. |

* `searxng_search` está presente só quando SearXNG está habilitado.

`searxng_search` é adicionado ao catálogo MCP quando SearXNG está habilitado. Aceita
`query`, `categories` opcional (`web`, `news`, `images`), `language` opcional,
e `max_results` opcional (1-50).
`memory.search` e `memory.recall` aceitam `query` mais `k` opcional (default
10, limitado em 50). `tree.read_chunk` aceita `chunk_id`. `tree.browse` aceita
`source_kinds`, `source_ids`, `entity_ids`, `since_ms`, `until_ms`,
`query`, `k` e `offset` opcionais. `tree.top_entities` aceita `kind` e
`k` opcionais. `tree.list_sources` aceita um `user_email_hint` opcional.

Habilite SearXNG em `config.toml` ou via env:

```toml
[searxng]
enabled = true
base_url = "http://localhost:8080"
max_results = 10
default_language = "en"
timeout_seconds = 10
```

```bash
OPENHUMAN_SEARXNG_ENABLED=true
OPENHUMAN_SEARXNG_BASE_URL=http://localhost:8080
OPENHUMAN_SEARXNG_MAX_RESULTS=10
OPENHUMAN_SEARXNG_DEFAULT_LANGUAGE=en
OPENHUMAN_SEARXNG_TIMEOUT_SECONDS=10
```

## Tool Registry

O HTTP JSON-RPC server também expõe um global tool registry read-only para
agentes e dashboards que precisam de metadata de discovery sem abrir uma sessêo MCP stdio:

| RPC method | Propósito |
| --- | --- |
| `openhuman.tool_registry_list` | Lista tools MCP stdio e controller-backed com `tool_id` estável, route, version, input/output schemas, allowed agents, tags, enabled state e health. |
| `openhuman.tool_registry_get` | Retorna uma entry de registry por `tool_id`, por exemplo `memory.search` ou `tools.web_search`. |

A registry é discovery-only. Nêo muda dispatch de tool nem checagens de permissêo;
chamadas MCP ainda passam por `tools/call`, e tools controller-backed
ainda roteam pelos seus métodos JSON-RPC existentes.

## Smoke Test

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"smoke","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | openhuman-core mcp
```

A resposta deve incluir `capabilities.tools` de `initialize` e os
nomes curados de tool de `tools/list`. Um run bem-sucedido escreve exatamente duas linhas de resposta
JSON compactas no stdout; a mensagem `notifications/initialized` é uma
notification e nêo tem resposta.

```text
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-06-18","capabilities":{"tools":{}},"serverInfo":{"name":"openhuman-core","version":"<crate version>"},"instructions":"..."}}
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"name":"memory.search",...},{"name":"memory.recall",...},{"name":"tree.read_chunk",...},{"name":"tree.browse",...},{"name":"tree.top_entities",...},{"name":"tree.list_sources",...}]}}
```
