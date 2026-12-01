> 🇧🇷 Traduçêo pt-BR. Original: [desktop-companion.md](desktop-companion.md)

---
description: Desktop companion domain — loop de interaçêo estilo Clicky amarrando hotkey, voz, screen intelligence, LLM, TTS e pointing visual numa única experiência de produto.
icon: robot
---

# Desktop Companion (`src/arckhe-openhuman/desktop_companion/`)

O desktop companion orquestra um loop de interaçêo estilo Clicky: ativaçêo de hotkey, captura de microfone, contexto de tela, raciocínio LLM, síntese de fala e pointing visual. Reusa blocos de construçêo existentes em vez de reimplementá-los.

## Blocos de construçêo

| Módulo | O que fornece | Path |
|--------|---------------|------|
| **screen_intelligence** | Sessões de captura permission-gated, `capture_now()`, `VisionSummary`, `AppContextInfo` | `src/arckhe-openhuman/screen_intelligence/` |
| **voice** | Hotkey listener (push/tap), captura de áudio, cloud STT (Whisper), TTS (`reply_speech`) | `src/arckhe-openhuman/voice/` |
| **meet_agent** | Padrêo de orquestraçêo LLM (STT -> LLM -> TTS), packing WAV | `src/arckhe-openhuman/meet_agent/` |
| **overlay** | Superfície de UI flutuante, attention events, typewriter bubbles | `src/arckhe-openhuman/overlay/` |
| **provider_surfaces** | Fila de event de connected-app (`ingest_event`, `list_queue`) | `src/arckhe-openhuman/provider_surfaces/` |
| **accessibility** | Contexto de foreground app (`foreground_context()`) | `src/arckhe-openhuman/accessibility/` |

## Layout do módulo

```text
src/arckhe-openhuman/desktop_companion/
  mod.rs          — module exports (light)
  types.rs        — CompanionState enum, CompanionConfig, ConversationTurn, session param/result types
  session.rs      — singleton session lifecycle, state machine, TTL, conversation history
  pipeline.rs     — STT -> screen context -> LLM -> TTS -> pointing orchestration
  pointing.rs     — [POINT:x,y:label:screenN] tag parser, multi-monitor coordinate mapping
  handoff.rs      — provider-surface queue matching for connected-app actions
  bus.rs          — broadcast channel for CompanionStateChangedEvent
  schemas.rs      — RPC controllers (companion_start_session, companion_stop_session, etc.)
```

## State machine

```text
Idle -> Listening -> Thinking -> Speaking -> Pointing -> Idle
                                    |           |
                                    v           v
                                 Listening   Listening  (interrupt)

Any state -> Error -> Idle (reset)
```

Transições válidas sêo aplicadas por `session::is_valid_transition()`. Paths chave:

- **Happy path**: Idle -> Listening -> Thinking -> Speaking -> Pointing -> Idle
- **No pointing**: Thinking -> Speaking -> Idle (sem POINT tags na resposta)
- **Interrupt**: Speaking/Pointing -> Listening (usuário re-ativa hotkey)
- **Cancel**: Thinking -> Idle (usuário cancela mid-think)
- **Error recovery**: Any -> Error -> Idle

## Pipeline de interaçêo

`pipeline.rs` orquestra um único turn:

1. **Ativaçêo** — state transiciona para Listening (será dirigido pela ponte de hotkey do Tauri shell na PR 2)
2. **STT** — samples de áudio transcritas via `voice::cloud_transcribe` (Whisper)
3. **Screen context** — `accessibility::foreground_context()` para nome do app + título da janela
4. **LLM** — chat-completions via `BackendOAuthClient` com system prompt, screen context e rolling conversation history (últimos 20 turns como contexto)
5. **Parse response** — extrai `[POINT:x,y:label:screenN]` tags via `pointing::parse_and_map()`
6. **Handoff check** — escaneia resposta por provider keywords, casa contra fila `provider_surfaces`
7. **TTS** — sintetiza speech via `voice::reply_speech` (ElevenLabs)
8. **Pointing** — emite pointing targets para animaçêo overlay
9. **Retorna a Idle**

O pipeline suporta cancelamento via `CancellationToken` — o Tauri shell pode cancelar em qualquer checkpoint (entre estágios STT, LLM, TTS).

Text input também é suportado via `run_text_turn()` que pula STT.

## Lifecycle de sessêo

- **Uma sessêo por vez** — aplicado por um `Mutex<Option<CompanionSessionInner>>` process-global
- **Consent obrigatório** — `start_session` rejeita `consent=false`
- **Enforcement de TTL** — sessões auto-expiram quando `status()` detecta TTL passado
- **Conversation history** — limitada a 50 turns, mais antigos drenados em overflow

## Superfície RPC

Namespace: `companion`. Todos os métodos passam pela registry padrêo de controllers.

| Método | Descriçêo |
|--------|-----------|
| `companion_start_session` | Inicia sessêo com consent explícito + TTL opcional |
| `companion_stop_session` | Encerra a sessêo ativa |
| `companion_status` | Estado atual, info da sessêo, TTL restante |
| `companion_config_get` | Lê configuraçêo do companion |
| `companion_config_set` | Atualiza configuraçêo do companion |

## Event bus

`CompanionStateChangedEvent` é broadcasted via um channel `tokio::sync::broadcast` (mesmo padrêo de `overlay::bus`). Três variantes `DomainEvent` roteiam para o domain `"companion"`:

- `CompanionSessionStarted { session_id }`
- `CompanionStateChanged { session_id, state, previous_state }`
- `CompanionSessionEnded { session_id, reason }`

## Sistema de pointing

Respostas LLM podem embedar `[POINT:x,y:label:screenN]` tags. `pointing.rs`:

- Parseia tags via regex
- Mapeia coordenadas screen-relative para coordenadas absolutas de desktop usando `ScreenGeometry`
- Clampa coordenadas a bounds de tela
- Cai para screen 0 quando o índice está out of range
- Strip tags do display text

## Handoff de provider-surface

`handoff.rs` escaneia o clean LLM response text por provider keywords (slack, discord, telegram etc.) e os casa contra items na fila `provider_surfaces`. Quando matches sêo encontrados, `HandoffEvent`s sêo incluídos em `TurnResult` para o Tauri shell / overlay surface.

## Escopo de plataforma

- **macOS**: Suporte completo — hotkey, screen capture, pointing, TTS, overlay
- **Windows/Linux**: Parcial — hotkey funciona (rdev), screen context stubbed, sem pointing

Código platform-specific é gated com `#[cfg(target_os = "macos")]`.

## Testing

| Arquivo | Cobertura |
|---------|-----------|
| `session_tests.rs` | Session CRUD, transições de state machine, TTL, consent, conversation history |
| `pipeline_tests.rs` | Orquestraçêo de turn, cancelamento, validaçêo de input, system prompt |
| `pointing_tests.rs` | Parse de tag, mapeamento de coordenada, multi-monitor, edge cases |
| `handoff.rs` (inline) | Keyword matching, fila vazia, cobertura de provider |
| `schemas.rs` (inline) | Contagem de controller, validaçêo de campo de schema |
| `tests/json_rpc_e2e.rs` | RPC round-trip completo: start -> status -> config -> stop |
