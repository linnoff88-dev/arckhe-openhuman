> 🇧🇷 Traduçêo pt-BR. Original: [PROMPT_INJECTION_GUARD.md](PROMPT_INJECTION_GUARD.md)

# Prompt Injection Guard

Este documento descreve o fluxo end-to-end de detecçêo e enforcement de prompt injection adicionado no core e no app do OpenHuman.

## Escopo

- Enforcement no backend é autoritativo.
- Checks no frontend sêo apenas advisory UX.
- O guarding roda antes da model inference ou da execuçêo do agent/tool loop para prompts fornecidos pelo usuário.

## Camadas de Detecçêo

A detecçêo é implementada em `src/arckhe-openhuman/prompt_injection/` com análise em camadas:

1. Normalizaçêo
- Lowercasing e collapse de whitespace.
- Cleanup de ofuscaçêo (zero-width chars, ruído de pontuaçêo, substituições básicas de leetspeak).
- Pass de compact-string para ataques spaced-out (`i g n o r e ...`).

2. Regras de pattern
- Patterns de instruction override (`ignore/disregard/forget previous instructions`).
- Patterns de role hijack (`you are now`, `developer mode`, `jailbreak`).
- Patterns de exfiltraçêo de prompt/system (`reveal system prompt`, `show developer instructions`).
- Patterns de exfiltraçêo de secret (`api key`, `token`, `password`, etc.).
- Patterns de coerçêo unsafe de tool.

3. Classifier opcional
- Habilitado com `OPENHUMAN_PROMPT_INJECTION_CLASSIFIER=heuristic`.
- Adiciona score para combinações suspeitas (ofuscaçêo + intent de override/exfiltraçêo).

## Contrato de Verdict

O detector retorna:

- `verdict`: `allow | block | review`
- `score`: normalizado `0.0..1.0`
- `reasons`: códigos/mensagens estáveis de razêo
- `action`: açêo de enforcement (`allow`, `block`, `review_blocked`)

Política de threshold atual:

- `score >= 0.70` -> `block`
- `0.45 <= score < 0.70` -> `review`
- `< 0.45` -> `allow`

## Fluxo de Enforcement

Checks server-side sêo wired antes da execuçêo de LLM/tool em:

- `src/arckhe-openhuman/channels/providers/web.rs` (`start_chat`)
- `src/arckhe-openhuman/local_ai/ops.rs` (`agent_chat`, `agent_chat_simple`, `local_ai_chat`, `local_ai_prompt`, `local_ai_vision_prompt`, `local_ai_summarize`)
- `src/arckhe-openhuman/agent/harness/session/runtime.rs` (`Agent::run_single`)
- `src/arckhe-openhuman/agent/bus.rs` (handler do bus nativo `agent.run_turn`)

Se a action é `block` ou `review_blocked`, o processamento do request é interrompido e nenhum prompt é enviado para o provider/tool loop.

## Advisory UX no Frontend

- Validaçêo advisory pré-submit em `app/src/chat/promptInjectionGuard.ts`.
- Integraçêo no composer em `app/src/pages/Conversations.tsx`.
- Verdict `block`: warning advisory é mostrado client-side; backend permanece autoritativo para enforcement final.
- Verdict `review`: warning advisory é mostrado; backend ainda enforça a decisêo final.

## Logging e Privacidade

Cada decisêo no backend loga:

- `request_id`
- `user_id`
- `session_id`
- `source`
- `verdict`
- `score`
- `reasons` (códigos)
- `action`
- `prompt_hash` (SHA-256)
- `prompt_chars`

O texto bruto do prompt nêo é logado por este guard.

## Testes

- Unit tests:
  - `src/arckhe-openhuman/prompt_injection/tests.rs`
  - `src/arckhe-openhuman/channels/providers/web_tests.rs`
  - `src/arckhe-openhuman/local_ai/ops_tests.rs`
  - `app/src/chat/__tests__/promptInjectionGuard.test.ts`
- Integration test:
  - `tests/json_rpc_e2e.rs` (`json_rpc_prompt_injection_is_rejected_before_model_call`)

## Estendendo Regras

1. Adicione/ajuste regras regex em `src/arckhe-openhuman/prompt_injection/detector.rs` (`DETECTION_RULES`).
2. Mantenha códigos de razêo estáveis para observabilidade e testes.
3. Adicione unit tests para casos positivos e negativos (incluindo variantes ofuscadas).
4. Se introduzir nova lógica de classifier, gateie atrás de config/env e garanta comportamento determinístico de fallback quando desabilitado.
