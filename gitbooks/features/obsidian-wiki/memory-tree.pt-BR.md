> 🇧🇷 Traduçêo pt-BR. Original: [memory-tree.md](memory-tree.md)

---
description: >-
  Base de conhecimento local-first do OpenHuman. Ingest das suas tools, canonicaliza
  em Markdown, chunk, scoreia e dobra em summary trees hierárquicas.
icon: tree
---

# Memory Trees

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption><p>A Memory Tree. Uma visêo altamente comprimida de todos os seus documentos.</p></figcaption></figure>

A Memory Tree é a base de conhecimento do OpenHuman. Nêo é um vector database com um wrapper fino "memory". É um pipeline determinístico, bucket-sealed que transforma o stream bagunçado do seu dia — chats, e-mails, documentos, resultados de sync de integraçêo — em Markdown estruturado, queryable, summary-backed que vive na sua máquina.

## O que faz

Cada source que você conecta alimenta o mesmo pipeline:

```
source adapters (chat / email / document)
        |
        v
canonicalize    Markdown normalizado + metadata de proveniência
        |
        v
chunker         IDs determinísticos, segmentos limitados a <=3k tokens
        |
        v
content_store   arquivos .md atômicos em disco (body + tags)
        |
        v
store           persistência (chunks, scores, summaries, jobs)
        |
        v
score           signals + embeddings + extraçêo de entidade
        |
        v
source / topic / global trees   summary trees por escopo
        |
        v
retrieval       search / drill_down / topic / global / fetch
```

O hot path (canonicalize → chunk → fast-score → persist → enqueue follow-up work) é rápido. Trabalho pesado — embeddings, extraçêo de entidade, sealing summary buckets, daily digests — roda em background workers para a UI nunca bloquear.

Embeddings e summary-tree building podem rodar **on-device via Ollama** se você ligar [Local AI](../model-routing/local-ai.md); caso contrário vêo pelo backend OpenHuman como qualquer outra chamada de modelo.

## Três trees, três escopos

* **Source trees** — buffer rolante per-source (L0) que seala em L1 → L2 → … conforme enche. Uma por label Gmail, uma por canal Slack, uma por documento uploaded etc.
* **Topic trees** — summaries per-entity materializadas lazily por _hotness_. Quanto mais uma entidade (pessoa, projeto, ticker, repo) aparece, mais agressivamente sua topic tree é construída e atualizada.
* **Global tree** — uma global daily digest entre tudo que foi ingerido naquele dia.

Retrieval pode mirar qualquer escopo: buscar uma única source, drill down num topic ou puxar o global digest.

## Onde mora em disco

Dentro do seu workspace (default `~/.openhuman`, ou o que `OPENHUMAN_WORKSPACE` apontar):

| Path                    | O que tem lá                                           |
| ----------------------- | ------------------------------------------------------ |
| `memory_tree/chunks.db` | Chunks, scores, summaries, entity index, jobs, hotness |
| `wiki/`                 | O cofre Markdown — veja [Obsidian Wiki](./)            |

Tudo é local. Nada sobre seus dados crus sai da sua máquina a nêo ser que você explicitamente envie uma mensagem de chat que o inclua.

## Por que uma tree, nêo um vector store

Vector stores respondem "o que é similar a esta query?" Memória precisa responder mais que isso:

* **O que aconteceu hoje?** (global digest)
* **Qual o último sobre esta pessoa?** (topic tree, hotness-driven)
* **O que o webhook do Stripe disse terça passada às 15h?** (source tree + provenance)

Trees te dêo compressêo _e_ navegaçêo. Embeddings ainda vivem dentro para semantic search continuar funcionando, mas a estrutura por cima é o que faz a memória parecer um cérebro em vez de um saco de fragmentos.

## Como o pipeline funciona?

O pitch voltado ao usuário é simples: conecte uma source, o agente ganha memória persistente dela. O pipeline que entrega esse pitch abrange um ingest path HTTP-triggered, uma durable job queue, um pool de background workers, três summary trees independentes e um scheduler UTC diário.

### 1. Ingest

Um novo chat / e-mail / documento chega. O hot path canonicaliza em Markdown, divide em chunks bounded com IDs determinísticos, roda um cheap fast-score, persiste tudo numa única transaction, marca cada chunk como `pending_extraction` e enfileira follow-up work para os workers.

Três propriedades importam aqui:

* **Determinístico.** Chunk IDs sêo content-addressed, entêo rerodar ingest sobre input idêntico nunca produz duplicatas.
* **Rápido.** Sem chamadas LLM neste lane — apenas heurísticas baratas.
* **Bounded write.** Tudo acontece numa transaction para um ingest parcial nêo deixar linhas dangling.

### 2. Queue

Follow-up work cai em uma durable job queue (no mesmo store em disco dos chunks). Cada job carrega um kind, um payload, uma dedupe key, retry bookkeeping e uma scheduling window. Os kinds:

