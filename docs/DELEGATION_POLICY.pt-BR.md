> 🇧🇷 Traduçêo pt-BR. Original: [DELEGATION_POLICY.md](DELEGATION_POLICY.md)

# Política de Delegaçêo

## Quando delegar vs. agir diretamente

O orchestrator segue uma política direct-first. Este documento codifica a árvore de decisêo de quatro níveis que o orchestrator aplica a cada mensagem do usuário.

## Tier 1 — Responder diretamente (sem tools)
Aplicar quando: conversa casual, perguntas factuais simples, confirmações, pedidos de esclarecimento, contexto já presente no system prompt.
Custo: 0 tokens (apenas output).
Regra: se você consegue responder sem chamar nenhuma tool, faça isso.

## Tier 2 — Usar uma tool direta
Aplicar quando: a tarefa precisa de uma tool mas nêo de execuçêo especializada (consulta de horário, leitura/escrita de memória, agendamento cron, estado do workspace, listagem de conexões).
Custo: 1 tool call + overhead de parse (~200-400 tokens).
Regra: prefira `current_time`, `cron_*`, `memory_*`, `memory_tree`, `read_workspace_state`, `composio_list_connections`, `ask_user_clarification`.

## Tier 3 — Spawn de um sub-agent (inline)
Aplicar quando: a tarefa requer execuçêo especializada (escrever código, crawlear docs, rodar shell, chamar integraçêo externa) que o orchestrator nêo consegue fazer diretamente.
Custo: turn completo de sub-agent (~1-5k tokens dependendo do archetype).
Regra: faça spawn do archetype mais restrito que consegue completar a tarefa. Prefira spawn inline (`spawn_worker_thread` sem thread dedicada) para tarefas que completam em <5 turns.

## Tier 4 — Spawn de uma worker thread dedicada
Aplicar quando: a tarefa é longa (>5 turns estimados), produz um transcript grande, ou o usuário quer explicitamente que seja rastreada como uma thread separada.
Custo: o mesmo do Tier 3, mas a thread pai nêo é inundada.
Regra: use `spawn_worker_thread` e devolva um resumo breve para a thread pai. Nêo encadeie workers (workers nêo podem fazer spawn de workers).

## Anti-padrões a evitar
- Fazer spawn de um sub-agent para responder uma pergunta cujo contexto o orchestrator já tem.
- Delegar uma tool call para um sub-agent quando `current_tier <= 2` se aplica.
- Usar `spawn_subagent` quando `delegate_{archetype}` cobre a tarefa — tools `delegate_*` carregam a definiçêo completa do archetype e têm filtragem de tools pré-configurada corretamente.
- Passar a conversa inteira do pai como contexto para um sub-agent — passe apenas o recorte relevante para a tarefa.
