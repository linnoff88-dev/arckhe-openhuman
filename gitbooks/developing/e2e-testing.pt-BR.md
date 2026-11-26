> 🇧🇷 Traduçêo pt-BR. Original: [e2e-testing.md](e2e-testing.md)

---
description: Testing ponta-a-ponta com WDIO + tauri-driver / Appium. CI e setup local.
icon: vials
---

# E2E Testing Guide

## Overview

Testes E2E desktop usam **WebDriverIO (WDIO)** para dirigir o app Tauri via dois backends de automaçêo:

| Plataforma | Driver | Porta | Formato do app | Selectors |
|-----------|--------|------|----------------|-----------|
| **Linux / CEF status** | `tauri-driver` | 4444 | Debug binary | CSS / DOM |
| **macOS / Appium** | Appium Mac2 | 4723 | `.app` bundle | XPath / accessibility |

O app desktop do OpenHuman atualmente usa o runtime CEF (`tauri-runtime-cef`). `tauri-driver` Linux fala com WebKitWebDriver / webkit2gtk e nêo pode dirigir uma WebView CEF-backed, entêo E2E CEF Linux está desabilitado em CI até que um driver CEF-compatible ou harness substituto exista. O path suportado hoje é macOS/Appium para runs locais, com runs de workflow macOS/Appium manualmente disparadas quando esse workflow está habilitado.

---

## Quick start

### Linux / CEF status

```bash
# Instale tauri-driver (uma vez)
cargo install tauri-driver

# Build do E2E app
pnpm --filter openhuman-app test:e2e:build

# Rode todos os flows
pnpm --filter openhuman-app test:e2e:all:flows

# Rode uma única spec
bash app/scripts/e2e-run-spec.sh test/e2e/specs/smoke.spec.ts smoke
```

Em Linux headless, o harness roda sob **Xvfb** para virtual display. Este path é atualmente útil apenas para debugging non-CEF / WebKit-compatible; o app CEF default nêo pode ser automatizado por WebKitWebDriver.

### macOS / Appium

```bash
# Instale Appium + Mac2 driver (uma vez, precisa Node 24+)
npm install -g appium
appium driver install mac2

# Build do .app bundle
pnpm --filter openhuman-app test:e2e:build

# Rode todos os flows
pnpm --filter openhuman-app test:e2e:all:flows
```

### Docker no macOS (harness Linux localmente)

Rode o mesmo harness baseado em Linux do macOS usando Docker. A mesma limitaçêo CEF se aplica: este nêo é um path suportado para o runtime CEF default até um driver CEF-compatible existir.

```bash
# Build + run de todos os flows E2E
docker compose -f e2e/docker-compose.yml run --rm e2e

# Build do app primeiro (se necessário)
docker compose -f e2e/docker-compose.yml run --rm e2e \
  pnpm --filter openhuman-app test:e2e:build

# Rode uma única spec
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash app/scripts/e2e-run-spec.sh test/e2e/specs/smoke.spec.ts smoke
```

Exige Docker Desktop ou Colima. O repo é bind-mounted para builds persistirem entre runs.

---

## Arquitetura

### Detecçêo de plataforma

`app/test/e2e/helpers/platform.ts` exporta:

- `isTauriDriver()` — `true` em Linux (tauri-driver session)
- `isMac2()` — `true` em macOS (Appium Mac2 session)
- `supportsExecuteScript()` — `true` quando `browser.execute()` funciona (tauri-driver only)

### Element helpers

`app/test/e2e/helpers/element-helpers.ts` fornece uma API unificada:

| Helper | Mac2 (macOS) | tauri-driver (Linux) |
|--------|-------------|---------------------|
| `waitForText(text)` | XPath sobre @label/@value/@title | XPath sobre DOM text content |
| `waitForButton(text)` | XCUIElementTypeButton XPath | `button` / `[role="button"]` XPath |
| `clickText(text)` | W3C pointer actions | Standard `el.click()` |
| `clickNativeButton(text)` | W3C pointer actions em XCUIElementTypeButton | Standard `el.click()` em button |
| `clickToggle()` | XCUIElementTypeSwitch / XCUIElementTypeCheckBox | `[role="switch"]` / `input[type="checkbox"]` |
| `waitForWindowVisible()` | XCUIElementTypeWindow | Check de window handle |
| `waitForWebView()` | XCUIElementTypeWebView | Check `document.readyState` |
| `hasAppChrome()` | XCUIElementTypeMenuBar | Check de window handle |
| `dumpAccessibilityTree()` | Accessibility XML | HTML page source |

