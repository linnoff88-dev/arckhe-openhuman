> 🇧🇷 Tradução pt-BR. Original: [subconscious.md](subconscious.md)

---
description: >-
  Background loop que avalia tasks de usuário / sistema contra o workspace e
  decide o que fazer.
icon: loader
---

# Subconscious Loop

Um sistema de avaliação e execução de tasks em background. Num tick periódico, carrega uma lista de tasks user-defined e system, lê o estado atual do seu workspace, decide o que fazer sobre cada uma e ou age autonomamente ou escala para você por aprovação.

Pense nele como a thread idle do agente: a parte que continua pensando depois que você parou de digitar.

***

## Como um tick funciona

```
┌─────────────────────────────────────────────────────────┐
│                    Heartbeat                            │
│           (dorme alguns minutos entre ticks)            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│                  Subconscious Engine                    │
│                                                         │
│  1. Carrega due tasks                                   │
│  2. Marca cada uma in-progress                          │
│  3. Constrói situation report (memória + workspace)     │
│  4. Avalia cada task com o local model                  │
│  5. Executa a decisão (act / noop / escalate)           │
│  6. Escreve o desfecho no activity log                  │
└─────────────────────────────────────────────────────────┘
                       │
           ┌───────────┼───────────┐
           ▼           ▼           ▼
         noop         act       escalate
        (skip)    (execute)   (deeper agent)
```

Cada tick é independente. Se um tick ainda está rodando quando o próximo começa (chamada de modelo lenta, blip de rede), o novo tick assume e os entries in-progress do antigo são marcados cancelled. Ticks nunca empilham.

***

## Tipos de task

### System tasks

Seedadas automaticamente quando o engine inicia. Não podem ser deletadas, só desabilitadas. Os defaults cobrem coisas que você ia querer qualquer assistente vigiando:

* Checar skills conectadas por erros ou desconexões
* Revisar memory updates novos por items acionáveis
* Monitorar system health (local model, memory, connections)

Você pode estender o set de system task listando adicionais num arquivo `HEARTBEAT.md` no seu workspace, uma task por linha.

### User tasks

Qualquer coisa que você adiciona manualmente pela UI. Toggle on/off, edit, delete. Exemplos:

* "Checar e-mails urgentes" (read-only)
* "Mandar daily summary para Slack" (write intent)
* "Resumir Notion updates" (read-only)

***

## Decisões

Para cada due task, o local model retorna uma de três decisões:

| Decisão  | Significado                                          |
| -------- | ---------------------------------------------------- |
| Skip     | Nada relevante agora                                 |
| Act      | Algo relevante encontrado, execute a task            |
| Escalate | Precisa de reasoning mais profundo, hand off ao cloud agent |

Como essa decisão é executada depende de a task ter **write intent** (pede ao agente para tomar ação) ou ser **read-only** (pede ao agente para olhar e reportar):

```
Decisão: Skip
  → Loga "nothing new", agenda próximo run

Decisão: Act
  → Executa no local model (read ou write)

Decisão: Escalate
  ├─ Write-intent task
  │   → Roda o cloud agent com permissões completas
  │   → Sem approval necessário (você pediu explicitamente a ação)
  │
  └─ Read-only task
      → Roda o cloud agent em modo analysis-only
      → Se o agent surfacea uma ação recomendada não-solicitada
      │   → Cria escalation card para sua aprovação
      │   → On approval → re-rodar com permissões completas
      └─ Senão → loga resultado, done
```

Cada avaliação de task cai no activity log com um colored dot e um status curto:

| Estado            | Cor             | Texto                  |
| ----------------- | --------------- | ---------------------- |
| In progress       | Azul (pulsando) | "Evaluating…"          |
| Acted             | Verde           | Texto do resultado     |
| Skipped           | Cinza           | "Nothing new"          |
| Awaiting approval | Âmbar           | "Waiting for approval" |
| Failed            | Coral           | Mensagem de erro       |
| Cancelled         | Cinza           | "Cancelled"            |
| Dismissed         | Cinza           | "Skipped"              |

