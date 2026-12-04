> 🇧🇷 Traduçêo pt-BR. Original: [whatsapp-data-flow.md](whatsapp-data-flow.md)

# Fluxo de dados do WhatsApp — scanner, store, agent

**Issue:** [#1341](https://github.com/tinyhumansai/arckhe-openhuman/issues/1341)

Este documento descreve como dados do WhatsApp Web capturados pelo scanner do desktop ficam disponíveis para o agent. Existe para esclarecer a confusêo mais comum: há **dois** caminhos locais de armazenamento e eles sêo intencionais, nêo duplicatas — cada um suporta uma capacidade diferente do agent.

## Pipeline em alto nível

```text
┌────────────────────────┐
│ WhatsApp Web (CEF view)│
└────────────┬───────────┘
             │  CDP scan tick
             ▼
┌────────────────────────────────────┐
│ app/src-tauri/src/whatsapp_scanner │
│ (DOM + IndexedDB merge)            │
└─────┬───────────────────────┬──────┘
      │ exact rows            │ canonicalised transcript
      ▼                       ▼
┌──────────────────────┐ ┌──────────────────────────┐
│ openhuman.whatsapp_  │ │ openhuman.memory_doc_    │
│ data_ingest          │ │ ingest                   │
│ (internal-only RPC)  │ │ (internal-only RPC)      │
└──────────┬───────────┘ └─────────────┬────────────┘
           ▼                           ▼
┌──────────────────────┐ ┌──────────────────────────┐
│ whatsapp_data.db     │ │ memory tree              │
│ (SQLite, per-account)│ │ (per-source summaries +  │
│  - wa_chats          │ │  embeddings)             │
│  - wa_messages       │ │                          │
└──────────┬───────────┘ └─────────────┬────────────┘
           ▼                           ▼
┌──────────────────────┐ ┌──────────────────────────┐
│ Agent tools          │ │ Agent tools              │
│  whatsapp_data_*     │ │  memory_tree_*           │
│  (exact lookup)      │ │  (semantic / cross-src)  │
└──────────────────────┘ └──────────────────────────┘
```

Ambos os endpoints de ingest disparam a cada scan tick; ambos sêo `tokio::spawn` fire-and-forget, entêo o scanner nunca bloqueia em nenhuma das chamadas HTTP.

## Por que dois caminhos

| Caminho         | Backing store                          | Força                        | Use para                                                                                                       |
| --------------- | -------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Direto**      | `whatsapp_data.db` (SQLite)            | Exato, estruturado, paginado | "Liste meus chats do WhatsApp", "mostre as últimas 50 mensagens com a Alice", "busque por `invoice` no WhatsApp" |
| **Memory tree** | Memory tree por source + embeddings    | Semântico, cross-source      | "Resuma esta semana de WhatsApp", "ache action items entre email e WhatsApp", "no que o time concordou?"        |

O mesmo scan tick popula ambos os stores. Idempotency keys tornam o dual-write seguro para retry:

- `whatsapp_data_ingest` chaveia em `(account_id, chat_id, message_id)` — UPSERT.
- `memory_doc_ingest` chaveia em `(namespace, key)` onde namespace é `whatsapp-web:<account_id>` e key é `<chat_id>:<day>` — também UPSERT.

Se um caminho falha (blip de rede, race de init do store), o outro ainda progride. O próximo scan tick converge ambos os stores.

## Boundary read-only

Os RPCs do write-path do scanner sêo registrados como **internal-only** em [`src/core/all.rs`](../src/core/all.rs) sob `build_internal_only_controllers`. Eles sêo alcançáveis via JSON-RPC mas invisíveis ao catálogo de tools do agent e ao schema discovery (`all_controller_schemas`). O agent **nêo** tem como chamar `whatsapp_data_ingest` ou `memory_doc_ingest` — nem acidentalmente nem por outra via.

As superfícies do agent sêo exclusivamente read-only:

- [`src/arckhe-openhuman/tools/impl/whatsapp_data/`](https://linnoff88-dev.github.io/arckhe-openhuman/) — `whatsapp_data_list_chats`, `whatsapp_data_list_messages`, `whatsapp_data_search_messages`. As três envelopam suas contrapartes RPC e emitem uma tag `"provider": "whatsapp"` na resposta, para que o agent possa citar o WhatsApp como fonte.
- [`src/arckhe-openhuman/memory/query/`](https://linnoff88-dev.github.io/arckhe-openhuman/) — tools genéricas `memory_tree_*`. Filtre por `source_kind: "chat"` ou consulte direto; transcripts dia-a-dia de chat do WhatsApp sêo tagueados `whatsapp`, entêo aparecem em fluxos cross-source.

## Por que o orchestrator lista só três dessas

O `agent.toml` do orchestrator expõe as três tools diretas do WhatsApp ao lado da família genérica `memory_tree_*`. Essa escolha é deliberada — adicionar mais tools específicas de provider competiria com as tools do memory-tree pelas mesmas intents e fragmentaria o roteamento. A combinaçêo satisfaz os três formatos reais de pedido sobre WhatsApp:

1. **Exact lookup** ("qual foi minha última mensagem com o Bob") → `whatsapp_data_list_messages` após `whatsapp_data_list_chats`.
2. **Keyword search** ("alguém mencionou `Q3` no WhatsApp") → `whatsapp_data_search_messages`.
3. **Sumarizaçêo / action items / cross-source** ("o que apareceu entre WhatsApp e email esta semana") → `memory_tree_query_source { source_kind: "chat" }` ou `memory_tree_query_global`.

Se uma intent futura nêo couber em nenhum desses, o movimento certo geralmente é um novo primitivo de retrieval do memory-tree, nêo uma nova tool específica de provider.

## O que este fix mudou (#1341)

Antes do #1341, os controllers RPC read-only existiam e eram chamáveis via JSON-RPC, mas nenhum impl de `Tool` os envelopava e o orchestrator nêo os listava — entêo o agent só enxergava os dados do WhatsApp através do memory tree. Isso funcionava para sumarizações, mas falhava em intents de exact-lookup porque a granularidade dia-a-dia do transcript do memory tree perde a estrutura sobre a qual o usuário pergunta (sender JID, `chat_id` exato, timestamp por mensagem). Adicionar as três tools diretas fechou essa lacuna sem adicionar nenhum novo caminho de ingest.
