> 🇧🇷 Traduçêo pt-BR. Original: [voice.md](voice.md)

---
description: >-
  Voz nativa — speech-to-text de entrada, text-to-speech de saída, lip-sync do mascot
  e um agente ao vivo no Google Meet que escuta e fala.
icon: microphone
---

# Voice

OpenHuman é voice-first quando você quer. STT, TTS e o agente ao vivo no Google Meet fazem parte do core, nêo de um plugin de terceiro.

## Speech-to-text

* **Hotkey** — modos push-to-talk e toggle.
* **Captura de áudio** — captura cross-platform de mic com voice-activity detection.
* **Transcriçêo em streaming** — palavras aparecem conforme você fala.
* **Filtro de alucinaçêo** — remove artefatos conhecidos ("Thanks for watching", frases induzidas por silêncio).
* **Postprocess** — pontuaçêo, capitalizaçêo, limpeza de dictation.

Dictation pode substituir o input de texto ativo no seu desktop, ou ser enviado direto para um chat com o agente.

## Text-to-speech

A fala de resposta é roteada por um modelo TTS hospedado. As respostas do agente podem ser faladas de volta numa voz que você escolhe, com timing e prosódia naturais. A seleçêo de voz é configurável por usuário, e o avatar mascot faz lip-sync ao stream de áudio via um viseme map.

## Agente ao vivo no Google Meet

A integraçêo de voz carro-chefe do OpenHuman:

* Entra em um Google Meet via webview embarcada.
* Streama áudio para STT em tempo real, transcreve todo mundo da chamada e escreve notas estruturadas na [Memory Tree](../obsidian-wiki/memory-tree.md) conforme a reuniêo avança.
* Quando você pede para falar (ou ele decide que tem algo útil a acrescentar), gera áudio pelo modelo TTS e **toca de volta para a reuniêo como um stream de câmera/mic de saída**, para que outros participantes realmente ouçam.

## Privacidade

* Captura de áudio é local. STT em streaming passa pelo backend do OpenHuman; nenhuma gravaçêo é retida além do transcript ao vivo.
* Áudio TTS é streamado e descartado — nada armazenado.
* Transcripts de meeting caem na sua memory tree local, como qualquer outra fonte.

## Veja também

* [Memory Tree](../obsidian-wiki/memory-tree.md) — onde transcripts e notas do Meet vivem.
* [Automatic Model Routing](../model-routing/) — o cérebro do Meet usa `hint:fast` para turnos conversacionais de baixa latência.
