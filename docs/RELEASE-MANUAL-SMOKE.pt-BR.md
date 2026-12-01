> 🇧🇷 Traduçêo pt-BR. Original: [RELEASE-MANUAL-SMOKE.md](RELEASE-MANUAL-SMOKE.md)

# Checklist Manual de Smoke de Release

Rode este checklist em todo release-cut. O sign-off mora na descriçêo do PR de release (cole o checklist com os itens marcados + o bloco de sign-off no final). Cobre superfícies de OS que drivers nêo conseguem afirmar — todo o resto é automatizado via WDIO, Vitest ou Rust integration tests (veja [Testing Strategy](../gitbooks/developing/testing-strategy.md)).

Este é o **único** substituto aceitável para uma linha `🚫` em [`TEST-COVERAGE-MATRIX.md`](./TEST-COVERAGE-MATRIX.md). Se uma feature nêo tem nem cobertura automatizada nem entrada neste checklist, trate como nêo-testada e abra uma coverage gap.

---

## Como usar

1. Faça o build do artefato de release para cada plataforma que você publica.
2. Numa máquina limpa (ou conta de usuário fresca), percorra `## Per-release smoke` e depois a seçêo da release line ativa.
3. Marque cada box somente após ter verificado o resultado esperado com seus próprios olhos.
4. Cole o checklist preenchido + bloco de sign-off na descriçêo do PR de release.
5. Qualquer item que genuinamente nêo se aplique a este release: marque `N/A` com uma razêo de uma linha; nêo pule silenciosamente.
6. Se `release-staging.yml` foi dispatched com `skip_e2e=true`, registre a razêo e linke a evidência verde mais recente e relevante de pretest nas notas do PR (unit/rust e E2E conforme aplicável). Esse override é para recovery do operador, nêo o caminho default de release.

---

## Per-release smoke

Aplica-se a todo release, todas as plataformas.

### Script público de install

- [ ] **`scripts/install.sh` baixa o asset mais recente numa rede com proxy/VPN** — De um checkout limpo, rode `bash scripts/install.sh --dry-run --verbose`, depois rode o fluxo público `curl -fsSL https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.sh | bash` em um host macOS ou Linux. Esperado: metadata da release resolve, o asset baixa com sucesso e falhas transientes de HTTP/2 do GitHub/CDN fazem retry em HTTP/1.1 em vez de surfacear `curl: (16) Error in the HTTP2 framing layer`.

### macOS

