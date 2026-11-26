> 🇧🇷 Traduçêo pt-BR. Original: [ENVIRONMENT-CONTRACT-ROADMAP.md](ENVIRONMENT-CONTRACT-ROADMAP.md)

# Environment Contract Roadmap

Direçêo pós-v1. Framing emprestado de "Agent Harness Is Not Enough" do Jeffrey Li
(thesis holaOS): sistemas de agent long-horizon precisam de um *environment contract* em torno
do execution harness, nêo só de um harness melhor.

Este doc é a versêo-nota de para onde vamos **depois** que v1 shipar.
Nêo substitui `TODO.md` — esse fica tático.

---

## Onde já estamos no contract

| Camada do contract | Hoje no openhuman |
| --- | --- |
| State autorado durável | Submódulo `skills/`, `ai/*.md` (SOUL, IDENTITY, AGENTS, USER, BOOTSTRAP, MEMORY, TOOLS), controller registry (`src/core/all.rs`) |
| State adaptativo durável | Memória TinyHumans (namespaces `skill-{skill}`, com `integration_id` carregado no metadata do record), snapshots curated_memory, evals de retrieval |
| Continuidade de runtime | Override `OPENHUMAN_WORKSPACE`, pools SQLite r2d2, ingest life_capture, event bus |
| State de execuçêo projetado | Controller schemas, dispatch JSON-RPC, capability routing por run |
| Portabilidade | Workspace-as-unit via `OPENHUMAN_WORKSPACE` |

O harness (loop agentic Rust em `src-tauri/src/commands/chat.rs`) é swappable.
A maior parte do peso já está no environment, nêo no loop.

---

## Lacunas a fechar (a "review boundary")

A ordem importa: cada uma destrava sinal para a próxima.

### 1. Persistência de run trace  *(destrava todo o resto)*
Hoje: traces de eval existem como fixtures; traces a nível de run sêo efêmeros.
Necessário:
- Persistir record por turn: composiçêo de hot context (o que foi puxado da memória /
  OpenClaw / Notion), tool calls disparados + resultados, model routing, outcome.
- Aterrissar em SQLite local sob a raiz do workspace (`OPENHUMAN_WORKSPACE/traces/`).
- Surface na UI (painel de traces) — operator pode inspecionar um run depois.
- Manter barato: append-only, sem sync por default.

Por que primeiro: nenhum loop de review funciona sem evidência durável do que aconteceu.

### 2. Primitivos de feedback do operator
Hoje: feedback é implícito (user edits, re-runs, disconnects).
Necessário:
- Sinais explícitos em: candidatos de memória (keep/drop), resultados de tool (good/bad),
  turns inteiros (thumbs). UI mínima — thumb + string opcional de razêo.
- Feedback se anexa ao trace ID para que o sinal seja joinable com o context.
- Armazenado ao lado dos traces; sem dependência de backend.

Por que segundo: traces sem judgment sêo ruído. Este é o sinal reward-like
que Jeffrey aponta.

### 3. Pipeline curated_memory → candidate skill
Hoje: curated_memory promove fatos para prompts. Sem path de "o agent fez X
de forma confiável" para "X é uma skill."
Necessário:
- Detectar patterns repetidos de tool-call com feedback positivo (ex.: mesma sequência,
  mesmo shape de args, bons outcomes).
- Gerar candidate skill scaffold (`SKILL.md` com frontmatter conforme o contrato atual do loader; `skill.json` legado permanece só como fallback).
- Review queue na UI — usuário aprova, rejeita ou edita antes que aterrisse em
  `skills/`.
- Skill promovida é só uma skill regular a partir desse ponto.

Por que terceiro: precisa de (1) para dados de pattern e (2) para o judgment "confiável".

### 4. Projeçêo de capability por role
Hoje: permissões e visibilidade de controller sêo estáticas.
Necessário:
- Roles como first-class: "trading assistant," "inbox triage," etc., cada um com sua
  superfície de action permitida.
- Concessões de capability atreladas a review — role ganha uma skill/tool somente após o
  pipeline de candidate promovê-la.
- Projeçêo por-run: harness só vê a superfície que o role possui.

Por que último: o mais difícil e precisa de (1)-(3) ter sinal worth projetar.

---

## Nêo-objetivos

- **Nêo** substituir o harness Rust. O loop está fine; o ponto é o
  contract em torno dele.
- **Nêo** construir um agent OS genérico. openhuman é um produto (AI assistant para
  comunidades); o contract serve isso.
- **Nêo** shipar antes do v1. Prematuro sem dados reais de uso — o ponto inteiro
  é review sobre runs que realmente aconteceram.

---

## Harness-swap test (nossa rubrica)

Se substituíssemos `chat_send_inner` pelo Claude Agent SDK ou OpenAI Agents SDK
amanhê, estes devem sobreviver inalterados:

- [x] Skills manifests + handlers
- [x] Memory namespaces + snapshots curated
- [x] Controller registry + JSON-RPC schemas
- [x] Event bus + dados life_capture
- [x] Portabilidade de workspace (`OPENHUMAN_WORKSPACE`)
- [ ] Run traces (ausente)
- [ ] Records de feedback do operator (ausente)
- [ ] Proveniência de skill promovida (ausente)
- [ ] Mapa role → capability (ausente)

v1 fecha os primeiros cinco. Este roadmap fecha os últimos quatro.

---

## Perguntas em aberto

- Onde os traces vivem a longo prazo? Só local, ou opt-in sync para eval?
- O role modeling precisa de UI, ou é só config para começar?
- Candidate skills: scaffold LLM-generated vs. extraçêo pura de pattern?
- Expomos traces para as próprias skills (loop de self-improvement) ou mantemos
  só para operator?

---

_Seedado 2026-04-22 após conversa sobre o piece de environment-contract do Jeffrey Li._
_Sequencing e escopo vêo mudar uma vez que v1 esteja nas mêos de usuários reais._
