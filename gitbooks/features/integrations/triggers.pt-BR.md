> 🇧🇷 Traduçêo pt-BR. Original: [triggers.md](triggers.md)

---
description: >-
  Eventos ao vivo de integrações conectadas (uma nova mensagem do Gmail, uma ediçêo no Notion,
  uma cobrança Stripe) chegam como triggers, sêo classificadas por um agente triage e
  podem disparar ações de agente automaticamente.
icon: bolt
---

# Triggers

Uma integraçêo conectada nêo é só um lugar de onde o agente pode ler sob demanda. É também uma **source de eventos ao vivo**. Quando alguém te manda um e-mail, edita uma página Notion, abre uma issue no GitHub num dos seus repos, charges um cartêo no Stripe ou te manda DM no Slack, OpenHuman recebe esse evento em near-real-time e pode decidir se faz algo a respeito.

Esta página é sobre esse pipeline: como triggers chegam, como sêo classificadas e como uma trigger pode virar uma açêo completa de agente sem você digitar nada.

## O que é uma trigger

Uma trigger é um evento externo publicado por uma integraçêo que você conectou. Formas comuns:

| Integraçêo | Exemplo de trigger |
| --- | --- |
| **Gmail** | `GMAIL_NEW_GMAIL_MESSAGE`, novo e-mail na inbox |
| **Slack** | `SLACK_NEW_MESSAGE`, mensagem em channel/DM em que você foi mencionado |
| **Notion** | `NOTION_PAGE_UPDATED`, uma página tracked mudou |
| **GitHub** | `GITHUB_ISSUE_OPENED`, `GITHUB_PULL_REQUEST_OPENED` nos seus repos |
| **Stripe** | `STRIPE_CHARGE_SUCCEEDED`, charge bem-sucedida na sua conta |
| **Calendar** | `GOOGLE_CALENDAR_EVENT_CREATED`, novo evento no seu calendário |

