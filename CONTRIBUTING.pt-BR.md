# Contribuindo com o OpenHuman

> 🇧🇷 Traduçêo pt-BR. Original em inglês: [CONTRIBUTING.md](CONTRIBUTING.md)

Obrigado pelo seu interesse em contribuir com o OpenHuman. Este guia é o caminho rápido para rodar um checkout novinho localmente, validar mudanças e abrir um pull request sem precisar montar notas de setup espalhadas por vários arquivos.

> **Novo em open source ou em programaçêo?** Comece por [`CONTRIBUTING-BEGINNERS.md`](CONTRIBUTING-BEGINNERS.md) — ele te guia em cada passo, desde instalar ferramentas até abrir seu primeiro PR.

Para referências mais profundas de arquitetura e subsistemas, use o GitBook em [`gitbooks/developing/`](gitbooks/developing/). Para regras de implementaçêo específicas do repositório e de coding-agent, veja [`AGENTS.md`](AGENTS.md) e [`CLAUDE.md`](CLAUDE.md).

## Índice

- [Código de Conduta](#código-de-conduta)
- [Começando](#começando)
- [Setup de Desenvolvimento](#setup-de-desenvolvimento)
- [Layout do Projeto](#layout-do-projeto)
- [Fluxo Git](#fluxo-git)
- [Fazendo Mudanças](#fazendo-mudanças)
- [Submetendo Mudanças](#submetendo-mudanças)
- [Convenções do Projeto](#convenções-do-projeto)

## Código de Conduta

Este projeto adere ao [Código de Conduta do Contributor Covenant](CODE_OF_CONDUCT.md). Ao participar, espera-se que você sustente esse código.

## Começando

- Leia o [README](README.md) para contexto do produto.
- Use [`gitbooks/developing/architecture.md`](gitbooks/developing/architecture.md) para a arquitetura atual do sistema.
- Cheque [issues abertas](https://github.com/tinyhumansai/arckhe-openhuman/issues) e discussões antes de começar o trabalho.
- Para questões de segurança, siga [SECURITY.md](SECURITY.md) e nêo abra issues públicas.

## Setup de Desenvolvimento

### 1. Pré-requisitos

| Requisito | Versêo / fonte da verdade | Notas |
| --- | --- | --- |
| Git | Estável atual | Necessário para clonar e atualizar submódulos vendorizados. |
| Node.js | `>=24.0.0` de [`app/package.json`](app/package.json) | Instale o release Node 24 atual ou mais novo. |
| pnpm | `pnpm@10.10.0` de [`package.json`](package.json) | O repositório força pnpm via o campo raiz `packageManager`. |
| Rust | `1.93.0` de [`rust-toolchain.toml`](rust-toolchain.toml) | Instale com `rustup`; `rustfmt` e `clippy` sêo componentes obrigatórios. |
| CMake | Estável atual | Exigido por dependências nativas Rust como os bindings do Whisper. |
| Ninja | Estável atual | Necessário no macOS para compilar o helper CEF do bundle. CMake delega a compilaçêo ao Ninja; sem ele, o build script do `cef-dll-sys` aborta. |
| ripgrep (`rg`) | Estável atual | Usado pelo step pre-push `lint:commands-tokens` (escaneia `app/src/components/commands/`). Sem ele, `git push` falha o hook com `rg: command not found`. |
| Sources vendorizadas do Tauri | Submódulos Git em `app/src-tauri/vendor/` | Necessárias para o Tauri CLI ciente de CEF e patches do plugin de notification. |
| Ferramentas macOS | Xcode Command Line Tools | Necessárias para builds desktop locais no macOS. |
| Pacotes desktop Linux | Build deps de sistema GTK/WebKit/AppIndicator | Instale o conjunto de pacotes que o Tauri exige para sua distro antes de tentar builds desktop. |

#### Setup específico para Windows

Windows requer várias ferramentas adicionais nêo necessárias no macOS ou Linux. Instale-as na ordem abaixo, reiniciando seu terminal após cada passo para que mudanças no PATH tenham efeito.

**1. Visual Studio C++ Build Tools**

O `cargo` do Rust precisa de um linker no Windows. O jeito mais fácil de obter um é durante o `rustup-init`: selecione a opçêo **1** (instalaçêo Default) quando perguntado, que inclui MSVC v143 e o Windows 11 SDK. Este é o instalador completo do Visual Studio, nêo o editor leve VS Code — fica apenas em `C:` e consome ~5,4 GB.

**2. LLVM / Clang**

O `whisper-rs-sys` depende de `libclang`. Baixe o release Windows x86_64 em [github.com/llvm/llvm-project/releases](https://github.com/llvm/llvm-project/releases) (~822 MB). Durante a instalaçêo, marque **"Add LLVM to system PATH for all users"**. Se aparecer aviso "PATH too long", pule o passo do PATH e defina a variável de ambiente manualmente:

```
LIBCLANG_PATH=C:\Program Files\LLVM\bin
```

**3. CMake**

`whisper.cpp` exige CMake. Instale via winget:

```bash
winget install Kitware.CMake
```

**4. Node.js e pnpm**

Instale Node.js 24+ e pnpm@10.10.0 normalmente.

**Ordem de instalaçêo recomendada**

1. VS Build Tools → reiniciar terminal
2. Rust (`rustup`) → reiniciar terminal
3. LLVM → reiniciar terminal
4. CMake → reiniciar terminal
5. Node.js + pnpm

**Checagem rápida de dependências**

```powershell
# Verifique que todas as ferramentas necessárias estêo acessíveis
rustc --version
cargo --version
clang --version
cmake --version
node --version
pnpm --version

# Verifique que libclang está acessível (necessário pelo whisper-rs-sys)
$env:LIBCLANG_PATH = "C:\Program Files\LLVM\bin"
clang -v
```

#### Notas de plataforma

- **Desenvolvimento somente-web** precisa de Node, pnpm e da toolchain Rust presente no repositório. Você pode normalmente ignorar pacotes de sistema só para desktop.
- **Desenvolvimento desktop** precisa do setup vendorizado Tauri/CEF. O entrypoint preferido é `pnpm --filter openhuman-app dev:app`, que garante que o Tauri CLI vendorizado esteja instalado e configura `CEF_PATH`.
- **Builds desktop Linux** exigem pacotes de sistema extras além de Node/Rust. Siga a lista de dependências Tauri específica da distro antes de rodar comandos desktop, e entêo use os scripts OpenHuman abaixo. Para troubleshooting de plataforma mais profundo, veja [`gitbooks/developing/getting-set-up.md`](gitbooks/developing/getting-set-up.md).
- **Windows 10 WSL + forwarding X11 clássico** nêo é suportado para o app desktop. A stack Tauri/CEF pode travar, renderizar janelas em branco ou crashear antes de logs úteis. Use desenvolvimento Windows nativo, ou Windows 11 WSLg se precisa de um workflow GUI Linux. O OpenHuman loga um aviso de startup quando detecta WSL com `DISPLAY` definido mas sem markers `WAYLAND_DISPLAY`/WSLg.
- **Builds desktop Windows** exigem adicionalmente Visual Studio C++ Build Tools (MSVC v143), LLVM/Clang e CMake. Veja [Setup específico para Windows](#setup-específico-para-windows) para a lista completa e ordem de instalaçêo.
- **Builds desktop macOS** exigem um certificado de codesign de uma vez só. Após clonar, rode `bash scripts/setup-dev-codesign.sh` uma vez para criar o certificado autoassinado local "OpenHuman Dev Signer" que o Tauri usa ao bundle de builds de dev. Sem ele, `pnpm --filter openhuman-app dev:app` falha no passo de bundle/assinatura com `OpenHuman Dev Signer: no identity found`.
- **Desenvolvimento de skills** acontece no repositório separado [`tinyhumansai/openhuman-skills`](https://github.com/tinyhumansai/openhuman-skills). Este repositório consome bundles de skills compilados do GitHub ou de um caminho de override local; nêo traz o source das skills como submódulo.

Exemplo de bootstrap macOS com Homebrew:

```bash
brew install node@24 pnpm rustup-init cmake ninja ripgrep
rustup toolchain install 1.93.0 --profile minimal
rustup component add rustfmt clippy --toolchain 1.93.0
# CEF compila um binário universal, entêo o target x86_64 é exigido até em Apple Silicon
rustup target add x86_64-apple-darwin
```

### 2. Clone e instale

Faça fork do repositório upstream no GitHub primeiro se você planeja submeter mudanças, entêo clone seu fork:

```bash
git clone git@github.com:SEU_USERNAME/openhuman.git
cd openhuman
git remote add upstream git@github.com:tinyhumansai/openhuman.git
git submodule update --init --recursive
pnpm install
```

Por que os submódulos importam aqui:

- `app/src-tauri/vendor/tauri-cef`
- `app/src-tauri/vendor/tauri-plugin-notification`

Essas árvores vendorizadas sêo parte da toolchain desktop atual. Se estiverem faltando, builds desktop e setup do Tauri CLI vêo falhar.

### 3. Configure para desenvolvimento

O OpenHuman usa dois templates de ambiente:

- Raiz [`https://linnoff88-dev.github.io/arckhe-openhuman/`](https://linnoff88-dev.github.io/arckhe-openhuman/): core Rust, shell Tauri, configurações compartilhadas de runtime.
- [`app/https://linnoff88-dev.github.io/arckhe-openhuman/`](app/https://linnoff88-dev.github.io/arckhe-openhuman/): variáveis `VITE_*` de frontend para o app web.

Copie para arquivos local-only antes de editar:

```bash
cp https://linnoff88-dev.github.io/arckhe-openhuman/ .env
cp app/https://linnoff88-dev.github.io/arckhe-openhuman/ app/.env.local
```

Orientaçêo mínima de configuraçêo:

- **Trabalho de UI / frontend web**: os defaults em `app/.env.local` costumam ser suficientes para startup local. Defina `VITE_BACKEND_URL` apenas se precisar de um backend nêo-produçêo em modo web.
- **Trabalho desktop**: deixe `OPENHUMAN_CORE_TOKEN` em branco para desenvolvimento local em modo filho a menos que você esteja intencionalmente ligando um core externo. O shell gerencia o fluxo de token do core embarcado.
- **Trabalho RPC do core / core standalone**: `OPENHUMAN_CORE_PORT=7788` e `OPENHUMAN_CORE_RPC_URL=http://127.0.0.1:7788/rpc` já estêo documentados no template raiz e sêo os defaults locais normais.
- **Desenvolvimento de skills**: use `SKILLS_REGISTRY_URL` ou `SKILLS_LOCAL_DIR` do template raiz ao apontar o app para um checkout local de skills compiladas.

Nunca faça commit de `.env`, `app/.env.local`, tokens ou outros segredos.

### 4. Comandos de bootstrap

Estes comandos cobrem os workflows locais mais comuns a partir da raiz do repositório:

```bash
# Instalar dependências do workspace
pnpm install

# Desenvolvimento somente web (Vite dev server)
pnpm dev

# Caminho preferido de desenvolvimento desktop (configura Tauri CLI vendorizado + env CEF)
pnpm --filter openhuman-app dev:app

# Entrypoint Tauri mais baixo nível
pnpm tauri dev

# Core Rust standalone
cargo run --manifest-path Cargo.toml --bin openhuman-core
```

Qual modo escolher:

- `pnpm dev`: iteraçêo só de frontend no browser.
- `pnpm --filter openhuman-app dev:app`: fluxo completo do app desktop com Tauri + CEF.
- `cargo run --bin openhuman-core`: trabalho de core/RPC quando você quer o servidor Rust sem o shell desktop.

### 5. Verifique seu setup

Se o setup estiver correto, todos estes comandos devem ter sucesso:

```bash
pnpm typecheck
pnpm lint
pnpm format:check
cargo check --manifest-path Cargo.toml
cargo check --manifest-path app/src-tauri/Cargo.toml
```

Se você só mudou docs em um workflow local normal, `pnpm format:check` é normalmente a única validaçêo necessária. PRs de autoria de IA ou agentes remotos ainda devem seguir [`docs/agent-workflows/codex-pr-checklist.md`](docs/agent-workflows/codex-pr-checklist.md) e reportar quaisquer comandos bloqueados com o comando exato e o erro.

### 6. Rode testes e checks

| Objetivo | Comando | Notas |
| --- | --- | --- |
| Typecheck frontend | `pnpm typecheck` | Roda o check de compile TypeScript do workspace app. |
| Lint frontend | `pnpm lint` | ESLint sobre `app/`. |
| Formataçêo | `pnpm format:check` | Roda Prettier mais checks de format Rust. |
| Testes unitários frontend | `pnpm test` ou `pnpm test:coverage` | Vitest em `app/`. |
| Testes Rust | `pnpm test:rust` | Usa o wrapper de mock backend compartilhado. |
| E2E desktop | `pnpm test:e2e` | Builda o app e roda as suites de fluxo desktop. |
| Debug runs Vitest pontuais | `pnpm debug unit ...` | Preferido para logs limitados durante iteraçêo. |
| Debug runs Rust pontuais | `pnpm debug rust ...` | Wrapper preferido para testes Rust focados. |

Contexto de merge-gate:

- PRs precisam atender aos checks aplicados pelo CI e manter cobertura de linhas mudadas em 80% ou acima.
- Para mudanças de código, rode os menores checks locais relevantes antes de fazer push.
- Para PRs de autoria de IA ou agentes remotos, siga também [`docs/agent-workflows/codex-pr-checklist.md`](docs/agent-workflows/codex-pr-checklist.md).

### 7. Dados locais e estado visível ao usuário

Caminhos locais úteis durante desenvolvimento:

- `~/.arckhe-openhuman/`: workspace padrêo para o core Rust e dados de app locais.
- `~/.openhuman-staging/`: workspace de staging quando `OPENHUMAN_APP_ENV=staging`.
- `app/.env.local`: overrides `VITE_*` voltados ao browser.
- `.env`: overrides do core Rust, shell Tauri e runtime compartilhado.

A maior parte da configuraçêo e fluxos de estado visíveis ao contribuidor estêo documentados em:

- [`gitbooks/developing/getting-set-up.md`](gitbooks/developing/getting-set-up.md)
- [`gitbooks/developing/architecture/frontend.md`](gitbooks/developing/architecture/frontend.md)
- [`gitbooks/developing/architecture/tauri-shell.md`](gitbooks/developing/architecture/tauri-shell.md)

## Layout do Projeto

```text
arckhe-openhuman/
├── app/                    # App React, shell Tauri, testes Vitest
│   ├── src/
│   ├── src-tauri/
│   └── test/
├── src/                    # Crate Rust do core e binário openhuman-core
├── docs/                   # Docs internos e de workflow
├── gitbooks/developing/    # Guias de arquitetura e setup voltados ao contribuidor
├── scripts/                # Scripts de dev, teste, debug e automaçêo
├── AGENTS.md               # Regras de repo para coding-agent
└── CLAUDE.md               # Orientaçêo adicional para contribuidor e workflow
```

Versêo curta:

- `app/` é a UI e o shell desktop.
- A raiz `src/` é o core Rust e a superfície JSON-RPC.
- `gitbooks/developing/` é o lugar canônico para docs mais profundos de subsistema.

## Fluxo Git

- Faça fork de [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman) e empurre branches para o seu fork.
- Pull requests miram a branch `main` do upstream.
- Nêo empurre direto para o upstream a menos que esteja explicitamente autorizado.

### Nomeaçêo de branches

Use um nome de branch curto e descritivo, por exemplo:

- `fix/socket-reconnect`
- `feat/settings-shortcuts`
- `docs/contributing-setup`

### Começando uma branch

```bash
git fetch upstream
git checkout main
git pull --ff-only upstream main
git checkout -b docs/sua-mudanca
```

## Fazendo Mudanças

1. Comece a partir de `main` e crie uma branch focada.
2. Mantenha o diff pequeno e escopado à issue que está resolvendo.
3. Rode os menores checks locais relevantes antes de empurrar.
4. Atualize docs com o código sempre que comportamento, comandos ou workflow de contribuidor mudarem.

### Checklist de sanidade do workflow

- Verifique que o comando que você está documentando existe no repositório atual.
- Prefira arquivos source-of-truth como `package.json`, `app/package.json`, `Cargo.toml`, `rust-toolchain.toml` e os templates de env em vez de docs em prosa mais antigos.
- Linke para capítulos do GitBook para arquitetura mais profunda em vez de duplicar grandes explicações internas.

## Submetendo Mudanças

1. Empurre sua branch para o seu fork.
2. Abra um pull request contra `tinyhumansai/openhuman:main`.
3. Preencha [`https://linnoff88-dev.github.io/arckhe-openhuman/`](https://linnoff88-dev.github.io/arckhe-openhuman/) completamente.
4. Linke a issue usando uma palavra-chave de closing como `Closes #1441`.
5. Sinalize quaisquer comandos de validaçêo bloqueados com o comando exato e o erro.

Se você está contribuindo por um coding agent ou ambiente remoto, inclua os metadados exigidos pelo template de PR e pelo Codex PR checklist.

### Recompensas para contribuidores

Maintainers podem recompensar contribuidores elegíveis pelo workflow automatizado em
[`docs/CONTRIBUTOR-REWARDS.md`](docs/CONTRIBUTOR-REWARDS.md). Primeiros pull requests
mergeados sêo tratados automaticamente, e maintainers podem aplicar a label `reward user`
para iniciar manualmente o mesmo fluxo de convite para Discord e merch.

## Convenções do Projeto

- Use Redux e os padrões de estado existentes do app em vez de adicionar novo armazenamento ad hoc no browser.
- Trate a lógica do core Rust como fonte da verdade; evite reimplementar regras de negócio no shell Tauri.
- Use o controller registry e a estrutura de módulos por domínio descrita em [`AGENTS.md`](AGENTS.md) para nova funcionalidade Rust.
- Mantenha logs grep-friendly e evite logar segredos, tokens ou PII completa.
- Siga a saída de ESLint, Prettier e formataçêo Rust como autoritativa.

Obrigado por contribuir com o OpenHuman.
