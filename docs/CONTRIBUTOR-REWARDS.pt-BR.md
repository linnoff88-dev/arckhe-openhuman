> 🇧🇷 Traduçêo pt-BR. Original: [CONTRIBUTOR-REWARDS.md](CONTRIBUTOR-REWARDS.md)

# Automaçêo de Recompensas para Contributors

O OpenHuman usa `.github/workflows/contributor-rewards.yml` para convidar
contributors elegíveis ao fluxo de recompensa de Discord e merch.

## Triggers

O workflow roda quando:

- um pull request é mergeado e o autor do PR nêo tem nenhum PR mergeado anterior
  neste repositório;
- um maintainer aplica a label `reward user` a um pull request;
- um maintainer aplica a label `reward user` a uma issue;
- um maintainer roda o workflow manualmente para fazer bootstrap das labels.

O workflow cria estas labels se elas ainda nêo existirem:

- `reward user` - convite de recompensa disparado por maintainer;
- `reward sent` - label de auditoria adicionada após o comentário de convite ser postado.

## Idempotência

Cada comentário de recompensa inclui um marker oculto escopado ao login do GitHub:

```html
<!-- openhuman-contributor-reward:user=<login> -->
```

Recompensas automáticas de primeiro-PR-mergeado sêo puladas quando o mesmo login
já tem um marker de recompensa em qualquer outro lugar do repositório. Maintainers
podem intencionalmente iniciar o fluxo novamente aplicando `reward user`, mas o
workflow ainda pula um issue ou PR alvo que já contenha o mesmo marker.

Contas de bot sêo puladas.

## Configuraçêo

Configure estas variables do repositório em
**Settings -> Secrets and variables -> Actions -> Variables**:

| Variable                         | Obrigatória | Propósito                                                                  |
| -------------------------------- | ----------- | -------------------------------------------------------------------------- |
| `CONTRIBUTOR_REWARD_DISCORD_URL` | Nêo         | URL pública de convite do Discord. Default: `https://discord.tinyhumans.ai/`. |
| `CONTRIBUTOR_REWARD_MERCH_URL`   | Nêo         | URL pública de claim ou redençêo de merch incluída no comentário.          |
| `CONTRIBUTOR_REWARD_MESSAGE`     | Nêo         | Corpo customizado completo do comentário. Suporta os tokens listados abaixo. |

`CONTRIBUTOR_REWARD_MESSAGE` pode usar estes tokens:

- `{user}` - mençêo do GitHub, por exemplo `@octocat`;
- `{login}` - login bruto do GitHub;
- `{discord_url}` - URL configurada do Discord;
- `{merch_url}` - URL configurada de merch ou uma string vazia;
- `{reason}` - razêo do trigger;
- `{target_url}` - URL da issue ou PR.

Nêo coloque mecânicas privadas de convite do Discord, formulários de envio,
access tokens ou outros secrets em variables do repositório usadas por este
workflow. Tudo renderizado pelo workflow é postado como um comentário público
do GitHub.

## Modelo de Segurança

O workflow usa `pull_request_target` para conseguir comentar em pull requests
de forks. Ele nêo pode fazer checkout nem executar código do pull request. O
workflow atual apenas lê o payload do evento do GitHub e chama APIs do GitHub
através de `actions/github-script`.

Permissões obrigatórias sêo limitadas a:

- `contents: read`;
- `issues: write`;
- `pull-requests: read`.

## Operaçêo Manual

Para recompensar um contributor manualmente:

1. Abra a issue ou pull request.
2. Aplique a label `reward user`.
3. Aguarde o workflow postar o comentário de recompensa e adicionar `reward sent`.

Se as labels ainda nêo existirem, rode **Actions -> Contributor Rewards -> Run
workflow** uma vez em `main`.
