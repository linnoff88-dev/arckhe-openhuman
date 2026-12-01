> 🇧🇷 Traduçêo pt-BR. Original: [tauri-shell.md](tauri-shell.md)

---
description: O desktop host (`app/src-tauri/`) — Tauri v2 + WebView, IPC, lifecycle de core embarcado, core bridge.
icon: desktop
---

# Tauri shell (`app/src-tauri/`)

O desktop host do OpenHuman: Tauri v2 + WebView, IPC commands, gerenciamento de janela e bridge para o runtime Rust `openhuman-core` embarcado (core JSON-RPC). **Nêo** duplica o domain stack completo; isso vive na crate Rust da raiz do repo (`openhuman_core`, `src/main.rs`).

## Responsabilidades

1. **Web UI** — Carrega o build Vite de `app/dist` (ou dev server na porta 1420).
2. **IPC** — Expõe um set pequeno e explícito de Tauri commands (veja [Commands](#tauri-ipc-commands-app-src-tauri)).
3. **Core lifecycle** — Inicia o in-process core server e proxia JSON-RPC via `core_rpc_relay`.
4. **AI prompts em disco** — Resolve `src/arckhe-openhuman/agent/prompts` bundled de resources / dev cwd para `ai_get_config` / `write_ai_config_file`.
5. **Window + tray** — Comportamento de janela desktop e system tray (veja `lib.rs`).

## Modelo de processo do core

`app/package.json` `core:stage` é intencionalmente um no-op mantido por compatibilidade de script. O app desktop linka o core in-process, entêo builds locais nêo precisam mais de um sidecar `openhuman-core-*` staged sob `app/src-tauri/binaries/`.

## Recovery de processo travado

Quit normal do app roda teardown de `RunEvent::ExitRequested`: child webviews sêo fechadas antes do CEF shutdown, o cancellation token do core embarcado é disparado, e a sweep final de processo envia `SIGTERM` a children diretos antes de escalar holdouts com `SIGKILL` após um curto grace period. Sumários de sweep sêo logados como `[app] sweep: term=N kill=M total=K`; qualquer count `kill` nêo-zero é um warning e significa que um child ignorou shutdown graceful.

No macOS, exits duros (Force Quit, `SIGKILL`, renderer crash) podem pular teardown normal. O próximo launch roda startup recovery antes do CEF cache preflight: lista processos OpenHuman cujo executable path pertence ao `.app/Contents` do launching, pula o processo atual, envia `SIGTERM`, espera brevemente, depois `SIGKILL`a stragglers que ainda casam o mesmo pid+command. Logs usam o prefixo `[startup-recovery]`.

Startup recovery pula quando `OPENHUMAN_CORE_REUSE_EXISTING=1` está set (para reuse manual de CLI-core ainda funcionar) e quando o `SingletonLock` do CEF é segurado por um processo vivo (para o caminho normal de segunda instância falhar sem matar o app já rodando). O Tauri command `process_diagnostics_list_owned` retorna a lista de processos atualmente owned; a implementaçêo macOS é bundle-scoped, Linux/Windows atualmente retornam vazio.

## Arquitetura do Tauri shell (`app/src-tauri/`)

### Overview

A crate **`app/src-tauri`** (Rust package **`OpenHuman`**, binário **`OpenHuman`**) é um host **desktop-only**. Embarca a UI React, registra plugins (deep link, opener, OS, notifications, autostart, updater), gerencia a main window e tray, e **relaya JSON-RPC** para o embedded core server.

Targets nêo-desktop falham em compile time (`compile_error!` em `lib.rs`).

### Layout de diretório (real)

```
app/src-tauri/src/
├── lib.rs                 # `run()`, ações tray/menu, plugins, `generate_handler!`, startup do core
├── main.rs                # Binary entry
├── core_process.rs        # CoreProcessHandle, task do embedded core server
├── core_rpc.rs            # HTTP client para core JSON-RPC
├── commands/
│   ├── mod.rs             # Re-exports
│   ├── core_relay.rs      # `core_rpc_relay`, bootstrap de core service-managed
│   ├── openhuman.rs       # Daemon host config, helpers de service estilo systemd
│   └── window.rs          # show/hide/minimize/close window
└── utils/
    ├── mod.rs
    └── dev_paths.rs       # Resolve paths de AI prompts bundled
```

**Nêo** existe `src-tauri/src/services/session_service.rs` nesta árvore; semântica de sessêo é handled na camada web + backend + core conforme aplicável.

### Data flow: UI → core

```
React (invoke)
    → core_rpc_relay { method, params, serviceManaged? }
        → core_rpc::call HTTP POST para OPENHUMAN_CORE_RPC_URL
            → embedded openhuman core server
```

`CoreProcessHandle` em `core_process.rs` é dono da task do embedded server; `commands/core_relay.rs` opcionalmente garante que um core **service-managed** está rodando antes de relayar.

### Comportamento de window e tray

- O shell cria um tray icon no startup e plug ações para abrir a main window ou quit.
- Em daemon mode (`daemon` / `--daemon`), a main window é escondida no launch e pode ser reaberta de ações do tray.
- No macOS `RunEvent::Reopen` também restaura e foca a main window.
- Windows e Linux usam as mesmas ações de tray (`Open OpenHuman`, `Quit`), com diferenças de rendering de tray específicas de desktop-environment em alguns setups Linux.

### Recursos bundled

`tauri.conf.json` bundla **`../../skills/skills`** e **`../../src/arckhe-openhuman/agent/prompts`** para skills e prompt markdown shipparem com o app.

### Relacionado

- IPC surface: veja a seçêo [Commands](#tauri-ipc-commands-app-src-tauri) abaixo
- HTTP bridge: veja a seçêo [Core bridge & helpers](#core-bridge-helpers-app-src-tauri) abaixo
- Rust domains (implementaçêo): repo root `src/arckhe-openhuman/`, `src/core_server/`

## Tauri IPC commands (`app/src-tauri`)

Todos os commands sêo registrados em **`app/src-tauri/src/lib.rs`** dentro de `tauri::generate_handler![...]` (desktop build). Nomes abaixo sêo os nomes **Rust** dos commands (camelCase em JS via serde onde aplicável).

### Demo / diagnostics

| Command | Propósito                                  |
| ------- | ------------------------------------------ |
| `greet` | Demo string (safe to remove em produçêo)   |

### AI configuration (bundled prompts)

| Command                | Propósito                                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ai_get_config`        | Constrói `AIPreview` de `SOUL.md` / `TOOLS.md` resolvidos sob `src/arckhe-openhuman/agent/prompts` bundled ou dev |
| `ai_refresh_config`    | Mesmo read path que `ai_get_config` (refresh hook)                                                         |
| `write_ai_config_file` | Escreve um único `.md` sob `src/arckhe-openhuman/agent/prompts` do repo (dev / safe filename checks)              |

### Core JSON-RPC relay

| Command          | Propósito                                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------- |
| `core_rpc_relay` | Body: `{ method, params?, serviceManaged? }` → forwarda para HTTP JSON-RPC local **`openhuman-core`** (`core_rpc.rs`) |

Use **`app/src/services/coreRpcClient.ts`** (`callCoreRpc`) do frontend.

### Gerenciamento de window

De **`commands/window.rs`** (nomes podem variar levemente; veja `lib.rs`):

| Command             | Propósito         |
| ------------------- | ----------------- |
| `show_window`       | Mostra main window |
| `hide_window`       | Esconde main window |
| `toggle_window`     | Toggle visibilidade |
| `is_window_visible` | Consulta visibilidade |
| `minimize_window`   | Minimiza          |
| `maximize_window`   | Maximiza          |
| `close_window`      | Fecha             |
| `set_window_title`  | Set string de title |

### Helpers de OpenHuman daemon / service

De **`commands/openhuman.rs`** (veja source para payloads exatos):

| Command                            | Propósito                                          |
| ---------------------------------- | -------------------------------------------------- |
| `openhuman_get_daemon_host_config` | Lê preferências de daemon host (ex.: tray)         |
| `openhuman_set_daemon_host_config` | Persiste preferências de daemon host               |
| `openhuman_service_install`        | Instala background service (platform-specific)     |
| `openhuman_service_start`          | Inicia service                                     |
| `openhuman_service_stop`           | Para service                                       |
| `openhuman_service_status`         | Consulta status                                    |
| `openhuman_service_uninstall`      | Desinstala service                                 |

### Picker de screen share (CEF / macOS)

De **`screen_capture/mod.rs`**. Backea o shim in-page `getDisplayMedia` em `webview_accounts/runtime.js`. Session-gated: o shim deve abrir uma sessêo com um gesto de usuário vivo antes que enumeraçêo / captura de thumbnails seja bem-sucedida. Veja issue #713 (picker UX) + #812 (session gating).

| Command                         | Propósito                                                                                                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `screen_share_begin_session`    | Abre sessêo de 30s de uma account webview, após um gesto `navigator.userActivation.isActive`. Retorna `{ token, sources }`. Rate-limited a 10/min por conta.           |
| `screen_share_thumbnail`        | Captura thumbnail de uma source única como base64 PNG. Exige token vivo e um `id` para o qual a sessêo foi emitida. macOS only; outras plataformas retornam erro.      |
| `screen_share_finalize_session` | Fecha a sessêo. Chamado pelo shim em Share ou Cancel; safe chamar com token unknown/expired (no-op).                                                                   |

### Workspace file links

De **`workspace_paths.rs`** (fecha `#1402`). Estes commands aceitam apenas paths workspace-relative. O shell resolve cada path contra o OpenHuman workspace ativo, canonicaliza o target e rejeita traversal, absolute paths, prefixos URI-like e symlink escapes antes de abrir ou ler qualquer coisa.

| Command                  | Propósito                                                                |
| ------------------------ | ------------------------------------------------------------------------ |
| `open_workspace_path`    | Abre arquivo ou diretório workspace existente com app default do SO.     |
| `reveal_workspace_path`  | Revela arquivo ou diretório workspace existente no file manager do SO.   |
| `preview_workspace_text` | Lê preview UTF-8 capped de arquivo workspace existente.                  |

### Removidos / nêo presentes

Os seguintes **nêo** existem na lista `generate_handler!` atual: `exchange_token`, `get_auth_state`, `socket_connect`, `start_telegram_login`. Autenticaçêo e sockets sêo handled no app **React** e no processo **core**, nêo via estes nomes IPC.

### Exemplo: core RPC

```typescript
import { invoke } from "@tauri-apps/api/core";

const result = await invoke("core_rpc_relay", {
  request: {
    method: "your.rpc.method",
    params: { foo: "bar" },
    serviceManaged: false,
  },
});
```

---

_Veja `app/src-tauri/src/lib.rs` para a lista autoritativa._

## Core bridge & helpers (`app/src-tauri`)

Este documento substitui o antigo split "SessionService / SocketService". A crate Tauri **nêo** embarca um Socket.io server duplicado nem Telegram client; em vez disso foca em **gerenciamento de processo** e **HTTP JSON-RPC** para o binário **`openhuman-core`**.

### `CoreProcessHandle` (`core_process.rs`)

- Resolve o executable **`openhuman-core`** (staged sob `binaries/` ou layout `PATH` / dev).
- Inicia ou attacha ao processo core e expõe sua RPC URL (`OPENHUMAN_CORE_RPC_URL`).
- Usado durante app setup em `lib.rs` (`app.manage(core_handle)`).

### `core_rpc` (`core_rpc.rs`)

- HTTP client para a JSON-RPC surface do core (localhost).
- Usado por **`core_rpc_relay`** para forwardar `method` + `params` do frontend.

### `commands/core_relay.rs`

- **`core_rpc_relay`** — garante que o core está rodando (in-process handle ou path **service-managed**), depois chama `core_rpc`.
- **`ensure_service_managed_core_running`** — bootstrapa service estilo systemd/launchd quando RPC está down (comportamento platform-specific dentro do core CLI).

### `commands/openhuman.rs`

- Daemon host JSON config (ex.: visibilidade do tray) sob o app data directory.
- Helpers install/start/stop/status/uninstall para o background service **openhuman**.

### `utils/dev_paths.rs`

- Resolve **`src/arckhe-openhuman/agent/prompts`** para desenvolvimento e paths de resource bundled para AI preview.

### `utils/tauriSocket.ts` (frontend)

Nêo está em `src-tauri`, mas **par** com o shell: o app React escuta eventos Tauri que espelham atividade de socket ao usar o cliente Rust-side. Veja `app/src/utils/tauriSocket.ts` e o capítulo [Frontend Services](frontend.md#services-layer).

---
