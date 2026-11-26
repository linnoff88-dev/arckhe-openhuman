> 🇧🇷 Traduçêo pt-BR. Original: [auto-fetch.md](auto-fetch.md)

---
description: >-
  A cada vinte minutos, OpenHuman percorre cada integraçêo ativa e dobra dados
  novos na sua memory tree. Sem prompts, sem loops de polling para você escrever.
icon: arrows-rotate
---

# Auto-fetch a partir de Integrações

A maioria dos "assistentes de AI" é reativa: você pergunta, eles pensam, respondem. OpenHuman é o oposto. Puxa do seu stack continuamente, entêo quando você perguntar "o que caiu na minha inbox durante a noite?" a resposta já está na [Memory Tree](memory-tree.md).

## Como funciona

Um único scheduler periódico tika a cada vinte minutos. A cada tick percorre cada [integraçêo](../integrations/README.md) ativa, busca o native provider correspondente e, se tempo suficiente passou desde o último sync daquela conexêo, chama `provider.sync(ctx, SyncReason::Periodic)`.

```
every 20 min
    |
    v
for each active connection (Gmail, Notion, GitHub, ...)
    |
    +--> check sync_state (toolkit, connection_id)
    |       - last sync timestamp
    |       - daily budget
    |       - dedup set
    |       - cursor
    |
    +--> if interval elapsed -> provider.sync()
            |
            +--> on success -> record_sync_success(ts)
```

Algumas coisas importam aqui:

* **Um tick global, nêo uma task por conexêo.** O número de conexões por usuário é pequeno; um único tick de 20 minutos basta e mantém a contabilidade trivial.
* **Estado é por `(toolkit, connection_id)`.** Cada conexêo tem seu próprio cursor, seu próprio timestamp de last-sync, seu próprio dedup set, seu próprio budget diário. Reinicializações reconstroem isso do KV local — um sync periódico perdido é inofensivo porque o próximo tick após restart o recupera.
* **Syncs nativos sêo compartilhados com caminhos event-driven.** Quando um webhook ou evento `on_connection_created` dispara um sync nêo-periódico, ele carimba o mesmo sync\_state, entêo o scheduler nêo dispara de novo redundantemente.
* **Erros sêo logados e engolidos.** O scheduler nunca pode panicar para fora do seu loop, ou o sync periódico para silenciosamente pelo resto da vida do processo.

## O que cai na memory tree

Cada provider é responsável por moldar sua própria ingest. O provider do Gmail, por exemplo, busca uma página de novas mensagens, roda o email canonicalizer e canaliza o resultado pelo mesmo caminho `ingest` que a UI manual usa — chunks caem no SQLite, summary bucket enche, topic tree fica sujo para qualquer entidade tocada.

Outros providers (GitHub, Slack, Notion, …) seguem o mesmo formato: buscar itens novos desde o cursor → canonicalizar → ingerir na [Memory Tree](memory-tree.md).

## Por que um tick de 20 minutos

O design original rodava a 60 segundos. Com vários providers conectados, isso significava um batuque constante de fetches HTTP e writes de DB, visivelmente ocupado em um laptop. Vinte minutos troca um pouco de staleness por carga em foreground bem menor. O `sync_interval_secs` por provider ainda limita o atraso _mínimo_ entre syncs reais; o tick global só afrouxa o teto.

## Tuning e visibilidade

* **Intervalo por provider** — cada native provider declara seu próprio `sync_interval_secs`, entêo toolkits de alto tráfego (Gmail) podem sincronizar mais frequente que os de baixo tráfego (Stripe).
* **Budget diário** — cada conexêo tem um budget diário de requisições para manter custos de API e rate limits sêos.
* **Logs** — atividade de sync é logada nos logs do core em nível debug.

## Veja também

* [Third-party Integrations](../integrations/README.md) — a camada de connector sobre a qual auto-fetch roda.
* [Memory Tree](memory-tree.md) — onde tudo acaba.
* [Smart Token Compression](../token-compression.md) — o que mantém "buscar tudo" barato.
