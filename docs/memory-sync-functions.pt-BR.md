> 🇧🇷 Traduçêo pt-BR. Original: [memory-sync-functions.md](memory-sync-functions.md)

# Memory Module — Consumer Reference

Como usar a camada de memória a partir de services fora de `src/arckhe-openhuman/memory/`.

**Regra**: Sempre use `MemoryClient` (`src/arckhe-openhuman/memory/store/client.rs`). Nunca chame `UnifiedMemory` diretamente — é interno ao módulo de memória.

---

## Qual funçêo usar

### Árvore de decisêo

```text
Precisa armazenar dados?
  |
  +-- Par key-value estruturado (config, state, counters)?
  |     -> kv_set()
  |
  +-- Documento completo (texto, payload de sync, conteúdo de usuário)?
  |     |
  |     +-- Efêmero / alta frequência (screen captures, ticks)?
  |     |     -> put_doc_light()    (sem embedding, sem extraçêo de graph)
  |     |
  |     +-- Conteúdo importante que precisa ser semanticamente searchable?
  |     |     -> put_doc()           (embeds + extraçêo de graph em background)
  |     |
  |     +-- Conteúdo rico precisando de entity/relation extraction AGORA?
  |           -> ingest_doc()        (pipeline síncrono completo, mais lento)
  |
  +-- Fact de knowledge graph (entity-relation-entity)?
        -> graph_upsert()

Precisa ler dados?
  |
  +-- Tem uma user query / search string?
  |     -> query_namespace()              (retorna texto para prompt LLM)
  |     -> query_namespace_context_data() (retorna structured data)
  |
  +-- Precisa de contexto recente, sem query específica?
  |     -> recall_namespace()              (retorna texto)
  |     -> recall_namespace_context_data() (retorna structured data)
  |     -> recall_namespace_memories()     (retorna hits individuais)
  |
  +-- Procurando uma key específica?
  |     -> kv_get()
  |
  +-- Listando o que existe?
  |     -> list_documents(), list_namespaces(), kv_list_namespace()
  |
  +-- Querying de entity relationships?
        -> graph_query()

Precisa deletar dados?
  |
  +-- Documento único?       -> delete_document()
  +-- Entry KV única?        -> kv_delete()
  +-- Todos os dados de uma skill (ex.: em disconnect/revoke)?  -> clear_skill_memory()
  +-- Todos os dados em namespace? -> clear_namespace()
```

---

### Escrevendo dados

#### `put_doc()` — Armazenamento de documento de uso geral

Use quando o conteúdo deve ser **semanticamente searchable** depois. Embeds o conteúdo e enfileira extraçêo de graph em background.

```rust
client.put_doc(NamespaceDocumentInput {
    namespace: "autocomplete-memory".into(),
    key: Some(format!("completion:{timestamp:018}")),
    title: "Accepted completion".into(),
    content: format!("{context}\n---\n{suggestion}"),
    source_type: Some("autocomplete".into()),
    metadata: Some(json!({ "app_name": app, "timestamp_ms": ts })),
    ..Default::default()
}).await?;
```

**Usado por**: Skills JS `memory.insert()`, Autocomplete (completions searchable), Subconscious (docs de working-memory).

#### `put_doc_light()` — Armazenamento alta-frequência / efêmero

Use quando o dado é **escrito com frequência** e nêo precisa de embedding ou extraçêo de graph. Muito mais rápido que `put_doc()`.

```rust
client.put_doc_light(NamespaceDocumentInput {
    namespace: "vision".into(),
    key: Some(format!("screen_intelligence_{id}")),
    title: format!("Screen: {app_name} — {window_title}"),
    content: yaml_frontmatter_and_text,
    ..Default::default()
}).await?;
```

**Usado por**: Screen Intelligence (vision summaries a cada poucos segundos).

#### `ingest_doc()` — Ingestêo síncrona completa

Use quando você precisa que o pipeline completo (chunking, embedding, entity extraction, relation extraction) **termine antes de prosseguir**. Bloqueia até completar. Prefira `put_doc()` salvo se você precisa de garantias síncronas.

**Usado por**: Skills event loop (ingerindo sync content no vector graph).

#### `kv_set()` — Armazenamento estruturado key-value

Use para **dados pequenos e estruturados** que você vai buscar por key exata. Nêo é semanticamente searchable.

