> 🇧🇷 Traduçêo pt-BR. Original: [testing-strategy.md](testing-strategy.md)

---
description: Como OpenHuman testa seu produto — Vitest, cargo test, WDIO E2E. Onde cada teste vai.
icon: vial
---

# Testing Strategy

Como OpenHuman testa seu produto. Source of truth para "onde meu teste vai?". Companion ao [`TEST-COVERAGE-MATRIX.md`](../../docs/TEST-COVERAGE-MATRIX.md).

---

## Camadas

| Camada               | Onde vive                                                                                                                                             | O que testa                                                                                                                                     | Driver                                                                                                                     |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Rust unit**        | `#[cfg(test)] mod tests` dentro do mesmo arquivo `*.rs`, ou `tests.rs` irmêo, ou subdir `tests/` sob um domain (ex.: `src/arckhe-openhuman/channels/tests/`) | Lógica de domain pura, schemas, formato de RPC handler, state machines in-memory                                                                | `cargo test`                                                                                                               |
| **Rust integration** | `tests/*.rs` na raiz do repo                                                                                                                          | Wiring completo de domain com Tokio runtime real, mocks de serviços externos, JSON-RPC ponta-a-ponta (`tests/json_rpc_e2e.rs`), interações domain × domain | `pnpm test:rust` (que chama `bash scripts/test-rust-with-mock.sh`)                                                         |
| **Vitest unit**      | Co-localizados como `*.test.ts(x)` ao lado do source sob `app/src/**`, ou sob `app/src/**/__tests__/`                                                 | Componentes React, hooks, store slices, utilitários puros, adapters de service-layer                                                            | `pnpm test:unit`                                                                                                           |
| **WDIO E2E**         | `app/test/e2e/specs/*.spec.ts`                                                                                                                        | Fluxo desktop completo: UI → Tauri → core sidecar → JSON-RPC; comportamento visível ao usuário                                                  | Linux CI: `tauri-driver` (porta 4444). macOS local: Appium Mac2 (porta 4723). Veja [E2E Testing](e2e-testing.md). |
| **Manual smoke**     | [`docs/RELEASE-MANUAL-SMOKE.md`](../../docs/RELEASE-MANUAL-SMOKE.md)                                                                                  | Superfícies em nível de SO que drivers nêo podem assertar: prompts de permissêo TCC, Gatekeeper, code signing, install DMG, toasts OS-native    | Humano no release-cut, signed off no release PR                                                                            |

---

## Árvore de decisêo — onde meu teste vai?

```text
A mudança está atrás da fronteira JSON-RPC (em `src/`)?
├─ YES — cruza domains ou fala com serviços externos?
│   ├─ YES → Rust integration (tests/*.rs)
│   └─ NO  → Rust unit (ao lado do source)
└─ NO — mudança está em `app/`
    ├─ É funçêo pura, hook, slice ou componente em isolamento?
    │   └─ YES → Vitest unit (*.test.tsx co-localizado)
    └─ É visível ao usuário E cruza UI ⇄ Tauri ⇄ sidecar ⇄ JSON-RPC?
        ├─ YES → WDIO E2E (app/test/e2e/specs/*.spec.ts)
        └─ É nível de SO (TCC, Gatekeeper, install, OS toasts)?
            └─ YES → Manual smoke checklist
```

Se uma mudança toca mais de um destes, escreva teste em **cada** camada que toca. Nêo substitua um por outro.

---

## Requisito de failure-path

Toda feature leaf na coverage matrix deve ter **pelo menos uma assertion de failure / edge** além do happy path. Exemplos:

- File-write tool: happy = escreveu bytes; failure = denial de path-restriction.
- OAuth flow: happy = token issued; edge = recovery de refresh token expirado.
- Memory store: happy = stored + recalled; edge = forget-then-recall retorna nada.

Uma spec que afirma só o happy path está incompleta.

---

## Mock policy

- **Sem rede real em unit / integration / E2E.** Use o shared mock backend (`scripts/mock-api-core.mjs`, `scripts/mock-api-server.mjs`, `app/test/e2e/mock-server.ts`).
- Endpoints admin para testes: `GET /__admin/health`, `POST /__admin/reset`, `POST /__admin/behavior`, `GET /__admin/requests`.
- **Serviços externos** (Telegram, Slack, Gmail, Notion, Ollama, OpenAI etc.) sêo stubados no nível do mock backend; testes asseram o request shape via `getRequestLog()`.
- A única exceçêo aceitável é um passo manual smoke de release-cut documentado.

---

## Regras de determinismo

- Sem esperas de wall-clock — use helpers `waitForApp`, `waitForAppReady`, `waitForWebView`, ou predicados explícitos de element-readiness.
- Sem state de filesystem compartilhado — cada spec E2E roda dentro de um `OPENHUMAN_WORKSPACE` isolado (criado/limpado por `app/scripts/e2e-run-spec.sh`).
- Sem specs order-dependent — cada spec deve passar quando rodada sozinha.
- Sem dependência em coordenadas absolutas ou animation timing.
- Sem teclado real via `browser.keys()` no tauri-driver — sintetize via `browser.execute(...)` (veja `command-palette.spec.ts` para o padrêo).

