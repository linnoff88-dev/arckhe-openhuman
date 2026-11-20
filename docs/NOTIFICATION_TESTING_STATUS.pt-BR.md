> 🇧🇷 Tradução pt-BR. Original: [NOTIFICATION_TESTING_STATUS.md](NOTIFICATION_TESTING_STATUS.md)

# Notificação OS Nativa — Status de Testes

Companion de `TAURI_CEF_FINDINGS_AND_CHANGES.md`.  
Este arquivo é um checklist de referência rápida: o que está pronto, o que ainda é necessário e como testar.

---

## O que está pronto

### tauri-cef (submódulo vendorado)

| Mudança | Arquivo |
|--------|------|
| `NotifyRenderProcessHandler` wired em `TauriApp::render_process_handler` | `vendor/tauri-cef/crates/tauri-runtime-cef/src/cef_impl.rs` |
| `run_cef_helper_process()` usa `NotifyApp` (não `None`) | `vendor/tauri-cef/crates/tauri-runtime-cef/src/lib.rs` |
| `notification::unregister(browser_id)` chamado no close do browser | `vendor/tauri-cef/crates/tauri-runtime-cef/src/cef_impl.rs` |
| Logs de dispatch adicionados (`[cef-notify] dispatch` / dropped) | `vendor/tauri-cef/crates/tauri-runtime-cef/src/notification.rs` |
| Logs de install `on_context_created` no runtime shim | `vendor/tauri-cef/crates/tauri-runtime-cef/src/notification.rs` |
| Logs de install `on_context_created` no helper shim | `vendor/tauri-cef/cef-helper/src/notification.rs` |
| Markers de debug: `window.__OPENHUMAN_CEF_NOTIFICATION_SHIM`, `__OPENHUMAN_CEF_NOTIFICATION_ORIGIN` | `vendor/tauri-cef/cef-helper/src/notification.rs` |
| Entry point de teste manual: `window.__openhumanFireNotification(title, opts)` | `vendor/tauri-cef/cef-helper/src/notification.rs` |
| `ensure-tauri-cli.sh` reinstala a CLI vendorada quando os sources de tauri-cef são mais novos | `scripts/ensure-tauri-cli.sh` |

### tauri-plugin-notification (vendorado para parar conflito de init-script)

| Mudança | Arquivo |
|--------|------|
| Plugin vendorado em `vendor/tauri-plugin-notification/` | `app/src-tauri/Cargo.toml` |
| Dependency do plugin trocada de git rev para local path | `app/src-tauri/Cargo.toml` |
| Chamada `.js_init_script(...)` removida do `init()` do plugin | `vendor/tauri-plugin-notification/src/lib.rs` |

**Por que isso importava:** Sem essa mudança, o plugin injetava um shim JS que forwardava `new Notification(...)` para `http://ipc.localhost/plugin:notification|notify`. Esse IPC sempre falha com 500 em webviews de terceiros (Slack), sobrescrevendo o shim CEF e bloqueando toda entrega de notificação.

### app shell openhuman-cursor

| Mudança | Arquivo |
|--------|------|
| Toggle default de notification setado para `true` | `src/notification_settings/mod.rs` |
| Env bypass `OPENHUMAN_DISABLE_SLACK_SCANNER=1` para inspeção em DevTools | `src/webview_accounts/mod.rs` |
| Notificação OS platform-specific com detecção de click adicionada | `src/webview_accounts/mod.rs` |
| macOS: `mac-notification-sys` + `wait_for_click` + `std::thread::spawn` | `src/webview_accounts/mod.rs` |
| Linux: `notify-rust` + `wait_for_action` + `std::thread::spawn` | `src/webview_accounts/mod.rs` |
| Windows: fallback fire-and-forget via `NotificationExt` | `src/webview_accounts/mod.rs` |
| Event Tauri `notification:click` emitido com `{ account_id, provider }` | `src/webview_accounts/mod.rs` |
| Logs de sucesso `[notify-click]` promovidos de `debug` para `info` | `src/webview_accounts/mod.rs` |
| `mac-notification-sys = "0.6"` adicionado às dependencies macOS | `app/src-tauri/Cargo.toml` |
| `notify-rust` adicionado às dependencies Linux | `app/src-tauri/Cargo.toml` |
| Import `NotificationExt` escopado para `#[cfg(all(feature = "cef", windows))]` | `src/webview_accounts/mod.rs` |
| `tokio::task::spawn_blocking` substituído por `std::thread::spawn` (corrige panic tokio do thread de callback CEF) | `src/webview_accounts/mod.rs` |
| Scanner fallback: baseline de unread por canal, síntese de notificação delta-based | `src/slack_scanner/mod.rs` |

---

## O que ainda é necessário

### 1. ✅ Registry do Slack scanner re-habilitado

**Arquivo:** `app/src-tauri/src/lib.rs`

Esse fix já foi aplicado neste PR. `ScannerRegistry` está agora registrado no app
state do Tauri, então o path de notificação fallback driven by scanner está ativo.

O seguinte foi adicionado em `lib.rs` dentro de `tauri::Builder::default()...manage(...)`:

