> 🇧🇷 Traduçêo pt-BR. Original: [browser-and-computer.md](browser-and-computer.md)

---
description: Abrir URLs, tirar screenshots, clicar, digitar e mover o mouse — nativamente.
icon: display
---

# Controle de Browser e Computador

Quando o agente precisa *usar* sua máquina da maneira que uma pessoa usaria — abrir uma página, fazer screenshot, clicar num botêo, digitar uma frase — estas ferramentas sêo como ele faz isso.

## Browser

* **Open** uma URL em uma webview embarcada da qual o agente pode ler.
* **Screenshot** da página atual.
* **Inspect** saída de imagem e metadados, para o agente descrever o que vê.

A superfície de browser roda via CEF (Chromium Embedded Framework) e inclui uma camada de segurança que limita o que as páginas podem fazer. Veja [Chromium Embedded Framework](../../developing/cef.md) para os detalhes de plataforma.

## Computador (mouse + teclado)

* **Mouse** — mover, clicar, arrastar.
* **Teclado** — digitar texto, enviar combinações de teclas.
* **Human path** — movimentos e cliques seguem trajetórias humanas em vez de teletransportar, entêo nêo disparam detecçêo ingênua de bot.

## Para que serve

* Operar sites que nêo têm API nem [integraçêo nativa](../integrations/README.md).
* Fluxos de UI de múltiplas etapas em que um único screenshot nêo basta.
* Automatizar apps locais a partir de um chat.

## Veja também

* [Web Scraper](web-scraper.md) — quando você só precisa do artigo, nêo da página inteira.
* [Chromium Embedded Framework](../../developing/cef.md) — a camada de runtime do browser.
