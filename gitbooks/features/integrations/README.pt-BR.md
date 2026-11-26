> 🇧🇷 Traduçêo pt-BR. Original: [README.md](README.md)

---
description: >-
  118+ integrações de terceiros — Gmail, Notion, GitHub, Slack, Stripe, Calendar
  e mais — com OAuth de um clique e zero API keys.
icon: plug
---

# Integrações de Terceiros (118+)

OpenHuman vem com acesso backend-proxied a **118+ serviços de terceiros**. Conectar qualquer um deles pelo caminho gerenciado é um fluxo OAuth de um clique dentro do app — nêo há API keys para configurar à mêo, e nem marketplace de plugins para navegar.

Por baixo, a camada de connector é alimentada pelo [Composio](https://composio.dev). No modo gerenciado default, o backend do OpenHuman é dono da API key Composio, do brokering de tokens OAuth, dos rate limits e do fan-out de trigger webhooks. Se você troca para modo direto, o core fala com o Composio com sua própria Composio API key; chamadas síncronas de tool funcionam, mas trigger webhooks em tempo real devem ser configurados na sua própria infraestrutura de webhook.

Uma vez que um serviço é conectado, aparece em quatro lugares ao mesmo tempo:

1. Como uma **tool de agente** — o modelo pode chamar diretamente.
2. Como uma **memory source** — [auto-fetch](../obsidian-wiki/auto-fetch.md) sincroniza na [Memory Tree](../obsidian-wiki/memory-tree.md) a cada vinte minutos.
3. Como um **sinal de profile** — sua atividade entre serviços alimenta sua personalizaçêo.
4. Como uma **trigger source** — eventos ao vivo (novo e-mail, nova charge, DM de entrada) fluem para o pipeline [Triggers](triggers.md) e podem disparar ações do agente automaticamente.

## Algumas coisas do catálogo

O catálogo abrange produtividade, business, social, messaging e Google. Uma amostra nêo exaustiva:

| Categoria               | Exemplos                                             |
| ----------------------- | ---------------------------------------------------- |
| **E-mail & calendário** | Gmail, Outlook, Google Calendar, Apple Calendar      |
| **Docs & storage**      | Google Docs, Google Drive, Notion, Dropbox, Airtable |
| **Code & dev**          | GitHub, Linear, Jira, Figma                          |
| **Comms**               | Slack, Discord, Microsoft Teams, Telegram, WhatsApp  |
| **CRM & sales**         | Salesforce, HubSpot                                  |
| **Commerce & payments** | Stripe, Shopify                                      |
| **Project management**  | Asana, Trello                                        |
| **Social**              | Twitter / X, Spotify, YouTube                        |

## Native vs proxied

Alguns serviços têm **native providers** — módulos Rust que sabem ingerir o serviço diretamente na Memory Tree (ex.: caminho nativo de ingest do Gmail). Outros sêo expostos só como **proxied tools**: o agente pode chamá-los, mas ainda nêo há ingest automático. Novos native providers sêo adicionados conforme as features chegam.

## Como conexões funcionam

Clique **Connect** em qualquer integraçêo. Uma janela do browser abre para OAuth. Depois que faz sign in, a conexêo fica ativa e o OpenHuman começa a sincronizá-la via [auto-fetch](../obsidian-wiki/auto-fetch.md) no próximo tick de 20 minutos.

Cada integraçêo mostra seu status atual:

* **Not connected** — integraçêo nêo foi configurada.
* **Connected** — integraçêo ativa e sendo sincronizada.
* **Manage** — integraçêo ativa com opções de reconfigurar ou desconectar.

Você pode revogar qualquer conexêo a qualquer momento na aba Skills.

## Canais de messaging

Três integrações sêo especiais. OpenHuman as usa para _falar de volta_ com você, nêo só ler:

* **Telegram** — o canal de messaging primário. Two-way: enviar e receber mensagens, gerenciar chats, buscar histórico, criar grupos, 80+ ações em seu nome. Todas as ações rodam com suas próprias credenciais encriptadas.
* **Discord** — enviar e receber mensagens via Discord. Conecte sua conta para receber mensagens do OpenHuman lá.
* **Web** — uma interface de chat baseada em browser dentro do app desktop. Mensagens ficam inteiramente locais.

Defina seu default em **Settings → Automation & Channels → Messaging Channels**. O status de rota ativa mostra qual canal está em uso. Telegram oferece dois modos de credencial: conectar via OpenHuman (um clique, encriptado) ou fornecer suas próprias credenciais para controle máximo.

## Skills

Além de serviços de terceiros, OpenHuman tem **skills** — pequenos módulos sandboxados que rodam dentro do app, buscam dados externos, rodam em schedule, transformam informaçêo e respondem a eventos. Cada um roda com limites de recursos impostos. Skills instalam pela aba Skills e integram com a mesma Memory Tree que tudo mais.

## Voz e tools nativas

Duas capabilities vêm nativas em vez de como integrações porque sêo load-bearing para a experiência desktop:

* [**Voice**](../native-tools/voice.md) — STT in, TTS out, mais um agente Google Meet ao vivo que entra em reuniões, transcreve para sua Memory Tree e pode falar de volta na chamada.
* [**Native tools**](../native-tools/README.md) — busca web embutida, scraper web-fetch e um toolset coder filesystem/git/lint/test/grep completo que o agente usa out of the box.

## Fronteira de privacidade

O core do OpenHuman nunca chama uma API de terceiro diretamente. Todas as requisições passam pelo backend OpenHuman, que cuida de tokens OAuth e rate limiting. Seus tokens nunca ficam em disco em plaintext na sua máquina, e o agente só vê os _resultados_ das chamadas de tool, nêo as credenciais.

Se você opta pelo modo Composio direto, essa fronteira muda: seu core local usa sua própria Composio API key e você é responsável pela conta Composio, rate limits, relaçêo de billing e qualquer endpoint de webhook necessário para entrega de trigger.

Veja [Privacy & Security](../privacy-and-security.md) para a fronteira completa.

## Veja também

* [Triggers](triggers.md) — eventos ao vivo de integrações conectadas e como disparam ações de agente.
* [Auto-fetch from Integrations](../obsidian-wiki/auto-fetch.md)
* [Memory Tree](../obsidian-wiki/memory-tree.md)
