> 🇧🇷 Tradução pt-BR. Original: [e2e-status.md](e2e-status.md)

# Status da Suite de Testes E2E

Documento de tracking vivo para a suite de testes E2E do OpenHuman. Atualizado sempre que specs são adicionados, fixed ou começam a falhar.

**Última atualização:** 2026-05-20
**Total de specs:** 66 (11 categorias)
**Runner:** WDIO + Appium Chromium no binário desktop CEF

---

## Visão geral da saúde da suite

| Categoria      | Specs | Issues conhecidos |
|---------------|-------|--------------|
| auth          | 6     | Pauses hardcoded substituídos por condition waits (2026-05-20) |
| navigation    | 6     | channels-smoke e insights-dashboard são shallow/só smoke |
| chat          | 10    | chat-harness-wallet-flow tem 6 waits sequenciais de 30s |
| skills        | 6     | skill-execution-flow está RC-7 (RPCs fantasma); 4 specs são stubs shallow |
| notifications | 4     | memory-roundtrip tem race de indexação async |
| webhooks      | 5     | webhooks-ingress-flow falta assertion de entrega de payload |
| providers     | 8     | telegram-flow é describe.skip; gmail/slack/whatsapp não cobrem multi-account |
| payments      | 4     | rewards-progression-persistence tem pauses hardcoded |
| settings      | 7     | settings-ai-skills usa assertions OR-chain |
| system        | 4+1L  | local-model-runtime é describe.skip; voice-mode tem pauses hardcoded |
| journeys      | 3     | Todos moderate depth |

L = spec Linux-only

---

## Como atualizar este documento

- **Adicionando um spec**: adicione-o à coverage matrix abaixo e a `e2e-run-all-flows.sh`
- **Fixing an issue**: risque a entry ou remova-a de Known Issues
- **Um spec começa a falhar**: adicione-o à seção Known Issues com tag de severidade + status
- **Pre-flight check**: `bash app/scripts/e2e-preflight.sh`

---

## Coverage matrix

### Auth (6 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| smoke.spec.ts | Bootstrap do harness, app carrega | deep | |
| login-flow.spec.ts | Deep-link auth → onboarding → home | deep | |
| auth-access-control.spec.ts | Handoff de billing dashboard | moderate | Tinha pauses hardcoded de 5s/8s — substituídos 2026-05-20 |
| logout-relogin-onboarding.spec.ts | Round-trip logout + re-login | moderate | |
| onboarding-modes.spec.ts | Sequência de step do onboarding | moderate | race de escrita de config.toml em CI lento |
| runtime-picker-login.spec.ts | Seleção de core mode + login | moderate | Race de bootstrap deep-link |

### Navigation (6 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| navigation.spec.ts | Tab bar + rendering de rota | deep | |
| navigation-smoothness.spec.ts | Timing de transição | moderate | |
| navigation-settings-panels.spec.ts | Routing do settings panel | moderate | |
| command-palette.spec.ts | Command search | moderate | |
| channels-smoke.spec.ts | Mount da channels surface | shallow | Sem validação de feature de canal |
| insights-dashboard.spec.ts | Insights panel | shallow | Sem validação de dados |

### Chat (10 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| chat-harness-send-stream.spec.ts | Send → SSE stream → UI render | deep | |
| chat-harness-cancel.spec.ts | Cancel mid-stream | deep | |
| chat-harness-scroll-render.spec.ts | Correctness de scroll + render | moderate | |
| chat-harness-subagent.spec.ts | Invocação de subagent | moderate | |
| chat-harness-wallet-flow.spec.ts | Chat + wallet state | moderate | 6 waits sequenciais de 30s; deveria usar condition waits |
| chat-tool-call-flow.spec.ts | Roundtrip de function calling | deep | |
| chat-multi-tool-round.spec.ts | Loop multi-turn de tool | deep | |
| chat-tool-error-recovery.spec.ts | Handling de tool error | deep | |
| agent-review.spec.ts | Agent review + feedback | moderate | |
| mega-flow.spec.ts | Journey completo (auth/oauth/chat/logout) | deep | |

### Skills (6 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| skills-registry.spec.ts | Install a partir de URL | moderate | State pós-install não verificado |
| skill-execution-flow.spec.ts | Ghost RPCs (RC-7) | skipped | **[RC-7 OPEN]** Runtime removido; spec chama métodos RPC inexistentes |
| skill-lifecycle.spec.ts | /skills page carrega | shallow | Sem validação de feature além de page mount |
| skill-multi-round.spec.ts | /chat page carrega | shallow | Nenhum comportamento de skill multi-round testado |
| skill-oauth.spec.ts | /skills page carrega | shallow | Nenhum fluxo OAuth testado |
| skill-socket-reconnect.spec.ts | Home page carrega | shallow | Nenhum comportamento de socket reconnect testado |

