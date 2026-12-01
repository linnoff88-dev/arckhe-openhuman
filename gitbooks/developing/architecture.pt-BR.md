> 🇧🇷 Traduçêo pt-BR. Original: [architecture.md](architecture.md)

---
description: Referência profunda de arquitetura para a codebase OpenHuman — repo layout, runtime scope, dual-socket sync, RPC flow.
icon: code-branch
---

# OpenHuman Architecture

**AI-powered super assistant para comunidades crypto, construído em Rust.**

OpenHuman é uma plataforma cross-platform de comunicaçêo e automaçêo feita sob medida para o ecossistema cryptocurrency. Uma única codebase React + Rust (Tauri) pode targetar múltiplas plataformas; **o que documentamos e shipamos para usuários hoje é desktop apenas** — **Windows, macOS e Linux**. Android, iOS e web **nêo** sêo suportados em docs ou releases atuais. O stack inclui um runtime Node.js gerenciado para skills tool-capable, infraestrutura WebSocket persistente Rust-native, e um AI tool protocol que deixa language models invocarem qualquer serviço conectado em tempo real.

---

## Layout do repositório (monorepo)

| Path                    | Conteúdo                                                                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`app/`**              | Workspace Yarn **`openhuman-app`**: UI Vite/React (`app/src/`), Tauri shell (`app/src-tauri/`), testes Vitest                                                       |
| **`src/`** (raiz)       | Library Rust **`openhuman_core`** + binário CLI **`openhuman-core`** — core server, JSON-RPC, runtime JavaScript first-class (`src/arckhe-openhuman/javascript/`) backed por uma implementaçêo Node.js gerenciada, channels, memory etc. |
| **`Cargo.toml`** (raiz) | Builda o binário `openhuman-core` (`cargo build --bin openhuman-core`) staged em `app/src-tauri/binaries/` para o bundle desktop                                    |
| **`skills/`**           | Skill packages consumidos pelo runtime                                                                                                                              |
| **`docs/`**             | Este book + guias per-tree (`docs/src/`, `docs/src-tauri/`)                                                                                                         |

A **WebView** do app desktop carrega a UI de `app/`; RPC pesado e skills rodam no processo **`openhuman-core`**, alcançável via HTTP do host Tauri (`core_rpc_relay`).

---

## Alcance de plataforma

**Suportado hoje (usuários finais):** desktop. Windows, macOS, Linux (installers nativos).

**Nêo suportado ainda:** Android, iOS, cliente web standalone (podem existir como targets experimentais no repo; nêo trate como product-ready).

```
                        OpenHuman (shipping)
                            |
                         Desktop
                    /      |      \
               Windows   macOS   Linux
                x64      x64     x64
               ARM64    ARM64   ARM64
```

Tauri v2 compila o Rust core em binários nativos per plataforma, embarcando o React frontend como WebView leve. Builds desktop produzem installers `.dmg`, `.msi`, `.AppImage` e `.deb`. Targets adicionais (mobile, web) estêo fora de escopo até explicitamente documentados como suportados.

---

## Arquitetura High-Level

```
+------------------------------------------------------------------+
|                        React Frontend                            |
|  Redux Toolkit  |  Socket.io Client  |  MCP Transport  |  UI    |
+------------------------------------------------------------------+
                          |  Tauri IPC Bridge  |
+------------------------------------------------------------------+
|                        Rust Core Engine                           |
|                                                                  |
|  +------------------+  +------------------+  +-----------------+ |
|  |  QuickJS Skills  |  |  Socket Manager  |  |  AI Encryption  | |
|  |  Runtime Engine   |  |  (Persistent WS) |  |  & Memory Store | |
|  +------------------+  +------------------+  +-----------------+ |
|                                                                  |
|  +------------------+  +------------------+  +-----------------+ |
|  |  Skill Registry  |  |  Cron Scheduler  |  |  Session & Auth | |
|  |  & Bridge APIs   |  |  (5s tick loop)  |  |  Management     | |
|  +------------------+  +------------------+  +-----------------+ |
|                                                                  |
|  +------------------+  +------------------+  +-----------------+ |
|  |   Telegram       |  |  SQLite Storage  |  |  OS Keychain    | |
|  |   Integration    |  |  (rusqlite)      |  |  Integration    | |
|  +------------------+  +------------------+  +-----------------+ |
+------------------------------------------------------------------+
                          |
              +-----------+-----------+
              |                       |
     Backend Services          External APIs
     (Socket.io Server)        (Telegram, etc.)
```

