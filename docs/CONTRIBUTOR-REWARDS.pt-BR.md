> 🇧🇷 Tradução pt-BR. Original: [CONTRIBUTOR-REWARDS.md](CONTRIBUTOR-REWARDS.md)

# Automação de Recompensas para Contributors

O OpenHuman usa `.github/workflows/contributor-rewards.yml` para convidar
contributors elegíveis ao fluxo de recompensa de Discord e merch.

## Triggers

O workflow roda quando:

- um pull request é mergeado e o autor do PR não tem nenhum PR mergeado anterior
  neste repositório;
- um maintainer aplica a label `reward user` a um pull request;
- um maintainer aplica a label `reward user` a uma issue;
- um maintainer roda o workflow manualmente para fazer bootstrap das labels.

O workflow cria estas labels se elas ainda não existirem:

- `reward user` - convite de recompensa disparado por maintainer;
- `reward sent` - label de auditoria adicionada após o comentário de convite ser postado.

## Idempotência

Cada comentário de recompensa inclui um marker oculto escopado ao login do GitHub:

```html
<!-- openhuman-contributor-reward:user=<login> -->
```

Recompensas automáticas de primeiro-PR-mergeado são puladas quando o mesmo login
já tem um marker de recompensa em qualquer outro lugar do repositório. Maintainers
podem intencionalmente iniciar o fluxo novamente aplicando `reward user`, mas o
workflow ainda pula um issue ou PR alvo que já contenha o mesmo marker.

Contas de bot são puladas.

## Configuração

Configure estas variables do repositório em
**Settings -> Secrets and variables -> Actions -> Variables**:

| Variable                         | Obrigatória | Propósito                                                                  |
| -------------------------------- | ----------- | -------------------------------------------------------------------------- |
| `CONTRIBUTOR_REWARD_DISCORD_URL` | Não         | URL pública de convite do Discord. Default: `https://discord.tinyhumans.ai/`. |
| `CONTRIBUTOR_REWARD_MERCH_URL`   | Não         | URL pública de claim ou redenção de merch incluída no comentário.          |
| `CONTRIBUTOR_REWARD_MESSAGE`     | Não         | Corpo customizado completo do comentário. Suporta os tokens listados abaixo. |

`CONTRIBUTOR_REWARD_MESSAGE` pode usar estes tokens:

- `{user}` - menção do GitHub, por exemplo `@octocat`;
- `{login}` - login bruto do GitHub;
- `{discord_url}` - URL configurada do Discord;
- `{merch_url}` - URL configurada de merch ou uma string vazia;
- `{reason}` - razão do trigger;
- `{target_url}` - URL da issue ou PR.

Não coloque mecânicas privadas de convite do Discord, formulários de envio,
access tokens ou outros secrets em variables do repositório usadas por este
workflow. Tudo renderizado pelo workflow é postado como um comentário público
do GitHub.

## Modelo de Segurança

O workflow usa `pull_request_target` para conseguir comentar em pull requests
de forks. Ele não pode fazer checkout nem executar código do pull request. O
workflow atual apenas lê o payload do evento do GitHub e chama APIs do GitHub
através de `actions/github-script`.

Permissões obrigatórias são limitadas a:

- `contents: read`;
- `issues: write`;
- `pull-requests: read`.

## Operação Manual

Para recompensar um contributor manualmente:

1. Abra a issue ou pull request.
2. Aplique a label `reward user`.
3. Aguarde o workflow postar o comentário de recompensa e adicionar `reward sent`.

Se as labels ainda não existirem, rode **Actions -> Contributor Rewards -> Run
workflow** uma vez em `main`.
