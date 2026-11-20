> 🇧🇷 Tradução pt-BR. Original: [README.md](README.md)

---
description: >-
  A face on-screen do OpenHuman, um mascot de desktop que fala, reage, entra
  nas suas reuniões e pensa em background mesmo quando você não está olhando.
icon: face-smile
---

# O Mascot

OpenHuman tem rosto. O mascot é um personagem animado que vive no seu desktop e age como a superfície visível do agente — o que está dizendo, no que está pensando, quando está idle, quando está ocupado, quando tem algo para te contar.

Não é um enfeite cromado. O mascot é plugado às mesmas peças que o resto do agente: voz, memória, o [subconscious loop](../subconscious.md) e a [integração Google Meet](../native-tools/voice.md). Quando o agente fala, o mascot é quem está falando; quando o agente está pensando, o mascot é quem está pensando.

## O que faz

### Fala e faz lip-sync com a própria voz

Quando o agente responde, o áudio é gerado por um modelo TTS hospedado e streamado para seus alto-falantes. Ao mesmo tempo, o mascot dirige um viseme map contra o áudio para que os formatos da boca casem com as palavras saindo. Não há um vídeo "talking head" separado — o mesmo stream de áudio que você ouve é o que dirige a animação.

Veja [Native Voice](../native-tools/voice.md) para o encanamento de speech-to-text, text-to-speech e meeting sobre o qual o mascot cavalga.

### Entra nas suas reuniões, como participante real

O mascot é a integração de voz carro-chefe do OpenHuman. Pode entrar em uma chamada Google Meet como participante real: ouve todo mundo, faz notas na sua [Memory Tree](../obsidian-wiki/memory-tree.md), fala de volta na chamada quando tem algo a dizer e canaliza sua própria face animada na reunião como o feed da câmera.

Este é o caso de uso headline e tem sua própria página, veja [Meeting Agents](meeting-agents.md).

### Se move e reage ao ambiente

O mascot tem estados de humor (idle, thinking, listening, talking, surprised, dreaming) e transiciona entre eles com base no que o agente está fazendo. Quando você começa a digitar, ele muda para uma pose de listening. Quando o modelo está raciocinando, mostra isso. Quando uma chamada de tool retorna algo notável, reage. Quando você para de interagir por um tempo, deriva para idle.

Depois que um turno termina, o mascot desktop também lê o cue de conversa que chega junto com o resultado do chat. Um cue de sucesso produz um pequeno acknowledgement feliz, incerteza produz um acknowledgement confuso, e warnings ou desfechos falhos produzem um acknowledgement preocupado. Se nenhum cue forte está presente, mantém o acknowledgement calmo existente pós-turno e cai para idle.

A intenção é se sentir vivo, não animado-em-trilhos.

### Lembra de você

O mascot é a parte visível de um agente que tem a [Memory Tree](../obsidian-wiki/memory-tree.md) por baixo. Lembra do que vocês conversaram, quem são as pessoas da sua vida, o que está aberto no seu prato, o que foi decidido e o que está pendente, através de cada source conectada. Quando te cumprimenta de manhã, não está começando do zero.

Essa memória é o que torna a personalidade consistente ao longo de semanas e meses. O mascot com quem você fala hoje sabe o que o mascot com quem você falou terça passada sabe.

### Pensa em background — o subconsciente

Mesmo quando você parou de digitar, o mascot continua pensando. O [Subconscious Loop](../subconscious.md) é um tick de background que:

* Carrega suas tasks pendentes e metas ambientes.
* Lê o estado atual do seu workspace e memória recente.
* Decide o que fazer sobre cada uma (executar autonomamente, segurar ou escalar para você por approval).
* Escreve o desfecho de volta em um activity log que você pode auditar.

Então quando você volta à mesa, o mascot pode já ter rascunhado o e-mail, atualizado o dashboard ou enfileirado a pergunta que precisa te fazer. O rosto na tela é o que fez o trabalho.

### Sonha

Quando você fica fora tempo suficiente, o mascot entra em estado de dreaming. Dreaming é o passe de consolidação offline do agente — destila os chunks do dia em summaries de horizonte mais longo, atualiza topic trees para as entidades que esquentaram, faz emergir padrões que não couberam em nenhuma source única. O mascot anima diferente enquanto sonha para você notar de relance: não está idle, está processando.

Quando você volta, os sonhos já foram dobrados na Memory Tree. O mascot acorda mais esperto do que foi dormir.

## Por que ter mascot afinal?

A maioria dos assistentes é um input de texto piscando. Tudo bem para uma ferramenta. Não está bem para algo que deve estar ao seu lado o dia inteiro, com memória persistente da sua vida, agindo em seu nome.

O mascot existe porque:

* **Presença bate painéis.** Um rosto para olhar de relance te diz, em um frame, se o agente está ocupado, idle, sonhando ou tentando chamar sua atenção.
* **Faz chamadas de voz parecerem conversa.** Um feed de câmera de um personagem animado fazendo lip-sync com a própria fala é uma experiência diferente de uma voz robótica com um tile preto.
* **Personalidade é uma superfície de UX.** Um personagem consistente na tela é mais fácil de confiar, conversar e perdoar quando erra do que uma API sem rosto.

## Veja também

* [Meeting Agents](meeting-agents.md) — o mascot no Google Meet: ouvindo, falando, animando, usando tools.
* [Native Voice](../native-tools/voice.md) — o encanamento STT / TTS sobre o qual o mascot cavalga.
* [Memory Tree](../obsidian-wiki/memory-tree.md) — o que o mascot lembra e como.
* [Subconscious Loop](../subconscious.md) — no que pensa enquanto você está fora.
* [Chromium Embedded Framework](../../developing/cef.md) — o pipeline câmera-para-Meet (referência developer).
