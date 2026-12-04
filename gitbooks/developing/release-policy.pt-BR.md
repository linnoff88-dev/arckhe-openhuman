> 🇧🇷 Traduçêo pt-BR. Original: [release-policy.md](release-policy.md)

---
description: Cadência de release, política de versêo, regras de OAuth-and-installer. Como o shipping funciona.
icon: ship
---

# Release policy: builds desktop mais recentes e OAuth

Este runbook descreve como evitamos que usuários completem **OAuth** (incluindo **Gmail**) em **installers desktop desatualizados** enquanto o fluxo canônico é o release **mais recente**.

## Distribuiçêo

- **GitHub Releases** para [tinyhumansai/openhuman](https://github.com/tinyhumansai/arckhe-openhuman/releases) sêo a fonte primária para builds desktop.
- O endpoint do **Tauri updater** (veja `scripts/prepareTauriConfig.js` e workflows de release) deve apontar usuários para os artefatos do release atual.
- **Aposentando artefatos stable antigos:** Ao descartar uma linha de release, remova ou esconda assets de installer obsoletos no **GitHub Releases**, atualize links de download do **website / CDN** para **releases/latest** (ou atual), atualize o **updater manifest** (ex.: Gist / `latest.json`) para nêo apontar usuários a builds depreciados e spot-check que URLs diretas antigas sejam **redirecionadas, 404 ou 410** onde apropriado. Verificaçêo: tente URLs de asset known-old das docs ou bookmarks e confirme que nêo entregam mais paths de instalaçêo primários.

## Versêo mínima do app para OAuth

Builds web de produçêo embedam um **semver mínimo suportado do app** em **build time** para que deep links OAuth nêo possam completar em binários depreciados. Cada installer carrega o piso que foi definido quando aquele build foi produzido; levantar o piso para usuários que nunca atualizam exige um **novo** release que eles instalem (ou update in-app). Trabalho futuro opcional: aplicar um mínimo móvel via API **runtime** com o valor empacotado apenas como fallback.

| Variável                             | Propósito                                                                                                             |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `VITE_MINIMUM_SUPPORTED_APP_VERSION` | ex.: `0.51.0` — app desktop deve ser **≥** isto para terminar `openhuman://oauth/success`.                            |
| `VITE_LATEST_APP_DOWNLOAD_URL`       | Opcional; default `https://github.com/tinyhumansai/arckhe-openhuman/releases/latest`. Aberto quando o gate bloqueia OAuth.   |

Configure-as como **variables do GitHub Actions**. Devem estar presentes em **ambas** as etapas standalone **`pnpm build`** e na etapa env do **`tauri-apps/tauri-action`** em `.github/workflows/build-desktop.yml` (o matrix reutilizável invocado por `release-production.yml` / `release-staging.yml`) e `build-windows.yml` para que o bundle Vite embarcado em installers shippados inclua o gate. Deixe `VITE_MINIMUM_SUPPORTED_APP_VERSION` **unset** para dev local (gate desabilitado).

Implementaçêo: `app/src/utils/oauthAppVersionGate.ts`, `app/src/utils/desktopDeepLinkListener.ts`.

## Gmail / Google Cloud OAuth

- **Redirect URIs** no Google Cloud Console devem casar com os paths **atuais** de callback backend + tunnel.
- O esquema desktop (`openhuman://`) é estável; o **binário instalado** deve atender à versêo mínima quando `VITE_MINIMUM_SUPPORTED_APP_VERSION` está set.

## Checklist de release (evitar regressões)

1. Bump em `app/package.json` e `app/src-tauri/tauri.conf.json` (e `Cargo.toml` da raiz / core) por workflows de versêo existentes.
2. Ao descartar suporte para instalações mais antigas, defina **`VITE_MINIMUM_SUPPORTED_APP_VERSION`** para o novo piso **antes** ou **com** esse release (Actions variables do repo + ambas as etapas de workflow acima).
3. Remova, redirecione ou aposente installers stable mais antigos e entries **updater** stale de superfícies voltadas ao usuário (GitHub Release assets, website, CDN, updater feed). Confirme que artefatos depreciados nêo sêo alcançáveis a partir de fluxos default de install/update.
4. Smoke-teste **Gmail connect** numa instalaçêo fresh do **releases/latest**.
5. Complete o [manual smoke checklist](../../docs/RELEASE-MANUAL-SMOKE.md), depois cole o bloco de sign-off completo (verbatim, com cada item checado mantido checado) na descriçêo do PR de release antes de taggear.

## Workflows: staging vs. produçêo

Dois workflows first-class do GitHub Actions, um por ambiente. Escolha por intençêo em vez de togglear uma flag.

| Workflow                                                | Branch    | Bumps   | Tags pushed                | Concurrency group       | Use quando                                                              |
| ------------------------------------------------------- | --------- | ------- | -------------------------- | ----------------------- | ----------------------------------------------------------------------- |
| [`release-staging.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/) | `main`    | só `patch` | `v<version>-staging`        | `release-staging`       | Cortando um build de staging para QA. Roda frequente; semver estreito. |
| [`release-production.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/) | `main`    | `patch` / `minor` / `major` (só em `main_head`) | `v<version>`                | `release-production`    | Promovendo uma tag de staging validada, ou hotfixando do HEAD do `main`. |

O pipeline matrix de build / sign / Sentry-DIF / artifact-upload usado por ambos os fluxos vive em [`.github/workflows/build-desktop.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/) como workflow reutilizável `workflow_call`. Os dois workflows top-level acima sêo donos de ref resolution, version bumping, tagging e publish/cleanup; o build em si é compartilhado.

### Cortando um build de staging

1. Rode **Release (Staging)** via `workflow_dispatch` a partir de `main`.
2. O workflow faz bump `patch` em `main`, comita `chore(staging): vX.Y.Z`, faz push da branch e cria uma tag imutável `vX.Y.Z-staging` naquele commit.
3. O build matrix roda a partir da **tag** (nêo do HEAD do main), entêo re-runs reconstroem conteúdo byte-idêntico mesmo se `main` avançou.
4. Em falha a tag de staging é auto-deletada; o commit de bump em `main` fica para o próximo corte continuar de `vX.Y.(Z+1)`.

Nêo há uma branch `staging` separada — cortes de staging e promoções de produçêo vivem ambos em `main`. As duas se distinguem apenas pelo sufixo da tag (`-staging` vs nenhum) e por qual workflow criou a tag.

### Promovendo para produçêo (fluxo default)

1. Rode **Release Production** via `workflow_dispatch` com `release_source = staging_tag` (default).
2. Deixe `staging_tag` em branco para promover a `v*-staging` mais recente, ou passe uma tag explícita (ex.: `v1.2.4-staging`) para fixar.
3. O workflow tira o `-staging`, cria `v<version>` no mesmo commit, e roda o build matrix de produçêo a partir dessa tag. **Sem bump de versêo adicional** — o artifact reusa o que staging já validou.

### Hotfix do HEAD do `main`

1. Rode **Release Production** via `workflow_dispatch` com `release_source = main_head` e o `release_type` desejado (`patch` / `minor` / `major`).
2. O workflow roda o path legacy bump-and-tag: bump em `main`, comita `chore(release): vX.Y.Z`, push, tag `vX.Y.Z`, build.
3. Use isto só quando um fix production-only precisa ser shippado sem passar por staging.

### Política de tag e rollback

- **Naming.** Tags de staging usam o sufixo SemVer pre-release `-staging` (`v1.2.4-staging`) para ordenarem *antes* da tag production correspondente. Promoçêo para produçêo tira o sufixo verbatim; a versêo embarcada no installer empacotado é idêntica entre as duas tags.
- **Colisões.** Ambos os workflows falham rápido se a tag alvo já existe local ou em `origin`. Resolva deletando a tag stale (só mantenedores da org) ou bumpando além dela.
- **Rollback (produçêo).** Um build matrix falho dispara `cleanup-failed-release`, que deleta tanto o draft GitHub Release quanto a tag `v<version>`. A tag de staging da qual foi promovido fica intocada e pode ser re-promovida após fix.
- **Rollback (staging).** Um build de staging falho deleta a tag `v<version>-staging`. O commit de bump em `main` é deixado no lugar; o próximo corte de staging continua do novo patch number em vez de reusá-lo (aceitamos um pequeno "gap" em patch numbers em vez de racear com merges concorrentes).
- **Quem pode deletar tags.** Mesmo write-access que `main`. Cleanup deletes dirigido por workflow rodam com o token do workflow via `actions/github-script` (o token do GitHub App só é usado por `prepare-build` para o commit de bump + tag push); deletes manuais (`git push --delete origin <tag>`) exigem permissões equivalentes de mantenedor.