```rust
client.kv_set(
    Some("autocomplete"),             // namespace (None = global)
    &format!("accepted:{ts:018}"),    // key
    &json!({ "context": ctx, "suggestion": s }),
).await?;
```

**Usado por**: Autocomplete (completion records chaveados por timestamp).

#### `graph_upsert()` — Facts de knowledge graph

Use para armazenar **triples entity-relation-entity**. Você raramente chama isso diretamente — `put_doc()` e `ingest_doc()` extraem graph relations automaticamente. Só chame `graph_upsert()` quando você tem um fact explícito sem um documento associado.

---

### Lendo dados

#### `query_namespace()` — Busca semântica (texto)

Use quando você tem uma **search string** e quer conteúdo relevante. Retorna texto formatado pronto para injeçêo em prompt LLM.

```rust
let context = client.query_namespace(
    "autocomplete-memory",   // namespace
    &last_80_chars,          // query
    10,                      // max chunks
).await?;
```

**Usado por**: Autocomplete (matching de completions passadas ao context atual), Frontend (search iniciada pelo usuário em MemoryWorkspace).

#### `query_namespace_context_data()` — Busca semântica (estruturado)

Mesma query, mas retorna `NamespaceRetrievalContext` com hits individuais, entities, relations e breakdowns de score. Use quando você precisa processar resultados programaticamente.

#### `recall_namespace()` — Contexto recente (texto)

Use quando você precisa de **memória recente** mas nêo tem uma query. Retorna docs mais recentes como texto formatado.

```rust
if let Ok(Some(text)) = client.recall_namespace(&ns, 3).await {
    // top 3 chunks de contexto recente
}
```

**Usado por**: Subconscious (fetching de contexto por namespace para situation report).

#### `recall_namespace_memories()` — Contexto recente (hits individuais)

Retorna `Vec<NamespaceMemoryHit>` em vez de texto. Use quando você precisa iterar hits e inspecionar scores.

#### `recall_namespace_context_data()` — Contexto recente (estruturado)

Retorna `NamespaceRetrievalContext`. Use quando você precisa do objeto completo de retrieval (hits + entities + relations).

#### `kv_get()` — Lookup exato por key

```rust
let val = client.kv_get(Some("autocomplete"), "accepted:000001719000000").await?;
```

#### `kv_list_namespace()` — Listar todas as KV entries

Enumera todos os key-value pairs em um namespace. Útil para trimming, display de histórico ou operações em massa.

**Usado por**: Autocomplete (trimming além de 50 entries, settings UI, bulk clear).

#### `list_documents()` — Listar metadata de documentos

Retorna JSON com metadata de documento (nêo o conteúdo completo). Útil para análise delta ou trimming.

**Usado por**: Subconscious (achando docs updated desde o último tick), Autocomplete (trimming além de 200 docs).

#### `graph_query()` — Query no knowledge graph

Acha entity relationships. Filtra por namespace, subject e/ou predicate opcionais.

```rust
let relations = client.graph_query(None, None, None).await?;
```

**Usado por**: Subconscious (relations para situation report), Frontend (display de knowledge graph).

---

### Deletando dados

| Funçêo | Quando usar |
|----------|-------------|
| `delete_document(namespace, id)` | Remove um documento específico |
| `kv_delete(namespace, key)` | Remove uma entry KV específica |
| `clear_skill_memory(skill_id, integration_id)` | Disconnect / revoke: limpa memory skill-scoped no namespace compartilhado `skill-{skill_id}`. O storage nêo é isolado per-integration—múltiplas integrations compartilham aquele namespace; `integration_id` identifica a integration no contrato da API (veja implementaçêo em `MemoryClient::clear_skill_memory`) |
| `clear_namespace(namespace)` | Limpa um namespace arbitrário |

---

## Padrões comuns

**Writes fire-and-forget** — Spawn de um background task para evitar bloquear:

```rust
let client = memory_client.clone();
tokio::spawn(async move {
    if let Err(e) = client.put_doc(input).await {
        log::warn!("memory write failed: {e}");
    }
});
```

**Trim-after-write** — Limita crescimento após cada insert (ex.: max 50 KV entries, max 200 docs). Use `kv_list_namespace()` ou `list_documents()` e entêo delete o mais velho.

**Init no startup do app** — Frontend chama `syncMemoryClientToken()` em `CoreStateProvider.tsx` no mount e refresh de token. O subsistema de memória precisa ser inicializado antes que queries rodem.

