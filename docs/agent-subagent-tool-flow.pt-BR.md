> 🇧🇷 Traduçêo pt-BR. Original: [agent-subagent-tool-flow.md](agent-subagent-tool-flow.md)

# Agent / Subagent / Tool Flow

Este documento explica o fluxo de runtime atual em torno do agent harness, com ênfase em:

- como o turn do main agent executa
- como tools sêo expostas e executadas
- como `spawn_subagent` funciona
- como subagents typed vs fork diferem
- onde olhar quando debugar issues de harness e delegation

Escopo: implementaçêo Rust atual sob `src/arckhe-openhuman/agent/` e `src/arckhe-openhuman/tools/`.

## Por que isso existe

O code path é dividido em várias camadas:

- definições built-in de agent em `src/arckhe-openhuman/agent/agents/`
- harness data + plumbing task-local em `src/arckhe-openhuman/agent/harness/`
- main session lifecycle em `src/arckhe-openhuman/agent/harness/session/`
- tools de delegation em `src/arckhe-openhuman/tools/impl/agent/`
- tools `delegate_*` sintetizadas em `src/arckhe-openhuman/tools/orchestrator_tools.rs`

Se você só ler um arquivo, o sistema parece mais simples do que é. O path real de runtime cruza todos eles.

## Mapa de arquivos

### Registry e definições

- `src/arckhe-openhuman/agent/agents/loader.rs`
  Carrega agents built-in de `agent.toml` mais builders dinâmicos `prompt.rs`.
- `src/arckhe-openhuman/agent/harness/definition.rs`
  Define `AgentDefinition`, `ToolScope`, `SubagentEntry`, `PromptSource` e dados que o registry consome.
- `src/arckhe-openhuman/agent/harness/mod.rs`
  Re-exporta os entrypoints do harness.

### Main agent session

- `src/arckhe-openhuman/agent/harness/session/builder.rs`
  Constrói um `Agent`, escolhe dispatcher, aplica filtragem de tool visíveis, sintetiza tools de delegation.
- `src/arckhe-openhuman/agent/harness/session/turn.rs`
  Main turn lifecycle, execuçêo de tool, setup de contexto parent/fork, persistência de transcript, hooks pós-turn.

### Subagent path

- `src/arckhe-openhuman/tools/impl/agent/spawn_subagent.rs`
  Entrypoint runtime da tool para spawns explícitos de subagent.
- `src/arckhe-openhuman/agent/harness/fork_context.rs`
  Contexto task-local de parent e fork.
- `src/arckhe-openhuman/agent/harness/subagent_runner.rs`
  Execuçêo typed/fork de subagent, inner loop, filtragem de tools, escritas de transcript, handoff de result grande.

### Generic tool loop / bus path

- `src/arckhe-openhuman/agent/harness/tool_loop.rs`
  Loop compartilhado LLM -> tool -> tool result -> LLM usado pelo bus handler e call sites legados.
- `src/arckhe-openhuman/agent/bus.rs`
  Entrypoint native event-bus `agent.run_turn`.

## Modelo de alto nível

Existem dois tiers de execuçêo relacionados mas distintos:

1. `Agent::turn`
   Este é o runtime stateful de session. Ele owns conversation history, reuso de system prompt, loading de memory, hooks, resume de transcript e o parent context que subagents precisam.

2. `run_subagent`
   Este é um delegated run isolado. Nêo vira uma session `Agent` completa aninhada. Roda um inner loop menor e retorna um único result de texto compacto ao parent como um tool result normal.
   Todo typed subagent prompt agora também appenda um suffix compartilhado "Sub-agent Role Contract" que explicitamente declara expectativas de role de sub-agent e exige outputs concisos e synthesis-ready.

Essa distinçêo importa ao debugar. Um subagent nêo é uma segunda cópia do session runtime completo.

## Diagrama de fluxo

### Fluxo completo parent -> tool -> subagent