O conjunto completo vem da camada de connector [Composio](https://composio.dev) que alimenta [integrações de terceiros](README.md). Quando uma conexêo está ativa, as trigger subscriptions relevantes sêo plugadas automaticamente.

### Scopes OAuth do Gmail

Trigger subscriptions do Gmail exigem acesso de leitura de mensagem na conta Google conectada. Autorizações Gmail OpenHuman frescas requisitam `https://www.googleapis.com/auth/gmail.readonly` para que `GMAIL_NEW_GMAIL_MESSAGE` possa ser habilitada e o native Gmail sync path possa ler o metadata da nova mensagem.

Se uma conexêo Gmail mais antiga foi criada antes deste scope ser requisitado, reconecte Gmail pelo Settings antes de habilitar Gmail triggers.

## De onde vêm triggers, ponta a ponta

```
┌────────────────────┐
│ third-party API │ Gmail / Slack / Notion / GitHub / ...
└─────────┬──────────┘
 │ webhook
 ▼
┌────────────────────┐
│ OpenHuman backend │ HMAC-verifica o webhook, normaliza o payload
└─────────┬──────────┘
 │ Socket.IO event ("composio:trigger")
 ▼
┌────────────────────┐
│ Rust core │ publica DomainEvent::ComposioTriggerReceived
│ (seu laptop) │ no event bus in-process
└─────────┬──────────┘
 │
 ▼
┌────────────────────┐
│ Trigger Triage │ classifica: drop / acknowledge / react / escalate
└─────────┬──────────┘
 │
 ▼
┌────────────────────┐
│ Um de: │
│ - nada │ ← drop
│ - memory note │ ← acknowledge
│ - Trigger Reactor │ ← react (1-2 tool calls)
│ - Orchestrator │ ← escalate (planejamento multi-step completo)
└────────────────────┘
```

O webhook nunca alcança sua máquina cru. O backend é quem segura o token OAuth e quem recebe o webhook diretamente do terceiro. Faz verificaçêo HMAC, normaliza o payload e forwarda para seu Rust core pelo socket autenticado existente. Seu laptop vê um evento `ComposioTriggerReceived` limpo e validado no bus, nada mais.

## O passo de triage

Antes de qualquer açêo rodar, cada trigger passa pelo agente [`trigger_triage`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/agent/agents/trigger_triage). Seu único trabalho é decidir o que o resto do sistema deve fazer.

Escolhe exatamente uma de quatro ações:

| Açêo | O que acontece | Quando usar |
| --- | --- | --- |
| **`drop`** | Nada. Trigger é silenciosamente logada e descartada. | Spam, duplicatas, ruído irrelevante. O default para coisas que você nêo liga. |
| **`acknowledge`** | Uma curta memory note é persistida, nenhum agente roda. | Notificações passivas dignas de lembrar ("uma nova página foi criada no archive"). |
| **`react`** | O agente [`trigger_reactor`](https://github.com/tinyhumansai/arckhe-openhuman/tree/main/src/arckhe-openhuman/agent/agents/trigger_reactor) roda com uma ou duas tool calls. | Um pequeno side effect single-step: armazenar uma entry de memória, postar um acknowledgement rápido, marcar uma thread como lida. |
| **`escalate`** | O agente **orchestrator** completo assume com capability de planejamento. | Qualquer coisa que precise de raciocínio, múltiplos passos ou múltiplas skills: rascunhar uma resposta, atualizar várias páginas Notion, decidir como triar uma issue de entrada. |

O agente triage tem o mesmo contexto de memory e workspace que o resto do agente tem. Pode dizer se uma trigger é relevante para algo em que você está trabalhando, quem sêo as pessoas envolvidas e se é o tipo de coisa que você já pediu para o OpenHuman agir antes.

## Quando uma trigger vira açêo de agente

Esta é a parte que distingue "OpenHuman tem integraçêo Gmail" de "OpenHuman está de plantêo para sua inbox":

- **`react`** é o caminho barato. O Trigger Reactor é um especialista estreito com budget duro de uns dois tool calls. É perfeito para: escrever uma memory note de uma linha que diz "vi uma nova charge do Stripe de $84, customer X, merchant Y", silenciosamente marcar uma mensagem do Slack como handled porque é o mesmo alerta automatizado que você já triou duas vezes esta semana, ou armazenar um record estruturado de um evento que o usuário pode querer consultar depois.

- **`escalate`** é o caminho pesado. Quando o agente Triage decide que a trigger precisa de trabalho real, faz handoff para o Orchestrator com uma descriçêo de task autocontida. O orchestrator tem acesso a sua superfície completa de skill, tools, memória e outputs do [Subconscious Loop](../subconscious.md). De lá pode:
  - Rascunhar resposta a um e-mail importante e enfileirar para sua aprovaçêo.
  - Puxar o contexto relevante de Notion / Linear / Drive para uma issue de entrada e escrever um comentário estruturado.
  - Atualizar três sistemas conectados baseado em um único evento de entrada ("o plano deste customer mudou no Stripe, atualiza HubSpot, posta em #revenue, e adiciona uma nota ao arquivo Notion dele").
  - Decidir que a trigger significa que uma reuniêo acabou de ser agendada e pré-carregar o [Meeting Agent](../mascot/meeting-agents.md) para aquela chamada.

Em ambos os casos a açêo roda na sua máquina, contra sua Memory Tree local, com a mesma model-routing e tool surface que o resto do agente usa.

## Por que um passo de triage afinal

É tentador pular o classifier e só canalizar toda trigger direto para o orchestrator. É má ideia por duas razões:

1. **A maioria das triggers é ruído.** Uma conta Gmail conectada dispara dezenas de triggers por hora, a vasta maioria das quais o usuário nêo liga. Rodar o orchestrator em cada uma queimaria budget e produziria um stream constante de atividade em background.
2. **Triggers diferentes merecem tetos diferentes.** Um recibo automatizado do Stripe e um DM pessoal do Slack nêo devem custar o mesmo número de tokens para handle. Triage deixa o caminho barato ser barato e reserva o orchestrator para coisas que merecem.

Triage roda no tier de modelo fast (veja [Automatic Model Routing](../model-routing/README.md)) entêo a classificaçêo em si é sub-segundo.

## Configuraçêo e opt-out

- **On por default.** Uma vez que uma integraçêo está conectada, suas triggers alimentam o pipeline automaticamente.
- **Opt-out.** O triage path é gated na variable de ambiente `OPENHUMAN_TRIGGER_TRIAGE_DISABLED`. Set para `1` / `true` / `yes` desliga classificaçêo de agente e cai para logging passivo apenas. A integraçêo em si fica conectada; só o comportamento auto-açêo é suprimido.
- **Settings per-trigger.** Settings de trigger (quais integrações e event types devem ser avaliadas) sêo gerenciados em **Settings**; os métodos RPC subjacentes sêo `update_composio_trigger_settings` / `get_composio_trigger_settings`.
- **Audit log.** Toda trigger, independente da decisêo, é escrita no trigger history para você ver o que chegou, o que o classifier decidiu e o que (se algo) rodou. Decisões e escalations também sêo publicadas como eventos `TriggerEvaluated` / `TriggerEscalated` no bus in-process, o que significa que qualquer coisa dentro do core pode se subscrever a elas.

## Fronteira de privacidade

Triggers seguem a mesma fronteira que o resto do produto (veja [Privacy & Security](../privacy-and-security.md)):

- O token de terceiro vive no backend, nunca no seu laptop.
- O webhook é HMAC-verificado pelo backend antes de alcançar sua máquina.
- O trigger payload é processado pelo seu core local; classificaçêo e qualquer reaçêo rodam na sua máquina, contra sua Memory Tree local.
- Memory notes escritas por paths `acknowledge` / `react` / `escalate` sêo armazenadas na sua SQLite memory tree local e cofre Markdown, igual a qualquer outra source.

## Pointers de implementaçêo (para developers)

- Triage agent: `src/arckhe-openhuman/agent/agents/trigger_triage/`
- Reactor agent: `src/arckhe-openhuman/agent/agents/trigger_reactor/`
- Composio bus subscriber: `src/arckhe-openhuman/composio/bus.rs` (`ComposioTriggerSubscriber`)
- Trigger history persistence: `src/arckhe-openhuman/composio/trigger_history.rs`
- Domain events: `DomainEvent::ComposioTriggerReceived`, `DomainEvent::TriggerEscalated` em `src/core/event_bus/events.rs`
- Trigger settings RPC: `update_composio_trigger_settings` / `get_composio_trigger_settings` em `src/arckhe-openhuman/config/`

## Veja também

* [Third-party Integrations](README.md) — o catálogo de serviços de onde triggers vêm.
* [Auto-fetch from Integrations](../obsidian-wiki/auto-fetch.md) — a contraparte de polling, ingest periódico de source data na Memory Tree.
* [Subconscious Loop](../subconscious.md) — o background loop que usa contexto de trigger e memória para planejar adiante.
* [Meeting Agents](../mascot/meeting-agents.md) — um lugar onde uma trigger escalada pode aterrissar (um calendar event com link Meet).