O frontend comunica com o Rust core **openhuman** de duas maneiras: **Tauri IPC** para um pequeno set de shell commands (janelas, AI file helpers, **`core_rpc_relay`**) e **HTTP JSON-RPC** para o processo core para business logic e skills. O core é dono de conexões persistentes onde aplicável, trabalho criptográfico para memory/features, e execuçêo sandboxed de skill via **QuickJS**.

---

## Performance Rust-Powered

OpenHuman escolheu Tauri + Rust em vez de Electron por razões fundamentais de performance e segurança:

| Métrica                       | OpenHuman (Tauri + Rust)                                  | Electron App típico          |
| ----------------------------- | --------------------------------------------------------- | ---------------------------- |
| Tamanho de binário            | Feature-dependent (CEF runtime + skills bundle dominam)   | ~150 MB+                     |
| Memória per skill context     | ~1-2 MB (QuickJS)                                         | ~150 MB+ (Chromium renderer) |
| Cold startup                  | Sub-500ms                                                 | 2-5 segundos                 |
| Garbage collection pauses     | None (Rust ownership model)                               | V8 GC pauses                 |
| Memory safety                 | Compile-time guaranteed                                   | Runtime exceptions           |
| Implementaçêo TLS             | rustls (sem dependência OpenSSL)                          | BoringSSL do Chromium        |

**Por que isto importa para uma plataforma crypto**: traders e analystas rodam OpenHuman ao lado de tools resource-intensive — charting software, múltiplas browser tabs, trading terminals. Um binário nativo com startup sub-500ms significa que o app parece nativo e fica fora do caminho. Zero GC pauses significa que feeds de preço em tempo real e alertas nunca sêo atrasados por memory management.

O **Tokio async runtime** dirige todo I/O. Conexões WebSocket, requisições HTTP, file operations e comunicaçêo inter-skill como tasks non-blocking num thread pool. Milhares de operações concorrentes (skill executions, cron jobs, socket events) compartilham um set fixo pequeno de threads do SO.

---

## Infraestrutura Socket Real-Time

OpenHuman implementa uma **arquitetura dual-socket**: um WebSocket client Rust-native no desktop e um JavaScript Socket.io client no web. A implementaçêo Rust sobrevive a app backgrounding, opera independente do WebView e lida com TLS via rustls.

```
Desktop Mode:                          Web Mode:

+-------------+                        +-------------+
|  React UI   |                        |  React UI   |
+------+------+                        +------+------+
       | Tauri IPC                            | Direct
+------+------+                        +------+------+
|  Rust Socket |                        |  JS Socket  |
|  Manager     |                        |  .io Client |
+------+------+                        +------+------+
       | tokio-tungstenite                    | Socket.io
       | + rustls TLS                         | (websocket/polling)
+------+------+                        +------+------+
|   Backend   |                        |   Backend   |
+-------------+                        +-------------+
```

**Rust Socket Manager** implementa framing Engine.IO v4 + Socket.IO v4 sobre WebSocket cru:

- **Handshake**: WebSocket connect, Engine.IO OPEN (extrai `sid`, `pingInterval`, `pingTimeout`), Socket.IO CONNECT com JWT auth, CONNECT ACK
- **Keep-alive**: Responde Engine.IO PING com PONG; timeout threshold = `pingInterval + pingTimeout + 5s` (default: 50 segundos)
- **Reconnection**: Exponential backoff de 1 segundo a 30 segundos máx. Reseta para 1s depois que uma conexêo bem-sucedida é perdida; continua crescendo se conexêo nunca foi estabelecida
- **CORS bypass**: O HTTP client `reqwest` do Rust faz chamadas de API externas diretamente, sem restrições de CORS de browser

A conexêo socket é **shared entre todas as skills**. Quando eventos chegam, o socket manager roteia para a skill apropriada via async message channels. Isto elimina overhead de conexêo per-skill inteiramente.

**Protocolo `tool:sync`**: a cada socket connect e mudança de lifecycle de skill, o client emite um evento `tool:sync` contendo a lista completa de tools disponíveis com seu connection status. Isto mantém o backend AI system ciente de todas as capabilities em tempo real.

---

## Skills Runtime Engine

A capability definidora do OpenHuman é seu **sandboxed JavaScript execution engine** rodando dentro do processo Rust. Skills sêo scripts de automaçêo leves que estendem a plataforma com tools custom, integrações e tasks agendadas.

