> 🇧🇷 Traduçêo pt-BR. Original: [cef.md](cef.md)

---
description: >-
  Por que OpenHuman ship seu próprio runtime Chromium, para que usamos hoje e
  o que a mesma superfície CDP desbloqueia em seguida.
icon: chrome
---

# Chromium Embedded Framework

OpenHuman nêo roda no webview embutido da plataforma. Ele ship seu próprio **runtime Chromium Embedded Framework (CEF)** via um fork de `tauri-runtime`, e essa única decisêo é load-bearing para quase toda feature "OpenHuman sabe o que está acontecendo nas suas tools" no produto.

Esta página explica por que CEF está no bundle, para que a codebase usa hoje e onde a mesma superfície pode ir.

## Por que CEF em vez de um webview stock

Tauri stock usa o webview nativo de cada plataforma — WKWebView no macOS, WebView2 no Windows, WebKitGTK no Linux. Eles funcionam bem para renderizar o app OpenHuman em si. Têm uma limitaçêo fatal para nosso caso de uso: **nenhum deles expõe Chrome DevTools Protocol (CDP)**.

CDP é a primitive load-bearing. Toda feature "veja o que acontece dentro de Slack / WhatsApp / Telegram / Discord / Meet" no OpenHuman fala com esses apps embarcados via CDP, nêo via JavaScript injetado. CDP nos dá:

* `Target.getTargets` para descobrir cada página e service worker.
* `IndexedDB.requestDatabaseNames` / `requestDatabase` / `requestData` para percorrer o storage local de um app de terceiro.
* `DOMSnapshot.captureSnapshot` para inspeçêo read-only de DOM que nêo dispara reatividade de framework.
* `Runtime.evaluate` para leituras one-shot efêmeras (um único serializer JSON fixo, nunca uma ponte persistente).
* `Page.addScriptToEvaluateOnNewDocument` para o pequeno número de casos onde genuinamente precisamos de um shim renderer-side antes do JS da página rodar.

Webviews stock nêo nos dêo nada disso. Por isso vendemos CEF.

O runtime vendado vive em [`app/src-tauri/vendor/tauri-cef/`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/app/src-tauri/vendor/tauri-cef) (forkado do branch upstream `tauri-cef` para `tinyhumansai/tauri-cef:feat/cef-notification-intercept`, atualmente CEF 146.4.1). Cada crate Tauri é patchado em `app/src-tauri/Cargo.toml` via `[patch.crates-io]` para apontar a este fork. O CLI `cargo-tauri` vendado bundla Chromium corretamente em `Contents/Frameworks/`; o stock `@tauri-apps/cli` produz um bundle quebrado que panica em `cef::library_loader::LibraryLoader::new`. [`scripts/ensure-tauri-cli.sh`](../../scripts/ensure-tauri-cli.sh) reinstala o CLI vendado sempre que o fork é mais novo que o binário instalado.

## Para que CEF é usado hoje

### Webviews de terceiro embarcadas

Todo provider conectado que roda como app web hospedado ganha sua própria child CEF webview:

* WhatsApp Web
* Telegram Web
* Slack
* Discord
* Google Meet
* LinkedIn
* Gmail
* Zoom
* browserscan

Storage por conta é isolado em `{app_local_data_dir}/webview_accounts/{id}/`. Dois workspaces Slack, dois browser profiles. Código: [`app/src-tauri/src/webview_accounts/mod.rs`](../../app/src-tauri/src/webview_accounts/mod.rs).

### Scanners dirigidos por CDP

Cada provider tem um **scanner module** em [`app/src-tauri/src/`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/app/src-tauri/src). Cada scanner mantém um WebSocket long-lived ao `--remote-debugging-port=19222` do CEF e tika num schedule fixo:

| Scanner            | Cadência                         | O que faz                                                            |
| ------------------ | -------------------------------- | -------------------------------------------------------------------- |
| `whatsapp_scanner` | 2s DOM tick + 30s walk full IDB  | Lê message stores, puxa metadata de mídia                            |
| `telegram_scanner` | Igual                            | Mais hand-off de QR-login para Telegram Desktop nativo               |
| `slack_scanner`    | 30s IDB walk                     | Pure IDB — sem scrape de DOM necessário                              |
| `discord_scanner`  | Periódico                        | Channel + DM state via CDP                                           |
| `meet_scanner`     | Periódico                        | Captions ao vivo + participant state durante calls                   |
| `imessage_scanner` | Periódico                        | **Sem webview.** Lê `~/Library/Messages/chat.db` direto no macOS    |