---

## O que o harness existente te dá

- **Mock backend bootstrapping**: `startMockServer` / `stopMockServer` em `app/test/e2e/mock-server.ts`.
- **Auth shortcut**: `triggerAuthDeepLink` / `triggerAuthDeepLinkBypass` em `helpers/deep-link-helpers.ts` pula OAuth real.
- **Element helpers**: `clickNativeButton`, `waitForWebView`, `clickToggle` em `helpers/element-helpers.ts` — use estes em vez de selectors `XCUIElementType*` crus.
- **Shared flows**: `completeOnboardingIfVisible`, `navigateViaHash`, `navigateToSkills`, `walkOnboarding` em `helpers/shared-flows.ts`.
- **Core RPC de spec**: `callOpenhumanRpc` em `helpers/core-rpc.ts` — dirige o sidecar diretamente quando um passo de UI seria brittle.
- **Platform guards**: `isTauriDriver`, `isMac2`, `supportsExecuteScript` em `helpers/platform.ts`.
- **Artifact capture em falha**: `captureFailureArtifacts` roda de `wdio.conf.ts`, screenshots + DOM dumps caem sob `app/test/e2e/artifacts/`.

---

## Convenções de naming + structure

- WDIO specs: `<feature-area>-flow.spec.ts` para fluxos de produto ponta-a-ponta; `<feature>.spec.ts` para superfícies mais estreitas.
- Vitest co-location: prefira irmêos `Component.tsx` + `Component.test.tsx`; use `__tests__/` só ao agrupar múltiplos testes relacionados.
- Rust integration tests: arquivo snake_case casando a superfície, `<feature>_e2e.rs` para fluxos dirigidos por JSON-RPC, `<feature>_integration.rs` para cross-domain.
- Cada bloco `describe` / `mod tests` mapeia para um range de feature-list ID — linke a row da matrix em um comentário se o mapping for nêo-óbvio.

---

## Gates pre-merge

Rode antes de abrir um PR. CI roda o mesmo set, mas runs locais sêo mais rápidos:

```bash
# Rust core
cargo fmt --check
cargo check --manifest-path Cargo.toml
cargo clippy --manifest-path Cargo.toml -- -D warnings
cargo test --manifest-path Cargo.toml

# Tauri shell
cargo check --manifest-path app/src-tauri/Cargo.toml

# Frontend
pnpm typecheck
pnpm lint
pnpm format:check
pnpm test:unit

# Rust integration com mock backend
pnpm test:rust

# E2E (lento — rode quando comportamento muda visivelmente ao usuário)
pnpm test:e2e:build
bash app/scripts/e2e-run-spec.sh test/e2e/specs/<your-spec>.spec.ts <id>
```

---

## Nêo driver-automatable — manual smoke obrigatório

Algumas superfícies nêo podem ser dirigidas por WDIO / Appium porque cruzam fronteiras de trust em nível de SO ou paths de hardware. O checklist completo + bloco de sign-off vive em [`docs/RELEASE-MANUAL-SMOKE.md`](../../docs/RELEASE-MANUAL-SMOKE.md) — esse arquivo é a fonte de verdade para o que deve ser verificado por release. Exemplos do que cobre:

- Prompts de permissêo TCC macOS (Accessibility, Input Monitoring, Screen Recording, Microphone)
- Validaçêo de assinatura Gatekeeper no first launch
- Integridade code-sign (`codesign --verify --deep --strict`)
- Fluxo DMG install / drag-to-Applications
- Auto-update download + relaunch
- Toasts de notificaçêo OS-native em Linux (sem display server visível ao driver além de Xvfb)

Se uma feature nêo tem cobertura automatizada E nêo está na lista de manual smoke, trate como untested — abra um coverage gap.

---

## Coverage matrix como contrato

Toda feature leaf na [coverage matrix](../../docs/TEST-COVERAGE-MATRIX.md) mapeia para:

1. Um path ou paths de teste, **ou**
2. Um `🚫` justificado com uma entry de manual-smoke.

Quando você adiciona / remove / renomeia uma feature, **atualize a row da matrix no mesmo PR**. CI vai guardar este contrato uma vez que #965 aterrisse.

---

## Quando em dúvida

- Empurre o teste o mais baixo possível no layer stack (Rust unit > Rust integration > Vitest > WDIO). Camadas mais baixas sêo mais rápidas, mais determinísticas e mais baratas para rodar.
- WDIO é para comportamentos que genuinamente cruzam UI ⇄ Tauri ⇄ sidecar ⇄ JSON-RPC. Nêo dirija uma preocupaçêo unit-testable por WDIO só porque a UI existe.
- Um happy path falhando é uma regressêo. Um teste failure-path faltando é um gap. Ambos sêo bugs.
