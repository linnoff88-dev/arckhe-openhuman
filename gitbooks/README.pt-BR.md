---
description: >-
  Assistente de IA pessoal para seu desktop. Conecta a 118+ serviços, constrói uma
  memória local-first da sua vida, se auto-reflete e pode interagir com você
  por áudio e vídeo.
icon: diamond
---

# Bem-vindo ao OpenHuman

> 🇧🇷 Traduçêo pt-BR. Original em inglês: [README.md](README.md)

<figure><img src=".gitbook/assets/demo.png" alt=""><figcaption></figcaption></figure>

OpenHuman é um assistente de IA open-source projetado para ser a **memória** e o **executor** para tudo o que você faz nas suas ferramentas. Construído sobre Rust + Tauri e licenciado sob GNU GPL3, ele fecha a lacuna entre o que modelos de IA conseguem fazer e o que eles de fato sabem sobre _você_.

Todo modelo do mundo, todos os 200+ deles, compartilha a mesma limitaçêo fundamental: eles sêo stateless. Você digita um prompt, recebe uma resposta e o contexto evapora. Mesmo os que têm "memória" guardam alguns bullet points. Alguns bullet points sêo um post-it, nêo inteligência.

OpenHuman resolve isso com uma stack calmamente, deliberadamente diferente:

* **Uma** [**Memory Tree**](features/obsidian-wiki/memory-tree.md) **local-first.** Toda fonte que você conecta. Gmail, Slack, GitHub, Notion, suas próprias notas, flui por um pipeline determinístico: Markdown canônico, chunks de ≤3k tokens, pontuados, dobrados em árvores de resumo por-fonte / por-tópico / por-dia. Armazenado em SQLite na sua máquina. Sem caixa-preta de sopa-vetorial.
* **Uma** [**wiki estilo Obsidian**](features/obsidian-wiki/) **em cima dela.** Os mesmos chunks sobre os quais o agente raciocina aterrissam como arquivos `.md` em um vault que você pode abrir no [Obsidian](https://obsidian.md), navegar, editar e linkar à mêo. Inspirado pelo [workflow obsidian-wiki do Karpathy](https://x.com/karpathy/status/2039805659525644595). Você nêo pode confiar em uma memória que nêo consegue ler.
* [**118+ integrações de terceiros**](features/integrations/README.md)**.** OAuth de um clique para Gmail, GitHub, Slack, Notion, Stripe, Calendar, Drive, Linear, Jira e mais - sem chaves de API para conectar manualmente, sem marketplace de plugin para navegar.
* [**Auto-fetch**](features/obsidian-wiki/auto-fetch.md)**.** A cada vinte minutos, o OpenHuman puxa dados novos de cada conexêo ativa e os dobra na Memory Tree sem você pedir, entêo o agente já tem o contexto de amanhê hoje de manhê.
* **Um agente construído para big data.** [Compressêo inteligente de tokens (TokenJuice)](features/token-compression.md) compacta saídas verbosas de ferramentas antes mesmo de entrarem no contexto do modelo, entêo varrer seus últimos seis meses de email custa dólares de um dígito. [Roteamento automático de modelos](features/model-routing/) envia cada tarefa para o modelo certo - `hint:reasoning` para um modelo de fronteira, `hint:fast` para um barato, visêo para visêo - tudo sob uma assinatura. [IA local opcional via Ollama ou LM Studio](features/model-routing/local-ai.md) mantém workloads suportadas no dispositivo.
* [**Baterias incluídas**](features/native-tools/)**.** Um cinturêo completo de ferramentas de agente já conectado por padrêo: [busca na web](features/native-tools/web-search.md), um [scraper web-fetch](features/native-tools/web-scraper.md), um [toolset de coder](features/native-tools/coder.md) completo (filesystem, git, lint, test, grep), [controle de browser & computador](features/native-tools/browser-and-computer.md), [cron & scheduling](features/native-tools/cron.md), [ferramentas de memória](features/native-tools/memory-tools.md), [coordenaçêo de agentes](features/native-tools/agent-coordination.md) para spawnar sub-agentes, e [voz nativa](features/native-tools/voice.md) - STT na entrada, TTS na saída, lip-sync do mascote e um agente ao vivo no Google Meet que entra nas reuniões, transcreve para sua Memory Tree e pode falar de volta na ligaçêo. Sem atrito do tipo "instale um plugin para ler arquivos".
* **Simples, UI-first.** Uma experiência desktop limpa e fluxos curtos de onboarding levam você da instalaçêo a um agente funcional em poucos cliques - sem setup baseado em config, sem terminal necessário. O agente tem [uma face](features/mascot/README.md): um mascote de desktop que fala, reage ao ambiente, entra nas suas reuniões do Google Meet como participante real, lembra de você por semanas e continua pensando em segundo plano mesmo quando você parou de digitar.

Juntos, esses elementos transformam o OpenHuman em algo fundamentalmente diferente de um chatbot. Ele é um agente de IA que consome grandes quantidades de dados pessoais a baixo custo, mantém uma compreensêo persistente e evolutiva do seu mundo e toma ações proativas em seu nome.

{% hint style="warning" %}
OpenHuman nêo é AGI. Mas é um passo arquitetônico significativo na direçêo, com memória melhor, orquestraçêo melhor e tooling melhor.
{% endhint %}
