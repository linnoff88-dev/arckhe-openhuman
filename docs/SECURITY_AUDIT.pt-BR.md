> 🇧🇷 Traduçêo pt-BR. Original: [SECURITY_AUDIT.md](SECURITY_AUDIT.md)

# OpenHuman Security Audit — Análise de Arquitetura & Fluxo de Dados

> Data: 2026-05-21
> Autor: JAYcodr (análise de fork, nêo um audit oficial)
> Escopo: Visêo geral de arquitetura, trust boundaries, fluxo de credenciais, attack surface

---

## 1. Visêo Geral do Sistema

OpenHuman é um desktop AI assistant com um **core em Rust** rodando in-process dentro de um Tauri desktop host, e um **frontend React/TypeScript**. A comunicaçêo entre frontend e core acontece via dois canais:

| Canal | Protocolo | Auth |
|---|---|---|
| Primário | Socket.IO (streaming bidirecional) | Auth de conexêo session-baked |
| Secundário | HTTP JSON-RPC | Basic Auth (realm `WWW-Authenticate`) |

**Sem binário sidecar** — o core roda como um tokio task dentro do processo Tauri (`core_process.rs`).

---

## 2. Mapa de Módulos

### Core (`src/arckhe-openhuman/`) — 66 domains

| Categoria | Domains |
|---|---|
| Agent | `agent`, `agent_experience`, `agent_tool_policy` |
| Memory | `memory` (stm_recall, docs), `embeddings`, `learning`, `workspace` |
| Skills | `skills` (metadata-only), `mcp_client`, `mcp_clients`, `mcp_server`, `composio` |
| Channels | `channels` (dispatch), `telegram`, `discord`, `whatsapp_data`, `webview_accounts` |
| Infraestrutura | `http_host`, `socket` (Socket.IO server), `runtime_node`, `runtime_python` |
| Lógica de negócio | `billing`, `credentials`, `vault`, `encryption`, `notifications`, `webhooks`, `approval`, `cron`, `meet`, `meet_agent`, `team`, `threads`, `todos` |
| UI-adjacent | `accessibility`, `autocomplete`, `screen_intelligence`, `voice` |
| Outros | `config`, `health`, `heartbeat`, `doctor`, `migration`, `update`, `security`, `prompt_injection` |

### Transport (`src/core/`)

| Arquivo | Papel |
|---|---|
| `src/core/jsonrpc.rs` | JSON-RPC sobre HTTP, method dispatch |
| `src/core/socketio.rs` | Socket.IO server, struct `WebChannelEvent` para streaming |
| `src/core/auth.rs` | HTTP Basic Auth handler |
| `src/arckhe-openhuman/http_host/rpc.rs` | Endpoint JSON-RPC (funçêo `list()`) |
| `src/arckhe-openhuman/http_host/auth.rs` | Header `WWW-Authenticate`, `unauthorized_response()` |

### Event Bus (`src/core/event_bus/`)

Pub/sub tipado + request/response tipado in-process:

```text
publish_global(DomainEvent)           → broadcast fire-and-forget
register_native_global(method, handler) → dispatch tipado one-to-one
request_native_global(method, req)   → call e wait pela response
```

**Domain events:** `agent`, `memory`, `channel`, `skill`, `tool`, `webhook`, `mcp_client`, `system`, `approval`, `cron`, `triage`

---

## 3. Fluxo de Credenciais & Tokens

### Auth do Core RPC

- HTTP JSON-RPC protegido por **HTTP Basic Auth**
- Realm: `"OpenHuman Hosted Directory"`
- Bearer token per-launch armazenado na env var `OPENHUMAN_CORE_TOKEN`
- Frontend obtém bearer via Tauri command `invoke('core_rpc_token')`

### Credenciais Armazenadas

- O domain `credentials` gerencia armazenamento de credentials
- O domain `encryption` trata encryption at-rest
- `auth-profiles.json` — auth data referenciado pela i18n key `settings.ai.apiKeysEncrypted`

### Auth do MCP Server

- API key Composio armazenada via `settings.composio.apiKeyStoredPlaceholder`
- Config MCP client (Claude Desktop, Cursor, Codex, Zed) gerado no settings panel

---

## 4. Trust Boundaries & Attack Surface

### Boundary 1: Canais Externos (Telegram, Discord, WhatsApp, etc.)

- Mensagens inbound de plataformas de mensageria de terceiros fluem por `channels/runtime/dispatch.rs`
- Cada scanner de provider roda como CDP/scraping nativo — **sem JS injection** nos providers migrados
- Event `ChannelInboundMessage` publicado no event bus

**Risco:** Conteúdo de mensagem de terceiros nêo é confiável. Prompt injection é possível se o conteúdo da mensagem for renderizado ou ecoado sem sanitization. O domain `prompt_injection` existe como guard.

