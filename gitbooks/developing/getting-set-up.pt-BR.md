> 🇧🇷 Traduçêo pt-BR. Original: [getting-set-up.md](getting-set-up.md)

---
description: Como buildar OpenHuman a partir do source — toolchain, Tauri CLI vendado e builds desktop locais.
icon: wrench
---

# Building & Installing OpenHuman

Este guia cobre o full desktop/source install path e installers de release.

Se você só precisa da crate Rust da raiz do repo numa máquina fresh, use [Building the Rust Core](building-rust-core.md). Essa página documenta a toolchain Rust pinada, prerequisites de pacote OS e os comandos `cargo` exatos para `openhuman-core`.

Este guia cobre dois paths:

1. Buildar e compilar OpenHuman do source
2. Instalar os binários de release stable mais recentes

## Prerequisites

- `git`
- Node.js 24 ou mais novo (veja `app/package.json`)
- `pnpm@10.10.0` (veja o campo `packageManager` do `package.json` raiz)
- Rust 1.93.0 via `rustup` com `rustfmt` e `clippy` (veja `rust-toolchain.toml`)
- CMake, exigido por dependências Rust nativas
- Submodules git sob `app/src-tauri/vendor/`, exigidos pelo Tauri CLI CEF-aware vendado
- Tools de build desktop da plataforma: Xcode Command Line Tools no macOS, ou o set de pacote Tauri GTK/WebKit/AppIndicator no Linux

Quick start macOS Homebrew:

```bash
brew install node@24 pnpm rustup-init cmake
rustup toolchain install 1.93.0 --profile minimal
rustup component add rustfmt clippy --toolchain 1.93.0
```

Quick start Arch Linux:

```bash
sudo pacman -S --needed nodejs npm rustup cmake base-devel clang openssl \
  alsa-lib xdotool libxtst libxi libevdev gtk3 webkit2gtk-4.1 \
  libayatana-appindicator librsvg patchelf nss nspr at-spi2-core \
  libcups libdrm libxkbcommon libxcomposite libxdamage libxfixes \
  libxrandr mesa pango cairo libxshmfence
npm install -g pnpm@10.10.0
rustup toolchain install 1.93.0 --profile minimal
rustup component add rustfmt clippy --toolchain 1.93.0
```

## Build a partir do source (compile local)

Rode da raiz do repositório:

```bash
# 1) Clone e entre no repo
git clone https://github.com/tinyhumansai/openhuman.git
cd openhuman

# 2) Fetch sources Tauri/CEF vendados
git submodule update --init --recursive

# 3) Instale deps JS (workspace)
pnpm install

# 4) Build dos artefatos do app desktop
pnpm build
```

Para desenvolvimento local em vez de build production:

```bash
# Desenvolvimento UI web-only
pnpm dev

# Desenvolvimento do app desktop com o Tauri/CEF CLI vendado: rode da raiz do workspace
pnpm --filter openhuman-app dev:app
```

## Instalar release stable mais recente (macOS/Linux x64)

Comando de install primário:

```bash
curl -fsSL https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.sh | bash
```

Comportamento do installer:

- Resolve release stable mais recente do OpenHuman para sua plataforma
- Valida digest de artifact quando disponível
- Instala localmente (sem sudo por default)
- macOS: instala `OpenHuman.app` em `~/Applications`
- Linux x64: instala AppImage como `~/.local/bin/openhuman` e escreve uma desktop entry

### Recipe de pacote Arch Linux

O repositório inclui uma recipe AUR `openhuman-bin` em
[`packages/arch/openhuman-bin`](../../packages/arch/openhuman-bin/). Usa o
AppImage oficial x86_64 como source do binário, extrai a árvore de application bundled
durante `makepkg`, instala uma desktop entry e expõe `/usr/bin/openhuman`.

Até o pacote ser publicado no AUR, build-o local no Arch:

```bash
cd packages/arch/openhuman-bin
makepkg --syncdeps --install
```

Depois da publicaçêo, usuários Arch podem instalar com:

```bash
yay -S openhuman-bin
```

Flags úteis:

```bash
# Preview ações sem escrever arquivos
curl -fsSL https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.sh | bash -s -- --dry-run
```

## Windows (stable mais recente)

Use PowerShell:

```powershell
irm https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.ps1 | iex
```

Comportamento do installer Windows:

- Resolve release stable mais recente
- Baixa MSI/EXE para x64
- Verifica digest quando disponível
- Roda install per-user onde suportado pelo pacote installer

## Build ARM Linux (aarch64)

O build ARM Linux exige handling especial por causa de dependências CEF e GTK.

### Prerequisites

```bash
# Instale xvfb para builds/testing headless
sudo apt install xvfb
```

### Build

```bash
cd app
pnpm tauri build --target aarch64-unknown-linux-gnu
```

### Rodando o binário ARM

O binário exige o CEF library path estar set:

### Opçêo 1 — Invocaçêo direta