```
+---------------------------------------------------------------+
|                     RuntimeEngine                             |
|                                                               |
|  +-------------------+  +-------------------+                 |
|  | SkillRegistry     |  | CronScheduler     |                |
|  | (HashMap + MPSC)  |  | (5s tick loop)    |                |
|  +--------+----------+  +--------+----------+                |
|           |                      |                            |
|  +--------v----------+  +--------v----------+  +----------+  |
|  | JavaScript Layer  |  | runtime_node      |  |  Bridge  |  |
|  | skill metadata    |  | managed Node.js   |  |   APIs   |  |
|  | + prompt context  |  | system/bundled    |  +----+-----+  |
|  | + tool discovery  |  | tool execution    |       |        |
|  +-------------------+  +-------------------+       |        |
|                                                      |        |
|  +---------------------------------------------------v-----+ |
|  |  net  |  db  |  store  |  cron  |  log  |  tauri  |     | |
|  |  HTTP    SQLite  KV       Schedule  Log    Platform|     | |
|  +------------------------------------------------------+   | |
+---------------------------------------------------------------+
```

**Node.js Runtime**: o core resolve um system `node` compatível quando possível e caso contrário instala uma distribuiçêo gerenciada no cache do OpenHuman. Skills primariamente expõem tool metadata e usam o runtime bridge para listar e executar tools em vez de rodar VMs QuickJS isoladas dentro do core.

| Parâmetro              | Valor |
| ---------------------- | ----- |
| Public language slot   | `javascript` |
| Current JS backend     | `runtime_node` |
| Managed Node version   | `v22.11.0` por default |
| Runtime source         | system `node` ou managed install |
| Integrity verification | SHA-256 contra `SHASUMS256.txt` |

**Arquitetura tool bridge**: pacotes `SKILL.md` fornecem metadata, instruções e helpers JS bundled opcionais. O Rust core é dono do tool registry autoritativo, e a ponte de runtime JavaScript lista tools e dispatcha named tool calls no core ou em helpers Node-backed.

**Bridge APIs** expõem capabilities da plataforma para o runtime bridge e helpers Node-backed:

| Bridge    | Capability                                                  |
| --------- | ----------------------------------------------------------- |
| **net**   | HTTP fetch via `reqwest` (30s default timeout, todos métodos) |
| **db**    | Banco SQLite per skill via `rusqlite`                       |
| **store** | Persistência key-value                                      |
| **cron**  | Schedule registration (expressões cron 6-field)             |
| **log**   | Logging estruturado roteado pelo crate Rust `log`           |
| **tauri** | Platform detection, notifications, env vars whitelisted     |

**Skill discovery** usa `SKILL.md` mais resources bundled opcionais:

| Field              | Propósito |
| ------------------ | --------- |
| `name`             | Nome display human-readable |
| `description`      | Sumário de trigger/selection |
| `metadata.id`      | Skill slug estável quando presente |
| `allowed-tools`    | Guidance de allowlist de tool |
| bundled resources  | scripts, references, assets |

Skills sêo sincronizadas de um repositório GitHub e descobertas em runtime. Execuçêo nêo é mais modelada como uma VM QuickJS embarcada por skill; comportamento JavaScript flui pelo shared runtime bridge em vez.

**Cron scheduler**: um loop de tick de 5 segundos checa todos os schedules registrados contra UTC time, usando o crate `cron` para parse de expressêo. Quando um schedule dispara, o scheduler envia mensagem `CronTrigger` para o channel da skill, invocando o handler `onCronTrigger()` da skill.

---

## AI & Tool Protocol (MCP)

OpenHuman implementa o **Model Context Protocol**, uma camada JSON-RPC 2.0 sobre Socket.io que deixa AI models descobrirem e invocarem tools expostas por skills.

```
User Prompt
    |
    v
AI Model (Backend)
    |
    |  1. mcp:listTools  -->  Frontend/Rust agrega todas as skill tools
    |  <-- tool catalog
    |
    |  2. Decide qual tool chamar
    |
    |  3. mcp:toolCall { skillId__toolName, arguments }
    |         |
    |         v
    |     Socket Manager roteia para Skill Registry
    |         |
    |         v
    |     QuickJS Skill Instance executa tool
    |         |
    |         v
    |     Bridge API call (HTTP, DB, etc.)
    |         |
    |  <-- mcp:toolCallResponse { result }
    |
    v
AI Response ao User
```

**Transport**: timeout de 30 segundos por request, prefixo de evento `mcp:`, IDs de request rastreados num pending response map. Tool names sêo namespaceados como `skillId__toolName` para roteamento sem ambiguidade.

