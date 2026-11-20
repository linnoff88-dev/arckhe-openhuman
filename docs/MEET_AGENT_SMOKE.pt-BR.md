> 🇧🇷 Tradução pt-BR. Original: [MEET_AGENT_SMOKE.md](MEET_AGENT_SMOKE.md)

# Meet-agent live loop — runbook de smoke test

Validação end-to-end de que o agent ouve, pensa e fala numa
chamada real do Google Meet. Dois laptops é o mais fácil (Laptop A roda
OpenHuman + entra no Meet como o agent; Laptop B é o host humano que cria
a chamada e ouve a voz do agent).

## Pre-flight

1. Faça sign in no OpenHuman para que um session token de backend exista. Sem
   ele, todos os três estágios de brain (STT/LLM/TTS) silenciosamente fazem
   fallback para stubs e você só ouvirá um tom de 200 ms — útil para smoke de
   plumbing mas não o loop real.
2. Garanta que o submódulo vendorado `tauri-cef` esteja em
   `feat/openhuman-audio-handler` (ou qualquer branch que carregue o módulo
   `audio` — veja `app/src-tauri/vendor/tauri-cef`).
3. `pnpm tauri dev` na raiz do repo.

## Passos

1. **Laptop B**: crie uma chamada Meet em <https://meet.google.com/new>,
   fique no lobby.
2. **Laptop A**:
   - Abra OpenHuman → Intelligence → Calls.
   - Cole a URL do Meet, set o display name (ex.: "OpenHuman Agent").
   - Clique *Join*.
   - Uma janela CEF dedicada abre. A barra de título lê
     "Meet — OpenHuman Agent".
3. **Laptop B**: admita o agent do lobby.
4. Confirme que as live captions do Meet estão ligadas. A ponte de captions auto-clica
   "Turn on captions" até ~30 vezes durante o primeiro minuto; se o
   botão não for achado (Meet UI muda), habilite CC manualmente.
5. Fale uma frase de wake-word no mic da chamada. Exemplos:
   - "Hey, OpenHuman — remember to email Bob about the launch."
   - "Hey OpenHuman, follow up with the design team next week."

   O agent deve responder com um ack curto enlatado ("Got it.",
   "Noted.", "Adding that.", "On it." ou "Captured.") roteado de volta
   para o áudio do Meet.

## O que observar

### Listen path (captions Meet → agent)

- O CEF audio handler / path de STT Whisper **não** é o listen path
  da chamada live; não espere log lines `cef stream start` ou `push_listen_pcm`
  (esses módulos são mantidos na tree como `_legacy_listen` para um
  opt-in futuro).

- Faça tail dos file logs (`~/Library/Application Support/OpenHuman/logs/`):

  ```text
  [meet-audio] inject reload requested session=…
  [meet-audio] bridge alive info={"installed":true,"sample_rate":16000,…}
  [meet-audio] captions drained count=N request_id=…
  [meet-agent-rpc] wake word fired request_id=… speaker=…
  [meet-agent] caption turn start request_id=… prompt_chars=…
  [meet-agent] caption turn done request_id=… reply_chars=… synth_samples=…
  ```

- Se `captions drained` nunca loga, a ponte de captions não achou
  a region de caption do Meet — ou CC está off (auto-enable falhou) ou
  Meet mudou o DOM e o seletor `aria-label="Captions"`
  precisa ser atualizado em `captions_bridge.js`. Confirme via o console da
  página embutida: `window.__openhumanCaptionsBridgeInfo()` — o
  field `region_found` deve ser `true` uma vez que captions estejam on.

### Speak path (agent → Meet)

- Inspecione o console da página Meet embutida (right-click → Inspect; ou
  conecte via a porta CDP 19222 no Laptop A): você deve ver
  `[openhuman-audio-bridge] feed failed: …` só em erros.
- Rode `window.__openhumanAudioBridgeInfo()` no console:

  ```json
  { "installed": true, "sample_rate": 16000, "audio_context_state": "running",
    "next_start_time": 12.3, "destination_track_count": 1 }
  ```

- **Laptop B**: você deve ouvir a reply do agent através do Meet, com
  o tile do agent acendendo o indicator "speaking".

### Mascot webcam

- Laptop B vê o SVG do mascot OpenHuman no tile do agent.
  Confirma que `--use-file-for-fake-video-capture` continua ativo (o
  speak path não quebra isso).

## Coisas que NÃO devem acontecer

- Prompt macOS de screen recording / permissão de microphone.
- Prompt macOS para instalar um system audio driver / kext.
- O indicator de mic da window principal do OpenHuman ligando (nós tap o
  áudio do CEF no nível do renderer, não via o mic do OS).

## Common failure modes

| Sintoma | Causa provável | Fix |
| --- | --- | --- |
| Heard event vazio / "STT failure" | Sem session de backend | Sign in |
| Spoke event presente, sem áudio no Laptop B | Bridge install falhou | Cheque `Page.reload` errored — devtools network |
| 1× turn dispara, depois nada | Flag `in_utterance` do VAD travada | Procure por events `EndOfUtterance`; pode precisar de um hangover maior |
| Áudio "robot voice" | Mismatch de sample-rate — bridge diz 16000 mas TTS deu outro rate | Confirme que o request `output_format=pcm_16000` foi honrado |
| `cef stream error` repetido | Renderer crashou | Cheque logs Chromium no data dir meet-call |

## Cleanup

- Feche a window meet-call. O handler de window-destroyed tear down
  `meet_audio` (drop do registration do audio handler → silencia
  captura imediatamente, sinaliza o speak pump → exits) e chama
  `openhuman.meet_agent_stop_session`, que loga os totais listened/spoken.
- O per-call data dir é wipado automaticamente.