```text
User message
    |
    v
+---------------------------+
| Agent::turn               |
| session/turn.rs           |
+---------------------------+
    |
    | 1. resume transcript if present
    | 2. build/reuse system prompt
    | 3. load memory context
    | 4. install ParentExecutionContext task-local
    v
+---------------------------+
| Parent iteration loop     |
| provider call             |
+---------------------------+
    |
    | provider response
    v
+---------------------------+
| Parse tool calls          |
| dispatcher + parser       |
+---------------------------+
    |
    +-------------------------------+
    | no tool calls                 |
    |                               |
    v                               |
+---------------------------+       |
| Final assistant text      |       |
| appended to parent history|       |
+---------------------------+       |
    |                               |
    v                               |
Return to caller                    |
                                    |
                                    | has tool calls
                                    v
                          +---------------------------+
                          | Execute tool calls        |
                          | parent tool runtime       |
                          +---------------------------+
                                    |
                +-------------------+-------------------+
                |                                       |
                | regular tool                          | spawn_subagent
                v                                       v
      +---------------------------+         +---------------------------+
      | Tool::execute(...)        |         | SpawnSubagentTool         |
      +---------------------------+         | impl/agent/               |
                |                           | spawn_subagent.rs         |
                | result                    +---------------------------+
                v                                       |
      +---------------------------+                     | validate args
      | append tool result        |                     | lookup AgentDefinition
      | to parent history         |                     | publish spawn event
      +---------------------------+                     v
                |                           +---------------------------+
                +-------------------------->| run_subagent(...)        |
                                            | subagent_runner.rs       |
                                            +---------------------------+
                                                        |
                              +-------------------------+-------------------------+
                              |                                                   |
                              | typed mode                                        | fork mode
                              v                                                   v
                    +---------------------------+                     +---------------------------+
                    | run_typed_mode            |                     | run_fork_mode             |
                    | - resolve model           |                     | - require ForkContext     |
                    | - filter tools            |                     | - replay parent prefix    |
                    | - build narrow prompt     |                     | - reuse parent tool specs |
                    +---------------------------+                     +---------------------------+
                              |                                                   |
                              +-------------------------+-------------------------+
                                                        |
                                                        v
                                            +---------------------------+
                                            | run_inner_loop            |
                                            | subagent private loop     |
                                            +---------------------------+
                                                        |
                            +---------------------------+---------------------------+
                            |                                                       |
                            | no tool calls                                         | tool calls
                            v                                                       v
                  +---------------------------+                         +---------------------------+
                  | final child text          |                         | child executes allowed    |
                  | returned to parent tool   |                         | tools, appends results,   |
                  +---------------------------+                         | loops again               |
                                                                        +---------------------------+
                                                        |
                                                        v
                                            +---------------------------+
                                            | SpawnSubagentTool returns |
                                            | ToolResult(output)        |
                                            +---------------------------+
                                                        |
                                                        v
                                            +---------------------------+
                                            | parent appends tool       |
                                            | result to history         |
                                            +---------------------------+
                                                        |
                                                        v
                                            +---------------------------+
                                            | next parent iteration     |
                                            | synthesizes final answer  |
                                            +---------------------------+
```

### Wiring de contexto para subagents

```text
Agent::turn
    |
    +--> build ParentExecutionContext
    |      - provider
    |      - all_tools / all_tool_specs
    |      - model / temperature
    |      - memory / memory_context
    |      - connected_integrations
    |      - composio_client
    |      - tool_call_format
    |      - session lineage
    |
    +--> with_parent_context(...)
              |
              +--> any tool call inside this turn can read current_parent()
                        |
                        +--> SpawnSubagentTool
                                  |
                                  +--> run_subagent(...)
                                            |
                                            +--> typed mode uses ParentExecutionContext directly
                                            |
                                            +--> fork mode also requires current_fork()
                                                      |
                                                      +--> exact parent prompt + prefix replay
```

## Startup e Loading do Registry

Agents built-in vivem sob `src/arckhe-openhuman/agent/agents/*/` como:

- `agent.toml`
- `prompt.rs`
- opcional `prompt.md` mantido como material de referência próximo

`loader.rs` parsea cada `agent.toml`, carimba o source como builtin e instala o builder de `prompt.rs` como `PromptSource::Dynamic`.

O `AgentDefinitionRegistry` global é inicializado no startup. `spawn_subagent` depende dele. Se o registry estiver ausente, a tool retorna um erro claro em vez de tentar rodar.

Consequência importante: agent delegation é data-driven. O runtime nêo hardcoda um enum de agents built-in.

## Como uma Main Agent Session é construída

`AgentBuilder::build` em `session/builder.rs` monta:

- provider
- tool registry completo
- visible tool specs
- memory backend
- prompt builder
- dispatcher
- context manager

Dois tool sets existem no build time:

- tool registry completo: o que o runtime pode executar
- visible tool set: o que o model pode ver em seu schema/prompt

Esse split é intencional. O parent pode ter acesso a mais runtime tools do que expõe diretamente ao model.

### Synthesised delegation tools

Para agents com `subagents = [...]` em sua definition, o builder sintetiza tools `delegate_*` usando `collect_orchestrator_tools()`:

- `SubagentEntry::AgentId("researcher")` vira um `ArchetypeDelegationTool`
- `SubagentEntry::Skills({ skills = "*" })` expande para um `SkillDelegationTool` por connected integration

Essas tools sêo adicionadas à surface model-visible no build time. Sêo wrappers em torno de delegation, nêo business logic standalone.

## Main Turn Flow

`Agent::turn` em `session/turn.rs` é o main harness path.

### 1. Transcript resume e prompt bootstrap

Em uma session fresca:

- tenta resume de um transcript anterior para reuso de KV-cache
- fetch de connected integrations
- fetch de learned context
- builda o system prompt uma vez
- armazena esse system prompt como a primeira mensagem

Em turns posteriores, deliberadamente nêo rebuilda o system prompt. Byte stability é tratada como runtime invariant para prefix caching de backend.

### 2. Injeçêo de memory context

Por turn, ele pede ao memory loader contexto relevante e preprenda esse contexto à user message. Esse é parent-session behavior. Subagents nêo rodam o mesmo memory lookup path.

### 3. Parent execution context é capturado

Antes do loop começar, `Agent::turn` faz snapshot de um `ParentExecutionContext` e o instala no task-local via `with_parent_context(...)`.

Esse contexto carrega os dados que subagents precisam:

- provider
- all tools and tool specs
- model / temperature
- memory handle
- loaded memory context
- connected integrations
- composio client
- tool call format
- session / transcript lineage

Sem esse task-local, `spawn_subagent` nêo pode funcionar.

### 4. Loop iterativo de provider

Para cada iteraçêo:

- context reduction roda primeiro
- o dispatcher converte history em provider messages
- o provider é chamado
- texto de response e tool calls sêo parseados
- tool calls sêo executadas
- tool results sêo appended ao history
- o loop repete até nenhuma tool call restar

Este é o parent loop completo. Também emite progress events e drives post-turn hooks.

## Tool Execution no Parent Loop

O parent loop especial-casa delegation mas senêo trata tools genericamente.

Comportamentos core:

- tools desconhecidas ou filtered-out viram resultados de erro estruturados
- tools `CliRpcOnly` sêo bloqueadas no loop autônomo
- tools approval-gated podem ser negadas antes da execuçêo
- outputs bem-sucedidos podem ser scrubbed / compactados / sumarizados

O history do parent preserva:

- assistant tool call intent
- tool results
- final assistant response

Esse formato de history é do que a próxima iteraçêo raciocina.

## Onde `spawn_subagent` entra

A tool de delegation explícita vive em `src/arckhe-openhuman/tools/impl/agent/spawn_subagent.rs`.

Seu flow é:

1. parsea `agent_id`, `prompt`, `context` opcional, `toolkit` opcional, `mode` opcional
2. requer o `AgentDefinitionRegistry` global
3. resolve a target definition
4. roda validaçêo pre-flight para `integrations_agent`
5. publica `DomainEvent::SubagentSpawned`
6. chama `run_subagent(...)`
7. publica event completed ou failed
8. retorna o texto final do subagent como um `ToolResult` normal

Importante: o parent model nunca vê o transcript interno do subagent. Ele só vê a string de tool result final retornada por `spawn_subagent`.

## Typed vs Fork Subagents

`run_subagent` escolhe um de dois modos.

### Typed mode

Default path. Implementado por `run_typed_mode(...)`.

Behavior:

- resolve model da definition
- filtra as tools do parent para o que o child tem permissêo de usar
- builda um novo system prompt narrow
- opcionalmente injeta inherited memory context
- roda um isolated inner tool loop

Este é o path normal de specialist-agent.

### Fork mode

Path de otimizaçêo. Implementado por `run_fork_mode(...)`.

Behavior:

- requer um `ForkContext` task-local
- replays o rendered prompt exato do parent e o prefix exato de mensagens
- reuse o snapshot de tool schema do parent
- appenda só o novo fork task prompt
- roda o mesmo inner loop

