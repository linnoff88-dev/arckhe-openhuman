> 🇧🇷 Traduçêo pt-BR. Original: [building-rust-core.md](building-rust-core.md)

---
description: Build do Rust core do zero em máquina fresh.
icon: terminal
---

# Building the Rust Core

Esta página é a referência voltada a contribuidor para compilar o Rust core em máquina fresh.

Cobre **apenas a crate da raiz do repo**:

- Cargo package: `openhuman`
- Binário: `openhuman-core`
- Library: `openhuman_core`

Se você quer o app desktop completo (`pnpm dev`, Tauri, CEF, tooling de frontend), use [Getting Set Up](getting-set-up.md). Esse path tem requisitos extras de JavaScript, submodule e desktop-runtime que **nêo** sêo necessários para um workflow `cargo` core-only.

## 1. Instale a toolchain Rust pinada

O repositório pina Rust em [`rust-toolchain.toml`](../../rust-toolchain.toml):

- Channel: `1.93.0`
- Components: `rustfmt`, `clippy`

Install recomendado:

```bash
rustup toolchain install 1.93.0 --component rustfmt --component clippy
rustup default 1.93.0
```

Você também pode deixar `cargo` auto-instalar de `rust-toolchain.toml` depois que o próprio `rustup` está instalado.

## 2. Clone o repo

Trabalho core-only:

```bash
git clone https://github.com/tinyhumansai/openhuman.git
cd openhuman
```

Isso basta para a crate root.

Trabalho desktop/Tauri é diferente:

- Submodules `app/src-tauri/vendor/` só sêo necessários ao buildar o desktop shell ou tooling Tauri CEF-aware.
- Para esse fluxo, siga [Getting Set Up](getting-set-up.md) e rode `git submodule update --init --recursive`.

## 3. Comandos de build

Da raiz do repositório:

```bash
# Check rápido de dependência + tipo
cargo check --manifest-path Cargo.toml

# Build debug do CLI / RPC binary
cargo build --manifest-path Cargo.toml --bin openhuman-core

# Build release
cargo build --manifest-path Cargo.toml --release --bin openhuman-core

# Testes Rust
cargo test --manifest-path Cargo.toml
```

Notas:

- O nome do **package** é `openhuman`, mas o binário runnable é **`openhuman-core`**.
- Se prefere comandos cargo package-oriented para scripts de packager, use `-p openhuman`.
- O binário buildado cai em `target/debug/openhuman-core` ou `target/release/openhuman-core`.

## 4. Prerequisites macOS

Instale:

- Xcode Command Line Tools: `xcode-select --install`

Por quê:

- `whisper-rs` compila código nativo durante o build.
- No macOS esta crate é buildada com a feature `metal` habilitada em [`Cargo.toml`](../../Cargo.toml), entêo toolchains Apple e SDK headers precisam estar presentes.

Depois do Xcode CLT instalado, o core deve buildar com os comandos cargo acima.

## 5. Prerequisites Linux

### Pacote core-only

Instale estes pacotes antes de rodar `cargo` numa máquina Linux fresh.

**Ubuntu / Debian:**

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake pkg-config clang libssl-dev libclang-dev \
  libasound2-dev libxi-dev libxtst-dev libxdo-dev libudev-dev \
  libstdc++-14-dev
```

**Arch Linux:**

```bash
sudo pacman -S --needed base-devel cmake pkgconf clang openssl \
  alsa-lib libxi libxtst xdotool libevdev
```

> Em Arch, `clang` inclui `libclang` e `base-devel` inclui `gcc` (provendo `libstdc++`), entêo pacotes `-dev` separados nêo sêo necessários.

Por que importam:

- `build-essential` / `base-devel`, `cmake`, `pkg-config` / `pkgconf`: builds nativos usados por dependências Rust transitivas.
- `clang`, `libclang-dev`: paths de bindgen / compilaçêo C e C++ usados por crates nativas.
- `libssl-dev` / `openssl`: headers OpenSSL necessários por algumas dependências de networking.
- `libasound2-dev` / `alsa-lib`, `libxi-dev` / `libxi`, `libxtst-dev` / `libxtst`, `libxdo-dev` / `xdotool`, `libudev-dev` (incluído em `systemd-libs` no Arch), `libevdev`: exigidos por crates de audio/input/device puxados pelo build do core.

### Nota `whisper-rs` + `clang`

`whisper-rs-sys` pode falhar sob `clang` com:

```text
fatal error: 'array' file not found
```

É por isso que as docs apontam `libstdc++-14-dev`: `clang` pode pegar headers GCC 14 C++ em runners Ubuntu.

Se o layout do seu distro ainda deixa `libstdc++.so` nêo-resolvido para o build, use o mesmo workaround documentado em [`AGENTS.md`](../../AGENTS.md):

```bash
# Ubuntu/Debian — ajuste a versêo GCC conforme necessário
sudo ln -sf /usr/lib/gcc/x86_64-linux-gnu/13/libstdc++.so /usr/lib/x86_64-linux-gnu/libstdc++.so
```

Arch Linux tipicamente nêo precisa deste workaround porque `gcc-libs` coloca `libstdc++.so` no library search path default.

### Pacote desktop/Tauri Linux

Se você está buildando o desktop shell em vez da crate core-only, instale o set mais amplo de dependências.

**Ubuntu / Debian** (espelhado de [`.github/workflows/build-desktop.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/)):

```bash
sudo apt-get update
sudo apt-get install -y \
  libgtk-3-dev libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev \
  patchelf cmake libasound2-dev libxdo-dev libxtst-dev libx11-dev libxi-dev \
  libevdev-dev libssl-dev libclang-dev \
  libnss3 libnspr4 libatk1.0-0 libatk-bridge2.0-0 libcups2 libdrm2 \
  libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 \
  libgbm1 libpango-1.0-0 libcairo2 libatspi2.0-0 libxshmfence1 libu2f-udev
```

**Arch Linux:**

```bash
sudo pacman -S --needed gtk3 webkit2gtk-4.1 libayatana-appindicator \
  librsvg patchelf nss nspr at-spi2-core libcups libdrm \
  libxkbcommon libxcomposite libxdamage libxfixes libxrandr \
  mesa pango cairo libxshmfence
```

Use as listas desktop só quando precisar de `app/src-tauri/`; para trabalho de root-crate, a lista core-only menor acima é a baseline relevante.

## 6. Prerequisites Windows

Instale:

- Rust via `rustup`
- Visual Studio Build Tools 2022 ou Visual Studio com o workload **Desktop development with C++**
- O target MSVC usado por CI e release builds: `x86_64-pc-windows-msvc`

Comandos recomendados depois que a toolchain Microsoft está instalada:

```powershell
rustup toolchain install 1.93.0 --component rustfmt --component clippy
rustup target add x86_64-pc-windows-msvc
cargo build --manifest-path Cargo.toml --bin openhuman-core
```

Nota Windows:

- O repo patcha `whisper-rs-sys` para forçar o MSVC CRT estático e evitar o mismatch `LNK2038` / `LNK1169` apontado em [`Cargo.toml`](../../Cargo.toml). Use a toolchain MSVC, nêo MinGW.

## 7. Paths relacionados

- [Getting Set Up](getting-set-up.md): setup contribuidor desktop completo com `pnpm`, Tauri, submodules e sidecar staging.
- [OpenHuman Architecture](architecture/README.md): onde o core encaixa no app desktop e RPC flow.