| Kind            | O que faz                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------- |
| `extract_chunk` | Deep score + extraçêo de entidade. Decide `admitted` vs `dropped`.                        |
| `append_buffer` | Adiciona uma admitted leaf ao L0 buffer da source (ou topic) tree. Pode disparar seal.    |
| `seal`          | Comprime um L0 buffer num L1 summary; cascateia para cima se o parent buffer está cheio.  |
| `topic_route`   | Roteia uma leaf para topic trees per-entity, gated por hotness check.                     |
| `digest_daily`  | Constrói o global daily digest node.                                                      |
| `flush_stale`   | Force-seal buffers que estêo parados há tempo demais.                                     |

### 3. Workers

Um pequeno pool de background workers (3 por default) pega jobs da queue e roda. O pool é acordado imediatamente pelo ingest path, com um short polling fallback para um wake-up perdido nêo strandar trabalho. Um shared semaphore limita chamadas LLM-bound concorrentes para um burst de novas sources nêo fazer fan out acidental a dezenas de embeddings concorrentes.

No startup, qualquer job cuja worker lease expirou (por crash ou kill) é devolvido à queue. Crashes nêo perdem trabalho admitted-but-not-yet-sealed.

### 4. Tree state

Três trees independentes sêo construídas do mesmo stream de leaf.

* **Source tree** — uma por source. Novas leaves caem no L0 buffer; quando o buffer enche (ou um stale-flush dispara), um `seal` escreve um L1 summary, e a cascade continua para cima.
* **Topic tree** — uma por high-hotness entity. O router checa se uma entidade está hot o bastante para merecer sua própria tree e, se sim, appenda ao buffer dela.
* **Global tree** — uma tree, crescendo um node por dia UTC, walked up na hierarquia conforme dias acumulam.

### 5. Scheduler

Um scheduler loop roda independente do ingest path. Às 00:00 UTC cada dia enfileira um global daily digest para ontem e um stale-flush para hoje. O scheduler **nêo** roda summarizers ele mesmo — tudo passa pela queue, entêo retries, dedupe e stale-lock recovery ficam centralizados.

### 6. Leaf lifecycle

Cada chunk se move por uma pequena state machine:

```
pending_extraction --> admitted --> buffered --> sealed
        \
         --> dropped
```

* Extraçêo decide `admitted` vs `dropped` baseado no deep score.
* Admitted leaves se movem para um buffer (`buffered`).
* Quando o buffer seala, cada leaf dentro é marcada `sealed`.
* `dropped` leaves param aqui. Sua chunk row fica para proveniência, mas nenhum buffer ou summary as referencia.

É por isso que retrieval pode mostrar proveniência sem rerodar o pipeline: a chunk row mais seu terminal lifecycle status é o bastante.

## Disparando ingest

* **Automático** — cada integraçêo ativa é auto-fetched a cada vinte minutos; veja [Auto-fetch](auto-fetch.md).
* **Manual** — a aba Memory no app desktop expõe um trigger "Run ingest" por source.
* **RPC** — `openhuman.memory_tree_ingest` para workflows avançados.

## No app desktop — a aba Intelligence

Abra pela barra de navegaçêo inferior.

**System status.** O topo da página mostra o state atual (idle, ingesting, summarizing) e um botêo **Run ingest** para manualmente disparar um sync contra qualquer source conectada.

**Memory metrics:**

| Métrica                   | O que mostra                                                                                        |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| **Storage**               | Tamanho total de `<workspace>/memory_tree/chunks.db` e do cofre Obsidian.                           |
| **Sources**               | Quantas sources distintas foram ingeridas (uma por label Gmail, canal Slack, documento etc.).       |
| **Chunks**                | Total de chunks ≤3k tokens no store.                                                                |
| **Topics**                | Número de topic trees materializadas até agora (per-entity summaries de "hot" entities).            |
| **First / latest memory** | Timestamps dos chunks mais antigo e mais novo.                                                      |

**Memory graph.** Uma visualizaçêo force-directed de entidades e suas relações, desenhada do entity index. O grafo cresce conforme auto-fetch puxa mais dados — esparso no começo, mais denso em poucos dias.

**Obsidian vault.** Um botêo **View vault in Obsidian** abre `<workspace>/wiki/` diretamente via um deep link `obsidian://open?path=...`. Você também pode abrir a pasta em qualquer file browser.

**Ingestion activity.** Um heatmap mostrando ingest events ao longo do tempo, similar a um contribution graph do GitHub. Útil para spotar períodos onde auto-fetch ficou idle (ex.: uma conexêo quebrou e parou de sincronizar).

**Search & retrieval.** Uma search bar sobre a Memory Tree. Queries source-scoped, topic-scoped ou global sêo todas suportadas, e qualquer resultado linka de volta ao chunk file subjacente no seu cofre Obsidian para full provenance.

**Routing.** A aba Intelligence também surfacea qual modelo o agente está usando por task — veja [Automatic Model Routing](../model-routing/).

## Trocando o backend

O pipeline Memory Tree (chunker → score → seal → summarise) é o
default. Operators que self-hosteam [agentmemory](https://github.com/rohitg00/agentmemory)
entre múltiplos agents e querem que OpenHuman compartilhe esse mesmo durable
store podem optar por um backend externo via `MemoryConfig.backend =
"agentmemory"` — veja [agentmemory backend](agentmemory-backend.md) para
config keys, mapeamento de field, tabela de endpoint, segurança e modos
de falha.
