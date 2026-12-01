> 🇧🇷 Traduçêo pt-BR. Original: [agent-harness.md](agent-harness.md)

---
description: >-
  Como um turn de agente realmente roda — o tool-call loop, dispatch de sub-agent,
  archetypes, triage, hooks e a maquinaria de cost/budget em torno deles.
icon: layer-group
---

# Agent Harness

O agent harness é o runtime que transforma uma mensagem de usuário (ou um webhook fire, ou um cron tick) numa interaçêo LLM completa usando tools. É dono do tool-call loop, dispatch de sub-agent, do pipeline trigger-triage e da hook surface ao redor deles. **Nêo** é dono do transporte HTTP de provider, implementações de tool, montagem de prompt-section nem storage de memória — esses sêo domains separados que o harness compõe.

Esta página percorre o que acontece num turn, depois faz zoom em cada peça móvel.

## O formato de um turn

Todo turn — seja o usuário acabou de digitar uma mensagem, um webhook Telegram acabou de disparar, ou um cron das 9h acabou de ticar — flui pelo mesmo lifecycle:

```
┌─ inbound ─────────────────────────────────────────────────────────┐
│ user message · channel inbound · webhook · cron · composio event │
└──────────────────────────┬────────────────────────────────────────┘
                           │
                           ▼  (apenas external triggers)
                ┌──────────────────────┐
                │   trigger triage     │  classifica → drop / notify /
                │   (small local LLM)  │  spawn reactor / spawn orchestrator
                └──────────┬───────────┘
                           │
                           ▼
            ┌──────────────────────────────┐
            │      Agent::turn()           │
            │  1. resume transcript        │
            │  2. build system prompt*     │
            │  3. inject memory context    │
            │  4. enter tool-call loop ────┼──► provider call
            │  5. dispatch tool calls  ────┼──► tool exec / sub-agent spawn
            │  6. context guard / compact  │
            │  7. stop-hook check          │
            │  8. final assistant text     │
            └──────────┬───────────────────┘
                       │ async, depois que usuário vê a reply
                       ▼
              ┌─────────────────┐
              │  post-turn      │  archivist · learning · cost log ·
              │  hooks          │  episodic memory indexing
              └─────────────────┘

* system prompt é construído apenas no primeiro turn — turns
  subsequentes reusam o prompt renderizado verbatim para o
  prefix KV-cache do backend de inferência permanecer válido.
```

O resto desta página é o mesmo diagrama, expandido.

## Sessions e `Agent::turn`

Uma **session** é a conversa viva que uma instância `Agent` está rodando. A struct `Agent` é dona de:

* O conversation history (system + user + assistant + tool messages).
* O provider client para chamar (modelo resolvido pelo [model router](../../features/model-routing/)).
* O tool registry visível ao modelo.
* Um memory loader que hidrata memórias relevantes antes de cada mensagem de usuário.
* Budgets per-turn — max tool iterations, max payload size, max USD cost.

`Agent::turn(user_message)` é o hot path. Num turn:

1. **Retoma o session transcript** se este é um processo fresh — re-carregando as mensagens exatas do provider do disco para o prefix KV-cache do backend de inferência ainda hittar.
2. **Constrói o system prompt** (apenas no primeiro turn). Puxa identity, soul, profile, memory, integrações conectadas, tools disponíveis, safety preamble — montados pelo prompt section builder.
3. **Injeta memory context** para a nova mensagem de usuário via o memory loader: chunks relevantes da [Memory Tree](../../features/obsidian-wiki/memory-tree.md), com citations anexadas para a UI mostrar proveniência.
4. **Entra no tool-call loop** (próxima seçêo).
5. **Spawna post-turn hooks** em background — o usuário recebe sua resposta antes de archivist / learning / cost logging terminarem.

O system prompt **nêo** é reconstruído em turns subsequentes. Mesmo mudanças cosméticas de byte invalidam o prefix KV-cache e forçam um full re-prefill, entêo contexto dinâmico per-turn (memory recall, snippets freshly-learned) é appended como conteúdo de mensagem visível ao usuário em vez de spliced no system prompt.

## O tool-call loop

Dentro de `Agent::turn`, o tool-call loop é o engine interno. Roda até `max_tool_iterations` rounds (default 10):

