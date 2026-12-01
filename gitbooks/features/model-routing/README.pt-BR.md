> 🇧🇷 Traduçêo pt-BR. Original: [README.md](README.md)

---
description: >-
  Uma subscription, vários modelos. Tasks escolhem seu modelo via prefixos de hint:
  reasoning vai para um modelo forte, paths fast para um rápido, vision para vision.
icon: route
---

# Automatic Model Routing

Partes diferentes de um agente querem modelos diferentes. Long reasoning quer um modelo de fronteira. Chamadas rápidas "conserta este typo" querem um fast e barato. Vision quer um modelo de vision. OpenHuman lida com isso por meio de um **router provider** embutido para você nunca ter que pensar nisso.

## Como uma requisiçêo é roteada

O parâmetro model em qualquer chat call pode tomar uma de duas formas:

- **Nome concreto de modelo** — ex.: `anthropic/claude-sonnet-4`. Roteia para o provider default com aquele modelo exato.
- **Prefixo de hint** — ex.: `hint:reasoning`. Procura o hint na route table e resolve para um par `(provider, model)`.

```rust
// src/arckhe-openhuman/providers/router.rs
fn resolve(&self, model: &str) -> (usize, String) {
    if let Some(hint) = model.strip_prefix("hint:") {
        if let Some((idx, resolved_model)) = self.routes.get(hint) {
            return (*idx, resolved_model.clone());
        }
    }
    (self.default_index, model.to_string())
}
```

O router envolve vários providers pré-criados (Anthropic, OpenAI, Google, Groq etc.) e escolhe o certo por requisiçêo. Hints podem ser remapeados em runtime sem reiniciar o core.

## Hints comuns

| Hint | Alvo típico | Quando é usado |
| --- | --- | --- |
| `hint:reasoning` | Um modelo de reasoning forte | Planejamento multi-step, math, turnos code-heavy |
| `hint:fast` | Um modelo fast/barato | UI helpers, autocompletes, chamadas pequenas de classificaçêo |
| `hint:vision` | Um modelo vision-capable | Screenshots, anexos de imagem, OCR |
| `hint:summarize` | Um modelo bom em compressêo | Memory tree summary builders |
| `hint:code` | Um modelo tunado para código | Turnos do coder nativo |

Os mappings exatos sêo configuráveis; os defaults vêm com routes sensatos por provider.

## Uma subscription

Routing acontece atrás de uma única subscription OpenHuman. Você nêo carrega API keys separadas para Anthropic, OpenAI, Google etc. — o backend faz brokering do acesso, e o router escolhe a certa por task. Essa é a promessa "uma subscription, muitos providers" do README, concretizada.

## Sobrescrevendo routes

- **Globalmente** — config TOML (struct `Config` em `src/arckhe-openhuman/config/schema/types.rs`) pode fornecer uma route table custom no startup.
- **Por chamada** — passe um nome concreto de modelo (sem prefixo `hint:`) e o router cai no provider default com aquele modelo exato.
- **Para uma skill** — skills podem pinar um hint ou um modelo no seu manifest.

## Pins de modelo por agente

Sub-agentes também podem pinar um modelo exato sem desabilitar routing automático para o resto do app. Use isso quando um orquestrador ou team lead precisar de um modelo mais forte, enquanto agentes folha de alto volume devem ficar num mais barato.

Inline calls ganham para uma delegaçêo:

```json
{
  "agent_id": "researcher",
  "model": "anthropic/claude-sonnet-4",
  "prompt": "Collect source notes for the launch memo."
}
```

Defaults persistentes vivem em `config.toml`:

```toml
[orchestrator]
model = "anthropic/claude-sonnet-4"

[teams.research]
lead_model = "openai/gpt-5.1"
agent_model = "groq/llama-3.1-8b-instant"

[teams.code]
agent_model = "qwen/qwen3-coder"
```

Ordem de resoluçêo:

1. Inline `model` em `spawn_subagent` ou uma chamada de delegaçêo de arquétipo.
2. `[orchestrator].model` ou `[teams.<team>]` / aliases embutidos como `[teams.research]` e `[teams.code]`.
3. O hint de modelo do próprio arquétipo e a route table normal.

Para `[teams.*]`, `lead_model` se aplica a agentes que podem delegar e `agent_model` a workers folha. Se só um está set, o harness cai nele para ambos os papéis.

## Por que isto nêo é só "model switcher"

Routing nêo é um dropdown de UI. O próprio agent loop emite hints baseado no que está prestes a fazer. Você nêo escolhe o modelo; a *task* escolhe. Essa é a diferença entre "multi-model" e "smart routing".

## Veja também

- [Smart Token Compression](../token-compression.md) — o que torna chamadas grandes de reasoning afford-áveis.
- [Native Tools](../native-tools/README.md) — chamadas diferentes de tool indicam routes diferentes.
- [Local AI (optional)](local-ai.md) — hints leves de chat podem rodar on-device.