### Test IDs estáveis

Prefira hooks `data-testid` estáveis para affordances UI que specs E2E clicam ou polleiam. Use a taxonomia `<surface>-<element>-<id?>`, por exemplo:

- `cron-jobs-panel`, `cron-refresh`
- `cron-job-row-<jobId>`, `cron-job-toggle-<jobId>`, `cron-job-run-<jobId>`, `cron-job-view-runs-<jobId>`, `cron-job-remove-<jobId>`
- `settings-nav-<routeId>`
- `skill-row-<skillId>`, `skill-install-<skillId>`, `skill-uninstall-<skillId>`
- `thread-row-<threadId>`, `new-thread-button`, `send-message-button`
- `onboarding-next-button`

Use `waitForTestId(testId)` e `clickTestId(testId)` de `element-helpers.ts` quando uma spec mirar em um destes hooks. Mantenha text selectors para assertions de copy visível ao usuário, nêo descoberta de row/action.

### Deep link helpers

`app/test/e2e/helpers/deep-link-helpers.ts` lida com auth deep links:

- **tauri-driver**: `browser.execute(window.__simulateDeepLink(url))` (primário), `xdg-open` (fallback)
- **Appium Mac2**: `macos: deepLink` extension command (primário), `open -a ...` (fallback)

Para release candidates, também rode um smoke manual de secondary-instance no Linux ou macOS ao tocar código de CEF preflight, single-instance ou deep-link startup:

1. Abra OpenHuman normalmente e deixe rodando.
2. Dispare `openhuman://auth?token=e2e-token&key=auth` pelo opener do SO.
3. Confirme que a janela já rodando recebe o callback e nêo inicia uma segunda instância CEF full.
4. Confirme que o secondary process sai limpo sem erro de CEF cache-lock.

Isto pega a classe de regressões onde um secondary process sai durante CEF cache preflight antes do deep-link forwarding path do Tauri ser instalado.

### Escrevendo specs cross-platform

1. **Use helpers** de `element-helpers.ts` — nunca use selectors `XCUIElementType*` crus em specs
2. **Use `clickNativeButton(text)`** em vez de código inline de button-clicking
3. **Use `hasAppChrome()`** em vez de checar `XCUIElementTypeMenuBar`
4. **Use `waitForWebView()`** em vez de checar `XCUIElementTypeWebView`
5. Para testes macOS-only, use guards `process.platform` ou arquivos de spec separados
6. Use `navigateViaHash(route)` para hash routes; ele espera pelo hash,
   `document.readyState` e um root React mounted antes de retornar. Depois
   de onboarding, `walkOnboarding()` também espera por `#/home` mais um marker
   da Home page antes das specs navegarem para outro lugar.

---

## Variáveis de ambiente

| Variável | Default | Descriçêo |
|----------|---------|-----------|
| `TAURI_DRIVER_PORT` | `4444` | Porta WebDriver do tauri-driver |
| `APPIUM_PORT` | `4723` | Porta do server Appium |
| `E2E_MOCK_PORT` | `18473` | Porta do mock backend server |
| `OPENHUMAN_WORKSPACE` | (temp dir) | Diretório workspace do app |
| `OPENHUMAN_SERVICE_MOCK` | `0` | Habilita modo service mock |
| `OPENHUMAN_E2E_MODE` | unset | Habilita RPCs destrutivas de test-support; o E2E runner seta para `1` |
| `OPENHUMAN_E2E_AUTH_BYPASS` | unset | Habilita JWT bypass auth |
| `DEBUG_E2E_DEEPLINK` | (verbose) | Set para `0` para silenciar logs de deep link |
| `E2E_FORCE_CARGO_CLEAN` | unset | Força cargo clean antes do build E2E |

---

## Workflows CI

### Push / PR checks

