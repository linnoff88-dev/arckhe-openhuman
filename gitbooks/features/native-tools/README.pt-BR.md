> 🇧🇷 Tradução pt-BR. Original: [README.md](README.md)

---
description: >-
  O toolset completo que o agente do OpenHuman tem out of the box — pesquisa, código,
  controle da sua máquina, agendar jobs, falar de volta com você e chamar 118+
  serviços terceiros.
icon: toolbox
---

# Native Tools

O agente do OpenHuman não chega vazio. Cada modelo por trás do agente tem um conjunto curado de tools disponível no momento em que você instala — sem marketplace de plugins, sem API keys para configurar, sem MCP servers para registrar. O cinto inteiro vem na caixa.

Esta página é o índice. Cada subpágina cobre uma família de tools.

## Por que entregar nativamente

Um modelo só-plugin significa que tools vivem em processos diferentes, atrás de RPC, com suas próprias histórias de auth e packaging. Tudo bem para extensibilidade aberta, mas para as tools **core** que todo agente precisa (ler um arquivo, buscar na web, editar código, marcar um lembrete, entrar em uma reunião), entregá-las in-process significa:

* Tratamento de erro consistente.
* Zero atrito de instalação.
* Toda saída passa por [Smart Token Compression](../token-compression.md) de graça.
* Fronteira de segurança previsível — tools de filesystem respeitam o escopo de workspace, e tools de rede usam por padrão o proxy gerenciado do OpenHuman a não ser que você opte por um caminho self-hosted como SearXNG.

## O cinto

| Família | O que cobre |
| ------- | ----------- |
| [Web Search](web-search.md) | Busca a web ao vivo via proxy gerenciado, ou opte por SearXNG self-hosted. |
| [Web Scraper](web-scraper.md) | Extrai texto limpo de qualquer URL — artigos, docs, READMEs. |
| [Coder](coder.md) | Read/write/edit/patch de arquivos, glob, grep, git, lint, test. |
| [Browser & Computer Control](browser-and-computer.md) | Abrir URLs, screenshot, click, type, mover o mouse. |
| [Cron & Scheduling](cron.md) | Jobs recorrentes, lembretes pontuais, runs de agente agendados. |
| [Voice](voice.md) | Speech-to-text de entrada, text-to-speech de saída, agente ao vivo no Google Meet. |
| [Memory Tools](memory-tools.md) | Recall, store, forget e busca na [Memory Tree](../obsidian-wiki/memory-tree.md). |
| [Third-party Integrations](../integrations/README.md) | A visão do agente dos [118+ serviços conectados](../integrations/README.md). |
| [Agent Coordination](agent-coordination.md) | Spawn de subagents, delegação para skills, planejar, perguntar ao usuário. |
| [System & Utilities](system-and-utilities.md) | Shell, node, SQL, hora atual, push notifications, LSP. |

## Veja também

* [Smart Token Compression](../token-compression.md) — o que mantém os custos de saída de tool delimitados.
* [Third-party Integrations](../integrations/README.md) — o pitch voltado ao usuário e fluxo OAuth para o catálogo de 118+.
* [Privacy & Security](../privacy-and-security.md) — a fronteira dentro da qual cada tool roda.
