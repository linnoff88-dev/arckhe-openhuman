> 🇧🇷 Tradução pt-BR. Original: [getting-started.md](getting-started.md)

---
description: >-
  Instale o OpenHuman, faça o onboarding in-app (sign in, conecte Gmail,
  escolha como a AI roda) e rode sua primeira requisição contra sua própria Memory Tree.
icon: play
---

# Getting Started

Esta página te guia na instalação do OpenHuman, no onboarding in-app e na execução da primeira requisição.

OpenHuman é open source sob a licença GNU GPL3. A codebase está em [github.com/tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman).

***

## Requisitos de sistema

OpenHuman roda em desktops **macOS, Windows e Linux**. 4 GB+ de RAM é recomendado; 16 GB+ se você pretende ingerir mailboxes ou repos muito grandes, ou rodar um [modelo local](../features/model-routing/local-ai.md) na mesma máquina.

### Permissões

Na primeira vez que abrir o OpenHuman, o SO pedirá as permissões que o app precisa (Accessibility no macOS, Input Monitoring para o hotkey de voz, Camera/Microphone se planeja usar o [Meeting Agent](../features/mascot/meeting-agents.md)). Você pode revisar e ajustar a qualquer momento em **Settings → Automation & Channels**.

***

## 1. Download e instale

Pegue o app desktop OpenHuman em [http://tinyhumans.ai/openhuman](http://tinyhumans.ai/openhuman) ou via o package manager da sua plataforma. Abra o app depois de instalado.

## 2. Faça sign in

A primeira tela é **"Sign in! Let's Cook"**. Várias opções de sign-in estão disponíveis, incluindo social login. Há também um painel **Advanced** para apontar o app a uma URL RPC de core custom se você roda seu próprio backend; a maioria dos usuários pode ignorar.

{% hint style="info" %}
**Sem lock-in permanente.** Fazer sign in não concede ao OpenHuman acesso contínuo a nada. Todo acesso terceiro exige aprovação OAuth explícita por integração nas etapas abaixo.
{% endhint %}

{% hint style="warning" %}
**Saiba o que é local e o que é gerenciado.** Seu banco Memory Tree, cofre Markdown, config de workspace e estado de runtime local vivem na sua máquina. O setup default ainda usa serviços hospedados pelo OpenHuman para sign-in, model routing, OAuth/tool calls de integração gerenciada e proxy de busca web. Use os paths de setup custom se quiser trazer seu próprio modelo, busca ou credenciais Composio. Algumas features hospedadas e triggers de integração em tempo real ainda exigem o backend gerenciado.
{% endhint %}

## 3. Rode sua primeira requisição

Depois que o Gmail tiver sido ingerido (o primeiro tick de auto-fetch acontece em até vinte minutos), experimente prompts como:

**Briefings**

* "O que preciso saber das últimas 12 horas?"
* "O que está esperando por mim?"

**Queries cross-source**

* "Resuma o que perdi hoje."
* "Quais são as decisões-chave desta semana?"
* "Extraia action items das minhas conversas recentes."
* "O que Sarah disse sobre o projeto entre email e chat?"

OpenHuman escolhe o modelo certo para cada task automaticamente. Veja [Automatic Model Routing](../features/model-routing/).

***

## 4. Abra o cofre Obsidian

A aba Memory tem um botão **View vault in Obsidian**. Clique para abrir `<workspace>/wiki/` no [Obsidian](https://obsidian.md). Você pode navegar pelos summaries do agente, soltar suas próprias notas e até construir links manuais — o agente vai pegar suas edições no próximo ingest. Veja [Obsidian-Style Memory](../features/obsidian-wiki/).

***

## 5. Deixe o mascot fazer mais

Agora que o agente tem memória e modelo, o resto do produto é sobre dar mais superfícies a ele:

* [**Meeting Agents**](../features/mascot/meeting-agents.md) — solte um link Google Meet e o mascot entra como participante real: ouve, faz notas na Memory Tree, fala de volta na chamada e usa tools ao vivo.
* [**Auto-fetch from Integrations**](../features/obsidian-wiki/auto-fetch.md) — conecte mais sources em **Settings**; a cada vinte minutos o scheduler puxa dados frescos para sua árvore.
* [**Native Voice**](../features/native-tools/voice.md) — push-to-talk dictation e respostas TTS para você falar com o OpenHuman em vez de digitar.
* [**Subconscious Loop**](../features/subconscious.md) — deixe o mascot continuar trabalhando em tasks pendentes enquanto você está fora.

## Entre na comunidade

OpenHuman está em early beta. Feedback e contribuições fazem diferença real neste estágio.

* **GitHub:** [github.com/tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman)
* **Discord:** [discord.tinyhumans.ai](https://discord.tinyhumans.ai)