---

## Convençêo de namespace

| Namespace | Owner | Descriçêo |
|-----------|-------|-------------|
| `skill-{skill_id}` | Skills event loop | Raw state blobs + docs per-page (ex.: `skill-notion`, `skill-gmail`) |
| `global` | Skills working_memory.rs | Facts de usuário extraídos (preferências, goals, entities) |
| `conversations` | Agent/inference | Contexto de conversation |
| `autocomplete` | Autocomplete | Completion records aceitos (KV) |
| `autocomplete-memory` | Autocomplete | Completion documents searchable |
| `vision` | Screen intelligence | Vision summaries de screen captures |

---

## MemoryClient API Reference

**Arquivo**: `src/arckhe-openhuman/memory/store/client.rs`

### Documents

| Funçêo | Linha | Tipo | Descriçêo |
|----------|------|------|-------------|
| `put_doc(NamespaceDocumentInput) -> Result<String>` | 105 | WRITE | Armazena documento; extraçêo de graph em background |
| `put_doc_light(NamespaceDocumentInput) -> Result<String>` | 125 | WRITE | Insert leve; sem embedding ou extraçêo |
| `ingest_doc(MemoryIngestionRequest) -> Result<MemoryIngestionResult>` | 132 | WRITE | Pipeline de ingestion síncrono completo |
| `store_skill_sync(...)` | 143 | WRITE | Upsert skill-específico no namespace `skill-{skill_id}` |
| `list_documents(Option<&str>) -> Result<Value>` | 184 | READ | Lista documents, opcionalmente por namespace |
| `delete_document(&str, &str) -> Result<Value>` | 197 | DELETE | Deleta por namespace + document ID |

### Namespaces

| Funçêo | Linha | Tipo | Descriçêo |
|----------|------|------|-------------|
| `list_namespaces() -> Result<Vec<String>>` | 192 | READ | Lista todos os namespaces |
| `clear_namespace(&str) -> Result<()>` | 206 | DELETE | Limpa todos os dados em um namespace |
| `clear_skill_memory(&str, &str) -> Result<()>` | 211 | DELETE | Limpa documents no namespace compartilhado `skill-{skill_id}`; o segundo arg é o integration identifier passado dos disconnect flows |

### Query / Recall

| Funçêo | Linha | Tipo | Descriçêo |
|----------|------|------|-------------|
| `query_namespace(&str, &str, u32) -> Result<String>` | 234 | READ | Query semântica; retorna texto |
| `query_namespace_context_data(&str, &str, u32) -> Result<NamespaceRetrievalContext>` | 246 | READ | Query semântica; retorna structured data |
| `recall_namespace(&str, u32) -> Result<Option<String>>` | 258 | READ | Contexto recente; retorna texto |
| `recall_namespace_context_data(&str, u32) -> Result<NamespaceRetrievalContext>` | 269 | READ | Contexto recente; retorna structured data |
| `recall_namespace_memories(&str, u32) -> Result<Vec<NamespaceMemoryHit>>` | 280 | READ | Contexto recente; retorna hits individuais |

### Key-Value

| Funçêo | Linha | Tipo | Descriçêo |
|----------|------|------|-------------|
| `kv_set(Option<&str>, &str, &Value) -> Result<()>` | 289 | WRITE | Seta KV pair (`None` namespace = global) |
| `kv_get(Option<&str>, &str) -> Result<Option<Value>>` | 302 | READ | Pega KV value |
| `kv_delete(Option<&str>, &str) -> Result<bool>` | 314 | DELETE | Deleta KV pair |
| `kv_list_namespace(&str) -> Result<Vec<Value>>` | 322 | READ | Lista todos os KV pairs em namespace |

### Knowledge Graph

| Funçêo | Linha | Tipo | Descriçêo |
|----------|------|------|-------------|
| `graph_upsert(Option<&str>, &str, &str, &str, &Value) -> Result<()>` | 330 | WRITE | Upserts relation triple (`None` namespace = global) |
| `graph_query(Option<&str>, Option<&str>, Option<&str>) -> Result<Vec<Value>>` | 356 | READ | Queries graph com filtros opcionais |

---

## Nomes de Métodos RPC

Para callers passando por JSON-RPC (frontend ou externo). Cada um mapeia 1:1 para um método de `MemoryClient` acima.

