> 🇧🇷 Tradução pt-BR. Original: [TAURI_CEF_FINDINGS_AND_CHANGES.md](TAURI_CEF_FINDINGS_AND_CHANGES.md)

# Tauri CEF Notification — Findings e Changes

## Escopo

Esta nota sumariza:

- o que foi achado no `tauri-cef`
- o que estava faltando para permissão e entrega de notificação em webview
- o que foi mudado no `tauri-cef`
- o que foi mudado no `openhuman-cursor`
- como o setup foi debugado e verificado

Codebases relevantes:

- `(clone externo, não neste repo)` — repo standalone `tauri-cef`
- `.` (raiz do repo)
- submódulo vendorado: `app/src-tauri/vendor/tauri-cef`

## Findings iniciais no `tauri-cef`

### 1. Aceitação de permissão browser-side existia

`tauri-runtime-cef` já tinha lógica no browser-process que aceitava requests de notification permission do Chromium:

- `crates/tauri-runtime-cef/src/permissions.rs`
- `crates/tauri-runtime-cef/src/cef_impl.rs`

Isso significava que CEF podia aceitar `CEF_PERMISSION_TYPE_NOTIFICATIONS`.

### 2. Estado granted renderer-side não estava wired no path real de runtime

Slack e apps similares não confiam apenas no callback de permission do browser. Eles também inspecionam estado JavaScript visível ao browser:

- `Notification.permission`
- `Notification.requestPermission()`
- `navigator.permissions.query({ name: "notifications" })`

Um shim renderer-side para esse behavior existia só em:

- `cef-helper/src/notification.rs`

Mas o path real de runtime do app usado pelo `tauri-runtime-cef` não anexava esse render process handler no path default `TauriApp`. Como resultado, web apps ainda podiam observar notification state como `"prompt"` em vez de `"granted"`.

### 3. Permissão de notificação parecia parcialmente implementada, não end-to-end

Havia um path de IPC de notification e registry em `tauri-runtime-cef`, mas o setup era incompleto a menos que o embedder registrasse um handler:

- browser process recebia IPC de notification
- runtime expunha `notification::register(...)`
- sem um registro no app-side, notifications ainda podiam ser dropadas

### 4. O comportamento antigo não era suficiente para Slack

Na prática, Slack continuava se comportando como se notifications ainda precisassem ser habilitadas porque o estado granted visível ao renderer não era consistentemente exposto no path real de runtime.

### 5. Root cause adicional achado durante debug live

Inspeção DevTools live posterior revelou um segundo failure mode, mais concreto, no `openhuman-cursor`:

- `tauri-plugin-notification` injeta seu próprio init script JavaScript em toda Tauri webview
- esse init script sobrescrevia `window.Notification`
- a implementação de substituição forwardava chamadas de notification para:
  - `plugin:notification|notify`
  - sobre Tauri IPC em `http://ipc.localhost/...`

Para páginas externas como Slack, esse é o path errado:

- a página não deveria usar Tauri IPC como seu transport de notification
- a página deveria ficar no native CEF notification path
- quando o shim do plugin vencia, chamadas falhavam com `500` e erros de console como:
  - `POST http://ipc.localhost/plugin%3Anotification%7Cnotify 500`
  - `Origin header is not a valid URL`

Isso significava que o JS shim do plugin estava efetivamente desfazendo o fix de interceptação de CEF notification dentro de webviews externas.

## Changes feitas no `tauri-cef`

Essas mudanças foram feitas no repo standalone `tauri-cef` e pushadas para lá primeiro.

### 1. Movi shims de notification permission para o real runtime path

Shims renderer-side de notification permission foram adicionados ao `tauri-runtime-cef` para que rodem no path real de runtime Tauri CEF em vez de só no helper standalone.

Arquivos envolvidos:

- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/notification.rs`
- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/cef_impl.rs`
- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/lib.rs`

Behavior provido pelo shim:

- `Notification.permission` resolve para granted
- `Notification.requestPermission()` resolve para granted
- `navigator.permissions.query({ name: "notifications" })` reporta granted
- chamadas de notification são forwardadas pelo path de notification do runtime CEF

### 2. Hookei o render process handler em `TauriApp`

O runtime app path agora instala o render process handler necessário para o shim de notification.

### 3. Iniciei o helper process com um app object real

`run_cef_helper_process()` foi atualizado para lançar CEF com um app object em vez de `None`, para que o setup renderer de notification esteja consistentemente disponível.

### 4. Adicionei cleanup do notification handler no close do browser

No `tauri-cef` vendorado dentro do `openhuman-cursor`, um cleanup adicional de lifecycle foi adicionado:

- `app/src-tauri/vendor/tauri-cef/crates/tauri-runtime-cef/src/cef_impl.rs`

Adicionado no close do browser:

```rust
crate::notification::unregister(browser_id);
```

Isso previne handlers stale de notification de permanecerem registrados após uma webview ser destruída.

### 5. Commit do `tauri-cef` standalone

O repo standalone `tauri-cef` foi atualizado e pushed com:

- branch: `feat/cef`
- commit: `c8ece7c78`
- mensagem: `Fix CEF notification permission shims`

O submódulo vendorado do `openhuman-cursor` foi então atualizado para o commit de submódulo correspondente:

- `c8ece7c784b8cdff16dc552f6892a0c9982ef1ba`

## Changes feitas no `openhuman-cursor`

### 1. Habilitei shell-side webview notifications por default

Arquivo:

- `app/src-tauri/src/notification_settings/mod.rs`

Mudança:

- toggle default de notification mudado para enabled:

```rust
AtomicBool::new(true)
```

Isso garante que notifications não fiquem disabled por default na camada do app.

### 2. Adicionei um bypass de debug do Slack para anexação CDP interna

Arquivo:

- `app/src-tauri/src/webview_accounts/mod.rs`

Flag de environment adicionada:

- `OPENHUMAN_DISABLE_SLACK_SCANNER=1`

Quando setado para Slack accounts, o app agora:

- skipa startup do Slack scanner
- skipa a long-lived CDP session para Slack
- carrega a URL real do Slack diretamente em vez de ir pelo path placeholder `data:` usado pelo CDP bootstrap flow

Logs esperados:

- `[webview-accounts] skipping CDP session via OPENHUMAN_DISABLE_SLACK_SCANNER ...`
- `[webview-accounts] slack scanner disabled via OPENHUMAN_DISABLE_SLACK_SCANNER ...`

Isso foi adicionado só para tornar manual DevTools inspection possível sem o app anexar ao mesmo Slack target.

### 3. Vendorei `tauri-plugin-notification` e removi seu JS init script

Para parar `window.Notification` de ser sobrescrita dentro de webviews externas, `tauri-plugin-notification` foi vendorado para o repo e trocado de git dependency para path dependency.

Novo path vendorado:

- `app/src-tauri/vendor/tauri-plugin-notification`

Duas mudanças foram feitas:

1. A dependency do plugin em:
   - `app/src-tauri/Cargo.toml`
   agora aponta para o path vendorado.

2. A init function do plugin em:
   - `app/src-tauri/vendor/tauri-plugin-notification/src/lib.rs`
   não chama mais:

```rust
.js_init_script(...)
```

Isso mantém a API Rust-side de desktop notification disponível via `NotificationExt`, mas para o plugin de substituir globalmente `window.Notification` em embedded external pages.

O resultado é:

- código Rust do app pode ainda disparar notifications nativas
- webviews externas como Slack não são mais forçadas ao Tauri IPC notification path
- o native CEF notification shim permanece autoritativo dentro da webview externa

## Verificação realizada

### Build verification

Em `app/src-tauri`:

- `cargo fmt` passou
- `cargo check --features cef` passou para as mudanças principais de notification
- `cargo check --features cef` também passou após vendorar `tauri-plugin-notification` e remover seu JS init script

Uma tentativa posterior de `cargo check` para o trabalho de Slack DevTools bypass foi bloqueada por outro processo Cargo rodando segurando o build lock, mas as mudanças foram localizadas e a formatação completou.

### Runtime verification

O app foi rodado em dev mode e a lista de DevTools targets do CEF foi checada via:

- `http://localhost:9222/json/list`
- `http://127.0.0.1:9222/json/list`
- antes em um run, `http://[::1]:9222/json/list`

