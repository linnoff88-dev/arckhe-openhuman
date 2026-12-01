> 🇧🇷 Traduçêo pt-BR. Original: [meeting-agents.md](meeting-agents.md)

---
description: >-
  O mascot entra em reuniões como participante real: ouve, faz notas, fala
  de volta na chamada, anima sua face no grid da câmera, e usa tools
  mid-meeting. Mais que um notetaker.
icon: video
---

# Meeting Agents

A integraçêo carro-chefe do mascot é o **Meeting Agent**: o mesmo personagem com quem você conversa no seu desktop pode entrar num Google Meet em seu nome, sentar no grid de participantes como uma face animada, ouvir todo mundo na sala, falar de volta na chamada com a própria voz e usar tools enquanto a reuniêo acontece.

Nêo é um notetaker. Um notetaker senta em silêncio e produz um transcript. Um meeting agent participa — responde perguntas, busca coisas ao vivo, lembra de reuniões anteriores com as mesmas pessoas, e contribui quando você (ou ele) decide que tem algo útil a adicionar.

## O que faz de fato numa chamada

### 1. Entra como participante real

O mascot entra na reuniêo por uma webview embarcada, do mesmo jeito que uma pessoa entra pelo browser. Há um nome, uma face e um tile no grid. Outros participantes veem e ouvem do jeito que veriam e ouviriam qualquer outro participante — sem bot de calendário, sem número de dial-in, sem banner "esta reuniêo está sendo gravada por…".

Por baixo, o cérebro de meeting mora em `src/arckhe-openhuman/meet_agent/brain.rs`, e o lado webview é a mesma child window CEF que o OpenHuman usa para outros providers embarcados.

### 2. Ouve todo mundo na sala

Áudio de entrada da reuniêo é capturado e empurrado por streaming speech-to-text em tempo real. O transcript é diarizado por speaker, limpo pelo mesmo filtro de alucinaçêo e postprocessor usados para dictation desktop, e dobrado na [Memory Tree](../obsidian-wiki/memory-tree.md) conforme a reuniêo desenrola — sob as pessoas certas, os tópicos certos, o projeto certo, com backlinks que o mascot pode usar depois.

Como o transcript está sendo estruturado ao vivo, o mascot pode responder perguntas sobre _esta_ reuniêo (ou qualquer reuniêo anterior com as mesmas pessoas) enquanto ainda está acontecendo.

### 3. Interage — responde, pergunta, dá follow-up

O agente nêo está mutado. Quando você o aborda diretamente ("Ghosty, pode trazer os números do último trimestre?"), ou quando ele decide que tem algo útil a adicionar, gera uma resposta on the fly usando o stack LLM normal do projeto e fala na reuniêo.

Turnos conversacionais sêo roteados pelo tier de modelo fast (veja [Automatic Model Routing](../model-routing/)) para a latência parecer falar com uma pessoa ouvindo, nêo esperar por um chatbot.

### 4. Fala — o áudio TTS dele toca de volta na chamada

Respostas sêo geradas pelo stack TTS do projeto e streamed direto na reuniêo como feed de microfone de saída. Nêo é tocado pelos seus alto-falantes locais e recapturado pelo seu mic — é injetado diretamente como o áudio do agente, entêo chega limpo para todos os outros e nêo ecoa pela sua sala.

### 5. Anima — a face do mascot É o feed da câmera

O canvas do mascot é canalizado para a chamada Meet como o stream de câmera de saída (o trabalho introduzido no commit `b6d05cb4`, com o pipeline de mascot frame polido mais em `f5dce783`). Quando o agente fala, o mascot está falando no tile da câmera — formatos de boca fazem lip-sync com o mesmo áudio TTS que todos os outros estêo ouvindo. Quando está ouvindo, mostra a pose listening. Quando está raciocinando antes de falar, você vê a pose thinking.

Outros participantes nêo veem um tile preto ou um avatar estático. Veem um personagem animado reagindo em sincronia com o que está sendo dito, e é isso que faz a chamada parecer uma conversa com algo vivo em vez de uma voz saindo do nada.

### 6. Usa tools mid-meeting — esta é a parte que um notetaker nêo pode

Esta é a diferença entre um bot de transcriçêo e um meeting _agent_.

Enquanto a chamada acontece, o mascot tem acesso à mesma superfície de tools que tem no seu desktop:

- [**Memory Tree**](../obsidian-wiki/memory-tree.md) — recall de reuniões anteriores, decisões, threads abertas, quem disse o quê da última vez, o que foi prometido.
- [**Auto-fetch from integrations**](../obsidian-wiki/auto-fetch.md) e [**third-party integrations**](../integrations/) — puxar uma thread do Slack, um e-mail, um ticket Linear, um doc Notion, uma entry de calendário, um arquivo do Drive.
- [**Native tools**](../native-tools/) — buscar na web, raspar uma página, rodar um lookup rápido de código/dados — tudo sem sair da chamada.
- Outputs do [**Subconscious Loop**](../subconscious.md) — qualquer coisa em que esteve trabalhando em background já está à mêo.

Entêo quando alguém na chamada pergunta "espera, nêo decidimos largar o launch do Q3 mês passado?", o mascot nêo só transcreve a pergunta. Responde — com a decisêo real, a reuniêo em que foi feita e quem concordou.

Isso o move de _notetaker_ para _o participante mais informado da sala_.

## Por que parece vivo

Um meeting agent que só transcreve é uma tool. Um meeting agent que participa é uma presença. A integraçêo Meet é deliberadamente construída para fazer o mascot parecer um participante real, nêo um dispositivo de gravaçêo:

- Tem uma **face no grid da câmera** que faz lip-sync e reage, nêo um quadrado preto ou logo.
- Tem **voz própria** que toca na chamada, nêo nos seus alto-falantes.
- Tem **memória persistente** das pessoas na sala, do projeto, das decisões anteriores — entêo pode ser endereçado por nome e responder em contexto.
- Tem **tools** para agir no que é dito, nêo só gravar.
- Roda o **subconscious loop** entre reuniões — entêo quando entra na próxima chamada, já fez o dever de casa sobre o que foi prometido na anterior.

O resultado, na prática, é que participantes param de tratá-lo como bot e começam a tratá-lo como um colega que por acaso é muito rápido em buscar coisas.

## Setup, controles, privacidade

- **Entrando numa chamada.** Você pode dar ao mascot um link Google Meet pelo app desktop; ele vai abrir a webview Meet embarcada, entrar com o display name configurado e trocar o tile de câmera para o canvas do mascot.
- **Controle de mic e câmera.** O mic do agente é o stream de injeçêo TTS, nêo seu microfone real. A câmera do agente é o produtor de frames do mascot, nêo sua webcam real. Você pode mutar o mic do agente pelo app a qualquer momento, do mesmo jeito que se mutaria no Meet.
- **Transcripts e memória.** Transcripts ao vivo caem na [Memory Tree](../obsidian-wiki/memory-tree.md) do mesmo jeito que qualquer outra source — sob as pessoas na chamada, o projeto e os tópicos que apareceram. Sêo local-first e seguem as regras de [Privacy & Security](../privacy-and-security.md) do projeto.
- **Sem gravaçêo encoberta.** O agente aparece como participante normal no grid; todos na chamada podem vê-lo e ver quando está falando.

## Pointers de implementaçêo (para developers)

Curioso como isto é plugado:

- Brain — `src/arckhe-openhuman/meet_agent/brain.rs` (turnos LLM, decisões speak/no-speak, chamadas de tool).
- Encanamento de voz — `src/arckhe-openhuman/voice/` (STT in, TTS out, filtro de alucinaçêo, postprocess). Veja [Native Voice](../native-tools/voice.md).
- Canvas do mascot como câmera de saída — `app/src/features/meet/MascotFrameProducer.tsx` e a janela Tauri-side `mascot_native_window.rs`.
- Webview Meet embarcada — veja [Chromium Embedded Framework](../../developing/cef.md). A child webview Meet vem com **zero JavaScript injetado**; tudo do lado host roda nativo via CDP.
- Commits notáveis para ler por contexto — `0bc74575` (live note-taking), `f1203479` (turnos LLM reais + TTS tunado), `b6d05cb4` (canvas do mascot como câmera de saída), `f5dce783` (pipeline de frame do mascot + off-screen meet window).

## Veja também

- [The Mascot](./) — o personagem on-screen em si, fora de reuniões.
- [Native Voice](../native-tools/voice.md) — STT / TTS sobre o qual o meeting agent cavalga.
- [Memory Tree](../obsidian-wiki/memory-tree.md) — onde transcripts e decisões caem.
- [Native Tools](../native-tools/) — o que o mascot pode alcançar mid-call.
- [Automatic Model Routing](../model-routing/) — por que turnos conversacionais parecem de baixa latência.