**Tool sync**: o evento `tool:sync` broadcasta o inventário completo de tools — skill ID, name, connection status e tool list — a cada socket connect e mudança de skill state. O backend AI system sempre tem visêo atualizada das capabilities disponíveis.

**AI Memory System**:

| Feature            | Implementaçêo                                          |
| ------------------ | ------------------------------------------------------ |
| Encryption at rest | AES-256-GCM com Argon2id key derivation                |
| Chunking           | 512 tokens por chunk, 64-token overlap                 |
| Search             | Hybrid: 70% vector similarity + 30% FTS5 full-text     |
| Embeddings         | OpenAI `text-embedding-3-small`                        |
| Knowledge graph    | Neo4j via REST API para relações de entidade           |
| Sessions           | Transcripts JSONL com compaction e tool compression    |

Memory encryption keys derivam de user credentials via Argon2id, garantindo arquivos de memory ilegíveis sem autenticaçêo. A busca hybrid combina entendimento semântico (vector similarity) com precisêo de keyword (SQLite FTS5) para recall confiável.

---

## Arquitetura de Segurança

```
+-------------------------------------------------------------------+
|                      Camadas de Segurança                         |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  |  OS Keychain     |  |  AES-256-GCM     |  |  Sandboxed       | |
|  |  (macOS/Win/Lin) |  |  Memory Encrypt  |  |  QuickJS per     | |
|  |  for credentials |  |  + Argon2id KDF  |  |  skill (64 MB)   | |
|  +------------------+  +------------------+  +------------------+ |
|                                                                   |
|  +------------------+  +------------------+  +------------------+ |
|  |  Single-Use      |  |  rustls TLS      |  |  No localStorage | |
|  |  Login Tokens    |  |  for all network |  |  for sensitive   | |
|  |  (5-min TTL)     |  |  connections     |  |  data            | |
|  +------------------+  +------------------+  +------------------+ |
+-------------------------------------------------------------------+
```

- **Credential storage**: integraçêo com OS keychain via crate `keyring` (macOS Keychain, Windows Credential Manager, Linux Secret Service) — desktop only
- **Memory encryption**: AES-256-GCM com Argon2id key derivation. Toda AI memory é encriptada em rest
- **Skill sandboxing**: cada instância QuickJS tem memory limits impostos (64 MB default) e stack limits (512 KB). Sem cross-skill memory access
- **Auth handoff**: autenticaçêo web-to-desktop usa single-use login tokens com TTL de 5 minutos, trocados via Rust HTTP client (bypassa CORS)
- **Network TLS**: todas as conexões WebSocket e HTTP usam rustls — sem dependência do OpenSSL da plataforma
- **State management**: dados sensíveis vivem em Redux (memória) e OS keychain (persistente). Sem localStorage para credenciais ou tokens
- **Prompt injection guard**: user prompts sêo normalizados/scored e enforced server-side (`allow | review | block`) antes de execuçêo de model/tool. Veja [`docs/PROMPT_INJECTION_GUARD.md`](../../docs/PROMPT_INJECTION_GUARD.md)

---

## Fluxo de Dados End-to-End

Um fluxo completo de user action a serviço externo e de volta:

```
User digita comando no chat UI
          |
          v
React Frontend dispatcha para AI provider
          |
          v
AI model recebe prompt + tool catalog (via tool:sync)
          |
          v
AI decide invocar uma skill tool (ex.: send Telegram message)
          |
          v
mcp:toolCall event enviado sobre Socket.io
          |
          v
Socket Manager (Rust) recebe event, parseia skillId__toolName
          |
          v
Skill Registry roteia message para QuickJS instance correto via MPSC channel
          |
          v
QuickJS skill executa tool handler
          |
          v
Bridge API: net.rs faz HTTP request via reqwest (CORS-free, rustls TLS)
          |
          v
External service responde (ex.: Telegram API)
          |
          v
Result flui de volta: Bridge -> QuickJS -> Registry -> Socket -> MCP -> AI -> UI
          |
          v
User vê o resultado no chat interface
```

Toda camada é async e non-blocking. O Rust core processa milhares de skill executions, cron triggers e socket events concorrentes num fixed Tokio thread pool.

---

## Technology Stack

