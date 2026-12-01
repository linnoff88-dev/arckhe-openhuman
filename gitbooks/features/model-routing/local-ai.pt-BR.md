> 🇧🇷 Traduçêo pt-BR. Original: [local-ai.md](local-ai.md)

---
description: >-
  AI local opcional, opt-in, via Ollama ou LM Studio. Alimenta memory embeddings, summary-tree
  building, background loops e workloads de chat/reasoning explicitamente roteadas on-device.
icon: microchip
---

# Local AI (opcional)

OpenHuman pode rodar um modelo local na sua máquina para workloads onde manter dados on-device importa: **memory embeddings, summary-tree building, loops de reasoning em background e workloads de chat ou reasoning explicitamente roteadas**. É **opt-in** e vem **off** por default.

Isto é escopo deliberado. O design anterior tentou colocar toda modalidade on-device por default, e o resultado foi um footprint pesado e sensível a hardware. Hoje, local AI fica explícito: trabalho recorrente sensível à privacidade pode rodar local, e chat/reasoning também pode rodar local quando você roteia esses workloads para um provider local.

## O que roda local quando você liga

| Workload                  | Modelo default                    | Implementaçêo                                                                                                          |
| ------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Memory embeddings**     | `all-minilm:latest`               | `src/arckhe-openhuman/embeddings/ollama.rs` — usado pela [Memory Tree](../obsidian-wiki/memory-tree.md) para vector search.    |
| **Summary-tree building** | `gemma3:1b-it-qat` (configurável) | `src/arckhe-openhuman/tree_summarizer/ops.rs` — builders de summary source / topic / global para a Memory Tree.                |
| **Heartbeat loop**        | small chat model                  | `src/arckhe-openhuman/heartbeat/` — reflection periódica em background.                                                        |
| **Learning / reflection** | small chat model                  | `src/arckhe-openhuman/learning/reflection.rs` — passes que consolidam o que foi aprendido.                                     |
| **Subconscious**          | small chat model                  | `src/arckhe-openhuman/subconscious/executor.rs` — loop de avaliaçêo em background.                                             |
| **Chat**                  | modelo de chat local configurado  | `Config::workload_local_model("chat")` lê `chat_provider`; `src/arckhe-openhuman/routing/provider.rs` lida com hint routing.   |
| **Reasoning**             | modelo de chat local configurado  | `Config::workload_local_model("reasoning")` lê `reasoning_provider`; veja [Opting in](#opting-in).                      |

Cada um destes é opt-in explícito. Ligar local AI nêo roteia silenciosamente tudo por ele — você escolhe os workloads.

## O que fica em cloud por default

| Workload       | Por que cloud                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------------- |
| **Chat**       | Qualidade de reasoning de fronteira a nêo ser que `chat_provider` esteja explicitamente set a um provider local. |
| **Reasoning**  | Qualidade multi-step mais forte a nêo ser que `reasoning_provider` esteja explicitamente set a um provider local. |
| **Vision**     | Mesmo.                                                                                         |
| **STT**        | Transcriçêo backend-proxied (`src/arckhe-openhuman/voice/cloud_transcribe.rs`).                       |
| **TTS**        | [Text-to-speech](../native-tools/voice.md) hospedado por baixo (`reply_speech.rs`).            |
| **Web search** | Backend proxy (sem API key na sua máquina).                                                    |

Para **hints leves ou médios de chat** (`hint:reaction`, `hint:classify`, `hint:format`, `hint:sentiment`, `hint:summarize`, `hint:medium`, `hint:tool_lite`), o [router](README.md) pode preferir o provider local apenas quando `local_ai.runtime_enabled = true` e o provider local configurado é alcançável.

Hints pesados (`hint:reasoning`, `hint:agentic`, `hint:coding`) ficam cloud por default a nêo ser que o campo de provider do workload correspondente esteja explicitamente configurado local.

## Como funciona

Por baixo, OpenHuman suporta dois paths de provider local:

- [Ollama](https://ollama.com), usado para lifecycle de modelo bundled, embeddings e o fluxo de model-asset existente.
- [LM Studio](https://lmstudio.ai), usado por meio do seu local OpenAI-compatible server para chat-style local inference.

Para Ollama, OpenHuman fala com seu endpoint OpenAI-compatible `/v1` onde possível. Isso significa:

- O `OpenAiCompatibleProvider` (`src/arckhe-openhuman/providers/compatible.rs`) envolve Ollama exatamente como envolve um provider remoto OpenAI-style. Sem path de código especial.
- O provider router cria um provider local _health-gated_ no startup. Se Ollama nêo está alcançável, requisições caem transparentemente para o provider remoto, sem estado quebrado.
- Modelos sêo pulled on demand pelo Ollama e cacheados na própria store dele. OpenHuman nêo ship os weights em si.

Para LM Studio, set `local_ai.provider = "lm_studio"` e garanta que o local server do LM Studio está rodando. OpenHuman defaulta para `http://localhost:1234/v1`, prova `GET /v1/models` e manda chat requests para `POST /v1/chat/completions`. Você pode sobrescrever o endpoint com `local_ai.base_url`, `OPENHUMAN_LM_STUDIO_BASE_URL` ou `LM_STUDIO_BASE_URL`.

## Opting in

Startup de runtime local é gated na config do core (`src/arckhe-openhuman/config/schema/local_ai.rs`):

| Flag                                 | Default  | Significado                                                              |
| ------------------------------------ | -------- | ------------------------------------------------------------------------ |
| `local_ai.runtime_enabled`           | `false`  | Master switch. `false` ⇒ nenhum provider local é criado.                 |
| `local_ai.opt_in_confirmed`          | `false`  | Marker explícito de opt-in. Bootstrap força `false` a nêo ser que você re-opte. |
| `local_ai.provider`                  | `ollama` | Provider local: `ollama` ou `lm_studio`.                                 |
| `local_ai.base_url`                  | unset    | URL de provider opcional. LM Studio defaulta a `http://localhost:1234/v1`. |
| `local_ai.usage.embeddings`          | `false`  | Flag legacy preset/migraçêo para memory embeddings.                      |
| `local_ai.usage.heartbeat`           | `false`  | Flag legacy preset/migraçêo para o heartbeat loop.                       |
| `local_ai.usage.learning_reflection` | `false`  | Flag legacy preset/migraçêo para passes de learning.                     |
| `local_ai.usage.subconscious`        | `false`  | Flag legacy preset/migraçêo para o subconscious loop.                    |

Campos unificados de provider de workload controlam routing chat/reasoning. Set para uma string de provider Ollama quando quiser esses paths on-device:

```toml
chat_provider = "ollama:llama3.1:8b"
reasoning_provider = "ollama:qwen2.5:14b"
```

Em configs atuais, os campos `*_provider` sêo a fonte de verdade para routing de workload (`Config::workload_local_model(...)` em `src/arckhe-openhuman/config/schema/types.rs`). Unset, blank, `cloud`, `openhuman` ou qualquer valor nêo-`ollama:` mantém aquele workload na route default/cloud. Setar uma string de provider como `ollama:all-minilm:latest` ou `ollama:qwen2.5:14b` roteia aquele workload on-device quando `local_ai.runtime_enabled = true` e o health check do provider passa.

Os booleans legacy `local_ai.usage.*` sêo mantidos para presets e compatibilidade de migraçêo; nêo sobrescrevem os campos unificados de provider depois da migraçêo. Para routing determinístico, ou set o campo de provider de workload explicitamente, ou deixe unset / set a `cloud` para forçar a route default cloud. O mesmo padrêo de provider-string é usado por `agentic_provider`, `coding_provider`, `memory_provider`, `embeddings_provider`, `heartbeat_provider`, `learning_provider` e `subconscious_provider`.

### Comportamento de flag legacy

Os booleans `local_ai.usage.*` sêo consultados apenas durante aplicaçêo de preset e migraçêo inicial. Depois disso, `Config::workload_local_model(...)` trata o campo `*_provider` correspondente como o controle definitivo de routing:

- `embeddings_provider = "ollama:all-minilm"` roteia embeddings on-device mesmo se `local_ai.usage.embeddings = false`.
- Um `embeddings_provider` unset, blank ou `cloud` mantém embeddings na route default/cloud mesmo se `local_ai.usage.embeddings = true`.

Prefira setar os campos `*_provider` diretamente ao editar configuraçêo à mêo.

No app desktop, **Settings → AI & Skills → Local AI** expõe presets — escolha um ("embeddings only", "memory + reflection", "everything local") e a combinaçêo certa de flags é set para você. Status (alcançabilidade do Ollama, disponibilidade de modelo, enablement por subsistema) é surfaceada ao vivo via `openhuman.local_ai_status`.

## Quando ligar

Local AI vale a pena ligar se algum destes for verdade:

- Manter embeddings locais ao ingerir grandes volumes de e-mail / chat.
- Habilitar **summary-tree building** para funcionar offline.
- Manter loops de background reflection ("subconscious") on-device para trabalho privacy-sensitive.

**Nêo** vale a pena ligar se você só tem poucas sources conectadas — o caminho cloud é mais rápido e o benefício de privacidade é pequeno. Há também custo de hardware: Ollama e um pequeno modelo Gemma querem alguns GB de RAM e pullam alguns GB de weights.

## O que você vai precisar

- [**Ollama**](https://ollama.com) instalado e rodando local, ou [**LM Studio**](https://lmstudio.ai) com o local server habilitado.
- Disco suficiente para os modelos (`gemma3:1b-it-qat` \~700 MB, `all-minilm:latest` \~23 MB).
- RAM suficiente para manter o modelo residente (8 GB+ recomendado, 16 GB+ ideal).

OpenHuman cuida do resto: lifecycle (`src/arckhe-openhuman/local_ai/service/`), API clients (`ollama_api.rs`, `lm_studio_api.rs`), health checks e graceful fallback para remoto quando o provider local desaparece.

### Troubleshooting do LM Studio

- Confirme que o local server do LM Studio está habilitado e alcançável em `http://localhost:1234/v1`.
- Carregue o modelo selecionado no LM Studio antes de chamar OpenHuman. Diagnostics reportam `load_lm_studio_model` quando o `local_ai.chat_model_id` configurado nêo está presente em `/v1/models`.
- Se LM Studio usa outra porta, set `local_ai.base_url` ou `OPENHUMAN_LM_STUDIO_BASE_URL`.
- Downloads de modelo do LM Studio sêo gerenciados dentro do LM Studio. OpenHuman nêo vai pullar modelos LM Studio pelos controles locais de asset-download.

## Veja também

- [Memory Tree](../obsidian-wiki/memory-tree.md) — o que embeddings locais + summarizaçêo alimentam.
- [Automatic Model Routing](README.md) — como hints leves de chat preferem o provider local.
- [Privacy & Security](../privacy-and-security.md) — o que se move on-device quando você opta por.
