> 🇧🇷 Tradução pt-BR. Original: [system-and-utilities.md](system-and-utilities.md)

---
description: Shell, node, SQL, hora atual, push notifications — as ferramentas pequenas que fecham o cinto.
icon: gear
---

# Sistema & Utilitários

A família coringa. Ferramentas pequenas e afiadas que o agente pega para arredondar uma tarefa.

## Ferramentas da família

| Ferramenta          | O que faz                                                                       |
| ------------------- | ------------------------------------------------------------------------------- |
| `shell`             | Executa um comando shell. Saída limitada, exit code capturado.                  |
| `node_exec`         | Executa um snippet Node.js — útil para scripts pontuais.                        |
| `npm_exec`          | Executa um script `npm`/`pnpm`/`yarn`.                                          |
| `current_time`      | Retorna a hora atual em qualquer fuso, com opções de formatação.                |
| `schedule`          | "Faça isso uma vez no tempo T" — para jobs recorrentes veja [Cron](cron.md).    |
| `pushover`          | Envia push notification para seus dispositivos.                                 |
| `insert_sql_record` | Adiciona uma linha ao SQL store estruturado do workspace do agente.             |
| `lsp`               | Consulta um language server (definitions, references, diagnostics).             |
| `workspace_state`   | Inspeciona o workspace atual — arquivos abertos, edições recentes, ambiente.    |
| `proxy_config`      | Lê ou altera a configuração de proxy para requisições de saída.                 |
| `tool_stats`        | Autorreflexão — quais tools foram usadas nesta sessão e com que frequência.     |

## Para que serve

* As partes de um workflow que não cabem em uma família de tools mais rica.
* "Roda este comando e me diz o que ele imprimiu."
* Comportamento ciente do tempo ("que horas são agora para o usuário?") sem cravar suposições de fuso nos prompts.
* Deixar o agente *te notificar* quando terminar um job longo.

## Veja também

* [Coder](coder.md) — para trabalho pesado de filesystem, prefira as tools dedicadas em vez de `shell`.
* [Cron & Scheduling](cron.md) — para qualquer coisa recorrente.
