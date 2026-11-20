> 🇧🇷 Tradução pt-BR. Original: [WEEKLY-CODE-REVIEW.md](WEEKLY-CODE-REVIEW.md)

# Relatório Semanal de Code-Review

Agregação agendada de sinais de saúde de código de evolução lenta, que o CI por PR
não pega.

## O que roda

Workflow: [`.github/workflows/weekly-code-review.yml`](../.github/workflows/weekly-code-review.yml).
Script: [`scripts/weekly-code-review.sh`](../scripts/weekly-code-review.sh).

O agregador atualmente coleta:

| Check           | Fonte                              | O que captura                                     |
| --------------- | ---------------------------------- | ------------------------------------------------- |
| Código não usado | `pnpm exec knip` (em `app/`)       | Arquivos, exports, dependencies e types não usados |
| Advisories Rust | `cargo audit` em core + Tauri shell | Advisories publicados do RustSec contra `Cargo.lock` |
| Backlog de TODOs | `grep` em `src/` + `app/src/`      | Drift de `TODO` / `FIXME` / `XXX` / `HACK`        |

Cada sub-check é **best-effort**: uma tool ausente ou falha transiente é
reportada inline no Markdown, não é fatal. Uma lane inteira ficar vermelha nunca
impede o restante do relatório de ser produzido.

## Schedule + trigger manual

- Cron: toda segunda-feira às **06:00 UTC** (`0 6 * * 1`).
- Manual: **Actions → Weekly Code Review → Run workflow**.
- Concurrency: uma execução por vez; triggers subsequentes entram em fila em vez de cancelar.

## Saídas

1. **Tracking issue** — criada fresh a cada execução, com label `weekly-code-review`.
   Reports abertos anteriores são fechados com um comentário "superseded", para
   que a triagem do maintainer mostre apenas a semana mais recente.
2. **Artifact** — `weekly-code-review-<run-id>` com:
   - `report.md` — o corpo legível por humano também usado para a issue.
   - `report.json` — digest machine-readable (outputs parseados dos checks) para
     qualquer tooling downstream.
     Retenção: 90 dias.

## Rodando localmente

A partir da raiz do repo:

```bash
bash scripts/weekly-code-review.sh            # escreve em weekly-code-review-out/
bash scripts/weekly-code-review.sh ./out      # diretório custom
```

Dependências: `pnpm` para knip, `cargo-audit` para advisories Rust, `python3`
para o shaping de JSON. Tools ausentes são puladas com uma nota no relatório.

## Triagem de um relatório

- **Código não usado** — findings do knip são sugestões; cheque o arquivo linkado
  antes de deletar. Deleções legítimas vão num PR `chore(cleanup)`.
- **Advisories Rust** — bump da crate afetada (`cargo update -p <crate>` para
  patch, ou pin de workaround) e re-rode `cargo audit` localmente.
- **Backlog de TODOs** — o contador é um sinal de direção, não um action item
  por si só. Observe tendência crescente ao longo de semanas sucessivas.

## Desabilitando / overrides

- **Skip pontual** — cancele a execução agendada na aba Actions.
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
  seria ruído, não sinal.
