> 🇧🇷 Traduçêo pt-BR. Original: [E2E-FULL-SUITE-SESSION-NOTES.md](E2E-FULL-SUITE-SESSION-NOTES.md)

# E2E full-suite hardening — notas de handoff de sessêo

Branch: `ci/full-e2e-run-2026-05-23` em `senamakel/openhuman` (fork).
Data: 2026-05-23 → 2026-05-24.

Este é o snapshot do que foi feito, do que se sabe e do que pegar
em seguida. Pareie isso com `gitbooks/developing/e2e-testing.md` (o
doc E2E existente) — este arquivo documenta o push multi-sessêo para deixar
a suite **completa** (todos os ~87 specs) confiavelmente verde no Linux + reproduzível
localmente em Docker.

---

## TL;DR — Estado atual

| Surface | Status |
|---|---|
| Full-suite CI no Linux | **72 / 87 passando** (15 falhando), 6 shards paralelos, ~25 min wall |
| Dois shards 100% verdes | **commerce (11/0)** + **webhooks (9/0)** |
| Runs locais em Docker no mesmo layout de 6 shards | `bash app/scripts/e2e-run-shards.sh` |
| Local + CI concordam em shard pass/fail | Sim (contagens per-spec diferem dentro de shards falhando; veja *instabilidade do CEF* abaixo) |
| macOS / Windows full-suite | Nêo validado ainda nesta sessêo — sharded jobs existem no workflow mas só Linux foi iterado |

SHA do branch no handoff: `2bad1f046` (`revert: drop Escape press in openConnectorModal`).

---

## O que mudou (commits, top → bottom é o mais recente)

1. `revert: drop Escape press in openConnectorModal` — regrediu 7
   connectors, revertido.
2. `fix(e2e): only press Escape in openConnectorModal when a modal
   backdrop is actually present` — superseded pelo revert.
3. `perf(e2e): split integrations into providers + webhooks shards` —
   matriz de 6 shards.
4. `test(e2e): finish composio_sync URL-drop + close stale modal in
   openConnectorModal`
5. `test(e2e): local shard runner + fix telegram-flow reference +
   connector log refs` — adiciona `app/scripts/e2e-run-shards.sh`.
6. `test(e2e): drop URL-based assertions for composio_sync/_execute`
7. `perf(e2e): isolate connector smoke specs into their own shard`
8. `test(e2e): orchestrator coverage + state-bleed fixes` — adiciona 23
   specs ausentes em `e2e-run-all-flows.sh`.
9. `test(e2e): align Linux specs with PR #2550 settings restructure`
10. `test(e2e): point auth-access-control logout test to /settings/account`
11. `test(e2e): drop assertions for surfaces removed in PR #2550`
12. `test(e2e): switch auth bypass from deep-link to loopback OAuth
    path` — mudança importante de fidelity, veja abaixo.
13. `perf(e2e): hoist Linux full-suite build into a single job,
    fan-out tests` — build-once → matrix shards.
14. `fix(e2e): gate build-skip on BOTH binary + CEF cache hits`
15. `fix(e2e): align CEF cache paths with actual download location`
16. `fix(e2e): set CEF_PATH when binary cache skips build`
17. `perf(e2e): cache built binary across shard runs`
18. `fix(e2e): install x86_64-apple-darwin target for Mac shard build`
19. `perf(e2e): shard full suite across 4 parallel jobs per OS`
20. `perf(e2e): run full suite in one shared session (no per-spec
    relaunch)` — primeiro grande jump de perf.
21. `fix(e2e): repair stale assertions in linux-cef-deb-runtime spec`
22. `fix(e2e): put cargo-tauri install root on PATH for macOS/Windows
    CI` — fix de build Mac/Win.

---

## Arquitetura como está hoje

### Workflow de CI

`.github/workflows/e2e-reusable.yml` define três tiers de job Linux:

```text
e2e-linux         (só smoke + mega-flow, roda quando inputs.full == false)
rust-e2e-linux    (`tests/*_e2e.rs` Rust-side contra mock backend)
build-linux-full  (um job: cargo tauri build + tar artifact, uploads)
e2e-linux-full    (matriz de 6 shards, cada um `needs: build-linux-full`)
```

O build job faz tar de `app/src-tauri/target/debug/OpenHuman`, `app/dist`
e `$HOME/Library/Caches/tauri-cef/` em um único artifact `tar -czf`
(~600 MB). Cada shard baixa + extrai para os paths canônicos e pula
o build step inteiramente. Caches de CEF/binário ainda vivem
no build job para manter cold builds rápidos.

### Shard layout

```text
foundation   = auth,navigation,system          (~21 specs)
chat         = chat,skills,journeys            (~19 specs)
providers    = providers,notifications         (~14 specs)
webhooks     = webhooks                        (~9 specs)
connectors   = connectors                      (~16 specs)
commerce     = payments,settings               (~11 specs)
```

O 6º shard (`webhooks` recortado do original `integrations`)
foi adicionado porque qualquer coisa acima de ~18-20 specs em uma sessêo CEF
compartilhada fica instável no Linux. A suite `connectors` é sua própria
categoria em `e2e-run-all-flows.sh` pela mesma razêo.

### Equivalente local

`app/scripts/e2e-run-shards.sh` é o mirror local da matriz de CI.
Roda cada shard como uma invocaçêo fresca de `e2e-run-all-flows.sh --suite=…`,
para que cada shard ganhe um processo CEF fresco.

```bash
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash -lc "bash app/scripts/e2e-run-shards.sh"
# ou um shard:
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash -lc "bash app/scripts/e2e-run-shards.sh foundation"
```

### Orchestrator (`app/scripts/e2e-run-all-flows.sh`)

Coleta todos os spec paths em uma única lista (`_spec_paths[@]`) e chama
`e2e-run-session.sh` UMA vez com a lista completa, em vez de per-spec.
Isso restaurou o design intent em `wdio.conf.ts` ("WDIO cria UMA
session por worker ... todos os specs rodam sequencialmente na mesma
session"). Per-spec relaunch custava ~15-30s de cold-start CEF
× 65 specs = 15+ min de overhead puro antes desta mudança.

`--suite=` agora aceita lista separada por vírgula (`--suite=auth,navigation,system`).

slack-flow está explicitamente **comentado out** no orchestrator — ele
crashou a sessêo CEF mid-spec consistentemente. Investigue antes de
re-habilitar.

---

## Loopback auth bypass (fidelity de produçêo)

Per PR #2550 o fluxo real de OAuth login usa um RFC 8252 loopback
listener (`http://127.0.0.1:53824/auth?state=…`) em vez do deep-link
`openhuman://`. E2E auth bypass ainda estava disparando
`openhuman://auth?token=…` diretamente via `window.__simulateDeepLink`,
que agora é o path legacy fallback.

Trocado em `app/test/e2e/helpers/loopback-auth-helpers.ts` +
`reset-app.ts`:

1. WebView chama o `startLoopbackOauthListener()` de produçêo (exposto
   em `window.__startLoopbackOauthListener` quando a flag de build E2E
   `VITE_OPENHUMAN_E2E_RESTART_APP_AS_RELOAD === 'true'` está setada em
   `app/src/utils/loopbackOauthListener.ts`).
2. WebView wire `awaitCallback()` → `__simulateDeepLink` para que a
   URL de callback seja reescrita `http://127.0.0.1:…/auth?…` →
   `openhuman://auth?…` e dispatched pelo handler de deep-link existente —
   mirroring exatamente o que `OAuthProviderButton.tsx` faz em
   produçêo.
3. `fetch()` node-side bate na URL de loopback com o bypass JWT +
   state nonce append; o listener Rust aceita, valida state,
   emite `loopback-oauth-callback`.

Isso significa que o `resetApp()` de todo spec agora exercita o mesmo Rust HTTP
server + state nonce check + Tauri event emit que vai para os usuários.

`triggerAuthDeepLink` / `triggerAuthDeepLinkBypass` sêo ainda mantidos para
deep links oauth-success (ex.: callbacks de connector do mega-flow) que
o path de loopback nêo cobre.

---

## Failures conhecidas e root causes

### Foundation (2 failing no CI, mais localmente)

| Spec | Causa | Dificuldade |
|---|---|---|
| `onboarding-modes` (Phase B) | Depois que Phase A chega a `/home`, `resetOnboardingFlagAndReload` resetta `onboarding_completed=false` + reload, mas o click no Custom-card no Phase B nêo registra (data-testid achado mas o click é interceptado ou stale). Precisa de inspeçêo do DOM do wizard re-mount. | médio |
| `runtime-picker-login` | `resetApp(skipAuth: true)` deveria pousar na Welcome screen, mas o renderer re-hydrata de um snapshot persisted e pousa em /home. `resetApp` já pollea pelo Welcome heading + re-replaces `#/` por até 10s; insuficiente. Provavelmente precisa esperar `snapshot.sessionToken` ser limpo (via `fetchCoreAppSnapshot`) antes de considerar o reset feito. | médio |

### Chat (3 failing)

| Spec | Causa |
|---|---|
| `chat-harness-subagent` | Orchestrator do agent nêo produz a string canary esperada. Comportamento real de produto/agent — nêo é bug de teste. |
| `chat-harness-wallet-flow` | Crypto agent nêo produz wallet quote. Comportamento real de produto. |
| `chat-multi-tool-round` | T2.1 (`agent calls tool 1 (file_read); timeline shows it`) — `expect.toBe(true)` falha. Pode ser timing ou mudança real de produto. |

`chat-conversation-history` H1.4 foi fixed antes — root cause foi
`getSelectedThreadId()` retornando o stale thread id do spec anterior
antes que o click do New-thread tivesse tempo de atualizar Redux. Fix: capture
o id anterior, espere por `selectedThreadId !== priorThreadId`.

### Providers (3 failing)

`conversations-web-channel-flow`, `telegram-channel-flow`,
`whatsapp-flow` — provavelmente a mesma instabilidade shared-CEF-session
batendo nos specs late-shard. Vale re-checar após qualquer reduçêo de shard adicional.

### Connectors (7 failing — todos batem no subtest "expired auth")

Os outros 9 connector tests em cada spec passam. A falha consistente
é "expired auth shows Reconnect button and does not log user
out" — o card click do `openConnectorModal()` é interceptado porque o
test anterior deixou um modal backdrop up. Tentativa de fix (`Escape`
antes do click) regrediu outros testes; revertido. Fix real provavelmente:
garantir close de modal em `afterEach` em vez de workaround no
open helper.

---

## Instabilidade shared-session CEF — o tema recorrente

Empiricamente, o debug build shared-CEF fica unreliable depois de
~18-20 specs em uma única session. Sintomas variam:

- `__simulateDeepLink ready? false (poll N)` depois que o listener estava
  previamente fine
- `A sessionId is required for this command`
- ECONNREFUSED ao Appium :4723 mid-suite
- Erros misteriosos de platform-mismatch do `esbuild` durante o TS
  transform do WDIO de um spec file (red herring — sub-sintoma do WDIO
  falhando em trazer o spec ao escopo após perda de session)

Mitigações aplicadas:

- Shard para que nenhum shard rode mais que ~16 specs (e os dois mais ocupados —
  foundation 21, chat 19 — estêo no limite do que funciona).
- Rode cada shard como uma invocaçêo fresca de `e2e-run-session.sh` localmente
  (mirrora isolamento de matrix de CI).

O que pode fixar de vez (nêo tentado nesta sessêo):

- Bump `specFileRetries` do WDIO para que uma perda de session reinicie o spec
  falho.
- `openhuman.test_reset` + reload periódico em uma cadência fixa (a cada
  10 specs?) para limpar leaks in-process.
- Buildar o test binary em `--release` para reduzir pressêo de memória per-process
  (debug CEF + builds tauri sêo pesados).

---

## Assertions stale / drift do PR #2550 — handled

PR #2550 ("fix(oauth): make loopback redirect actually work, plus
settings cleanup") moveu um monte de surfaces de settings. Testes fixed:

- Logout/Clear App Data vive em `/settings/account` (era `/settings`).
  Updated helper `logoutViaSettings` + `settings-data-management` +
  `auth-access-control`.
- Rota `/settings/connections` deletada (ConnectionsPanel removido).
  `settings-account-preferences` dropou a assertion pós-recovery-phrase
  de wallet status; `navigation-settings-panels` N2.2
  `.skip`-ed com ponteiro para o PR.
- "Notification Routing" nêo é mais entry top-level de Developer Options
  — movida para uma tab em `/settings/notifications#routing`.
  `settings-advanced-config` navega para `/settings/notifications`
  e clica na tab Routing.
- `screen-intelligence` dropou a assertion "Permissions" no Linux
  (a section é gateada atrás de `status.platform_supported`, true
  só no macOS).

---

## Composio connector specs — o gotcha de URL do `composio_sync`

Os 15 connector smoke specs cada um tinha:

```ts
clearRequestLog();
await callOpenhumanRpc('openhuman.composio_sync', { toolkit: TOOLKIT_SLUG });
const syncReq = getRequestLog().find(
  r => r.method === 'POST' && r.url.includes('/composio/sync')
);
expect(syncReq).toBeDefined();  // sempre falhava
```

`/composio/sync` nêo existe no mock router e o RPC
`composio_sync` short-circuita com "no native provider
registered" para qualquer connector sem um provider Rust-side, entêo nenhum
HTTP request é logado. A assertion estilo-probe nunca teve chance.

O intent real (per a mensagem de log `PASS:` do spec: "sync does not
nuke session") é coberto por `assertSessionNotNuked()` na próxima
linha. Dropei o URL check nos 15 specs todos.

Mesmo fix para `composio_execute` / `/composio/execute`.

---

## Quirks de docker local

- O docker-compose tem named volumes per-platform para `node_modules`
  e `.pnpm-store` (o `node_modules` host bind-mounted iria
  atropelar Linux binaries com os de macOS).
- `e2e-bootstrap` (em `e2e/docker-entrypoint.sh`) instala Appium 3 +
  chromium driver no primeiro entry e cacheia no volume npm.
- Docker Desktop morre se o host tem < ~1 GB livre. Watch out para
  `ENOSPC` enquanto rodar suites longas — output files crescem rápido.
- `tee /tmp/local-shards.log` é o jeito recomendado de capturar o
  output do sharded run; o output file do bg-task é cleaned up
  agressivamente pelo harness.

---

## Prioridades sugeridas para a próxima sessêo

1. **Foundation Phase B onboarding + runtime-picker Welcome.**
   `resetApp(skipAuth)` está perto — pollea pelo Welcome heading,
   force-replaces hash para `#/`, dá 10s. Precisa adicionalmente
   pollear `fetchCoreAppSnapshot()` até `sessionToken` ter sumido antes de
   retornar. Provavelmente 1-2 horas de trabalho cuidadoso.

2. **Connector expired-auth `openConnectorModal`.** Adicione um
   `afterEach` que explicitamente fecha qualquer modal aberto (`Escape` +
   espera pelo backdrop sumir) em vez da abordagem fracassada
   "Escape-before-open". ~30 min.

3. **CEF session retry.** Adicione WDIO `specFileRetries: 1` para que uma
   session-loss no shard N+1 retente spec N+1 em um slot fresco
   em vez de cascatear o resto do shard. Isso deve recuperar
   talvez 5-8 das failures late-shard.

4. **Validar macOS + Windows full-suite.** Workflow já tem a
   estrutura de shard para ambos, mas eles nêo foram exercitados nesta
   sessêo (foco Linux). Re-dispatch com `-f run_macos=true
   -f run_windows=true -f full=true` e triage.

5. **Re-habilitar slack-flow uma vez que o fix de stability do CEF aterrisse.** É
   o único spec que o orchestrator deliberadamente pula hoje.

---

## File paths chave

- Workflow: `.github/workflows/e2e-reusable.yml`
- Orchestrator: `app/scripts/e2e-run-all-flows.sh`
- Local sharder: `app/scripts/e2e-run-shards.sh`
- Session runner: `app/scripts/e2e-run-session.sh`
- Build script: `app/scripts/e2e-build.sh`
- WDIO config: `app/test/wdio.conf.ts`
- Helper de loopback auth: `app/test/e2e/helpers/loopback-auth-helpers.ts`
- Loopback de produçêo (expõe `__startLoopbackOauthListener` para
  E2E): `app/src/utils/loopbackOauthListener.ts`
- Helper reset-app: `app/test/e2e/helpers/reset-app.ts`
- Helper Composio: `app/test/e2e/helpers/composio-helpers.ts`
- Docker setup: `e2e/docker-compose.yml`, `e2e/docker-entrypoint.sh`

---

## Cheatsheet de comandos úteis

```bash
# CI: dispatch de um full run Linux-only no fork (só run_macos / run_windows sêo inputs)
gh workflow run E2E --repo senamakel/openhuman \
  --ref ci/full-e2e-run-2026-05-23 \
  -f run_macos=false -f run_windows=false -f full=true

# CI: summary de shard
gh run view <run-id> --repo senamakel/openhuman | grep -E '^(✓|X|\*|-) '

# CI: per-shard pass/fail + lista de specs falhando
gh api repos/senamakel/arckhe-openhuman/actions/jobs/<job-id>/logs > /tmp/job.log
grep -c 'PASSED in linux' /tmp/job.log
grep -c 'FAILED in linux' /tmp/job.log
grep 'FAILED in linux' /tmp/job.log \
  | sed -E 's|.*specs/||;s|\.spec\.ts.*||' | sort -u

# Local: full sharded run
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash -lc "bash app/scripts/e2e-run-shards.sh" 2>&1 | tee /tmp/local-shards.log

# Local: single shard
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash -lc "bash app/scripts/e2e-run-shards.sh foundation"

# Local: single spec
docker compose -f e2e/docker-compose.yml run --rm e2e \
  bash -lc "bash app/scripts/e2e-run-session.sh test/e2e/specs/<spec>.spec.ts"
```