```rust
// já aplicado
.manage(Arc::new(slack_scanner::ScannerRegistry::new()))
```

Com essa mudança:
- O scanner rastreia unread counts por canal
- Quando o unread count de um canal aumenta, o scanner sintetiza uma notificação OS nativa
- Este é o path fallback porque a sessão embutida do Slack não chama `new Notification(...)` para mensagens reais de incoming

### 2. Verificar end-to-end com uma mensagem real de Slack incoming

Uma vez que o scanner registry esteja registrado:

1. Rode o app: `cd app && pnpm dev:app`
2. Abra a webview Slack — espere Slack carregar fully
3. Tenha alguém te enviando uma mensagem Slack de outro device
4. Observe o log:
   ```bash
   tail -f /tmp/openhuman-dev-app.log | grep --line-buffered "notify-cef\|notify-click\|scanner\|unread"
   ```
5. Sequência de log esperada:
   ```
   [scanner] unread delta channel=... prev=N new=M
   [notify-cef][<account_id>] source=... tag=... title_chars=N body_chars=M
   ```
6. Toast OS deve aparecer
7. Clique no toast → esperado:
   ```
   [notify-click][<account_id>] clicked provider=slack
   ```
8. A webview Slack deve vir para foco (frontend rotea `notification:click` → `setActiveAccount` → `activate_main_window`)

### 3. Verificar que o shim CEF instala no context da página do Slack

Antes de confiar em mensagens reais, confirme que o helper shim está ativo via DevTools:

1. Abra `brave://inspect`
2. Ache o target da página Slack → clique **Inspect**
3. No Console, rode:
   ```js
   window.__OPENHUMAN_CEF_NOTIFICATION_SHIM   // deve ser true
   window.__OPENHUMAN_CEF_NOTIFICATION_ORIGIN  // deve ser a URL do Slack
   ```
4. Se ambos presentes, o CEF helper shim instalou corretamente

### 4. Verificar o path de trigger manual do helper end-to-end

Com DevTools aberto no target Slack:

```js
window.__openhumanFireNotification("Slack CEF test", { body: "Manual trigger" })
```

Log esperado:
```
[cef-notify] dispatch browser_id=N source=Window title="Slack CEF test" origin=...
[notify-cef][<account_id>] source=Window tag= silent=false title_chars=14 body_chars=13
```

E um toast de notificação OS deve aparecer. Se nenhum toast aparece, o bloqueador está em `forward_native_notification` em `webview_accounts/mod.rs`.

### 5. Limpar a instrumentação de debug (pós-verificação)

Uma vez que notificações estejam funcionando confiavelmente, remova:

- Marker global `window.__OPENHUMAN_CEF_NOTIFICATION_SHIM`
- Marker global `window.__OPENHUMAN_CEF_NOTIFICATION_ORIGIN`
- Trigger manual `window.__openhumanFireNotification`
- Referência salva `window.__OPENHUMAN_CEF_NOTIFICATION_CONSTRUCTOR`
- Chamadas `[cef-helper-notify]` `eprintln!` em `cef-helper/src/notification.rs` (ou substitua por `log::debug!` apropriado)

---

## Como rodar o app corretamente

O app **precisa** ser iniciado com `dev:app`, não `tauri dev` diretamente:

```bash
cd app && pnpm dev:app
```

`dev:app` seta `CEF_PATH=$HOME/Library/Caches/tauri-cef` e garante que o `cargo-tauri` vendorado esteja instalado. Sem isso, o app dá panic no startup em `cef::library_loader` com `No such file or directory`.

Localização de log live:

```bash
tail -f /tmp/openhuman-dev-app.log | grep --line-buffered "notify-cef\|notify-click\|scanner\|unread\|cef-notify"
```

---

## Key log prefixes

| Prefix | Onde | Significado |
|--------|-------|---------|
| `[cef-helper-notify] on_context_created` | renderer subprocess | callback de shim disparou para um novo JS context |
| `[cef-helper-notify] installed shims` | renderer subprocess | shim instalado naquele context |
| `[cef-helper-notify] execute` | renderer subprocess | `new Notification(...)` chamado pelo JS da página |
| `[cef-notify] dispatch` | browser process | IPC de notification recebido do renderer, handler chamado |
| `[cef-notify] dropped` | browser process | IPC de notification recebido mas nenhum handler registrado |
| `[notify-cef][id]` | `webview_accounts` | payload de notification chegou ao app, toast OS sendo enviado |
| `[notify-click][id] clicked` | `webview_accounts` | usuário clicou no toast OS, emitindo `notification:click` |
| `[webview-accounts] slack ScannerRegistry not in app state` | `webview_accounts` | scanner registry está faltando — adicione `.manage(ScannerRegistry::new())` em `lib.rs` |

---

## Lado frontend (já wired, sem mudanças necessárias)

`app/src/services/webviewAccountService.ts` já escuta `notification:click`:

```ts
listen('notification:click', ({ payload }) => {
  dispatch(setActiveAccount(payload.account_id));
  invoke('activate_main_window');
});
```

Nenhuma mudança de frontend é necessária. O routing de click vai funcionar uma vez que o lado Rust emita o event.
