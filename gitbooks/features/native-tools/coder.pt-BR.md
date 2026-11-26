> 🇧🇷 Traduçêo pt-BR. Original: [coder.md](coder.md)

---
description: Toolset completo para trabalhar em codebases reais — read, write, edit, search, git, lint, test.
icon: code
---

# Coder

A família coder é o que torna o OpenHuman um parceiro de coding viável em vez de uma janela de chat que *finge* conhecer a codebase.

## Ferramentas da família

| Ferramenta       | O que faz                                                            |
| ---------------- | -------------------------------------------------------------------- |
| `file_read`      | Lê um arquivo (com números de linha, tipo `cat -n`).                 |
| `file_write`     | Escreve um novo arquivo.                                             |
| `edit_file`      | Edits direcionadas — match-and-replace com checagens de unicidade estritas. |
| `apply_patch`    | Aplica um unified diff.                                              |
| `glob_search`    | Encontra arquivos por padrêo glob.                                   |
| `grep`           | Busca estilo Ripgrep pela árvore.                                    |
| `list_files`     | Percorre uma árvore de diretórios.                                   |
| `read_diff`      | Diff entre dois arquivos ou revisões.                                |
| `git_operations` | Status, diff, log, blame, branch, commit.                            |
| `run_linter`     | Roda o linter do projeto.                                            |
| `run_tests`      | Roda o comando de teste do projeto.                                  |
| `csv_export`     | Exporta resultados de query como CSV.                                |

## Por que sêo nativas, nêo apenas shell

Uma shell tool com `cat`/`sed`/`awk` poderia *tecnicamente* fazer tudo isso. As tools nativas existem porque:

* Edits passam por checagem de unicidade, entêo o agente nêo pode atropelar a linha errada por acidente.
* Reads voltam com números de linha aos quais o agente pode se referir em follow-ups.
* Operações git parseiam saída em dados estruturados, em vez de deixar o agente raspar porcelain.
* Runs de lint e teste sêo plugados aos comandos reais do projeto, nêo a chutes genéricos.

## Escopo de workspace

Tools de filesystem respeitam uma fronteira de workspace — o agente nêo pode ler ou escrever fora dela sem permissêo explícita. Mesma fronteira que o resto do app usa para `OPENHUMAN_WORKSPACE`.

## Veja também

* [Sistema & Utilitários](system-and-utilities.md) — `shell`, `node_exec`, `npm_exec` para o resto do dev loop.
* [Coordenaçêo de Agentes](agent-coordination.md) — `todo_write`, `spawn_subagent` para refactors maiores.
