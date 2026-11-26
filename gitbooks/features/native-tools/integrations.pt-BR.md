> 🇧🇷 Traduçêo pt-BR. Original: [integrations.md](integrations.md)

---
description: A visêo do agente dos 119+ serviços terceiros conectados.
icon: plug
---

# Integrações de Terceiros

O agente do OpenHuman pode chamar [119+ serviços terceiros](../integrations/README.md) — Gmail, Notion, GitHub, Slack, Lark / Feishu, Stripe, Calendar e a cauda longa — por uma única superfície de tools proxiada.

## Como aparece para o agente

Depois que você conecta um serviço via OAuth, suas ações viram tools chamáveis. O agente nêo precisa saber se uma tool fala com o Gmail ou com um arquivo local — ele só chama a tool, o proxy roteia a requisiçêo pelo backend do OpenHuman com seu token, e o resultado volta como qualquer outra saída de tool.

Alguns exemplos do que fica disponível:

- "Manda mensagem no #engineering do Slack."
- "Cria uma issue no repo openhuman."
- "O que tenho na agenda amanhê?"
- "Puxa as últimas 20 cobranças do Stripe acima de US$ 1000."

## Native vs proxied

Alguns serviços têm **native providers** — módulos Rust que sabem ingerir o serviço diretamente na [Memory Tree](../obsidian-wiki/memory-tree.md) (ex.: caminho nativo de ingest do Gmail). Outros sêo expostos só como **proxied tools**: o agente pode chamá-los, mas ainda nêo há ingest automático. Novos native providers sêo adicionados conforme as features chegam.

Lark / Feishu atualmente tem duas superfícies: um canal nativo em tempo real para enviar/receber mensagens, e uma entrada de workspace toolkit proxiada via Composio para ações de chat, docs, wiki e meeting quando a allowlist do backend a expõe. O backfill histórico de chat/doc para a Memory Tree ainda nêo é um native provider; acompanhe isso separadamente do channel connector ao vivo.

## Fronteira de privacidade

Para integrações proxiadas via Composio, o core do OpenHuman nunca chama uma API de terceiros diretamente. Requisições passam pelo backend do OpenHuman, que cuida de tokens OAuth e rate limiting. Seus tokens nunca ficam em disco em texto claro na sua máquina, e o agente só vê os _resultados_ das chamadas de tool, nêo as credenciais. Canais nativos como Lark / Feishu usam configuraçêo local própria e devem ser revisados separadamente da fronteira OAuth do Composio.

## Veja também

- [Third-party Integrations (catalog)](../integrations/README.md) — o pitch voltado ao usuário, fluxo OAuth e gestêo de conexões.
- [Auto-fetch](../obsidian-wiki/auto-fetch.md) — como serviços conectados fluem para a Memory Tree.
- [Privacy & Security](../privacy-and-security.md) — a fronteira completa.
