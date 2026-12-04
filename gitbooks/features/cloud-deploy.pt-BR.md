> 🇧🇷 Traduçêo pt-BR. Original: [cloud-deploy.md](cloud-deploy.md)

---
description: Hospedando o openhuman-core headless na cloud — DigitalOcean App Platform, Fly.io ou Docker Compose em qualquer VPS.
icon: cloud
---

# Cloud deployment

OpenHuman é um app desktop, mas seu **Rust core** (`openhuman-core`) é um
JSON-RPC server headless que pode ser hospedado na cloud. Deployar o core
separadamente é útil para:

- Multi-device access — apontar vários clients desktop ao mesmo core hosted
- Internal testers sem toolchains Rust locais
- Cron jobs / webhooks long-running que devem sobreviver a uma sessêo de laptop

Este guia cobre quatro deploy paths, mais fácil primeiro:

1. [DigitalOcean App Platform: one-click](#1-digitalocean-app-platform-one-click)
2. [DigitalOcean App Platform: manual via doctl](#2-digitalocean-app-platform-manual-via-doctl)
3. [Qualquer VPS via Docker Compose](#3-any-vps-via-docker-compose)
4. [Fly.io](#4-flyio)

O que é deployado em cada path: um único container rodando
`openhuman-core serve` na porta `7788`. Hosts públicos devem sentar atrás do
TLS do provider, por exemplo `https://core.example.com/rpc`. Hosts private-only
em localhost, redes RFC1918 ou tailnets como Tailscale podem usar
HTTP plain, por exemplo `http://100.x.x.x:7788/rpc`, quando o core nêo está
alcançável da internet pública. O app desktop já sabe falar
com um core remoto; set `OPENHUMAN_CORE_RPC_URL` e `OPENHUMAN_CORE_TOKEN=...`
em `app/.env.local` e abra.

---

## Escolhas de UI remota

O deployment remoto suportado do OpenHuman é **core remoto, UI local**: rode
`openhuman-core` num servidor Linux e aponte um client desktop a essa RPC URL.
O core deployed ainda nêo serve a UI React/Tauri completa como web app de produçêo.
Features desktop-only ainda precisam do Tauri shell, incluindo tray
controls, deep links nativos, scanners de conta CEF, integraçêo com OS keychain e
affordances de window/screen.

Para uma UI browser-accessible num servidor privado hoje, use o Vite web build como
superfície de development/preview contra o core remoto:

```bash
# No servidor, rode o core com um token explícito.
export OPENHUMAN_CORE_HOST=0.0.0.0
export OPENHUMAN_CORE_PORT=7788
export OPENHUMAN_CORE_TOKEN="$(openssl rand -hex 32)"
openhuman-core serve

# Em outro shell no servidor, sirva a UI só em loopback.
pnpm --dir app dev -- --host 127.0.0.1 --port 1420
```

Depois tunele ambas as portas do seu workstation:

```bash
ssh -L 1420:127.0.0.1:1420 -L 7788:127.0.0.1:7788 user@server
```

Abra `http://127.0.0.1:1420`, escolha a opçêo remote/core na tela de first-run
e digite `http://127.0.0.1:7788/rpc` mais o valor `OPENHUMAN_CORE_TOKEN` do servidor.

Se você serve a browser UI de uma origin non-loopback, adicione essa origin exata à
CORS allowlist do core:

```bash
export OPENHUMAN_CORE_ALLOWED_ORIGINS="https://openhuman-ui.example.com"
```

Origins Vite loopback como `http://127.0.0.1:1420` e
`http://localhost:1420` sêo permitidas automaticamente. Origins `http://` públicas nêo
sêo recomendadas porque cada RPC call carrega o bearer token.

---

## Fonte única de verdade para o bearer token

Cada chamada `/rpc` carrega `Authorization: Bearer <token>`. O core tem duas
maneiras de carregar esse token no startup ([`src/core/auth.rs`](../../src/core/auth.rs)):

1. **Variável de ambiente `OPENHUMAN_CORE_TOKEN`** — pre-seedada pelo caller
   (Tauri shell, Docker, App Platform, systemd unit, …). O core usa este
   valor as-is e **nunca** escreve um arquivo.
2. **Arquivo `{workspace}/core.token`** — gerado pelo core no primeiro boot
   *apenas quando `OPENHUMAN_CORE_TOKEN` está unset*. `openhuman core run` standalone
   usa isto para CLI clients poderem `cat` o arquivo.

**Rule of thumb para qualquer deploy remoto / dockerizado: sempre set
`OPENHUMAN_CORE_TOKEN`.** Nêo confie em `core.token` num container —
filesystems efêmeros o perdem em redeploy, e qualquer client tentando ler o
arquivo de fora do container vai pegar valor stale ou vazio. Os dois
paths sêo deliberadamente mutuamente exclusivos no startup; misturá-los é a
razêo mais comum por trás de "o dashboard pega 401 depois que redeployei".

Para checar o que o core *rodando* está usando, rode [`scripts/print-core-token.sh`](../../scripts/print-core-token.sh)
no host (ou dentro do container com `docker compose exec`):

```bash
scripts/print-core-token.sh --where     # imprime 'env' ou 'file:/path'
scripts/print-core-token.sh --redact    # primeiros 8 hex chars + '…' (safe para logs)
scripts/print-core-token.sh             # valor completo (pipe direto num client)
```

O first-run picker do app desktop também expõe um botêo **Test connection**
ao lado dos fields Core RPC URL + token, que dispara `core.ping` contra a
URL com o token digitado e reporta `Connected ✓` / `Auth failed` /
`Unreachable` inline antes de persistir a configuraçêo.

---

## O que você precisa antes de começar

| Setting                    | Obrigatório | Notas                                                                 |
|----------------------------|-------------|-----------------------------------------------------------------------|
| `OPENHUMAN_CORE_TOKEN`     | sim         | Bearer token que clients enviam ao `/rpc`. Gere com `openssl rand -hex 32`. **Qualquer um com este token pode dirigir o core.** |
| `BACKEND_URL`              | sim         | Backend Tinyhumans com que o core fala (`https://api.tinyhumans.ai` para prod). |
| `OPENHUMAN_APP_ENV`        | nêo         | `production` ou `staging`. Default `production`.                      |
| `OPENHUMAN_CORE_HOST`      | nêo         | Default `0.0.0.0` no container.                                       |
| `OPENHUMAN_CORE_PORT`      | nêo         | Default `7788`.                                                       |
| `RUST_LOG`                 | nêo         | `info` está bom; `debug` para triage.                                 |

Endpoints expostos pelo container rodando:

- `GET /health` — public liveness probe. Usado pelo healthcheck de cada deploy path.
- `POST /rpc` — entrypoint JSON-RPC bearer-protected.
- `GET /events`, `GET /ws/dictation` — streaming channels públicos.

O diretório `OPENHUMAN_WORKSPACE` (`/home/arckhe-openhuman/.openhuman` dentro do
container) segura config, sqlite databases e skill state do core. **Mount-o
num volume persistente** em todo deploy de produçêo ou você vai perder dados em
restart.

---

## 1. DigitalOcean App Platform: one-click

Clique no botêo abaixo para criar uma nova App Platform application deste
[`.do/app.yaml`](https://linnoff88-dev.github.io/arckhe-openhuman/) do repositório:

[![Deploy to DO](https://www.deploytodo.com/do-btn-blue.svg)](https://cloud.digitalocean.com/apps/new?repo=https://github.com/tinyhumansai/arckhe-openhuman/tree/main)

Depois, na UI do App Platform, **antes do primeiro deploy completar**:

1. Abra a aba **Settings → App-Level Environment Variables**.
2. Substitua o valor placeholder `OPENHUMAN_CORE_TOKEN` por um secret forte
   (`openssl rand -hex 32`). Marque como encriptado.
3. Se está deployando staging, mude `OPENHUMAN_APP_ENV` para `staging` e
   `BACKEND_URL` para `https://staging-api.tinyhumans.ai`.
4. Aperte **Save**. App Platform redeploya com o novo secret.

App Platform lida com TLS, restart-on-crash, log streaming e rolling
redeploys em `git push` (set `deploy_on_push: true` em `.do/app.yaml` para opt-in).

> **Nota de persistência:** App Platform Basic nêo fornece block storage. O
> workspace do core vive no filesystem efêmero do container e é perdido
> em redeploy. Para storage durável, attach um managed database ou upgrade para
> um tier que suporta volumes. Veja o [path Compose](#3-any-vps-via-docker-compose)
> para uma alternativa self-host com persistent volumes out of the box.

---

## 2. DigitalOcean App Platform: manual via doctl

Se você prefere nêo clicar pela UI:

```bash
# One-time: install doctl e autentique.
doctl auth init

# Edite .do/app.yaml — set OPENHUMAN_CORE_TOKEN para um valor real (ou passe
# em create time via --spec com envsubst). Depois:
doctl apps create --spec .do/app.yaml

# Acompanhe o build:
doctl apps list
doctl apps logs <app-id> --type build --follow
```

Atualize um app existente depois de editar o spec:

```bash
doctl apps update <app-id> --spec .do/app.yaml
```

---

## 3. Qualquer VPS via Docker Compose

Funciona em qualquer host com Docker Engine ≥ 24 e o plugin Compose —
DigitalOcean Droplet, Hetzner, Linode, EC2, um home server.

Cada release de produçêo publica uma imagem multi-tagged no GHCR:

```bash
docker pull ghcr.io/tinyhumansai/openhuman-core:latest        # tracka o latest prod cut
docker pull ghcr.io/tinyhumansai/openhuman-core:v1.2.4        # pinado por tag GitHub Release
docker pull ghcr.io/tinyhumansai/openhuman-core:1.2.4         # pinado por SemVer
```

A imagem é `linux/amd64`. Hosts arm64 puxam o tarball standalone
attached à mesma GitHub Release (`openhuman-core-<version>-aarch64-unknown-linux-gnu.tar.gz`)
ou buildam a imagem do source num builder arm64.

Run rápido com uma imagem publicada:

```bash
docker run -d --name openhuman-core -p 7788:7788 \
  -e OPENHUMAN_CORE_TOKEN="$(openssl rand -hex 32)" \
  -e BACKEND_URL=https://api.tinyhumans.ai \
  -e OPENHUMAN_APP_ENV=production \
  -v openhuman-workspace:/home/arckhe-openhuman/.openhuman \
  ghcr.io/tinyhumansai/openhuman-core:latest
```

Ou use o arquivo Compose in-repo (ainda builda a imagem localmente do
`Dockerfile`; troque o campo `image:` para `ghcr.io/tinyhumansai/openhuman-core:latest`
em `docker-compose.yml` para consumir a imagem publicada em vez):

```bash
# No servidor:
git clone https://github.com/tinyhumansai/openhuman.git
cd openhuman

# Configure secrets:
cp .env.example .env
# Edite .env — no mínimo:
#   BACKEND_URL=https://api.tinyhumans.ai
#   OPENHUMAN_CORE_TOKEN=<openssl rand -hex 32>
#   OPENHUMAN_APP_ENV=production

# Build e start:
docker compose up -d

# Verifique:
docker compose ps
curl -fsS http://localhost:7788/health
```

### Install headless sem Docker

Se você nêo pode rodar Docker no host, pegue o tarball CLI standalone
attached à [GitHub Release](https://github.com/tinyhumansai/arckhe-openhuman/releases/latest) mais recente:

```bash
# Pegue o tarball que casa com a arch do seu host.
ARCH="$(uname -m)"
case "$ARCH" in
  x86_64)  TARGET=x86_64-unknown-linux-gnu  ;;
  aarch64) TARGET=aarch64-unknown-linux-gnu ;;
  *) echo "Unsupported arch: $ARCH"; exit 1 ;;
esac
VERSION=1.2.4   # set para a release que você quer
curl -fsSL "https://github.com/tinyhumansai/arckhe-openhuman/releases/download/v${VERSION}/openhuman-core-${VERSION}-${TARGET}.tar.gz" \
  | tar -xz -C /usr/local/bin
openhuman-core --version
```

Depois rode `openhuman-core serve` sob o service manager de sua escolha
(systemd, supervisord, …) com as mesmas environment variables documentadas
acima.

### Contrato headless de self-update

Deployments headless devem tratar `openhuman.update_apply` como a primitive safe:
baixa o release asset, escreve atomicamente próximo ao binário atual e retorna.
Nada sai automaticamente.

`openhuman.update_run` segue `config.update.restart_strategy`:

- `self_replace` (default): staging do binário, publica um in-process restart request e deixa o core rodando respawnar a si mesmo.
- `supervisor`: staging do binário e retorna `restart_requested=false`. Seu service manager externo deve reiniciar o processo.

Para serviços Linux long-running, set:

```toml
[update]
restart_strategy = "supervisor"
rpc_mutations_enabled = false
```

ou as env vars equivalentes:

```bash
OPENHUMAN_AUTO_UPDATE_RESTART_STRATEGY=supervisor
OPENHUMAN_AUTO_UPDATE_RPC_MUTATIONS_ENABLED=false
```

Stance `systemd` recomendado:

```ini
Restart=always
ExecReload=/bin/kill -HUP $MAINPID
```

Fluxo de operator:

1. Chame `openhuman.update_check` para descobrir uma release.
2. Configure `restart_strategy = "supervisor"` no seu `update.toml` (ou set
   `OPENHUMAN_AUTO_UPDATE_RESTART_STRATEGY=supervisor`) para o core stagear o
   novo binário sem tentar re-exec a si mesmo, depois chame
   `openhuman.update_apply` ou `openhuman.update_run`. `restart_strategy` é uma
   configuration setting, nêo um RPC parameter.
3. Reinicie o unit explicitamente: `systemctl restart openhuman`.

Se download ou staging falha, o binário rodando é deixado no lugar e nenhum
restart é requested. Se um binário staged se prova ruim depois do restart, role back restaurando
o binário anterior do seu package manager, image tag ou release artifact e reiniciando o supervisor de novo.

O arquivo Compose ([`docker-compose.yml`](../../docker-compose.yml)) mapeia o core
em `:7788`, monta um volume named `openhuman-workspace` para persistência e
seta `restart: unless-stopped` para o core voltar após host reboots.

### Atualizando

```bash
git pull
docker compose build
docker compose up -d
```

Para deployments de produçêo RPC-exposed, prefira deixar mutating update RPCs
desabilitadas (`OPENHUMAN_AUTO_UPDATE_RPC_MUTATIONS_ENABLED=false`) e fazer
rollouts pelo seu fluxo existente de image tag ou package-management em vez.

### Logs

```bash
docker compose logs -f openhuman-core
```

### Rotating o bearer token

`OPENHUMAN_CORE_TOKEN` é a única coisa entre a internet pública
e full RPC access. Rotate em schedule e após qualquer suspeita de leak:

```bash
# 1. Gere novo token e atualize o server-side .env.
openssl rand -hex 32 > /tmp/new-token
sed -i.bak "s|^OPENHUMAN_CORE_TOKEN=.*|OPENHUMAN_CORE_TOKEN=$(cat /tmp/new-token)|" .env
rm /tmp/new-token .env.bak

# 2. Reinicie o container para o novo valor chegar ao core process.
docker compose up -d --force-recreate openhuman-core

# 3. Confirme que o container rodando está usando o novo token (redacted).
docker compose exec openhuman-core /bin/sh -c \
  'echo -n "$OPENHUMAN_CORE_TOKEN" | head -c 8; echo "…"'

# 4. Atualize cada desktop client (Switch mode → re-paste no picker, ou
# edite OPENHUMAN_CORE_TOKEN em app/.env.local e relaunch). Clients que
# ainda seguram o token antigo vêo pegar HTTP 401 no próximo /rpc call — isso
# é esperado, nêo regressêo.
```

Para App Platform, faça o mesmo em **Settings → App-Level Environment
Variables**: edite o secret `OPENHUMAN_CORE_TOKEN` e deixe App Platform
redeployar. Nêo há arquivo de token separado para deletar; a env var é o único state.

### Colocando atrás de TLS

Use Caddy, nginx ou Traefik como reverse proxy na frente de `:7788`. Um
`Caddyfile` mínimo:

```caddy
core.example.com {
  reverse_proxy localhost:7788
}
```

---

## Apontando o app desktop a um core hosted

No environment file do app desktop (`app/.env.local`):

```bash
# Use o core hosted em vez de spawnar um sidecar local.
OPENHUMAN_CORE_RUN_MODE=external
OPENHUMAN_CORE_RPC_URL=https://core.example.com/rpc
OPENHUMAN_CORE_TOKEN=<o mesmo token que você setou no servidor>
```

Para uma VM tailnet-only privada sem IP público, use a URL tailnet em vez:

```bash
OPENHUMAN_CORE_RUN_MODE=external
OPENHUMAN_CORE_RPC_URL=http://100.x.x.x:7788/rpc
OPENHUMAN_CORE_TOKEN=<o mesmo token que você setou no servidor>
```

Reinicie o app desktop. A provider chain em `App.tsx` vai rotear todas RPC
calls para o core remoto; nada mais muda. Hosts `http://` públicos sêo
rejeitados pelo app picker; use HTTPS para qualquer core publicamente alcançável.

---

## Ownership de named-volume e o Docker entrypoint

Docker cria named volumes owned `root:root` por default. Como o core
roda como o usuário non-root `openhuman` (UID 10001), o primeiro write após o
banner — `init_rpc_token → write_token_file` em `$OPENHUMAN_WORKSPACE` —
levantaria `Permission denied (os error 13)` se nada fixar o ownership
primeiro.

A imagem ship um entrypoint dedicado em
`/usr/local/bin/docker-entrypoint-core.sh` que:

1. Inicia como `root`.
2. Roda `mkdir -p` + `chown openhuman:openhuman` em ambos `$OPENHUMAN_WORKSPACE`
   e `$HOME/.openhuman` (o diretório onde `core.token` é escrito quando
   `OPENHUMAN_CORE_TOKEN` está unset).
3. Chama `exec gosu openhuman openhuman-core "$@"` para dropar privilégios e
   handar off ao binário.

Isto é **idempotent**: num volume freshly-created o chown cura o
diretório root-owned; num volume que já foi curado o chown é
no-op. Nenhum `docker volume rm` manual é necessário ao upgrar de imagens
anteriores a este fix.

O entrypoint é nomeado `docker-entrypoint-core.sh` e plugado **apenas** no
`Dockerfile` raiz. A imagem E2E (`e2e/docker-entrypoint.sh`) nêo é afetada.

---

## 4. Fly.io

[Fly.io](https://fly.io) é um bom fit para `openhuman-core`: lida com TLS
automaticamente, suporta persistent volumes em todos os tiers e pode auto-stopar
machines idle para cortar custos.

### Prerequisites

- [flyctl](https://fly.io/docs/flyctl/install/) instalado e autenticado (`fly auth login`)
- Uma conta Fly.io

### Step 1 — Launch o app

```bash
fly launch --no-deploy --config .fly/fly.toml
```

Fly.io detecta o `Dockerfile` automaticamente. Escolha uma regiêo próxima dos
seus usuários e pule o primeiro deploy quando perguntado. Isto gera um arquivo de config.

### Step 2 — Configure `.fly/fly.toml`

O repo ship um template em [`.fly/fly.toml`](https://linnoff88-dev.github.io/arckhe-openhuman/). Preencha
`<your-app-name>` e `<your-region>` com os valores que você escolheu durante
`fly launch`:

```toml
app = '<your-app-name>'
primary_region = '<your-region>'

[build]
  dockerfile = "Dockerfile"

[env]
  OPENHUMAN_CORE_HOST = "0.0.0.0"
  OPENHUMAN_CORE_PORT = "7788"
  OPENHUMAN_WORKSPACE = "/home/arckhe-openhuman/.openhuman"
  RUST_LOG = "info"

[[mounts]]
  source = "openhuman_workspace"
  destination = "/home/arckhe-openhuman/.openhuman"

[http_service]
  internal_port = 7788
  force_https = true
  auto_stop_machines = 'stop'
  auto_start_machines = true
  # min_machines_running = 0 para a machine totalmente quando idle (mais barato), mas
  # o primeiro request após idle paga uma cold-start penalty (container boot +
  # init do Rust binary — vários segundos). Set a 1 para manter uma machine warm.
  min_machines_running = 0
  processes = ['app']

  [[http_service.checks]]
    interval = "30s"
    timeout = "5s"
    grace_period = "10s"
    method = "GET"
    path = "/health"

[[vm]]
  memory = '1gb'
  cpus = 1
```

### Step 3 — Crie um volume persistente

```bash
fly volumes create openhuman_workspace --size 5 --region <your-region> --config .fly/fly.toml
```

**Mount o workspace num volume persistente** ou dados sêo perdidos em todo
redeploy.

### Step 4 — Set secrets

```bash
# Obrigatório
fly secrets set OPENHUMAN_CORE_TOKEN="$(openssl rand -hex 32)"
fly secrets set BACKEND_URL="https://api.tinyhumans.ai"
fly secrets set OPENHUMAN_APP_ENV="production"

# Recomendado para qualquer deployment publicamente alcançável:
fly secrets set OPENHUMAN_AUTO_UPDATE_RPC_MUTATIONS_ENABLED="false"
fly secrets set OPENHUMAN_AUTO_UPDATE_RESTART_STRATEGY="supervisor"

# Opcional — error reporting e analytics:
fly secrets set OPENHUMAN_CORE_SENTRY_DSN="https://<key>@o<org>.ingest.sentry.io/<project>"
fly secrets set OPENHUMAN_ANALYTICS_ENABLED="true"
```

Salve o valor de `OPENHUMAN_CORE_TOKEN` — você vai precisar para conectar o
app desktop depois. **Qualquer um com este token pode dirigir o core**; trate
como password e rotate com `fly secrets set OPENHUMAN_CORE_TOKEN="$(openssl rand -hex 32)"`
após qualquer suspeita de leak.

### Step 5 — Deploy

```bash
fly deploy --config .fly/fly.toml
```

Verifique que o core está saudável:

```bash
curl -fsS https://<your-app-name>.fly.dev/health
```

### Step 6 — Aponte o app desktop ao core hosted

Em `app/.env.local`:

```bash
OPENHUMAN_CORE_RUN_MODE=external
OPENHUMAN_CORE_RPC_URL=https://<your-app-name>.fly.dev/rpc
OPENHUMAN_CORE_TOKEN=<o token que você setou no Step 4>
```

Ou use o **first-run picker** no app desktop (fields Core RPC URL + token
com um botêo **Test connection**) para configurar sem editar arquivos.

### Continuous deployment

Para redeployar automaticamente em todo push para `main`, adicione um workflow file em
`.github/workflows/fly-deploy.yml`:

```yaml
name: Fly Deploy
on:
  push:
    branches:
      - main
    paths:
      - 'src/**'
      - 'Cargo.toml'
      - 'Cargo.lock'
      - 'Dockerfile'
      - '.fly/fly.toml'
      - 'scripts/docker-entrypoint-core.sh'
jobs:
  deploy:
    name: Deploy openhuman-core
    runs-on: ubuntu-latest
    concurrency: deploy-group
    steps:
      - uses: actions/checkout@v4
      # Pin a Fly action a um tagged release (ou um commit SHA completo) em vez
      # de `@master` — trackar um branch móvel confia em todo commit futuro
      # pushed lá, incluindo qualquer um feito por conta de mantenedor comprometida.
      - uses: superfly/flyctl-actions/setup-flyctl@1.5
      - run: flyctl deploy --remote-only --config .fly/fly.toml
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

Gere um deploy token com `fly tokens create deploy` e adicione como um
repository secret nomeado `FLY_API_TOKEN`.

### Atualizando

```bash
fly deploy --config .fly/fly.toml
```

Para deployments version-pinned, atualize a image tag em `.fly/fly.toml` e
redeploye:

```toml
[build]
  image = "ghcr.io/tinyhumansai/openhuman-core:v1.2.4"
```

### Logs

```bash
fly logs --config .fly/fly.toml
```

### Gotcha conhecido — UID mismatch em volumes

Se você troca entre buildar do `Dockerfile` (que cria o
usuário `openhuman` em UID 10001) e puxar a imagem GHCR pre-built (que
usa UID 1000), arquivos já escritos no persistent volume vêo ser owned
pelo UID antigo e produzir `Permission denied (os error 13)` no startup.

Fix por SSH-ing e re-owning o workspace:

```bash
fly ssh console --config .fly/fly.toml
chown -R openhuman:openhuman /home/arckhe-openhuman/.arckhe-openhuman/
exit
fly machine restart --config .fly/fly.toml
```

---

## Smoke test

O repo ship [`.github/workflows/deploy-smoke.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/),
que roda em todo PR que toca os deploy artifacts. Builda a
imagem Docker, boota, e polleia `/health`, entêo uma regressêo no cloud
deploy path falha CI antes de aterrissar em `main`.

O workflow contém dois jobs:

- **`docker-image`** — seta `OPENHUMAN_CORE_TOKEN` e mounta nenhum volume.
  Protege o path DigitalOcean App Platform (`.do/app.yaml`) onde o
  token é sempre pre-set e nenhum persistent volume é usado.
- **`docker-volume-permissions`** — omite `OPENHUMAN_CORE_TOKEN` e mounta
  um volume anônimo fresh em `/home/arckhe-openhuman/.openhuman`. Reproduz o
  modo de falha exato da issue #2065 e afirma que `/health` retorna 200
  e que `Permission denied (os error 13)` está ausente dos logs.

Para rodar a mesma checagem local:

```bash
docker build -t openhuman-core:smoke .

# Opcional: tune build profile e Cargo parallelism.
# Mantenha CARGO_BUILD_JOBS=1 em builders restritos; levante em machines maiores.
docker build --build-arg CARGO_PROFILE=release --build-arg CARGO_BUILD_JOBS=4 -t openhuman-core:release .

# Token-set path (App Platform):
docker run -d --name oh-smoke -p 7788:7788 \
  -e OPENHUMAN_CORE_TOKEN=smoke-test-token \
  openhuman-core:smoke
curl -fsS http://localhost:7788/health
docker rm -f oh-smoke

# Fresh-volume / no-token path (Docker Compose, VPS):
docker volume create oh-vol-test
docker run -d --name oh-vol-smoke -p 7789:7788 \
  -v oh-vol-test:/home/arckhe-openhuman/.openhuman \
  openhuman-core:smoke
curl -fsS http://localhost:7789/health
docker rm -f oh-vol-smoke
docker volume rm oh-vol-test
```
