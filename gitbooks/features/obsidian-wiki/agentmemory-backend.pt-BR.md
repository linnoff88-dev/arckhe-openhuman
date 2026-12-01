> 🇧🇷 Traduçêo pt-BR. Original: [agentmemory-backend.md](agentmemory-backend.md)

---
description: >-
  Backend opcional do trait `Memory` que delega para um servidor REST agentmemory
  rodando localmente, para usuários que self-hosteam agentmemory entre
  Claude Code, Cursor, Codex, OpenCode e OpenHuman.
icon: database
---

# agentmemory backend

O backend default do trait `Memory` do OpenHuman é `sqlite` — o unified store
documentado em [Memory Trees](memory-tree.md). Para usuários que já
self-hosteam [agentmemory](https://github.com/rohitg00/agentmemory) —
tipicamente porque querem uma única memória durável compartilhada entre Claude Code,
Cursor, Codex, OpenCode e OpenHuman — OpenHuman expõe um backend opt-in
que proxia cada chamada de trait pela surface REST do agentmemory.

Selecionar `backend = "agentmemory"` pula o path SQLite + embedder do OpenHuman
inteiramente. agentmemory é dono das camadas de storage, embedding e retrieval.
OpenHuman vira um cliente REST fino.

## Quando usar isto

Use o backend agentmemory se:

- Você já roda `npx -y @agentmemory/agentmemory` para um ou mais
  coding agents e quer que OpenHuman compartilhe o mesmo durable store.
- Você quer hybrid BM25 + vector + graph retrieval sem provisionar um
  embedder separado no lado OpenHuman.
- Você prefere o lifecycle do agentmemory (consolidaçêo, scoring de retençêo,
  auto-forget, extraçêo de graph) ao unified store do OpenHuman.

Mantenha o backend default `sqlite` se:

- Você quer operaçêo single-process self-contained sem dependência de daemon externa.
- Você depende de features Memory Tree específicas do OpenHuman (chunking,
  sealing, summary trees) que operam sobre o SQLite store. O pipeline
  Memory Tree nêo é afetado pelo trait backend — opera no document store do
  host, ortogonalmente — mas o backend agentmemory é mais valioso quando
  você já padronizou em agentmemory entre outros agents.

## Quick start

1. **Instale + inicie agentmemory** (um terminal):

   ```bash
   npx -y @agentmemory/agentmemory
   ```

   Defaulta para `http://localhost:3111` (REST) + `ws://localhost:49134`
   (engine). Primeiro boot gera um HMAC secret em `~/.agentmemory/.hmac`
   e imprime uma vez.

2. **Aponte OpenHuman para ele** no seu `config.toml`:

   ```toml
   [memory]
   backend = "agentmemory"
   # Defaults abaixo — set apenas ao sobrescrever.
   # agentmemory_url        = "http://localhost:3111"
   # agentmemory_secret     = ""           # HMAC bearer token, opcional
   # agentmemory_timeout_ms = 5000
   ```

3. **Reinicie OpenHuman.** A factory short-circuita o SQLite path
   e loga `[memory::factory] using agentmemory backend at <url>`.

É isso. Call sites OpenHuman existentes (`store`, `recall`, `get`,
`list`, `forget`, `namespace_summaries`, `count`, `health_check`) funcionam
sem mudança.

## Config keys

| Campo | Default | Propósito |
|---|---|---|
| `agentmemory_url` | `http://localhost:3111` | Base URL para o servidor REST agentmemory |
| `agentmemory_secret` | _none_ | HMAC bearer token opcional. Enviado como `Authorization: Bearer <secret>` |
| `agentmemory_timeout_ms` | `5000` | Timeout reqwest per-request |

Quando `backend == "agentmemory"`, os seguintes campos `MemoryConfig` existentes sêo **ignorados** — agentmemory é dono do próprio embedding stack via `~/.agentmemory/.env`:

- `embedding_provider`
- `embedding_model`
- `embedding_dimensions`
- `sqlite_open_timeout_secs`

Setá-los neste path é no-op. O local-AI Ollama health-gate
também nêo roda neste path — o daemon do agentmemory gerencia o próprio
lifecycle de embedder.

## Mapeamento de campo

`MemoryEntry` do OpenHuman ↔ wire row do agentmemory:

| Campo OpenHuman | Campo agentmemory | Notas |
|---|---|---|
| `namespace` | `project` | Defaulta para `"default"` quando vazio |
| `key` | `title` | |
| `content` | `content` | |
| `id` | `id` | agentmemory-generated (`mem_<rand>`) |
| `category: Core` | `type: "fact"` | |
| `category: Daily` | `type: "conversation"` | |
| `category: Conversation` | `type: "conversation"` | |
| `category: Custom(s)` | `type: "fact"` + `concepts: [s]` | Tag custom rolada no array concepts para permanecer queryable |
| `session_id` | `sessionIds: [...]` | OpenHuman expõe single id; agentmemory persiste array |
| `timestamp` | `updatedAt` (RFC3339) | Cai para `createdAt` se `updatedAt` ausente |
| `score` (apenas recall hits) | smart-search `score` | Populado em respostas `recall`, `None` em `get` / `list` |

agentmemory carrega campos adicionais — `concepts` (auto-extraídos),
`files` (path tags), `strength` (retention score), `version`,
`supersedes` (a lifecycle chain) — que este backend deixa em
defaults. Sêo internos à camada de lifecycle do agentmemory e nêo
precisam de round-trip pelo trait do OpenHuman.

## Trait method → endpoint

| Método `Memory` | agentmemory REST | Notas |
|---|---|---|
| `store` | `POST /agentmemory/remember` | `{project, title, content, type, concepts, sessionIds}` |
| `recall` | `POST /agentmemory/smart-search` | Hybrid BM25 + vector + graph |
| `get` | `POST /agentmemory/smart-search` | + filtro exact-title client-side |
| `list` | `GET /agentmemory/memories?latest=true&project=<ns>` | |
| `forget` | `get(ns, key)` → `POST /agentmemory/forget` | Dois passos: resolve id depois forget |
| `namespace_summaries` | `GET /agentmemory/projects` | Retorna `[{name, count, lastUpdated}]` |
| `count` | `GET /agentmemory/health` | Lê campo `memories` |
| `health_check` | `GET /agentmemory/livez` | |

`RecallOpts.category`, `RecallOpts.session_id` e `RecallOpts.min_score`
sêo aplicados como **filtros client-side** na resposta smart-search.
A REST surface do agentmemory nêo os expõe como filtros server-side
hoje. Para janelas de recall muito grandes (limit > 100) prefira emitir uma
query string mais apertada para reduzir trabalho server-side em vez de
depender de post-filtering client-side.

## Segurança

Quando `agentmemory_secret` está set, o client honra o contrato de plaintext-bearer guard
v0.9.12 do agentmemory:

- **Loopback hosts** (`localhost`, `127.0.0.1`, `::1`) sobre `http://` —
  permitido. Local dev path.
- **`https://`** para qualquer host — permitido.
- **HTTP plaintext para host non-loopback** — emite um warning stderr
  one-time em construction time. O bearer é observável no wire.
- **`AGENTMEMORY_REQUIRE_HTTPS=1`** (env de processo, ASCII-case-insensitive
  casa `1` ou `true`) — escala o warning para refusal hard em
  client construction. O backend falha em iniciar em vez de vazar o
  bearer uma vez.

Production deploys devem set `AGENTMEMORY_REQUIRE_HTTPS=1` para um
TLS terminator mal configurado falhar barulhento em vez de vazar silenciosamente.

O plaintext-bearer guard espelha os integration plugin guards na
[PR #315 do agentmemory](https://github.com/rohitg00/agentmemory/pull/315)
para um operator que viu o warning em Hermes / OpenClaw / pi
reconhecer a mesma mensagem no OpenHuman.

## Modos de falha

| Falha | Comportamento do backend |
|---|---|
| Daemon unreachable no startup | `from_config` succede (URL parseia), mas `health_check()` retorna false na primeira chamada. Trait methods bubble up `reqwest` transport errors |
| Network timeout | `anyhow::Error` per trait contract; surfaceia ao caller |
| Resposta 4xx / 5xx | `anyhow::Error` com snippet de status + body |
| Bearer sobre plaintext non-loopback (sem env) | Warning stderr one-time, request prossegue |
| Bearer sobre plaintext non-loopback + `AGENTMEMORY_REQUIRE_HTTPS=1` | Refusal hard em construction time |
| `agentmemory_url` vazia | Refusal hard em construction time com hint para deixar unset para o default |
| Sintaxe de URL inválida | Refusal hard em construction time com o parser error |

**Sem fallback automático para SQLite.** Se o daemon está down no boot, o
backend surfaceia o transport error barulhento. Operators flipam de volta para
`backend = "sqlite"` em `config.toml` para recuperar. Rationale: um silent
SQLite fallback esconderia um daemon mal configurado — "private, simple,
predictable" ganha de "magically tolerant".

## Notas de performance

O backend é um proxy REST fino — adiciona um HTTP round-trip por
chamada de trait. Implicações práticas:

- `store` e `forget` sêo single-RTT.
- `recall`, `get`, `list` sêo single-RTT.
- `forget` contra key unknown é two-RTT (o lookup `get` implícito
  + uma confirmaçêo no-op). Caller pode short-circuit isso checando
  o return value de um `list` prévio.
- A REST do agentmemory é `127.0.0.1` por default — latência same-host é
  sub-millisecond. Sobre um managed deploy com terminaçêo HTTPS, espere
  ~10–30ms por RTT.
- O timeout per-request default é 5 segundos. Bumpe
  `agentmemory_timeout_ms` se vir timeouts intermitentes em
  cold-start do iii engine; primeira-request latency do agentmemory
  após um long idle pode esticar para 3–5s dependendo do persistence
  state.

## Migraçêo: de SQLite para agentmemory

Nêo há migraçêo in-place hoje. O path recomendado:

1. Exporte suas memórias existentes do SQLite store via RPC de export
   existente do OpenHuman (ou por SQL direto).
2. Percorra o export e POST cada row para `/agentmemory/remember` com
   o mesmo `project` + `title` + `content`. agentmemory atribuirá
   novos ids; o lado OpenHuman os pega no primeiro `list`.
3. Set `backend = "agentmemory"` e reinicie.

Um bulk import path dedicado está filed como follow-up.

## Referência de implementaçêo

Arquivos in-tree:

- [`store/agentmemory/mod.rs`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/memory/store/agentmemory/mod.rs) — módulo surface
- [`store/agentmemory/backend.rs`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/memory/store/agentmemory/backend.rs) — `impl Memory for AgentMemoryBackend`
- [`store/agentmemory/client.rs`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/memory/store/agentmemory/client.rs) — wrapper reqwest + plaintext-bearer guard
- [`store/agentmemory/mapping.rs`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/memory/store/agentmemory/mapping.rs) — `MemoryEntry` ↔ agentmemory JSON
- [`tests/agentmemory_backend.rs`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/tests/agentmemory_backend.rs) — 12 testes de integraçêo axum-mock

Upstream relacionado:

- agentmemory repo — <https://github.com/rohitg00/agentmemory>
- agentmemory REST contract — keys `~/.agentmemory/.env` + endpoint
  list no README do agentmemory
- v0.9.12 plaintext-bearer guard — agentmemory PR #315