Cada scan emite payloads `webview:event` e faz POST `openhuman.memory_doc_ingest` direto ao core RPC, entêo a memória cresce esteja a janela UI aberta ou em background.

### Câmera mascot do Google Meet

O truque CEF mais chamativo. O Meet agent nêo só _atende_ uma reuniêo, **transmite** a si mesmo como câmera. Isso funciona porque CEF nos deixa:

1. Injetar uma pequena ponte (`camera_bridge.js`) via `Page.addScriptToEvaluateOnNewDocument` antes que qualquer código do Meet rode.
2. Sobrescrever `navigator.mediaDevices.getUserMedia` para retornar um `MediaStream` de um canvas escondido 640×480 em vez de uma câmera real.
3. Renderizar o SVG do mascot nesse canvas, trocando mood states (idle, thinking, talking) via `window.__openhumanSetMood(...)` dirigido do Rust via CDP.

Há também um path build-time que rasteriza o SVG do mascot para Y4M e usa a flag nativa do CEF `--use-file-for-fake-video-capture` — uma fake-camera source completamente nativa sem JS algum.

Código: [`app/src-tauri/src/meet_video/`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/app/src-tauri/src/meet_video).

### Interceptaçêo de notification nativa

O fork em `feat/cef-notification-intercept` adiciona shims renderer-side para `Notification.permission`, `Notification.requestPermission()` e `navigator.permissions.query({name: "notifications"})`. Estes agora instalam no path real `tauri-runtime-cef` em cada caminho de código runtime, entêo quando Slack checa se pode mostrar notifications, a resposta é consistente com o que os permission callbacks do CEF já concederam.

Esta é a maior parte de `docs/TAURI_CEF_FINDINGS_AND_CHANGES.md`. É por isso que Slack para de pedir a mesma permission cinco vezes na sessêo.

## A regra "no new JS injection"

A regra está documentada em [`CLAUDE.md`](../../CLAUDE.md): **providers migrados carregam com zero JavaScript injetado**. Todo scraping acontece nativamente via CDP do lado scanner.

Isto importa porque qualquer coisa host-controlled que roda dentro de uma origin de terceiro é uma vulnerabilidade de attack-surface. Uma ponte JS persistente dentro do Slack está a uma atualizaçêo do Slack de quebrar, e a um erro de vazar a ponte para JS controlado por attacker. CDP de fora do renderer é estritamente melhor.

| Provider    | Migrado?      | O que carrega no startup         |
| ----------- | ------------- | -------------------------------- |
| WhatsApp    | ✅             | Zero JS                          |
| Telegram    | ✅             | Zero JS                          |
| Slack       | ✅             | Zero JS                          |
| Discord     | ✅             | Zero JS                          |
| browserscan | ✅             | Zero JS                          |
| Gmail       | grandfathered | Legacy `runtime.js` bridge       |
| LinkedIn    | grandfathered | Legacy `LINKEDIN_RECIPE_JS`      |
| Google Meet | grandfathered | Camera + audio + caption bridges |

Injeçêo legacy deve encolher, nunca crescer. Novos providers vêo direto para o path CDP-only.

## CEF prewarm

Uma CEF webview escondida (`cef-prewarm`) inicializa o browser no app launch para a primeira child webview spawnar instantaneamente quando o usuário clica. É derrubada antes de `cef::shutdown()` para evitar races no quit. Veja `app/src-tauri/src/lib.rs` em torno do prewarm + close lifecycle.

## Triage de startup Windows

CEF inicializa antes da UI de onboarding poder se recuperar de falhas de renderer. Se
usuários Windows reportarem saída silenciosa, spinner permanente "Connecting..." ou
uma assertion `tauri-runtime-cef` antes da primeira janela interativa aparecer, peça
estes detalhes na issue:

* Edition Windows e número de build completo, especialmente para builds Insider.
* Versêo OpenHuman e tipo de installer (`.msi` ou `.exe`).
* Se `%LOCALAPPDATA%\com.openhuman.app` foi movido de lado antes de retentar.
* Linhas de log de startup de `[startup]`, `[cef-profile]` e `[cef-startup]`.
* Qualquer texto de panic que nomeie `tauri-runtime-cef/src/lib.rs`.

Para builds Windows Insider, também confirme se o mesmo installer abre no
release Windows estável atual. Isso separa um problema de profile/cache de uma
regressêo de compatibilidade SO/runtime no startup CEF.