### Notifications (4 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| notifications.spec.ts | Ingest + list + mark-read + UI | deep | |
| memory-roundtrip.spec.ts | Doc store + recall cross-namespace | moderate | Race de indexação async em CI lento |
| cron-jobs-flow.spec.ts | UI de criação de job | moderate | |
| autocomplete-flow.spec.ts | Chat autocomplete | shallow | |

### Webhooks & Tools (5 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| webhooks-ingress-flow.spec.ts | RPC endpoints + debug panel | moderate | Sem assertion real de entrega de payload |
| webhooks-tunnel-flow.spec.ts | Tunneling | moderate | |
| tool-browser-flow.spec.ts | Browser tool | moderate | |
| tool-filesystem-flow.spec.ts | Filesystem security | deep | |
| tool-shell-git-flow.spec.ts | Shell + git | moderate | |

### Providers (8 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| telegram-flow.spec.ts | Integração Telegram | skipped | **[SKIPPED OPEN]** describe.skip — sem spec de replacement |
| gmail-flow.spec.ts | Gmail OAuth | moderate | Path de token refresh não testado |
| accounts-provider-modal.spec.ts | Modal de conexão de account | moderate | |
| slack-flow.spec.ts | Slack OAuth + Redux state | moderate | Cenário multi-account não testado |
| whatsapp-flow.spec.ts | WhatsApp OAuth + state | moderate | Cenário multi-account não testado |
| notion-flow.spec.ts | Notion OAuth | moderate | Path de scope upgrade não testado |
| conversations-web-channel-flow.spec.ts | Messaging em web channel | moderate | Razão de skip Linux está stale |
| composio-triggers-flow.spec.ts | Trigger enable/disable + UI | moderate | Sem entrega de trigger event testada |

### Payments (4 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| card-payment-flow.spec.ts | Card payment + error handling | moderate | |
| crypto-payment-flow.spec.ts | Crypto payment | moderate | |
| rewards-unlock-flow.spec.ts | Rewards unlock | moderate | |
| rewards-progression-persistence.spec.ts | Persistence de rewards | moderate | Pauses hardcoded; deveria usar condition waits |

### Settings (7 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| settings-channels-permissions.spec.ts | Channels + settings de privacy | moderate | |
| settings-data-management.spec.ts | Data management | moderate | |
| settings-dev-options.spec.ts | Developer options | moderate | |
| settings-ai-skills.spec.ts | Config LLM | shallow | Assertions OR-chain (passa se qualquer painel de LLM estiver presente) |
| settings-account-preferences.spec.ts | Account preferences | moderate | |
| settings-advanced-config.spec.ts | Advanced config | moderate | |
| settings-feature-preferences.spec.ts | Feature toggles | moderate | |

### System (6 specs + 1 Linux-only)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| local-model-runtime.spec.ts | Integração Ollama | skipped | **[SKIPPED OPEN]** describe.skip |
| voice-mode.spec.ts | Voice I/O | shallow | Pauses hardcoded |
| screen-intelligence.spec.ts | Screen awareness | shallow | |
| audio-toolkit-flow.spec.ts | Audio toolkit | shallow | |
| tauri-commands.spec.ts | Tauri IPC surface | moderate | |
| service-connectivity-flow.spec.ts | Service discovery | moderate | Requer OPENHUMAN_SERVICE_MOCK=1 |
| linux-cef-deb-runtime.spec.ts | Path /usr/bin Linux | moderate | Só Linux |

### User Journeys (3 specs)

| Spec | Feature coberta | Profundidade | Issues conhecidos |
|------|----------------|----------------|--------------|
| user-journey-full-task.spec.ts | Task completion end-to-end | moderate | |
| user-journey-settings-round-trip.spec.ts | Round-trip de persistence de settings | moderate | |
| chat-conversation-history.spec.ts | Histórico de conversation | moderate | |

---

## Known Issues

