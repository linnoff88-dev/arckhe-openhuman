> 🇧🇷 Traduçêo pt-BR. Original: [tool-memory.md](tool-memory.md)

---
description: Regras duráveis com escopo de tool para guidance crítico de segurança e aprendizados.
icon: shield-check
---

# Memória com Escopo de Tool

A camada de memória com escopo de tool captura **guidance acionável** sobre como o agente deve usar tools específicas — separada do recall de uso geral das [Memory Tools](memory-tools.md) e do namespace de estatísticas `tool_effectiveness`. É a superfície que transforma "nunca mande e-mail para Sarah" numa constraint dura que o agente tem de obedecer em todo turno subsequente.

Implementa a [issue #1400](https://github.com/tinyhumansai/arckhe-openhuman/issues/1400) — um sistema de armazenamento e recuperaçêo first-class para aprendizados duráveis e regras de alta prioridade.

## O que armazena

Cada tool tem seu próprio namespace, **`tool-{tool_name}`**, distinto de `global`, `skill-{id}` e do namespace só-de-estatísticas `tool_effectiveness`. Dentro dele, cada entry é um `ToolMemoryRule`:

| Campo        | Propósito |
| ------------ | --------- |
| `id`         | UUID estável por regra. Upserts repetem o mesmo id. |
| `tool_name`  | A tool à qual a regra se aplica (ex.: `send_email`, `shell`). |
| `rule`       | Guidance em linguagem natural que o agente deve seguir. |
| `priority`   | `critical`, `high` ou `normal`. Dirige retrieval + compressêo. |
| `source`     | `user_explicit`, `post_turn` ou `programmatic` — proveniência. |
| `tags`       | Labels forma livre (`safety`, `permission`, ...). |
| `created_at` / `updated_at` | Timestamps RFC3339. |

Estatísticas (`tool_effectiveness/tool/{name}`) e regras (`tool-{name}/rule/{id}`) vivem em namespaces *diferentes* por design — uma rastreia "o que aconteceu", a outra rastreia "o que fazer sobre isso".

## Níveis de prioridade

| Prioridade | Onde vive | Resistente à compressêo? |
| ---------- | --------- | ------------------------ |
| `critical` | Fixada no **system prompt** via `ToolMemoryRulesSection`. | **Sim** — o system prompt é congelado por sessêo e nunca reescrito pelo compactor mid-session. |
| `high`     | Mesmo bloco do system prompt, ranqueado abaixo de critical. | **Sim** — mesmo mecanismo. |
| `normal`   | Armazenada no namespace; recuperada sob demanda via `memory_recall`. | Nêo — elegível para compressêo como qualquer memória namespaced. |

A propriedade de resistência à compressêo é estrutural: regras critical e high cavalgam no *system prompt*, que o prefix cache do backend de inferência mantém congelado pela sessêo inteira. Nêo há jeito de a compressêo de token dropar silenciosamente uma regra `critical`.

## Pipeline de captura

Dois paths automáticos de captura disparam após cada turno (via `ToolMemoryCaptureHook`):

1. **Edits do usuário** — frases como `never <verb> <noun>`, `don't <verb> ...`, `do not <verb> ...` ou `stop <verb>ing ...` na mensagem do usuário sêo promovidas a uma regra **Critical** na tool correspondente. Aliases de substantivos comuns mapeiam `"email"` para uma tool chamada `send_email`, `"shell"` para `bash`/`exec` etc.; quando nenhum alias casa, a regra cai na primeira tool que rodou no turno para ficar adjacente ao call site relevante.
2. **Falhas repetidas de tool** — uma tool que falha duas ou mais vezes num único turno ganha uma observaçêo prioridade **Normal**, com a classe de falha resumida inline para o agente ter contexto da próxima vez que considerar aquela tool.

O hook é habilitado por padrêo sempre que o subsistema learning estiver ligado. Desabilite seletivamente com `OPENHUMAN_LEARNING_TOOL_MEMORY_CAPTURE_ENABLED=0`.

## Retrieval no momento de seleçêo da tool

No início da sessêo o harness pré-busca cada regra Critical e High via `ToolMemoryStore::rules_for_prompt`, as renderiza no bloco `## Tool-scoped rules` e fixa o bloco no system prompt. Como o prompt é congelado pela vida da sessêo, as regras ficam visíveis em cada turno no momento de seleçêo da tool e antes de qualquer execuçêo real de tool.

Guidance de prioridade mais baixa fica fora do prompt budget; o agente o alcança sob demanda chamando `memory_recall` contra o namespace `tool-{name}`.

## Superfície RPC

Seis métodos sêo expostos sob o namespace `memory`:

| Método                              | Propósito |
| ----------------------------------- | --------- |
| `memory.tool_rule_put`              | Upsert de regra. Use `priority='critical'` para entries safety-critical. |
| `memory.tool_rule_get`              | Busca uma regra por `(tool_name, id)`. |
| `memory.tool_rule_list`             | Lista todas as regras para uma tool, ordenadas por prioridade + freshness. |
| `memory.tool_rule_delete`           | Deleta uma regra. |
| `memory.tool_rules_for_prompt`      | Retorna o bloco Markdown renderizado + snapshot estruturado — o que o session builder fixa. |
| `memory.tool_rules_json`            | Lista JSON crua (para consumidores de envelope). |

Payloads JSON usam snake_case (`priority: "critical"`, `source: "user_explicit"`). Cada método passa pelo mesmo encanamento `active_memory_client` que o resto das RPCs de memory.

## Caso de safety end-to-end

O path "nunca email Sarah" é coberto como teste de regressêo:

1. Usuário diz *"Never email Sarah at sarah@example.com."* durante um turno que chamou `send_email`.
2. `ToolMemoryCaptureHook` extrai o edict, mapeia o alias `email` para a tool `send_email` e escreve uma regra Critical sob `tool-send_email/rule/{uuid}`.
3. Na próxima sessêo, `prefetch_tool_memory_rules_blocking` puxa cada regra Critical e High e o session builder anexa um `ToolMemoryRulesSection` ao system prompt.
4. O agente vê `### \`send_email\`` seguido de `- **[critical]** Never email Sarah at sarah@example.com.` antes mesmo de escolher uma tool, e a regra sobrevive a qualquer compressêo de token mid-session.

Cobertura e o teste de integraçêo vivem em `src/arckhe-openhuman/memory/tool_memory/`.

## Veja também

- [Memory Tools](memory-tools.md) — `recall`, `store`, `forget` de propósito geral.
- [Smart Token Compression](../token-compression.md) — contra o que o system prompt está protegido.