```
loop {
    1. context guard      - se history é muito grande, microcompact / autocompact
    2. stop-hook check    - budget caps, max-iterations, custom kill switches
    3. provider call      - envia messages + tool specs, streama a resposta
    4. parse response     - split assistant text de tool calls
    5. se nenhum tool call - retorna texto final
    6. execute tool calls - dispatch cada um (próxima seçêo)
    7. summarize oversize - roteia tool outputs enormes pelo summarizer agent
    8. append results     - empurra tool results no history, loop again
}
```

Toda iteraçêo emite um evento `AgentProgress` em tempo real para a UI renderizar streaming token-by-token, status "calling tool X" e updates de cost per-iteration.

### Tool dispatch e dialetos de tool-call

LLMs diferentes falam dialetos diferentes de tool-calling. O harness abstrai isso com um trait `ToolDispatcher`, que tem três implementações concretas:

* **Native** — providers com APIs first-class de tool-calling (Anthropic, OpenAI). Tool calls voltam como campos estruturados, nêo no body de texto.
* **XML** — fallback para modelos nêo treinados nativamente para tool-calling mas que podem seguir instruções. Tools sêo envolvidas em tags `<tool_call>{...}</tool_call>` no assistant text.
* **P-Format** — um formato de texto compacto usado por alguns modelos menores.

O dispatcher é selecionado per provider, o que mantém o loop em si dialect-agnostic. O mesmo código de loop dirige Claude, GPT, Gemini e um modelo Ollama local.

### Gerenciamento de contexto mid-loop

Chains longas de tool-calling podem estourar o context window. Duas camadas lidam com isso:

* **Tool-result budget** — todo tool result é checado contra um per-call byte budget. Qualquer coisa acima é hard-truncated com um marker explicativo para o modelo saber que nêo viu o output completo.
* **Microcompact / autocompact** — quando history total se aproxima do context window, o harness compacta turns mais antigos em summaries antes da próxima provider call. O history compactado mantém o system prompt e os turns mais recentes intactos (estabilidade do KV-cache) e reescreve o meio.

### Tool results oversized — o desvio do summarizer

Algumas tool calls retornam payloads enormes — uma açêo Composio despejando 200 KB de JSON, um web scrape retornando 50 KB de markdown, um `file_read` sobre um log de milhares de linhas. Hard-truncar mid-payload dropa o que cair após o cut.

Quando um tool result excede o threshold do summarizer, é roteado por um sub-agent `summarizer` dedicado antes de entrar no history do parent. O summarizer comprime o payload por um extraction contract que preserva identifiers e key facts, e o parent agent só vê o summary comprimido. Hard truncation continua sendo o backstop downstream quando summarization falha ou o payload é têo absurdamente grande que pagar por uma LLM call sobre ele nêo faz sentido econômico.

### Self-healing para comandos faltando

Quando o sub-agent code-executor roda um shell command e o runtime responde "command not found", um interceptor self-healing pega o erro, spawna um sub-agent `ToolMaker` para escrever um script polyfill para o comando faltando e retenta a call original. Há um per-command attempt cap para um comando genuinamente impossível nêo loopar para sempre.

## Sub-agents — o padrêo orchestrator

OpenHuman é **multi-agent**. O agent com quem o usuário está conversando é o **Orchestrator** — um agent senior, strategy-level que decide quando responder diretamente, quando usar uma tool direta e quando spawnar um sub-agent especialista.

### Por que multi-agent

Um único agent que sabe tudo também tem um system prompt do tamanho de um livro pequeno. Dividir trabalho entre especialistas significa:

* Cada sub-agent recebe um **narrow system prompt** com apenas as seções que precisa (identity / memory / safety preamble podem ser stripadas).
* Cada sub-agent recebe um **filtered tool registry** — o integrations agent nêo precisa de filesystem tools, o coder nêo precisa do catálogo Composio.
* Histories de sub-agent nunca vazam de volta para o parent — o parent vê um tool result compacto, nêo a conversa interna.
* Modelos mais baratos podem fazer o leaf work. O orchestrator está num modelo de reasoning forte; um research sub-agent pode estar num mais rápido e barato.

### Os archetypes embutidos

Cada archetype vive sob `agents/<name>/` com um `agent.toml` (metadata, tool scope, hint de modelo) e um prompt:

| Archetype           | Quando o orchestrator escolhe                                                           |
| ------------------- | --------------------------------------------------------------------------------------- |
| `orchestrator`      | O agent top-level. Nunca spawnado por outro orchestrator.                               |
| `planner`           | Decomposiçêo multi-step — quebrar um pedido complexo em sub-tasks ordenadas.            |
| `researcher`        | Web/doc lookups, citation hunting.                                                      |
| `code_executor`     | Escrever, rodar e debugar código no workspace.                                          |
| `critic`            | Code review, quality checks no output de outro agent.                                   |
| `summarizer`        | Comprimir tool results oversized (chamado pelo harness, geralmente nêo pelo modelo).    |
| `archivist`         | Distilaçêo de memória — o que persistir, o que esquecer.                                |
| `tool_maker`        | Self-healing — escreve polyfills para shell commands faltando.                          |
| `tools_agent`       | Especialista genérico para tasks arbitrárias tool-bound.                                |
| `integrations_agent`| Atado a um toolkit Composio específico (Gmail, GitHub, Slack…) para ações desse toolkit.|
| `trigger_triage`    | Classifica eventos externos de entrada em drop / notify / spawn-reactor / spawn-agent.  |
| `trigger_reactor`   | Reaçêo leve a um trigger triado que nêo precisa de full orchestrator turn.              |
| `morning_briefing`  | Daily digest curado rodado por cron.                                                    |
| `welcome` / `help`  | Onboarding flows.                                                                       |

Archetypes custom ship como arquivos TOML sob `$OPENHUMAN_WORKSPACE/agents/*.toml` (ou `~/.arckhe-openhuman/agents/*.toml` para especialistas user-global). Definitions custom sobrescrevem built-ins em colisêo de id.

### Rodando um sub-agent

Quando o orchestrator chama `spawn_subagent` (ou uma das tools de conveniência `delegate_*`), o runner:

1. Lê o execution context do parent de uma task-local — o provider do parent, sandbox mode, cancellation fence, transcript root.
2. Resolve o modelo do sub-agent — inline `model` override primeiro, depois config-level pins (`[orchestrator].model`, `[teams.*].lead_model`, `[teams.*].agent_model`), depois o hint do archetype ou modelo herdado do parent.
3. Filtra o tool registry do parent conforme `tools`, `disallowed_tools` e `skill_filter` da definition. Em modo `fork`, o registry completo do parent é herdado verbatim.
4. Constrói um system prompt narrow, omitindo as seções que a definition pede para stripar.
5. Roda um inner tool-call loop usando a mesma maquinaria que o parent.
6. Retorna um resultado de texto compacto. O history intra-sub-agent nunca é spliced de volta no parent — o orchestrator vê um único tool result e segue.

Para tasks que nêo precisam bloquear o turn do orchestrator, `spawn_worker_thread` roda o sub-agent em background e o orchestrator continua imediatamente.

### Spawn hierarchy e tiers

Nem todo agent tem permissêo de spawnar todo outro agent. O harness modela uma hierarquia de três tiers que espelha o split de cost / latency / depth-of-thought entre modelos:

```text
Chat        (rápido, UX-focused — ex.: orchestrator no hint `chat`)
  │
  ├─► Worker      ◄─── fast path: uma delegaçêo, leaf faz o trabalho
  │
  └─► Reasoning   (lento, deep-thinking — ex.: planner no hint `reasoning`)
        │
        └─► Worker  ◄─── deep path: reasoning decompõe, workers executam
```

Cada `AgentDefinition` carrega um campo `agent_tier` (`chat` / `reasoning` / `worker`, default `worker`). O contrato:

| Tier         | Pode spawnar      | NêO pode spawnar             | Membros típicos                                          |
| ------------ | ----------------- | ---------------------------- | -------------------------------------------------------- |
| `chat`       | `reasoning`, `worker` | outro `chat`                | `orchestrator`                                           |
| `reasoning`  | `worker`          | outro `reasoning`, qualquer `chat` | `planner` (hoje o canônico)                          |
| `worker`     | nada[^1]          | qualquer coisa               | researcher, code_executor, critic, archivist, tool_maker, integrations_agent, … |

[^1]: Skill-wildcard entries (`{ skills = "*" }`) sêo isentas porque colapsam para uma única tool `delegate_to_integrations_agent` cujo target é um worker — sêo uma surface de fan-out delegation, nêo um recursive spawn.

**Por que as regras.**
- *Chat → chat é sem sentido.* O tier chat existe para UX snappy. Um chat agent spawnando outro chat agent só dobra TTFT e queima tokens sem comprar nenhuma nova capability.
- *Reasoning → reasoning explode depth.* O tier reasoning é caro. Chains de reasoning agents tendem a re-decompor o mesmo problema e criar hierarquias descontroladas.
- *Worker → qualquer coisa mistura execuçêo e orquestraçêo.* Workers sêo leaves para o parent sempre ver um resultado compacto, nêo um transcript de nested delegations.

