> 🇧🇷 Traduçêo pt-BR. Original: [memory-tools.md](memory-tools.md)

---
description: Como o agente lê, escreve e busca em sua própria memória de longo prazo.
icon: brain
---

# Ferramentas de Memória

A [Memory Tree](../obsidian-wiki/memory-tree.md) é a base de conhecimento do OpenHuman. As ferramentas de memória sêo como o agente conversa com ela durante uma conversa.

## Ferramentas da família

| Ferramenta | O que faz                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------- |
| `recall`   | Busca na Memory Tree por consulta — com escopo de origem, escopo de tópico ou global. Retorna chunks com proveniência. |
| `store`    | Escreve uma nova memória que o agente decidiu vale a pena guardar (um fato, uma preferência, um pedaço de contexto). |
| `forget`   | Remove uma memória por ID — usado quando algo está errado, desatualizado, ou o usuário pede explicitamente para esquecer. |

Também há uma superfície de recuperaçêo ciente da árvore (drill down em um tópico, buscar o digest global de um dia) — o agente escolhe a certa com base na pergunta.

## Por que sêo ferramentas, nêo contexto implícito

A Memory Tree é grande demais para despejar em toda conversa. As ferramentas deixam o modelo *perguntar* — "o que sei sobre Alice?", "o que aconteceu ontem?", "lembra do webhook do Stripe da semana passada" — e a camada de recuperaçêo retorna apenas os chunks relevantes, com proveniência de volta ao arquivo-fonte no seu cofre Obsidian.

## Veja também

* [Memory Tree](../obsidian-wiki/memory-tree.md) — de onde estas ferramentas leem e escrevem.
* [Auto-fetch](../obsidian-wiki/auto-fetch.md) — como a árvore é populada inicialmente.