```bash
REL_DIR=app/src-tauri/target/aarch64-unknown-linux-gnu/release
CEF_DIR=$(ls -d "$REL_DIR"/build/cef-dll-sys-*/out/cef_linux_aarch64 2>/dev/null | head -n1)
export LD_LIBRARY_PATH="$CEF_DIR:$REL_DIR/deps:$REL_DIR${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
"$REL_DIR/OpenHuman" --no-sandbox
```

### Opçêo 2 — Wrapper script (recomendado)

Salve em `~/bin/openhuman` e torne executável (`chmod +x ~/bin/openhuman`):

```bash
#!/bin/bash
REL_DIR=/path/to/app/src-tauri/target/aarch64-unknown-linux-gnu/release
CEF_DIR=$(ls -d "$REL_DIR"/build/cef-dll-sys-*/out/cef_linux_aarch64 2>/dev/null | head -n1)
export LD_LIBRARY_PATH="$CEF_DIR:$REL_DIR/deps:$REL_DIR${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec "$REL_DIR/OpenHuman" --no-sandbox "$@"
```

### Install de pacote DEB

```bash
DEB_FILE=$(ls app/src-tauri/target/aarch64-unknown-linux-gnu/release/bundle/deb/OpenHuman_*_arm64.deb | head -n1)
sudo dpkg -i "$DEB_FILE"
```

### Fix de inicializaçêo GTK

O build ARM exige que GTK seja inicializado antes de Tauri criar o system tray. Isto é handled em `vendor/tauri-cef/crates/tauri-runtime-cef/src/lib.rs`:

```rust
// Após inicializaçêo CEF, adicione:
#[cfg(target_os = "linux")]
{
    gtk::init().ok();
}
```

Se o tray falhar em inicializar com "GTK has not been initialized", rebuild depois de garantir que este fix está no lugar.

Links de download manual (todas as plataformas):

- Website: https://tinyhuman.ai/openhuman
- Latest release: https://github.com/tinyhumansai/arckhe-openhuman/releases/latest

## Troubleshooting

### macOS: `pnpm dev:app` sai com "CEF cache is held by another OpenHuman instance"

**Sintoma**

`pnpm dev:app` (ou qualquer debug build do Tauri shell) sai antes da janela aparecer com mensagem como:

```
[openhuman] CEF cache at /Users/<you>/Library/Caches/com.openhuman.app/cef is held by another OpenHuman instance (host <hostname>, pid 12345).
Quit the running instance and try again.
Workaround:
  pkill -f "OpenHuman.app/Contents"
  pkill -f "openhuman-core"
```

**Causa**

CEF (Chromium Embedded Framework) segura um lock exclusivo no seu user-data directory via um symlink `SingletonLock` sob `~/Library/Caches/com.openhuman.app/cef`. Tanto o `.app` bundle instalado quanto o binário dev usam o mesmo identifier (`com.openhuman.app`), entêo nêo podem rodar lado a lado. Sem o preflight, `cef::initialize` retorna failure e o `tauri-runtime-cef` vendado panica com Rust backtrace e mensagem sem açêo (esta foi issue #864 antes do preflight aterrissar).

**Fix**

Quit a outra instância OpenHuman e re-rode. Path mais rápido:

```bash
pkill -f "OpenHuman.app/Contents"
pkill -f "openhuman-core"
pnpm dev:app
```

Se o lock é deixado por um processo crashed (PID nêo mais vivo), o preflight remove o `SingletonLock` stale automaticamente e o startup de dev prossegue, sem cleanup manual.

**Limitaçêo conhecida**

Builds dev e release ainda compartilham `com.openhuman.app` como o identifier de cache. Isolar dev para um cache separado `com.openhuman.app.dev` exige mudanças no `tauri-runtime-cef` vendado (cache path é construído dentro do runtime do bundle identifier, nêo exposto ao openhuman shell). Rastreado como follow-up para #864.

### Processo `openhuman` RPC stale na porta do core

**Sintoma**

Um Tauri build anterior ou harness `openhuman-core run` deixou um processo escutando em `OPENHUMAN_CORE_PORT` (default `7788`). Até a issue #1130 o novo Tauri build atacharia silenciosamente naquele listener, levando a version drift e 401s quando o `OPENHUMAN_CORE_TOKEN` do novo build nêo casava.

**Comportamento atual (issue #1130)**

`core_process::ensure_running` agora prova a porta no startup:

- Se `GET /` identifica o listener como um OpenHuman core (JSON body com `"name": "openhuman"`), é tratado como um processo stale de um run anterior e proativamente terminado (`SIGTERM`, depois `SIGKILL` após 750ms em Unix; `taskkill /F /T /PID` no Windows). O Tauri host entêo spawna seu próprio embedded core fresh.
- Se o listener é outra coisa (ou nêo fala HTTP), startup falha barulhento com o conflito surfaceado no log em vez de atachar silenciosamente.
- Set `OPENHUMAN_CORE_REUSE_EXISTING=1` para optar de volta no comportamento legacy attach-to-anything, útil ao rodar `openhuman-core run` como harness manual de debugging.

**Cleanup manual (ainda funciona)**

```bash
pkill -f "OpenHuman.app/Contents"
pkill -f "openhuman-core"
```
