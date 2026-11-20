> 🇧🇷 Tradução pt-BR. Original: [agent-coordination.md](agent-coordination.md)

---
description: Ferramentas que o agente usa para planejar, delegar e pedir ajuda.
icon: sitemap
---

# Coordenação de Agentes

Além de fazer o trabalho, o agente tem ferramentas para *organizar* o trabalho — planejar jobs multi-etapa, delegar para especialistas, spawnar subagents e pausar para perguntar ao usuário quando algo é genuinamente ambíguo.

## Ferramentas da família

| Ferramenta              | O que faz                                                                                       |
| ----------------------- | ----------------------------------------------------------------------------------------------- |
| `todo_write`            | Mantém uma lista estruturada de TODOs ao longo de uma tarefa longa. Marcadas como done conforme avança. |
| `spawn_subagent`        | Inicia um agente novo com sua própria janela de contexto para uma subtarefa autocontida.        |
| `spawn_worker_thread`   | Trabalho em background que não precisa bloquear a conversa principal.                           |
| `delegate`              | Passa uma tarefa a um especialista (ex.: um arquétipo com prompts/tools/permissões diferentes). |
| `archetype_delegation`  | Roteia para um arquétipo nomeado — coder, researcher, planner etc.                              |
| `skill_delegation`      | Entrega para uma [skill](../integrations/README.md#skills) instalada no workspace.              |
| `ask_clarification`     | Pausa e faz uma pergunta precisa ao usuário em vez de adivinhar.                                |
| `plan_exit`             | Sai de uma fase de planejamento e começa a executar.                                            |
| `check_onboarding_status` / `complete_onboarding` | Condiciona comportamento ao status de onboarding do usuário.    |

`spawn_subagent` e chamadas de delegação de arquétipo aceitam um campo `model` opcional para um pin exato de modelo one-off. Se omitido, o harness usa pins por agente em nível de config quando presentes e, caso contrário, cai nos hints normais de model-routing.

## Por que são ferramentas, não comportamento implícito

Tarefas longas desmoronam quando o agente tenta manter tudo na mesma cabeça. Dividir trabalho via TODOs e subagents significa:

* Cada subagent ganha contexto limpo — menos tokens, menos distrações.
* A thread principal mantém uma visão de alto nível do progresso.
* Falhas em um galho não envenenam o resto.

Pedir clarificação também é uma tool, de propósito: torna "eu deveria perguntar ao usuário" uma decisão *visível* à qual o agente pode ser direcionado, não um comportamento emergente.

## Veja também

* [Coder](coder.md) — o que um subagent arquétipo coder tipicamente usa.
* [Subconscious Loop](../subconscious.md) — a thread de agente em background sempre ligada.
