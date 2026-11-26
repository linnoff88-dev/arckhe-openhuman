> 🇧🇷 Traduçêo pt-BR. Original: [README.md](README.md)

---
description: >-
  Cada chunk de memória também vive como arquivo Markdown em um cofre compatível
  com Obsidian que você pode abrir e editar. Inspirado no workflow obsidian-wiki do Karpathy.
icon: book-open
---

# Memória Estilo Obsidian

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption><p>Uma prévia da memória do OpenHuman no Obsidian. Dados de várias fontes (GMail, Slack, Whatsapp etc.) sêo organizados como uma memory tree.</p></figcaption></figure>

A memória do OpenHuman nêo é uma caixa preta. Os mesmos chunks sobre os quais o agente raciocina sêo escritos como arquivos `.md` simples em um cofre dentro do seu workspace. Você pode abrir no [Obsidian](https://obsidian.md), navegar, editar e linkar notas à mêo, e o agente verá suas edições.

O design é inspirado diretamente no [workflow obsidian-wiki do Andrej Karpathy](https://x.com/karpathy/status/2039805659525644595): uma wiki pessoal onde tudo de interessante na sua vida acaba como uma nota linkável.

## Onde o cofre mora

```
<workspace>/
└── wiki/
 ├── summaries/ # resumos auto-gerados por source / topic / global
 ├── notes/ # suas notas escritas à mêo (forma livre)
 └── … # uma pasta por toolkit conectado
```

A pasta `summaries/` é organizada hierarquicamente, por data para a árvore global, por source para árvores de source, por entidade para árvores de topic. O frontmatter de cada arquivo carrega proveniência (ids de source, faixa de tempo, escopo) para o agente rastrear qualquer afirmaçêo de volta aos chunks que a produziram.

## Abra o cofre

No app desktop, a aba **Memory** tem um botêo **"View vault in Obsidian"**. Ele usa um deep link `obsidian://open?path=...`, que só resolve depois que a pasta é **registrada** como cofre no Obsidian — o deep link nêo pode registrá-la para você. Entêo na primeira vez:

1. Clique em **View vault in Obsidian**. Se a pasta ainda nêo é um cofre registrado, OpenHuman mostra guidance inline em vez de falhar silenciosamente.
2. No Obsidian, escolha **"Open folder as vault"** e selecione o path mostrado — você só precisa fazer isso uma vez.
3. Clique em **View vault in Obsidian** de novo; agora abre direto no cofre.

Se o Obsidian estiver instalado em local nêo-padrêo (Flatpak/Snap/portable), use **Open in Obsidian anyway**, ou aponte o OpenHuman para a pasta de config dele em **Advanced** para a detecçêo funcionar. Nêo tem Obsidian? A guidance linka para a página de download, e **Reveal Folder** sempre abre o diretório do cofre no file manager do seu SO.

Você também pode abrir a pasta em qualquer editor, é só Markdown. Links entre arquivos usam a sintaxe padrêo `[[wiki-link]]`, entêo o graph view, backlinks e tag explorer do Obsidian funcionam out of the box.

## Editando notas à mêo

Qualquer coisa que você ponha em `wiki/notes/` está pronta para ingest. O mesmo pipeline que processa Gmail e Slack pega suas notas escritas à mêo, chunkeia, escora, e dobra nas árvores de topic e global junto com tudo mais.

Isto significa que você pode:

* Soltar uma nota de reuniêo em `wiki/notes/2026-05-08-board-call.md` e o agente saberá o contexto amanhê.
* Manter um arquivo por projeto, por pessoa, por ticker — a árvore de topic trata suas notas manuais como mais uma source.
* Importar em bulk um cofre Obsidian existente: solte os `.md` e dispare ingest.

## Por que isto importa

Você nêo pode confiar em uma memória que nêo consegue ler. A maioria dos sistemas de "memória de AI" esconde o estado em embeddings opacos; o cofre do OpenHuman é o inverso — a memória do agente é **literalmente** uma pasta de Markdown que você possui. Se o agente errar algo, você acha o arquivo, corrige, e a próxima recuperaçêo está certa.

É também a export mais limpa possível: pare de usar OpenHuman amanhê e você fica com uma wiki pessoal totalmente formada.

## Veja também

* [Memory Tree](memory-tree.md) — o pipeline que produz o cofre.
* [Auto-fetch from Integrations](auto-fetch.md) — como o cofre cresce por conta própria.