Este é para reuso de prefix-cache, nêo para isolation mais estrito. É deliberadamente byte-stable e closely coupled ao shape do parent request.

## Como a Tool Filtering funciona para Subagents

Typed subagents nêo ganham um tool registry clonado. Em vez disso o runner filtra a tool list do parent por index.

Inputs de filtragem:

- `definition.tools`
- `definition.disallowed_tools`
- `definition.skill_filter`
- `SubagentRunOptions.skill_filter_override`
- `definition.extra_tools`

Regras adicionais de runtime:

- subagents non-`welcome` perdem `complete_onboarding`
- `tools_agent` strips Composio skill tools
- `integrations_agent` com um toolkit bound pode injetar tools dinâmicas per-action Composio

Os tool names permitidos viram tanto:

- a allowlist de execuçêo
- o tool catalog visível no prompt

Se o model emitir uma tool call fora dessa allowlist, o runner feeds back um result de erro e continua.

## Construçêo de Prompt para Typed Subagents

Typed mode cria um `PromptContext` e entêo faz uma de:

- `PromptSource::Dynamic`: chama o Rust prompt builder diretamente
- `PromptSource::Inline` ou `PromptSource::File`: load raw body, depois envelopa com `render_subagent_system_prompt(...)`

Flags da definition controlam quais sections standard sêo omitidas:

- `omit_identity`
- `omit_memory_context`
- `omit_safety_preamble`
- `omit_skills_catalog`
- `omit_profile`
- `omit_memory_md`

Esta é uma das principais alavancas de token-saving no harness.

## O Subagent Inner Loop

A execuçêo delegada real acontece em `run_inner_loop(...)`.

É um tool loop slim-down:

- call provider
- parse tool calls
- persist transcript após provider response
- execute tools
- append results
- persist transcript novamente
- para em final text ou max iterations

Retorna:

- final output text
- iteration count
- aggregated usage

Diferente do parent `Agent::turn`, nêo owns o broader session lifecycle.

## Special cases do Integrations Agent

`integrations_agent` é o subagent path mais tricky.

### Toolkit gate em `spawn_subagent`

Se `agent_id == "integrations_agent"`:

- `toolkit` é mandatório
- o toolkit precisa existir na allowlist
- se existe mas nêo está conectado, a tool retorna uma success message explicando que authorization é required

Isso intencionalmente nêo é sempre tratado como uma hard tool failure, porque integrations desconectadas sêo um state user-facing, nêo necessariamente um runtime error.

### Override de text-mode

Em `run_inner_loop`, `integrations_agent` com tool specs força text mode em vez de native tool calling.

Por quê:

- JSON schemas Composio grandes podem estourar limites de grammar/context do provider

O que muda:

- tool specs sêo omitidas do API payload
- instruções estilo XML de tool sêo injetadas no system prompt
- o runner parsea blocos `<tool_call>...</tool_call>` de plain text
- tool results em text mode sêo fed back como uma user message contendo tags `<tool_result>`

Se um delegated integration run parece diferente de native-tool runs, geralmente é por isso.

### Cache de handoff de result grande

Para runs de `integrations_agent` toolkit-scoped, tool results oversized podem ser substituídos por placeholders e stashed em um `ResultHandoffCache` in-memory.

O child pode entêo chamar `extract_from_result(result_id, query)` para fazer follow-up questions targeted contra o payload cached.

Isso nêo é o mesmo que generic payload summarization. É um path de progressive-disclosure específico para delegated tool outputs oversized.

## Shape de Result Parent -> Subagent -> Parent

Conceitualmente o data flow é:

1. parent model emite `spawn_subagent(...)`
2. tool runtime executa o delegated subagent loop
3. subagent finaliza com um final text output
4. `spawn_subagent` retorna esse text como seu tool result
5. parent history recebe o tool result
6. parent model ganha outra iteraçêo e sintetiza a answer user-facing

O parent nêo absorve o trace de reasoning interno do child nem o full message history. Só o compact final output cruza a boundary.

## Bus Path vs Session Path

Existem dois entrypoints externos para manter direito.

### `Agent::turn`

Usado para full stateful sessions. Este é o harness mais rico.

### `agent.run_turn` via `src/arckhe-openhuman/agent/bus.rs`

Este native event-bus handler chama `run_tool_call_loop(...)` diretamente usando payloads Rust owned.

Suporta:

- provider reuse
- tool filtering
- per-turn extra tools
- progress streaming

