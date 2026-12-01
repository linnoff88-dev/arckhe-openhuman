> 🇧🇷 Traduçêo pt-BR. Original: [token-compression.md](token-compression.md)

---
description: >-
  TokenJuice — um overlay de regras que compacta saídas verbosas de tool antes que
  entrem no contexto do LLM. Varrer milhares de e-mails fica barato.
icon: file-zipper
---

# Smart Token Compression

Tokens de LLM sêo caros, e saída verbosa de tool é onde a maioria deles vai morrer. Um `git status` em um repo agitado, um log de `cargo build`, uma thread de 600 mensagens, um `docker ps -a` contra um cluster real — cada um pode inflar uma janela de contexto por quase nenhum ganho de informaçêo.

OpenHuman vem com **TokenJuice**, um port de [vincentkoc/tokenjuice](https://github.com/vincentkoc/tokenjuice) integrado diretamente no caminho de execuçêo de tools. Antes que qualquer resultado de tool chegue ao modelo, TokenJuice passa a saída por um overlay de regras que tira o ruído e mantém o sinal.

## Overlay de regras em três camadas

Regras sêo JSON, e fazem merge nesta ordem, camadas posteriores sobrescrevem anteriores:

<table><thead><tr><th width="134.41796875">Camada</th><th>Path</th><th>Propósito</th></tr></thead><tbody><tr><td><strong>Builtin</strong></td><td>enviada com o binário</td><td>defaults sensatos para git, npm, cargo, docker, kubectl, ls etc.</td></tr><tr><td><strong>User</strong></td><td><code>~/.config/tokenjuice/rules/</code></td><td>seus overrides pessoais, aplicam em todo projeto</td></tr><tr><td><strong>Project</strong></td><td><code>.tokenjuice/rules/</code></td><td>overrides específicos do repo, comitados, compartilhados com o time</td></tr></tbody></table>

Cada regra nomeia um padrêo de tool/command e uma estratégia de reduçêo (truncate, dedup linhas, fold whitespace, drop regexes que casam, summarize seções, …). Novas regras sêo apenas arquivos JSON; sem recompilar.

## Por que isso importa para a memória

TokenJuice é o que torna [auto-fetch](obsidian-wiki/auto-fetch.md) economicamente viável. Quando o provider do Gmail sincroniza uma página de 200 mensagens, TokenJuice compacta cada e-mail canonicalizado _antes_ de entrar no modelo que constrói summaries. O mesmo se aplica a diffs do GitHub, dumps de canal do Slack e qualquer outra fonte firehose.

Concretamente: ingerir seus últimos seis meses de e-mail por um modelo de fronteira custa dólares de um dígito em vez de centenas.

## Onde mora no pipeline

```
tool call result
      │
      ▼
TokenJuice (classify → match rule → reduce)
      │
      ▼
LLM context
```

Implementaçêo: `src/arckhe-openhuman/tokenjuice/` (`classify.rs`, `reduce.rs`, `rules/compiler.rs`, `tool_integration.rs`).

## Inspecionando e sobrescrevendo

* Solte um arquivo JSON em `~/.config/tokenjuice/rules/` para adicionar ou sobrescrever uma regra globalmente.
* Solte um em `.tokenjuice/rules/` dentro de um repo para fazer o mesmo por projeto.
* Inicie o core com `RUST_LOG=openhuman_core::openhuman::tokenjuice=debug` para ver o que está casando e quanta saída está sendo enxugada.

## Veja também

* [Native Tools](native-tools/README.md) — a maioria das saídas pesadas de tool flui por TokenJuice.
* [Memory Tree](obsidian-wiki/memory-tree.md) — o consumidor downstream da saída comprimida.
