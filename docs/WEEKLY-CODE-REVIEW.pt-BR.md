> 🇧🇷 Traduçêo pt-BR. Original: [WEEKLY-CODE-REVIEW.md](WEEKLY-CODE-REVIEW.md)

# Relatório Semanal de Code-Review

Agregaçêo agendada de sinais de saúde de código de evoluçêo lenta, que o CI por PR
nêo pega.

## O que roda

Workflow: [`.github/workflows/weekly-code-review.yml`](https://linnoff88-dev.github.io/arckhe-openhuman/).
Script: [`scripts/weekly-code-review.sh`](../scripts/weekly-code-review.sh).

O agregador atualmente coleta:

| Check           | Fonte                              | O que captura                                     |
| --------------- | ---------------------------------- | ------------------------------------------------- |
| Código nêo usado | `pnpm exec knip` (em `app/`)       | Arquivos, exports, dependencies e types nêo usados |
| Advisories Rust | `cargo audit` em core + Tauri shell | Advisories publicados do RustSec contra `Cargo.lock` |
| Backlog de TODOs | `grep` em `src/` + `app/src/`      | Drift de `TODO` / `FIXME` / `XXX` / `HACK`        |

Cada sub-check é **best-effort**: uma tool ausente ou falha transiente é
reportada inline no Markdown, nêo é fatal. Uma lane inteira ficar vermelha nunca
impede o restante do relatório de ser produzido.

## Schedule + trigger manual

- Cron: toda segunda-feira às **06:00 UTC** (`0 6 * * 1`).
- Manual: **Actions → Weekly Code Review → Run workflow**.
- Concurrency: uma execuçêo por vez; triggers subsequentes entram em fila em vez de cancelar.

## Saídas

1. **Tracking issue** — criada fresh a cada execuçêo, com label `weekly-code-review`.
   Reports abertos anteriores sêo fechados com um comentário "superseded", para
   que a triagem do maintainer mostre apenas a semana mais recente.
2. **Artifact** — `weekly-code-review-<run-id>` com:
   - `report.md` — o corpo legível por humano também usado para a issue.
   - `report.json` — digest machine-readable (outputs parseados dos checks) para
     qualquer tooling downstream.
     Retençêo: 90 dias.

## Rodando localmente

A partir da raiz do repo:

```bash
bash scripts/weekly-code-review.sh            # escreve em weekly-code-review-out/
bash scripts/weekly-code-review.sh ./out      # diretório custom
```

Dependências: `pnpm` para knip, `cargo-audit` para advisories Rust, `python3`
para o shaping de JSON. Tools ausentes sêo puladas com uma nota no relatório.

## Triagem de um relatório

- **Código nêo usado** — findings do knip sêo sugestões; cheque o arquivo linkado
  antes de deletar. Deleções legítimas vêo num PR `chore(cleanup)`.
- **Advisories Rust** — bump da crate afetada (`cargo update -p <crate>` para
  patch, ou pin de workaround) e re-rode `cargo audit` localmente.
- **Backlog de TODOs** — o contador é um sinal de direçêo, nêo um action item
  por si só. Observe tendência crescente ao longo de semanas sucessivas.

## Desabilitando / overrides

- **Skip pontual** — cancele a execuçêo agendada na aba Actions.
- **Pausa indefinida** — comente o bloco `schedule:` em
  `.github/workflows/weekly-code-review.yml`. `workflow_dispatch` continua funcionando.
- **Aposentar** — delete o workflow + `scripts/weekly-code-review.sh` e
  remova a label `weekly-code-review`. Nenhum outro código referencia eles.

## Intencionalmente fora de escopo no primeiro corte

- npm audit: a saída do `audit` do Yarn v1 é bagunçada e barulhenta; revisitar
  quando o projeto migrar para Yarn berry ou adotar `audit-ci` / a action de
  dependency review do GitHub.
- Diff de bundle-size: precisa de uma baseline para fazer sentido; workflow separado.
- Review assistido por AI: CodeRabbit já roda por PR; duplicar semanalmente
  seria ruído, nêo sinal.