| ID | Spec | Severidade | Status | Descrição |
|----|------|----------|--------|-------------|
| RC-7 | skill-execution-flow.spec.ts | HIGH | **[RC-7 OPEN]** | Chama métodos RPC que foram removidos quando o QuickJS runtime foi stripped. Spec vai falhar fantasma silenciosamente até ser atualizado ou deletado. |
| SKIP-1 | telegram-flow.spec.ts | MEDIUM | **[SKIPPED OPEN]** | Suite inteira é `describe.skip`. Sem cobertura de replacement. |
| SKIP-2 | local-model-runtime.spec.ts | LOW | **[SKIPPED OPEN]** | Suite inteira é `describe.skip`. Ollama é opcional — aceitável. |
| RACE-1 | memory-roundtrip.spec.ts | LOW | **[RACE]** | Race de indexação async em máquinas de CI lentas. Intermitente. |
| RACE-2 | onboarding-modes.spec.ts | LOW | **[RACE]** | Race de escrita de config.toml durante restart do core. Intermitente. |
| SHALLOW-1 | skill-lifecycle.spec.ts | MEDIUM | **[SHALLOW]** | Só asserta page mount, nenhum comportamento de skill lifecycle. |
| SHALLOW-2 | skill-multi-round.spec.ts | MEDIUM | **[SHALLOW]** | Só asserta que /chat page carrega. |
| SHALLOW-3 | skill-oauth.spec.ts | MEDIUM | **[SHALLOW]** | Só asserta que /skills page carrega. Sem OAuth. |
| SHALLOW-4 | skill-socket-reconnect.spec.ts | MEDIUM | **[SHALLOW]** | Só asserta que home page carrega. Sem socket reconnect. |
| PAUSE-1 | chat-harness-wallet-flow.spec.ts | LOW | **[PAUSE]** | Seis chamadas sequenciais `browser.pause(30_000)`. Deveriam ser substituídas por condition waits. |
| PAUSE-2 | rewards-progression-persistence.spec.ts | LOW | **[PAUSE]** | Pauses hardcoded. Deveriam ser substituídas por condition waits. |
| PAUSE-3 | voice-mode.spec.ts | LOW | **[PAUSE]** | Pauses hardcoded no flow de voice I/O. |
| STALE-1 | conversations-web-channel-flow.spec.ts | LOW | **[STALE]** | A condição de skip Linux usa uma razão que não se aplica mais. |
| ASSERT-1 | settings-ai-skills.spec.ts | LOW | **[SHALLOW]** | Assertions OR-chain: passa se qualquer painel de provider LLM estiver presente. |

---

## Flags de behavior do mock API

Essas flags são setadas via `setMockBehavior(key, value)` de `mock-server.ts` e
controlam o mock backend compartilhado em `http://127.0.0.1:18473`.

| Flag | Tipo | Descrição |
|------|------|-------------|
| `seed` | string | Seed de randomização fuzzy para geração de mock data |
| `forceError503` | `'true'` / `'false'` | Força HTTP 503 em todos os endpoints non-admin |
| `llmStreamScript` | JSON string | Sequência customizada de deltas de response LLM. Array de objetos `{delta: string}` |
| `composioConnections` | JSON string | Override da lista de Composio connections (ex.: `'[]'` para vazio) |
| `composioAvailableTriggers` | JSON string | Override dos triggers disponíveis retornados pela API |
| `composioActiveTriggers` | JSON string | Override do state de triggers ativos |
| `purchaseError` | string | Trigger de falha de payment (o valor vira a mensagem de erro) |
| `plan` | `'FREE'` / `'BASIC'` / `'PRO'` | Override do billing plan retornado por `/settings` |
| `planActive` | `'true'` / `'false'` | Override se o plan está ativo |
| `planExpiry` | ISO date string | Override da data de expiry do plan |
| `session` | `'revoked'` / `'active'` | Força 401 nos endpoints de auth quando setado para `'revoked'` |

Reset de todas as flags para defaults: `resetMockBehavior()`.

---

## Como rodar

```bash
# Suite completa (todos os 66 specs)
bash app/scripts/e2e-run-all-flows.sh

# Categoria de suite única
bash app/scripts/e2e-run-all-flows.sh --suite chat

# Pare após primeira falha
bash app/scripts/e2e-run-all-flows.sh --bail

# Spec único (iteração mais rápida)
bash app/scripts/e2e-run-session.sh test/e2e/specs/smoke.spec.ts smoke

# Só pre-flight check
bash app/scripts/e2e-preflight.sh

# Com debug output de Appium/WDIO
WDIO_LOG_LEVEL=debug bash app/scripts/e2e-run-all-flows.sh --suite auth

# Pule preflight (ex.: em CI onde rodou como step separado)
bash app/scripts/e2e-run-all-flows.sh --skip-preflight

# Use o debug runner (output de summary + tee do log)
pnpm debug e2e test/e2e/specs/smoke.spec.ts
pnpm debug e2e test/e2e/specs/notifications.spec.ts notifications --verbose
```

---

## Como adicionar um novo spec

1. **Crie o spec file** em `app/test/e2e/specs/YOUR-SPEC.spec.ts`.

2. **Scaffold do harness:**
   ```typescript
   import { resetApp } from '../helpers/reset-app';
   import { startMockServer, stopMockServer } from '../mock-server';

   describe('Your feature', () => {
     before(async () => {
       await startMockServer();
       await resetApp('e2e-your-spec');
     });
     after(async () => {
       await stopMockServer();
     });

     it('does the thing', async () => { /* ... */ });
   });
   ```

3. **Registre no orchestrator** — adicione uma chamada `run(...)` na
   seção de suite correta de `app/scripts/e2e-run-all-flows.sh`.

4. **Adicione a este tracking doc** — adicione uma row à tabela de coverage matrix
   para a categoria apropriada com uma profundidade de coverage honesta.

5. **Adicione quaisquer novos métodos RPC** a `REQUIRED_RPC_METHODS` em
   `app/test/e2e/helpers/rpc-preflight.ts` se o spec chamar métodos RPC
   ainda não listados lá.

6. **Rode pre-flight** antes de executar: `bash app/scripts/e2e-preflight.sh`.