**Enforcement.** Duas camadas:

1. **Loader-time (estático).** [`agents::loader::validate_tier_hierarchy`](../../../src/arckhe-openhuman/agent/agents/loader.rs) roda sobre o merged registry (built-ins + workspace TOMLs) e se recusa a bootar um registry que lista uma entry same-tier ou worker-with-subagents. Archetypes built-in sêo checados em compile-test time; TOMLs shipados pelo usuário sêo checados em workspace load.
2. **Runtime depth gate (dinâmico).** Independente do tier, o sub-agent runner limita total spawn chain depth em `MAX_SPAWN_DEPTH = 3` via um task-local counter incrementado entre `run_subagent`, surfaceado como agent error `SpawnDepthExceeded`. Isso faz com que um TOML shipado pelo usuário que drope a anotaçêo de tier ainda nêo consiga recursar além de três hops.

> **Status:** o tier check loader-time, o campo `agent_tier` e o runtime depth-counter task-local estêo live. Depth é bounded tanto pelo contrato loader estático quanto pelo guard runtime `MAX_SPAWN_DEPTH = 3`.

### Especialistas toolkit-specific

Para toolkits Composio com centenas de ações (GitHub sozinho tem 500+), carregar toda açêo no tool set do sub-agent infla o prompt size. O harness ranqueia as ações do toolkit contra o prompt de task parent-refined com um filtro CPU-only barato (verb detection, token overlap, verb-alignment boost) e só carrega o top-ranked subset no sub-agent. Sem model call, pura heurística — rápido e explicável.

## Triage — lidando com triggers externos

Quando um webhook dispara, um cron tika ou um Composio event chega, o sistema nêo pode simplesmente passar direto ao orchestrator. A maioria dos triggers é ruído; alguns merecem uma notificaçêo; só uns poucos merecem um full agent turn. O **trigger-triage pipeline** é o gate.

```
TriggerEnvelope ──► run_triage ──► TriageDecision ──► apply_decision
                       │                                     │
                       │                                     ├─► drop (noise)
                       │                                     ├─► notify only
                       │                                     ├─► spawn trigger_reactor
                       │                                     └─► spawn orchestrator
                       │
                       └── small local LLM (com cloud-LLM retry fallback)
```

O evaluator é intencionalmente barato — um modelo local pequeno onde disponível, caindo para um modelo remoto no retry. A decisêo é cached para triggers idênticos nêo re-classificarem. Apenas triggers que escalam para "spawn orchestrator" passam pela maquinaria full `Agent::turn`.

## Hooks — alavancas de observability e policy

Duas surfaces de hook envolvem o loop, em pontas opostas:

### Stop hooks (mid-turn)

Stop hooks disparam **entre** iterações do tool-call loop. Sêo a alavanca de policy para budget caps, rate limits e custom kill switches. Hooks built-in:

* **Budget stop hook** — limita cumulative turn cost em USD usando o per-iteration cost accumulator.
* **Max-iterations stop hook** — limita iteration count de fora da config persistente do agent.

Um hook retornando `Stop` aborta o loop com uma razêo clara que o caller pode surfaceiar ao usuário. Stop hooks sêo distintas de interrupts (próxima seçêo): sêo policy-driven, nêo user-driven.

### Post-turn hooks

Post-turn hooks disparam **depois** que o turn completa, em background. Recebem um snapshot `TurnContext` — user message, assistant response, cada tool call com arguments e outcome, total wall-clock, iteration count, session ID. Consumidores built-in:

* **Archivist** — distila quais fatos do turn valem persistir em long-term memory.
* **Learning** — alimenta updates de reflection, tool-tracker e user-profile.
* **Cost log** — linha de cost final per-turn.
* **Episodic memory indexing** — escreve o turn na [Memory Tree](../../features/obsidian-wiki/memory-tree.md) como chunk para future recall.

Hooks rodam via `tokio::spawn`, entêo o usuário recebe sua resposta antes de qualquer um deles terminar.

## Interrupts — cancelamento graceful

Um `InterruptFence` é checado em safe points fixos no loop — antes de cada tool execution, antes de cada sub-agent spawn, antes de cada provider call. Quando o usuário aperta Ctrl+C ou envia `/stop`:

* A fence flipa.
* Cada sub-agent rodando vê a mesma flag (é shared via `Arc`) e abandona no próximo checkpoint.
* Provider streams in-flight sêo dropados.
* O archivist ainda dispara com qualquer contexto parcial que existe, para a conversa nêo ser perdida.

Interrupts sêo user-driven; stop hooks sêo policy-driven. Compartilham o encanamento subjacente "halt the loop cleanly" mas entram de lados diferentes.

## Cost accounting

Toda provider response carrega um bloco `UsageInfo` — input tokens, output tokens, cached input tokens e um `charged_amount_usd` autoritativo populado pelo backend OpenHuman. `TurnCost` soma esses entre cada provider call dentro de um turn para o harness poder:

* Emitir telemetry de cost per-iteration sobre o progress channel.
* Alimentar o budget stop hook para um turn descontrolado se cortar mid-loop.
* Logar linhas de end-of-turn cost acuradas.

Quando o backend nêo surfaceia um charged amount (builds mais antigos, providers que nêo billam por ele), uma pequena tabela per-tier rate fornece um token-rate floor estimate. Cost direto do backend sempre ganha quando disponível.

## Fork context — reuse de KV-cache entre o harness

O harness usa uma task-local `ParentExecutionContext` para threadar parent state em sub-agents sem explodir cada function signature. O mesmo padrêo carrega o sandbox mode atual, a interrupt fence e a stop-hook list. Sub-agents que herdam o provider, modelo e prompt prefix do parent conseguem **compartilhar o KV-cache prefix do parent** no backend de inferência — mensuravelmente mais barato que re-prefillar do zero.

## Recap de self-healing

Alguns sistemas adaptativos pequenos sentam em cima do main loop:

* **Self-healing para comandos faltando** — `ToolMaker` polyfills, capped retry attempts.
* **Circuit-breaker do payload summarizer** — três falhas consecutivas de sub-agent numa session desabilitam summarization, caindo para truncation.
* **Triage local-vs-remote retry** — local LLM primeiro; remote fallback em parse failure.

Nenhuma muda o formato do loop — só fazem os modos de falha comuns recuperáveis sem o usuário ter que intervir.

## Onde olhar no código

O harness vive inteiramente sob `src/arckhe-openhuman/agent/`. O README naquele diretório enumera a superfície pública; os arquivos mais load-bearing sêo:

| Arquivo / dir                  | O que vive lá                                                       |
| ------------------------------ | ------------------------------------------------------------------- |
| `harness/session/turn.rs`      | `Agent::turn` — o lifecycle descrito acima.                         |
| `harness/tool_loop.rs`         | O inner tool-call loop.                                             |
| `harness/subagent_runner/`     | `run_subagent`, fork-mode, oversized-result handoff.                |
| `harness/definition.rs`        | `AgentDefinition` — o que um archetype declara.                     |
| `harness/tool_filter.rs`       | Toolkit-action ranking para integrations sub-agents.                |
| `harness/payload_summarizer.rs`| Desvio para tool-result oversized.                                  |
| `harness/self_healing.rs`      | Interceptor de missing-command.                                     |
| `harness/interrupt.rs`         | A cancellation fence.                                               |
| `dispatcher.rs`                | Abstraçêo de tool-call dialect.                                     |
| `triage/`                      | Classificaçêo + escalation de external-trigger.                     |
| `agents/`                      | Archetypes built-in — um subdiretório por agent.                    |
| `hooks.rs` / `stop_hooks.rs`   | Surfaces de hook post-turn e mid-turn.                              |
| `cost.rs`                      | Per-turn USD/token accounting.                                      |
| `progress.rs`                  | Eventos de progress em tempo real para a UI.                        |
| `memory_loader.rs`             | Injeçêo de Memory-Tree context per user message.                    |

## Veja também

* [Architecture overview](README.md) — onde o harness senta no quadro maior.
* [Memory Tree](../../features/obsidian-wiki/memory-tree.md) — de onde o memory loader lê e onde post-turn hooks escrevem.
* [Automatic Model Routing](../../features/model-routing/) — como `model: "hint:reasoning"` resolve para provider+model concreto.
* [Native Tools - Agent Coordination](../../features/native-tools/agent-coordination.md) — a surface voltada ao usuário para `spawn_subagent`, `delegate_*`, `todo_write`.