Mas nêo cria um full `Agent` session object. Se você está debugando channel-dispatch behavior, essa distinçêo importa.

## Checklist de Debug

### 1. Confirme em qual execution tier você está

Pergunte primeiro:

- full `Agent::turn` session?
- bus `agent.run_turn` path?
- explicit `spawn_subagent` tool?
- synthesised `delegate_*` tool levando a `spawn_subagent`?

Se você confundir esses, logs vêo parecer contraditórios.

### 2. Cheque registry state

Se delegation falha muito cedo, confirme:

- `AgentDefinitionRegistry::init_global(...)` rodou no startup
- o target agent id existe
- workspace overrides nêo shadowou a expected built-in definition

### 3. Cheque task-local availability

Se `run_subagent` errora com missing context:

- `NoParentContext` significa que a tool rodou fora de um parent turn
- `NoForkContext` significa que fork mode foi requested mas o fork snapshot nunca foi instalado

Esses sêo wiring issues, nêo prompt issues.

### 4. Cheque tool visibility vs tool execution

Uma tool pode existir no parent registry mas ainda ser invisível para um child devido a:

- `ToolScope` nomeado
- `disallowed_tools`
- `skill_filter`
- welcome-only stripping
- toolkit narrowing

Se o model diz "Unknown tool" ou "not available to this sub-agent", inspecione filtering primeiro.

### 5. Cheque transcript artifacts

Subagents persistem transcripts por iteraçêo usando o parent session lineage mais uma child session key. Isso é útil para debugar partial runs e crashes durante tool execution.

Parent sessions e subagents nêo escrevem identical transcript shapes, entêo compare like with like.

### 6. Cheque o provider mode

Se tool calling está malformed, verifique se o run usou:

- native tools
- p-format / xml instructions
- integrations-agent text mode

O parser e message shape diferem.

## Log Prefixes úteis

Esses prefixes sêo as âncoras de grep mais úteis:

- `[agent_loop]`
- `[agent]`
- `[tool-loop]`
- `[spawn_subagent]`
- `[subagent_runner]`
- `[subagent_runner:typed]`
- `[subagent_runner:fork]`
- `[subagent_runner:text-mode]`
- `[subagent_runner:handoff]`
- `[orchestrator_tools]`
- `[agent::bus]`
- `[transcript]`

## Melhores Tests Existentes para Ler Primeiro

Para end-to-end harness behavior:

- `src/arckhe-openhuman/agent/harness/session/tests.rs`
  - `turn_dispatches_spawn_subagent_through_full_path`
  - `turn_dispatches_spawn_subagent_in_fork_mode`

Para runner behavior em isolation:

- tests de `src/arckhe-openhuman/agent/harness/subagent_runner.rs`
  - typed mode retorna texto
  - inclusêo/omissêo de memory-context
  - tool filtering
  - one-tool execution
  - blocked tool recovery
  - fork prefix replay
  - missing parent/fork context errors

Para orchestration-tool synthesis:

- tests de `src/arckhe-openhuman/tools/orchestrator_tools.rs`

Para generic parent loop behavior:

- `src/arckhe-openhuman/agent/tests.rs`

## Common Failure Modes

### Subagent nunca inicia

Geralmente um de:

- registry nêo inicializado
- `agent_id` inválido
- missing parent context
- missing fork context

### Subagent inicia mas nêo consegue chamar tools esperadas

Geralmente um de:

- tool filtered out por definition scope
- `skill_filter` ou toolkit override estreitou demais
- tool é `CliRpcOnly`
- dynamic integration tools nêo foram injetadas porque o toolkit/client state estava ausente

### Integrations agent se comporta diferente de outros agents

Geralmente esperado. Pode estar em text mode e pode estar usando o oversized-result handoff cache.

### Parent parece "perder" child reasoning

Esperado. Só o final output do child é retornado para o parent. Internal child history fica isolada.

## Modelo Mental Prático

O modelo mental mais seguro é:

- o parent session é o durable conversation runtime
- tools sêo a execution boundary
- subagents sêo implementações de tool que por acaso rodam seu próprio mini LLM loop
- fork mode é um path de cache-optimization, nêo uma feature diferente de produto
- `integrations_agent` é um delegated runtime especial com extra provider e payload safeguards

Se você debugar a partir desse modelo, o codebase atual faz muito mais sentido.