***

## Dois modelos, um loop

| Stage                                    | Onde roda               | Por quê                                       |
| ---------------------------------------- | ----------------------- | --------------------------------------------- |
| Avaliação per-task (cada tick)           | Local model (Ollama)    | Free, sem rate limit, fine on-device          |
| Execução text-only (summarize, check)    | Local model             | Mesmo                                         |
| Execução com tools (send, post, …)       | Cloud agent             | Tools, contexto maior, retries em rate-limit  |
| Modo analysis para escalated reads       | Cloud agent (read-only) | Reasoning mais profundo quando local model desiste |

A divisão mantém o loop barato: você só paga por cloud calls quando uma task realmente precisa.

***

## Approval gate

Approval só é necessário quando o agent quer tomar uma **write action que você não pediu explicitamente**.

| Task intent                    | Agent quer escrever | Approval necessário?       |
| ------------------------------ | ------------------- | -------------------------- |
| "Send digest to Slack" (write) | Yes                 | Não, você pediu            |
| "Check urgent emails" (read)   | No                  | Não, resultado read-only   |
| "Check urgent emails" (read)   | Yes (forward them)  | **Sim**, write não-solicitada |

O approval flow:

1. O cloud agent roda em modo analysis-only.
2. Surfacea uma recomendação, ex.: _"forward 3 urgent emails to #team-alerts."_
3. Um escalation card aparece na UI sob **Approval Needed**.
4. **Go ahead** re-roda com permissões completas.
5. **Skip** não faz nada.

Escalations relacionadas a skill (integração quebrada, OAuth expirado, scope faltando) mostram um botão **Fix in Skills** que te leva direto para a página Skills em vez.

***

## Tratamento de falha

Um failure counter rastreia ticks consecutivos onde o passo de avaliação inteiro falhou (local model down, rede out). Reseta para zero em qualquer tick bem-sucedido e aparece na status bar da UI em coral quando não-zero.

Per-task failures não disparam este counter — o tick em si ainda é considerado bem-sucedido.

Se um tick falha ou é cancelado, o engine não avança seu timestamp "last seen", então o próximo tick bem-sucedido cobre a mesma janela. Nada no seu workspace é pulado.

***

## Configuração

O loop é configurável no app desktop:

* **Enable / disable.** Liga ou desliga o background loop inteiro.
* **Tick interval.** Quanto frequente um tick dispara. Default 5 minutos; é também o mínimo.
* **Inference.** Se o local model avalia tasks cada tick. Desabilite se preferir só rodar coisas pelo botão manual **Run Now**.
* **Context budget.** Quanto do situation report do workspace pode ser passado de uma vez. O default é sano; aumente para contexto mais rico, abaixe para cost mais apertado.

***

## Na UI

Vive sob **Intelligence → Subconscious**.

* **Status bar.** Task count, total de ticks, last tick time, failure counter (se houver).
* **Active Tasks.** System tasks (read-only, com badge "default") e suas próprias tasks (toggle + delete).
* **Approval Needed.** Amber cards para escalations pendentes. Cada um tem title, description e priority. Botões: **Go ahead**, **Fix in Skills** (quando relevante), ou **Skip**.
* **Activity Log.** Feed cronológico de cada avaliação de task, colored dot + result. Auto-refresha enquanto algo está em progresso.
* **Run Now.** Manualmente dispara um tick. Retorna imediatamente; a UI faz poll pelo resultado.

***

## Veja também

* [Memory Tree](obsidian-wiki/memory-tree.md) — de onde o situation report lê.
* [Auto-fetch from Integrations](obsidian-wiki/auto-fetch.md) — como o workspace fica fresh entre ticks.
* [Local AI (optional)](model-routing/local-ai.md) — o modelo on-device que alimenta a avaliação.
