> 🇧🇷 Traduçêo pt-BR. Original: [README.md](README.md)

---
description: >-
  Formato de alto nível do sistema OpenHuman (desktop shell, Rust core, Memory
  Tree, agent loop). Ponteiro para a arquitetura profunda de developer no repo.
icon: code-branch
---

# Architecture

OpenHuman é open-source sob GNU GPL3. Esta página é o formato de alto nível do sistema; a arquitetura profunda de developer vive em [deep architecture reference](../architecture.md) no repo.

## O formato

OpenHuman é um app desktop **React + Tauri v2** com um **Rust core** que faz o trabalho pesado.

```
┌──────────────────────────────────────────────────┐
│ Tauri shell (app/src-tauri/) │
│ • windowing, integraçêo SO, sidecar lifecycle │
│ • CEF child webviews para integration providers │
└──────────────────────────────────────────────────┘
 │ JSON-RPC (HTTP) ↕
┌──────────────────────────────────────────────────┐
│ Rust core (`openhuman` binary, `src/`) │
│ • Pipeline Memory Tree │
│ • Adapters de integraçêo + scheduler auto-fetch │
│ • Provider router (model routing) │
│ • Compressêo TokenJuice │
│ • Native tools (search, fetch, fs, git, …) │
│ • Voz (STT in, TTS out, agente Meet) │
└──────────────────────────────────────────────────┘
 │
┌──────────────────────────────────────────────────┐
│ React frontend (app/src/) │
│ • Telas, navegaçêo │
│ • Fala com core via `coreRpcClient` │
│ • Sem lógica de negócio — só apresentaçêo │
└──────────────────────────────────────────────────┘
```

**Onde a lógica mora:**

* **Rust core** — toda a lógica de negócio. Memory Tree, integrações, model routing, tools, voz. Autoritativo.
* **Tauri shell** — windowing, lifecycle de processo, IPC. Um delivery vehicle, nêo onde as features moram.
* **React frontend** — UI e orquestraçêo. Chama o core via JSON-RPC.

## Fluxo de dados

1. **Connect** — OAuth em uma [integraçêo](../../features/integrations/README.md). Backend armazena o token; core nunca o vê em plaintext.
2. **Auto-fetch** — A cada vinte minutos o [scheduler](../../features/obsidian-wiki/auto-fetch.md) percorre cada conexêo ativa e pede a cada native provider para sincronizar.
3. **Canonicalize** — Saída do provider (uma página de e-mail, um diff do GitHub, um dump de canal Slack) é normalizada em Markdown tagueado com proveniência.
4. **Chunk** — Markdown é dividido em chunks determinísticos ≤3k tokens.
5. **Store** — Chunks caem em SQLite (`<workspace>/memory_tree/chunks.db`) e como arquivos `.md` em `<workspace>/wiki/`.
6. **Score** — Workers de background rodam embeddings, extraçêo de entidade, scoring de hotness.
7. **Summarize** — Árvores de summary source / topic / global sêo construídas e atualizadas a partir do pool de chunks.
8. **Retrieve** — Quando você pergunta, o agente consulta a Memory Tree (search / drill down / topic / global / fetch).
9. **Compress** — Saída de tool e dados grandes de source passam por [TokenJuice](../../features/token-compression.md) antes de entrar no contexto LLM.
10. **Route** — O [router](../../features/model-routing/) escolhe o provider+model certo para o hint da task.

## Fronteira de privacidade

Fica na sua máquina:

* O SQLite DB da Memory Tree.
* O cofre Markdown Obsidian.
* Buffers de captura de áudio e qualquer estado de modelo local.

Passa pelo backend OpenHuman (sob uma subscription):

* Chamadas LLM (model providers).
* Proxy de busca web.
* OAuth de integraçêo e proxying de tool.
* Streaming TTS.

Veja [Privacy & Security](../../features/privacy-and-security.md) para o quadro completo.

## Open source

* **Repo:** [github.com/tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman). GNU GPL3.
* **Issues e PRs** sêo bem-vindos. O projeto está em early beta.
* Para contribuidores, o guia canônico de developer é [deep architecture reference](../architecture.md).