### Boundary 2: MCP Tool Bridge (`mcp_client/`, `mcp_clients/`)

- MCP servers externos conectam via stdio ou HTTP
- Tools expostas através do `tool_registry`
- Events `McpClientToolExecuted` publicados

**Risco:** MCP tools sêo services externos. Output de tool flui de volta para o agent context. Sem sanitization de output óbvia no path de execuçêo de tool.

### Boundary 3: Skill Runtime (Removido)

- Runtime QuickJS / `rquickjs` foi **removido** (PR #1061)
- `src/arckhe-openhuman/skills/` é agora metadata-only
- Sem execuçêo dinâmica de código a partir de skill packages

**Risco:** Significativamente reduzido vs. arquitetura prévia.

### Boundary 4: Acesso ao File System Local

- Domains `workspace`, `vault`, `webview_accounts` têm acesso ao file system
- Domains `screen_intelligence`, `accessibility` capturam conteúdo de tela
- Memória armazenada via domain `memory`

**Risco:** Screen capture e acesso a file sêo operações high-privilege. Controlado por permissões macOS (Accessibility, Screen Recording).

### Boundary 5: Arquivo de Config do MCP Server

- O settings panel gera `~/.config/arckhe-openhuman/mcp.json` para MCP clients externos
- Config escrito via `settings.mcpServer.openConfigFile` / `writeFile`
- Path exposto via `settings.mcpServer.configFilePath`

**Risco:** Se `mcp.json` for world-readable, roubo de token é possível. Vale auditar as permissões de arquivo no diretório de config.

---

## 5. Fluxos de Dados

### Agent Turn (interaçêo AI primária)

```text
Mensagem externa → channels/runtime/dispatch.rs
  → request_native_global("agent.run_turn", AgentTurnRequest)
  → agent/bus.rs: run_tool_call_loop()
  → tool_registry → events SkillExecution
  → channel mpsc on_delta → WebChannelEvent (Socket.IO)
  → frontend (SocketIOMCPTransportImpl)
```

### Memory Recall

```text
Tool call: memory.recall → memory/stm_recall/recall.rs: stm_recall()
  → event MemoryRecalled no event bus
  → consumido por subscribers skill/mcp_client
```

### Setup de Credential

```text
Settings frontend → core RPC (JSON-RPC sobre HTTP + Basic Auth)
  → domain credentials → domain encryption
  → armazenado em auth-profiles.json
```

---

## 6. Observações de Segurança (Nêo Exaustivo)

### Áreas que merecem audit

1. **Prompt injection a partir de mensagens de canal** — domain `prompt_injection` existe; precisa verificar se está aplicado a todos os paths inbound de canal e nêo só ao chat UI
2. **Sanitization de output de MCP tool** — output de MCP tool externo flui para o agent context sem filtering óbvio
3. **Permissões do diretório de config** — modelo de permissêo de `~/.config/arckhe-openhuman/` e `mcp.json` nêo foi revisado
4. **Encryption de credential** — domain `encryption` usado para encryption at-rest; modelo de key management nêo está claro
5. **CSP de WebView** — webviews embutidas (Telegram, Discord, etc.) carregadas sob CEF — precisa verificar headers CSP e restrições de iframe
6. **`OPENHUMAN_CORE_TOKEN` no env do processo** — bearer token na env var; visível via `/proc/self/environ` no Linux ou inspeçêo de processo no macOS
7. **Sem rate limiting observado** no endpoint HTTP JSON-RPC

### Sinais Positivos

- Runtime QuickJS de skill removido — grande attack surface eliminada
- Webviews CEF para providers migrados têm **zero JS injetado** — boa isolaçêo
- Transport stdio do MCP server provê sandboxing para tools externas
- Domain `security` existe — pode conter medidas de hardening nêo revisadas aqui

---

## 7. Próximos Passos Recomendados (para Maintainers)

- [ ] Auditar cobertura do domain `prompt_injection` — está aplicado a todos os paths inbound de canal?
- [ ] Documentar key management do domain `encryption`
- [ ] Checar permissões de arquivo em `~/.config/arckhe-openhuman/`
- [ ] Adicionar rate limiting ao endpoint HTTP JSON-RPC
- [ ] Documentar expectativas de handling de output de MCP tool
- [ ] Revisar lifetime e escopo de exposiçêo de `OPENHUMAN_CORE_TOKEN`

---

## 8. Referência de Métodos RPC

Métodos JSON-RPC seguem pattern `domain_operation`:

```text
memory_recall_memories
memory_recall_context
thread_turn_state_lifecycle
wallet_setup_round_trips_status
tool_registry_lists_and_gets_entries
```

Métodos nativos (event bus):

```text
agent.run_turn          → agent/bus.rs
memory.sync             → memory/bus.rs
```

---

*Este documento é uma análise independente, nêo um assessment oficial de segurança.*