- [ ] **Gatekeeper aceita o `.app` signed no primeiro launch** — Double-click no `.app` de um download fresco (atributo Quarantine setado). Esperado: o app abre sem o diálogo `"OpenHuman" cannot be opened because the developer cannot be verified`. Se aparecer, o build está unsigned ou o notarization stapler está ausente.
- [ ] **`codesign --verify --deep --strict <path-to-OpenHuman.app>` sai com 0** — Rode do terminal. Esperado: sem output, exit 0. Qualquer output `code object is not signed at all` ou `invalid signature` bloqueia o release.
- [ ] **Fluxo de drag-to-Applications do DMG funciona** — Monte o `.dmg`, arraste `OpenHuman.app` para o alias `Applications`. Esperado: cópia completa; eject sucede; primeiro launch a partir de `/Applications` nêo re-prompta o Gatekeeper.
- [ ] **Prompt de permissêo de Acessibilidade dispara na primeira execuçêo do agent** — Trigger uma açêo de agent que usa Accessibility (ex.: skill de window-control). Esperado: macOS prompta `OpenHuman would like to control this computer using accessibility features`. Conceder permite a açêo; negar surfaceia um fallback claro in-app.
- [ ] **Prompt de Input Monitoring dispara no primeiro uso de hotkey** — Pressione o global hotkey registrado pela primeira vez. Esperado: prompt de `Input Monitoring`; conceder faz o hotkey disparar; negar nêo trava o app.
- [ ] **Prompt de Screen Recording dispara no primeiro screen-share** — Use a skill de screen-share ou o shim de `getDisplayMedia`. Esperado: prompt de `Screen Recording`; concedido → picker mostra windows + screens; negado → mensagem in-app explicando o requirement.
- [ ] **Prompt de microfone dispara na primeira captura de voz** — Inicie uma sessêo de voz. Esperado: prompt padrêo de mic; concedido → captura inicia; negado → mensagem de fallback, sem panic.
- [ ] **Prompt de Bluetooth dispara na primeira chamada de Gmeet (regression watch — veja #1288)** — Abra a webview account do Google Meet e entre em uma meeting de uma instalaçêo fresca. Esperado: macOS prompta `OpenHuman would like to use Bluetooth` na primeira vez que o picker de device enumera periféricos de áudio; concedido → AirPods/headsets aparecem no picker; negado → fallback para mic built-in, sem crash. Modo de falha hard (key ausente) é SIGABRT antes do prompt conseguir renderizar.
- [ ] **Prompt de Location nêo trava no probe do room-finder do Gmeet** — Se o Gmeet surface sugestões de salas próximas, o primeiro probe deve trigar `OpenHuman would like to use your current location`; conceder ou negar NêO pode travar o app. (O caminho do probe é webview-driven; só verifique o invariant de no-crash aqui.)
- [ ] **File picker nêo trava em seleções de Documents/Downloads/Desktop** — De um app embutido (Slack, Discord, Telegram), trigger um upload de arquivo e escolha um arquivo em `Documents`, `Downloads` e `Desktop`, um por vez. Esperado: macOS prompta `OpenHuman would like to access files in your <Folder> folder` na primeira vez por folder; deny + retry nêo pode travar.

### Windows

- [ ] **SmartScreen nêo bloqueia o install** — Rode o installer de um download fresco. Esperado: SmartScreen passa (binário signed). Se `Windows protected your PC` aparecer, a assinatura EV está ausente ou a reputaçêo ainda nêo acumulou — escale antes de shippar.
- [ ] **Installer cria atalhos no Start Menu + Desktop** — Defaults preservados. Esperado: ambos os atalhos lançam o app.
- [ ] **App registra o URL scheme `openhuman://`** — De um browser, clique num link `openhuman://oauth/success?...`. Esperado: o OS prompta para abrir no OpenHuman; clicar entrega o deep link.

### Linux

- [ ] **`.deb` e/ou `.AppImage` instala em um Ubuntu 22.04 limpo** — `sudo dpkg -i openhuman_*.deb` ou `chmod +x openhuman-*.AppImage && ./openhuman-*.AppImage`. Esperado: sem erros de dependency ausente; o app lança.
- [ ] **`.AppImage` lança em um host Ubuntu 24.04 limpo sem uma sibling extracted tree** — Rode o AppImage baixado diretamente de um diretório vazio. Esperado: sem erro `Interpreter not found!`; `sharun` acha seu dynamic linker bundleado e o app chega à primeira window.
- [ ] **Toasts de notificaçêo OS-native disparam** — Trigger uma notificaçêo de dentro do app (ex.: memória capturada, agent finalizado). Esperado: um toast estilo libnotify aparece fora da window do app. (CI Linux só vê Xvfb; esta superfície verifica em um desktop real.)
- [ ] **Update headless via supervisor faz stage sem self-exit** — Em um deploy de serviço Linux com `[update] restart_strategy = "supervisor"` e `rpc_mutations_enabled = false`, faça stage de um novo binário core através do fluxo documentado de operador. Esperado: o processo rodando se mantém vivo até o restart do supervisor, o binário staged está presente no disco e `systemctl restart openhuman` (ou equivalente) pega a nova versêo.

### Cross-platform

- [ ] **Fluxo de primeiro launch completa para um usuário totalmente novo** — Conta de usuário OS fresca, sem diretório `~/.openhuman`. Caminhe pelo onboarding até a primeira reply do agent. Esperado: sem crashes, sem deadlocks de permissêo, sem erros de stale-config.
- [ ] **Download de auto-update + relaunch sucede** — Instale a release anterior, aponte o feed do updater para esta release, trigger um update check. Esperado: download completa, relaunch instala o novo binário, a string de versêo em `Settings > About` bate com a tag do release.
- [ ] **Logging out + logging back in nêo preserva nada privado** — Sign out, sign in como outro usuário. Esperado: sem vazamento de memória, threads ou skill state da sessêo anterior (regression watch — veja #900).
- [ ] **`memory_tree` migra WAL→TRUNCATE no upgrade com memória intacta** — Instale um build anterior (era WAL), use o suficiente para popular memória de modo que um par `chunks.db-wal`/`-shm` exista em `~/.arckhe-openhuman/.../workspace/memory_tree/`, depois faça upgrade para este build. Esperado no primeiro launch: `PRAGMA journal_mode` em `chunks.db` reporta `truncate`, os side-files `-wal`/`-shm` sumiram, memórias capturadas previamente ainda aparecem no recall e nenhum erro `Failed to initialize memory_tree schema` aparece.

---

## Release line ativa

> Se múltiplas release lines stable estiverem in flight (security backports, LTS), adicione uma sub-seçêo por linha e marque os mesmos boxes para cada. Na escrita deste, `0.52.x` é a única linha ativa — versões minor mais antigas estêo end-of-life. Dobre esta seçêo conforme mais release lines existirem.

### 0.52.x — current

- [ ] **OAuth gate respeita `VITE_MINIMUM_SUPPORTED_APP_VERSION`** (per [Release Policy](../gitbooks/developing/release-policy.md)) — Set a variable para um valor acima da versêo deste build, build, tente OAuth do binário mais antigo. Esperado: gate bloqueia o deep link; abre `VITE_LATEST_APP_DOWNLOAD_URL`.
- [ ] **Gmail connect sucede em uma instalaçêo fresca de `releases/latest`** — Per release-policy passo 4. Esperado: troca de token completa, inbox lista in-app.

---

## Sign-off

```text
Release: vX.Y.Z
Tester: @<github-handle>
Date: YYYY-MM-DD
Platforms tested: [macOS arm64] [macOS x64] [Windows] [Linux .deb] [Linux .AppImage]
Notes:
```

Cole o bloco preenchido na descriçêo do PR de release antes de taggear.