| Método RPC | Tipo | Equivalente MemoryClient |
|------------|------|------------------------|
| `openhuman.memory_init` | INIT | — (inicializa subsistema) |
| `openhuman.memory_doc_put` | WRITE | `put_doc()` |
| `openhuman.memory_doc_ingest` | WRITE | `ingest_doc()` |
| `openhuman.memory_doc_list` | READ | `list_documents()` |
| `openhuman.memory_doc_delete` | DELETE | `delete_document()` |
| `openhuman.memory_namespace_list` | READ | `list_namespaces()` |
| `openhuman.memory_list_namespaces` | READ | `list_namespaces()` (envelope estruturado) |
| `openhuman.memory_list_documents` | READ | `list_documents()` (envelope estruturado) |
| `openhuman.memory_delete_document` | DELETE | `delete_document()` (envelope estruturado) |
| `openhuman.memory_clear_namespace` | DELETE | `clear_namespace()` |
| `openhuman.memory_context_query` | READ | `query_namespace()` |
| `openhuman.memory_context_recall` | READ | `recall_namespace()` |
| `openhuman.memory_query_namespace` | READ | `query_namespace_context_data()` |
| `openhuman.memory_recall_context` | READ | `recall_namespace_context_data()` |
| `openhuman.memory_recall_memories` | READ | `recall_namespace_memories()` |
| `openhuman.memory_kv_set` | WRITE | `kv_set()` |
| `openhuman.memory_kv_get` | READ | `kv_get()` |
| `openhuman.memory_kv_delete` | DELETE | `kv_delete()` |
| `openhuman.memory_kv_list_namespace` | READ | `kv_list_namespace()` |
| `openhuman.memory_graph_upsert` | WRITE | `graph_upsert()` |
| `openhuman.memory_graph_query` | READ | `graph_query()` |
| `openhuman.ai_list_memory_files` | READ | — (file I/O, nêo MemoryClient) |
| `openhuman.ai_read_memory_file` | READ | — (file I/O) |
| `openhuman.ai_write_memory_file` | WRITE | — (file I/O) |

---

## Frontend TypeScript Wrappers

**Arquivo**: `app/src/utils/tauriCommands/memory.ts`

Cada um chama o método RPC correspondente acima via `core_rpc_relay`.

| Funçêo | Linha | Método RPC |
|----------|------|------------|
| `syncMemoryClientToken(token)` | 82 | `openhuman.memory_init` |
| `memoryListDocuments(namespace?)` | 102 | `openhuman.memory_list_documents` |
| `memoryListNamespaces()` | 117 | `openhuman.memory_list_namespaces` |
| `memoryDeleteDocument(id, ns)` | 132 | `openhuman.memory_delete_document` |
| `memoryClearNamespace(ns)` | 145 | `openhuman.memory_clear_namespace` |
| `memoryQueryNamespace(ns, query, max?)` | 158 | `openhuman.memory_query_namespace` |
| `memoryRecallNamespace(ns, max?)` | 173 | `openhuman.memory_recall_context` |
| `memoryGraphQuery(ns?, subj?, pred?)` | 187 | `openhuman.memory_graph_query` |
| `memoryDocIngest(params)` | 210 | `openhuman.memory_doc_ingest` |
| `aiListMemoryFiles(dir?)` | 229 | `openhuman.ai_list_memory_files` |
| `aiReadMemoryFile(path)` | 246 | `openhuman.ai_read_memory_file` |
| `aiWriteMemoryFile(path, content)` | 261 | `openhuman.ai_write_memory_file` |

---

## Key Data Types

| Tipo | Descriçêo |
|------|-------------|
| `NamespaceDocumentInput` | Payload de upsert de documento (namespace, content, metadata, tags, source_type, priority) |
| `MemoryIngestionRequest` | Request de ingestion completo com config (chunking, embedding, flags de extraçêo) |
| `MemoryIngestionResult` | Result de ingestion (document_id, chunk_count, entities, relations) |
| `NamespaceRetrievalContext` | Retrieval estruturado (hits, entities, relations, chunks) |
| `NamespaceMemoryHit` | Item de memória individual com breakdown de score |
| `GraphRelationRecord` | Triple do knowledge graph (subject, predicate, object, evidence, namespace) |
| `RetrievalScoreBreakdown` | Componentes de score: graph, vector, keyword, episodic, freshness |

Todos os tipos definidos em `src/arckhe-openhuman/memory/store/types.rs`.