## Fallback de shell Linux para crashes de startup CEF

Em alguns desktops Linux, especialmente setups de driver proprietário NVIDIA sob Wayland/XWayland, o shell Tauri/CEF pode falhar durante configuraçêo de janela nativa antes do app React ficar usável. Um sintoma conhecido é um erro X11 `BadWindow` depois que CEF reporta o main browser context.

Quando o core em si está saudável, você pode continuar desenvolvendo rodando o core e frontend separadamente:

```bash
cargo build --bin openhuman-core
./target/debug/openhuman-core run --port 7788
```

Em outro terminal:

```bash
cd app
pnpm dev
```

Abra a URL Vite num browser normal, escolha **Advanced** / remote core mode, set a RPC URL para `http://127.0.0.1:7788/rpc` e use o bearer token escrito pelo core. Isto contorna features native-only como tray, auto-update e webviews de provider embarcadas, mas mantém agent, memory, skills e RPC surface disponíveis para debugging.

## Audit de plugin

Qualquer coisa nova adicionada a `app/src-tauri/src/lib.rs` deve ser auditada por chamadas `js_init_script`. `tauri-plugin-opener` ship um init script (`init-iife.js`) por default que adiciona um click listener global; nós o configuramos com `.open_js_links_on_click(false)` para nêo rodar dentro de webviews de terceiro. O init script de `tauri-plugin-notification` foi do mesmo modo dropado da cópia vendada.

## Para onde isto pode evoluir

A superfície CDP é de propósito geral. Hoje alimenta memory ingest de uma lista fixa de providers; a mesma primitive pode fazer muito mais.

### Automaçêo de browser como agent tool first-class

Hoje o agent tem [native tools](../features/native-tools/README.md) para filesystem, git, web search e web fetch. A próxima tool óbvia é **"dirigir uma sessêo real de browser"**: logar num SaaS onde o usuário já está autenticado, preencher form, scrapeear tabela paginada, baixar export.

O encanamento já está lá. Uma skill `@arckhe-openhuman/browser_task` poderia spawnar uma CEF webview dedicada, dirigi-la via CDP do core e surfaceá-la como tool call. Os profiles por-conta existentes do usuário significam zero re-auth.

### CEF headless para replay server-side

O mesmo padrêo de scanner (WebSocket long-lived → walk IDB + DOM snapshot) funciona sem UI. CEF headless no core sidecar pode replayar sessões em schedule, útil para usuários que hospedam o core em cloud e querem auto-fetch de sources que nêo expõem uma clean OAuth API.

### Hooks de privacy na camada de processo de browser

O `CefRequestHandler` do CEF já nos deixa interceptar network requests. Um pequeno passo de "interceptar e logar" para "interceptar e rewrite": ad-block, tracker-block, DNS pinning, request rewriting por provider. Privacy como feature first-class de browser em vez de um shim JS leaky dentro de cada origin.

### Framework de testing dirigido por CDP

O padrêo scanner — spawnar webview, walk IDB, snapshot DOM, evaluate uma expressêo efêmera — é estruturalmente idêntico à orquestraçêo de teste E2E. Poderíamos ship `@arckhe-openhuman/web_test` como uma public skill: `connect_cef → snapshot → evaluate → assert`. Testes escritos em Rust puro contra qualquer web app, sem dependência de Selenium / Playwright.

### Channel de mensagem renderer ↔ Rust

Hoje todo CDP `Runtime.evaluate` é fire-and-forget. Um channel bidirecional long-lived de renderer para Rust (do jeito que Tauri faz IPC para o host app) desbloquearia casos de uso de streaming: live typing detection, real-time selection / highlight tracking, proactive nudges. Desenhar isto sem violar a regra "no persistent JS bridge in third-party origins" é a constraint interessante.

### Merge multi-conta

Cada conta conectada ganha seu próprio profile e seu próprio IDB. CDP pode snapshotar IDB de uma conta, decrypt-merge com a de outra, e upsertar em um shared memory doc — ex.: uma unified Slack memory entre três workspaces.

## Veja também

* [`docs/TAURI_CEF_FINDINGS_AND_CHANGES.md`](../../docs/TAURI_CEF_FINDINGS_AND_CHANGES.md) — o deep dive de notification-permission.
* [`CLAUDE.md`](../../CLAUDE.md) — a regra canônica "no new JS injection".