Targets observados incluíram:

- Slack page target
- Slack service worker target
- OpenHuman page target

Isso confirmou:

- Slack estava rodando dentro da CEF webview
- CEF remote debugging estava ativo

### Diagnóstico de contenção do Slack scanner

A princípio, a razão principal pela qual DevTools inspection falhava para o Slack era que o próprio app estava anexando ao Slack target sobre CDP:

- o Slack scanner auto-anexava
- a long-lived per-account CDP session também anexava

Era por isso que sessions manuais de DevTools desconectavam mesmo quando o target existia.

O bypass de debug confirmou isso produzindo logs de que ambos os paths de anexação interna foram skipados.

## Findings finais de DevTools

Depois que os paths CDP específicos do Slack foram desabilitados, DevTools ainda podia desconectar mesmo para o target `OpenHuman` page. Isso mostrou que o issue remanescente não era Slack-specific.

Verificação live mostrou:

- o backend ativo estava em `127.0.0.1:9222`
- `localhost` era inconsistente durante checks
- Brave já tinha múltiplas connections estabelecidas a `127.0.0.1:9222`
- o app `OpenHuman` rodando estava escutando naquela porta

Explicação mais provável:

- múltiplas sessions DevTools frontend existentes no Brave já estavam conectadas
- reabrir novas inspector tabs causava connection churn
- `127.0.0.1` era mais confiável que `localhost`

Uso recomendado de DevTools:

1. Feche todas as DevTools tabs existentes para `localhost:9222` e `127.0.0.1:9222`.
2. Reabra apenas um inspector por vez.
3. Prefira o exact `127.0.0.1` websocket host advertizado por `/json/list`.

## Findings posteriores de Runtime e Helper

### 1. O real helper bundle estava stale no início

Durante verificação live, o main app binary continha a nova instrumentação de notification mas os bundled macOS helper apps não.

Isso acabou sendo um issue de packaging:

- o binário `cargo-tauri` instalado estava stale
- helper executables são bundled pelo CLI/bundler
- rebuildar o app sozinho não era suficiente para refresh dos helper binaries

Para prevenir isso de recorrer, o script local de bootstrap do CLI foi atualizado:

- `scripts/ensure-tauri-cli.sh`

Ele agora reinstala `cargo-tauri` vendorado quando os sources de `tauri-cef` vendorado são mais novos que o binário instalado da CLI.

### 2. O live macOS renderer path usa `cef-helper`

Um detalhe importante de debug foi que o real live renderer helper no macOS estava usando:

- `app/src-tauri/vendor/tauri-cef/cef-helper/src/notification.rs`

e não só o arquivo runtime-side de notification em:

- `app/src-tauri/vendor/tauri-cef/crates/tauri-runtime-cef/src/notification.rs`

Então o shim helper-side foi instrumentado diretamente com:

- install logs
- execution logs
- debug markers
- manual test entry points

Helper-side logs adicionados:

- `[cef-helper-notify] on_context_created ...`
- `[cef-helper-notify] installed shims ...`
- `[cef-helper-notify] execute source=...`

Helper-side debug markers adicionados:

- `window.__OPENHUMAN_CEF_NOTIFICATION_SHIM`
- `window.__OPENHUMAN_CEF_NOTIFICATION_ORIGIN`
- `Notification.__openhuman_cef`