| Camada         | Technology                      | Por quê                                                  |
| -------------- | ------------------------------- | -------------------------------------------------------- |
| **Frontend**   | React 19, TypeScript 5.8        | Modern component model, type safety                      |
| **State**      | Redux Toolkit + Persist         | Predictable state com offline persistence                |
| **Build**      | Vite 7                          | Sub-second HMR, builds production otimizados             |
| **Styling**    | Tailwind CSS                    | Utility-first, design system consistente                 |
| **Framework**  | Tauri v2                        | Native cross-platform com overhead mínimo                |
| **Language**   | Rust (2021 edition)             | Memory safety, zero-cost abstractions                    |
| **Async**      | Tokio                           | High-performance async I/O runtime                       |
| **JS Runtime** | Node.js                         | Managed V8 runtime para tool helpers e skill-adjacent JS |
| **Database**   | SQLite (rusqlite)               | Embedded, zero-config, isolamento per-skill              |
| **WebSocket**  | tokio-tungstenite + rustls      | Persistent connections com native TLS                    |
| **HTTP**       | reqwest                         | Async HTTP com suporte rustls + native-tLS               |
| **Encryption** | aes-gcm + argon2                | AES-256-GCM encryption, Argon2id key derivation          |
| **Scheduling** | cron crate + custom scheduler   | Standard cron expressions, 5-second resolution           |
| **Telegram**   | Removed                         | Telegram integration removed                             |
| **Realtime**   | Socket.io (client)              | Comunicaçêo bidirecional event-based                     |
| **AI**         | MCP (JSON-RPC 2.0)              | Standardized tool protocol para LLM integration          |
| **Search**     | OpenAI embeddings + SQLite FTS5 | Hybrid semantic + keyword search                         |
| **Graph**      | Neo4j                           | Entity relationship knowledge graph                      |

---

## iOS Client (experimental)

O iOS client é um app Tauri v2 que compartilha a codebase UI React/TypeScript mas ship **sem Rust core binary on-device**. Toda lógica AI, RPC e domain permanece no desktop core; o app iOS é um thin transport client.

### Arquitetura de transport

```
iOS App (React + Tauri iOS shell)
  |
  TransportManager  (app/src/services/transport/TransportManager.ts)
  |-- LanHttpTransport     direct HTTP para desktop core (mesma LAN)
  |-- TunnelTransport      socket.io relay; E2E encrypted
  |-- CloudHttpTransport   fallback via cloud backend API
```

Transport é selecionado por `ConnectionProfile` armazenado em secure storage. No pairing, o app iOS armazena `{channelId, sessionToken, corePubkey, devicePrivkey}`.

### Pairing flow

1. Desktop: RPC `devices_create_pairing` -> backend emite `{channelId, pairingToken, sessionToken}`.
2. Desktop mostra QR: `openhuman://pair?cid=<>&pt=<>&cpk=<>&rpc=<>&exp=<>`.
3. iOS escaneia QR, gera X25519 keypair, conecta ao backend (`tunnel:connect`, `role:client`).
4. Backend consome `pairingToken` (single-use) e retorna iOS `sessionToken`.
5. X25519 key agreement sobre `tunnel:frame` -> XChaCha20-Poly1305 symmetric key.
6. Desktop emite `DomainEvent::DevicePaired`; device aparece no Devices panel.

### Paths chave

| Path | Propósito |
| --- | --- |
| `src/arckhe-openhuman/devices/` | Devices domain Rust (pairing, store, crypto, event bus) |
| `app/src/services/transport/` | Estratégias de transport TS + manager |
| `app/src/lib/tunnel/` | Tunnel crypto TS (X25519 + XChaCha20-Poly1305) |
| `app/src/pages/ios/` | Telas iOS-specific (PairScreen, MascotScreen) |
| `packages/tauri-plugin-ptt/` | Swift PTT plugin (AVAudioEngine + SFSpeechRecognizer) |
| `app/src-tauri/Info.ios.plist` | Privacy strings para iOS Info.plist |
| `docs/ios/SETUP.md` | Guia de setup developer |

### Segurança

- Tunnel backend é blind forwarder — nunca vê plaintext payloads.
- `pairingToken` é single-use, TTL'd, hashed at rest no backend.
- `sessionToken` é per-peer e revocável do Devices panel desktop.
- Speech recognition roda on-device (Apple Speech framework); áudio nunca sai do device.
- **TODO:** migrar iOS symmetric session key para Keychain para persistência entre restarts.

### Dependência backend

`tinyhumansai/backend#709` implementa o protocolo socket.io `tunnel:register` / `tunnel:connect` / `tunnel:frame`. Pairing end-to-end nêo funciona até essa PR ser merged e deployed.