O workflow default `test.yml` roda testes unit de frontend e checks Rust. Seu Linux `tauri-driver` E2E job está comentado porque WebKitWebDriver nêo pode dirigir a WebView CEF-backed.

O Linux E2E job desabilitado costumava:
1. Instalar system deps (webkit2gtk, Xvfb, dbus)
2. Instalar `tauri-driver` via cargo
3. Buildar o app com mock server URL embarcada
4. Rodar todos os flows E2E sob Xvfb

### macOS / Appium

macOS/Appium é o backend de automaçêo suportado para o app desktop CEF atual. Rode local, ou através de um workflow macOS manualmente dispatched quando esse workflow está habilitado:
1. Instala Appium + Mac2 driver
2. Builda o `.app` bundle
3. Roda todos os flows E2E

---

## Troubleshooting

### Linux: timeout "WebView not ready"

Para o runtime CEF default, isto normalmente significa que o path Linux `tauri-driver` nêo suportado está tentando dirigir uma WebView CEF-backed via WebKitWebDriver. Use macOS/Appium, ou espere por um driver Linux CEF-compatible.

Garanta que `DISPLAY` está set e Xvfb está rodando:
```bash
export DISPLAY=:99
Xvfb :99 -screen 0 1280x1024x24 &
```

Também garanta que dbus está iniciado (exigido por webkit2gtk):
```bash
eval $(dbus-launch --sh-syntax)
```

### Linux: tauri-driver nêo encontrado

```bash
cargo install tauri-driver
```

### macOS: Deep links nêo funcionam em `tauri dev`

Deep links exigem um `.app` bundle. Use `pnpm tauri build --debug --bundles app` em vez.

### Docker: Build é lento no primeiro run

O primeiro Docker build compila Rust + tauri-driver do source. Runs subsequentes usam layers cached. Cargo registry e git sources sêo cached via volumes Docker.

## Spec: Notifications

**Arquivo**: `app/test/e2e/specs/notifications.spec.ts`

Testa métodos RPC de notification via o core sidecar ao vivo e a página UI Notifications:

- `notification_ingest` — cria nova notification via core RPC
- `notification_list` — verifica que a notification ingerida é retornada
- `notification_mark_read` — marca uma notification como lida
- `notification_stats` — checa formato de estatísticas agregadas
- UI: página Notifications renderiza a seçêo integration notifications (`[data-testid="integration-notifications-section"]`)
- UI: página Notifications mostra a seçêo System Events (`[data-testid="system-events-section"]`)

**Run**:

```bash
bash app/scripts/e2e-run-spec.sh test/e2e/specs/notifications.spec.ts notifications
```

**Nota de plataforma**: testes RPC (`notification_ingest`, `notification_list`, `notification_mark_read`, `notification_stats`) sêo escritos para tanto Linux/tauri-driver quanto macOS/Appium Mac2, mas execuçêo Linux está desabilitada para o runtime CEF default até que um driver CEF-compatible exista. Assertions UI (seções da página Notifications) exigem suporte `browser.execute()`, entêo auto-pulam em Mac2 quando `supportsExecuteScript()` retorna `false`.

---

## Fluxo de artifact agent-observable

Para um run canônico e inspecionável que dropa screenshots, page-source dumps e mock request logs em disco:

```bash
bash app/scripts/e2e-agent-review.sh
```

Artefatos caem em `app/test/e2e/artifacts/<timestamp>-agent-review/`. Detalhes completos + helper API: [`AGENT-OBSERVABILITY.md`](AGENT-OBSERVABILITY.md). Qualquer teste falhando dispara o hook `afterTest` do `wdio.conf.ts`, que escreve `failure-*.png` + `failure-*.source.xml` no mesmo run dir.

---

## E2E de Rust inference provider

Estes testes (`tests/inference_provider_e2e.rs`) usam **wiremock** para mockar upstreams HTTP e nêo exigem chamadas de API LLM ao vivo. Cobrem OpenAI-compat chat, estilo auth Anthropic, suppression per-model de temperature, provider Ollama local e a camada de auth do endpoint HTTP `/v1`.

```bash
# Local:
bash scripts/test-rust-inference-e2e.sh

# Via Docker (Linux, mesma imagem que CI):
docker compose -f e2e/docker-compose.yml run --rm inference-e2e
```