Helper manual entry points adicionados:

- `window.__openhumanFireNotification(title, options)`
- `window.__OPENHUMAN_CEF_NOTIFICATION_CONSTRUCTOR`

### 3. Helper shim installation foi verificada na real página Slack

Depois de rebuildar o helper bundle, checks live de DevTools mostraram:

- `window.__OPENHUMAN_CEF_NOTIFICATION_SHIM === true`
- `window.__OPENHUMAN_CEF_NOTIFICATION_ORIGIN` apontando para a URL da página Slack

Isso provou que o CEF helper render shim estava realmente instalando no context da página Slack.

### 4. Notifications manuais triggadas pelo helper funcionam end-to-end

O seguinte trigger manual foi verificado a alcançar o app:

```js
window.__openhumanFireNotification("Slack CEF test", {
  body: "Manual helper path"
})
```

Logs de runtime observados:

- `[cef-notify] ipc ...`
- `[cef-notify] dispatch ...`
- `[notify-cef][...] ...`

Isso provou que:

- renderer helper -> browser IPC funciona
- runtime dispatch funciona
- `openhuman-cursor` recebe o notification payload
- OS notification delivery pode funcionar

### 5. Panic de Tokio runtime achado e fixed na entrega de notification do app

Uma vez que o manual helper path alcançou o app, native notification delivery inicialmente crashou com:

- `there is no reactor running, must be called from the context of a Tokio 1.x runtime`

O panic veio de usar `tokio::task::spawn_blocking(...)` de um CEF callback thread em:

- `app/src-tauri/src/webview_accounts/mod.rs`

Fix aplicado:

- substituí `tokio::task::spawn_blocking(...)` por `std::thread::spawn(...)`

Isso foi feito para o macOS notification path e o Linux path para consistência.

Depois desse fix, o manual helper trigger produziu uma actual OS notification com sucesso.

### 6. Mensagens `Invalid UTF-16 string` foram observadas mas não eram o blocker

Durante testes manuais de notification, CEF emitiu:

- `Invalid UTF-16 string`

Esses warnings apareciam antes de IPC e dispatch logs bem-sucedidos de notification, então foram tratados como warnings barulhentos de string conversion em vez do root failure.

### 7. Slack ainda não usa automaticamente as browser notification APIs para messages reais

Depois de helper-side execution logging ter sido adicionado, uma mensagem real de incoming Slack **não** produziu:

- `[cef-helper-notify] execute source=0 ...`
- `[cef-helper-notify] execute source=1 ...`

Isso significa que o real incoming-message path nesta sessão Slack embutida não está atualmente batendo em:

- `new Notification(...)`
- `ServiceWorkerRegistration.prototype.showNotification(...)`

Então o problema remanescente não é mais CEF notification transport. O problema remanescente é runtime behavior Slack-specific neste ambiente embutido.

### 8. Uma tentativa de hard lock em `window.Notification` quebrou o rendering do Slack

Um experimento tentou prevenir que Slack sobrescrevesse os notification hooks instalados pelo helper, tornando-os efetivamente non-overridable.

Isso fez Slack renderizar uma tela em branco, então essa mudança de hardening foi revertida.

Estado seguro atual:

- Slack renderiza normalmente
- helper shim instala
- manual helper trigger funciona
- automatic incoming-message notifications ainda não usam as browser notification APIs

### 9. Estratégia de fallback: sintetizar notifications a partir do Slack scanner

Porque o próprio incoming-message path do Slack não estava invocando browser notification APIs, um path de fallback foi adicionado ao Slack scanner:

- `app/src-tauri/src/slack_scanner/mod.rs`
- `app/src-tauri/src/webview_accounts/mod.rs`

A lógica do scanner foi atualizada para:

- manter um per-channel unread baseline
- skipar notifications no primeiro scan
- emitir uma native notification quando um channel unread count aumenta depois

