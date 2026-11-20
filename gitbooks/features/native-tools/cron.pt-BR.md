> 🇧🇷 Tradução pt-BR. Original: [cron.md](cron.md)

---
description: Jobs recorrentes, lembretes pontuais e runs de agente agendados — first-class.
icon: clock
---

# Cron & Agendamento

Agendamento é uma capability first-class, não uma gambiarra. O agente pode configurar jobs recorrentes ("toda quinta às 9h, resuma minha caixa de entrada"), lembretes pontuais ("me cutuca sobre isso em três horas") e runs arbitrários de agente em schedule cron.

## Ferramentas da família

| Ferramenta    | O que faz                                                            |
| ------------- | -------------------------------------------------------------------- |
| `cron_add`    | Cria um novo job agendado — expressão cron + prompt do agente.       |
| `cron_list`   | Lista jobs existentes e seus próximos horários de execução.          |
| `cron_update` | Edita um job existente — muda schedule, prompt ou estado habilitado. |
| `cron_remove` | Deleta um job.                                                       |
| `cron_run`    | Roda um job uma vez, imediatamente, independente do schedule.        |
| `cron_runs`   | Inspeciona o histórico recente — quando, quanto tempo, o que produziu. |

Há também uma tool `schedule` one-shot em [Sistema & Utilitários](system-and-utilities.md) para casos "faça isso uma vez no tempo T" que não precisam de entrada recorrente.

## Para que serve

* Digests diários / semanais entregues no seu canal de mensagens preferido.
* Polling de uma integração lenta que não envia eventos.
* Lembretes que o próprio agente é dono ("me lembra quinta de seguir com Alice").
* Pesquisa recorrente — "toda segunda, veja o que há de novo sobre este tema e me escreve um brief".

## Como amarra no resto

Cada run de cron é apenas uma invocação normal de agente, então pode usar qualquer outra tool — buscar na web, consultar a [Memory Tree](../obsidian-wiki/memory-tree.md), chamar uma [integração de terceiro](../integrations/README.md), enviar mensagem. O histórico de runs é registrado para você ver o que cada tick produziu.

## Veja também

* [Sistema & Utilitários](system-and-utilities.md) — a tool one-shot `schedule`.
* [Agent Coordination](agent-coordination.md) — para jobs que se desdobram em subagents.