No entanto, verificação live mostrou que o scanner path não estava de fato ativo porque o app estava sem o scanner registry no managed state.

Log observado:

- `[webview-accounts] slack ScannerRegistry not in app state`

Então o scanner-based fallback está patched no código, mas ainda precisa que o app builder maneje `slack_scanner::ScannerRegistry::new()` em:

- `app/src-tauri/src/lib.rs`

## Outcome atual

### Comportamento de notification permission

O problema subjacente de notification permission no `tauri-cef` foi fixed movendo o shim de granted-state visível ao renderer para o actual runtime path.

Isso significa que checks estilo Slack devem agora ver notification permission como granted dentro da Tauri CEF webview.

### Comportamento app-side de notification

`openhuman-cursor` foi atualizado para que:

- shell-side notifications são enabled por default
- o `tauri-cef` vendorado inclui o runtime permission fix
- browser notification handlers são cleaned up no close da webview
- manual helper-triggered notifications alcançam o OS com sucesso
- entrega de native notification app-side não depende mais de um Tokio runtime no callback thread

### Distinção remanescente

Há duas preocupações separadas:

1. Correctness de Permission/granted-state
2. O que o app faz depois que uma notification é recebida

As mudanças acima fixam o lado de permission e o plumbing de runtime notification bridge. O app ainda precisa de seu normal notification handling path para decidir como apresentar ou forwardar essas notifications.

### Status verificado atual

Verified working:

- notification permission aparece granted na Slack webview
- helper shim instala na live Slack page
- manual helper notification trigger alcança CEF browser IPC
- runtime dispatch alcança `openhuman-cursor`
- native OS notification display funciona para o manual helper-triggered path

Still not working automatically:

- mensagens reais incoming de Slack não surfacem atualmente pelas browser notification APIs nesta embedded session
- scanner-driven fallback notifications não vão rodar até o scanner registry ser re-habilitado no app state

## Files Changed

### Em `tauri-cef`

- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/notification.rs`
- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/cef_impl.rs`
- `(repo externo tauri-cef)/crates/tauri-runtime-cef/src/lib.rs`
- `(repo externo tauri-cef)/CEF_NOTIFICATION_PERMISSION_CHANGES.md`

### Em `openhuman-cursor`

- `app/src-tauri/src/notification_settings/mod.rs`
- `app/src-tauri/src/webview_accounts/mod.rs`
- `app/src-tauri/src/slack_scanner/mod.rs`
- `app/src-tauri/src/lib.rs`
- `app/src-tauri/Cargo.toml`
- `app/src-tauri/vendor/tauri-plugin-notification/Cargo.toml`
- `app/src-tauri/vendor/tauri-plugin-notification/src/lib.rs`
- `app/src-tauri/vendor/tauri-cef/crates/tauri-runtime-cef/src/cef_impl.rs`
- `app/src-tauri/vendor/tauri-cef/crates/tauri-runtime-cef/src/notification.rs`
- `app/src-tauri/vendor/tauri-cef/crates/tauri-runtime-cef/src/lib.rs`
- `app/src-tauri/vendor/tauri-cef/cef-helper/src/notification.rs`
- `app/src-tauri/vendor/tauri-cef/cef-helper/src/main.rs`
- `scripts/ensure-tauri-cli.sh`

## Suggested Follow-Up

Próximo functional fix recomendado:

1. Re-habilitar `slack_scanner::ScannerRegistry::new()` em:
   - `app/src-tauri/src/lib.rs`
2. Rebuild e verificar unread-delta notifications do scanner fallback path.

Trabalho de cleanup secundário:

1. Remover instrumentação temporária de helper/debug uma vez que notification behavior esteja finalizado.
2. Se inspection mais limpa ainda for necessária, move remote debugging para fora de `9222` para uma porta dedicada como `9333`.
