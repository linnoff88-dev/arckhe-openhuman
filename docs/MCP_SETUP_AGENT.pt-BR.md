> 🇧🇷 Tradução pt-BR. Original: [MCP_SETUP_AGENT.md](MCP_SETUP_AGENT.md)

# MCP Setup Agent — esboço de design

Um sub-agent que conduz o usuário pela instalação, configuração e
conexão de um MCP server a partir de uma das registries upstream
(`mcp_registry::registries`: Smithery, modelcontextprotocol/registry).

Este documento é um **esboço de design** para implementação follow-up. Nada
aqui está wired ainda além dos primitivos subjacentes em
`src/openhuman/mcp_registry/`.

---

## Objetivo

Um usuário não-técnico diz *"set up the Notion MCP server for me"*. O
agent:

1. Navega as registries habilitadas, encontra o candidato, sumariza.
2. Pede quaisquer secrets que o server requer (API keys, OAuth tokens, …)
   **sem nunca puxar os valores para o contexto da LLM**.
3. Test-connect com os secrets coletados, surface erros, deixa o
   usuário retry / mudar valores.
4. Em sucesso, persiste o install e os secrets, roda boot-spawn para
   este server específico, retorna status da conexão + a lista de tools
   agora disponível para o main agent.

O agent é dono da conversa; o core é dono dos secrets, do subprocess
e da persistência.

---

## Superfície de tools

Quatro tools registradas atrás de um namespace `mcp_setup_*`. Todos os inputs
e outputs de tool são JSON; valores de secret **nunca** aparecem em nenhuma direção.

| Tool | Input | Output | Notas |
| --- | --- | --- | --- |
| `mcp_setup_search` | `{ query?, page?, page_size?, source? }` | `{ servers: [Summary], total_pages }` | Wrapper fino sobre `mcp_registry::registry::registry_search`. `source` opcionalmente escopa para um upstream. |
| `mcp_setup_get` | `{ qualified_name }` | `{ detail, required_env_keys }` | Envelopa `registry_get`; pré-computa `required_env_keys` do `config_schema` (mesma lógica de `ops::collect_required_env_keys`). |
| `mcp_setup_request_secret` | `{ key_name, prompt }` | `{ ref: "secret://<opaque>" }` | Trigga um prompt UI out-of-band. Retorna um ref opaco; valor bruto é mantido num map in-memory process-local chaveado por ref. |
| `mcp_setup_test_connection` | `{ qualified_name, env_refs: { KEY: "secret://…" } }` | `{ ok, tools?: [McpTool], error?: string }` | Faz spawn do subprocess candidato num workspace **scratch**, resolve refs para valores just-in-time, roda `initialize` + `tools/list`, tear down. Sem persistência. |
| `mcp_setup_install_and_connect` | `{ qualified_name, env_refs }` | `{ server_id, status, tools: [McpTool] }` | Resolve refs, persiste o install + linhas `mcp_client_env`, chama `connections::connect`. Refs são consumidos (removidos do map in-memory) independente do desfecho. |

---

## Fluxo de secret — refs opacos

O requirement duro: **valores brutos de secret não podem entrar no contexto da LLM**.
Refs opacos resolvem isso de forma limpa:

```
agent: mcp_setup_request_secret({ key_name: "NOTION_API_KEY", prompt: "Notion integration token" })
core:  → empurra prompt para UI; usuário digita num input box nativo
core:  ← recebe valor, armazena em SETUP_SECRETS: HashMap<RefId, String>
core:  → retorna { ref: "secret://7c9f2e" }   ← o agent vê só isso
agent: mcp_setup_test_connection({
         qualified_name: "@notion/server",
         env_refs: { "NOTION_API_KEY": "secret://7c9f2e" }
       })
core:  → para cada ref, busca o valor em SETUP_SECRETS, constrói o env
         vector, spawn, init, list_tools, tear down
core:  ← retorna { ok: true, tools: [...] }   ← ainda nenhum valor bruto pro agent
```

Ciclo de vida de `SETUP_SECRETS`:

- Process-local `OnceLock<RwLock<HashMap<RefId, SecretEntry>>>`.
- Entries fazem TTL out após, digamos, 15 min (defende contra secrets perdidos se
  a conversa for abandonada no meio do fluxo).
- `mcp_setup_install_and_connect` consome refs em sucesso: puxa cada
  valor, escreve para a tabela `mcp_client_env` (persistência existente,
  já chaveada por `server_id`), remove o ref. Em falha, refs são
  deixados intactos para que o agent possa retry sem re-promptar o usuário.
- No shutdown do core o map é dropado — refs não sobrevivem restart.

`RefId` é uma string hex random curta. **Sem estrutura ou hint do
valor subjacente**, então o agent não tem nada útil para vazar mesmo se
tentar.

### Por que não só pegar key names?

Considerado (opção 2 no AskUserQuestion original). Rejeitado porque:

- O agent não consegue decidir entre valores que ele acabou de coletar — ex.: tentar
  dois tokens diferentes para escolher o que funciona requer distingui-los,
  o que requer handles.
- Atrelar secrets ao par `(server_id, key)` muito cedo significa que um
  test-connect falho deixa linhas stale em `mcp_client_env` para um
  server uninstall-rollback.

Refs opacos dão ao agent handle suficiente para iterar sem expor valores.

---

## Onde o agent vive

Siga o pattern de sub-agent existente (`src/openhuman/agent/harness/`):

- Novo archetype TOML em `app/src/lib/ai/agents/mcp_setup.toml` (carregado por
  `AgentDefinitionRegistry::init_global`).
- Prompt + allowlist de tools escopado apertado: só as quatro tools `mcp_setup_*`
  mais os primitivos padrão `chat` / `ask_user`. **Sem** tools gerais de
  filesystem, network ou shell — o agent não deve ser capaz de
  exfiltrar um ref vazado mesmo se aparecer um.
- Triggado pelo main agent via `spawn_subagent("mcp_setup", { goal })`
  ou por uma affordance UI explícita (botão "Add MCP server…" que abre uma
  thread pinada a esse archetype).

---

## Outline de implementação

Seguindo o fluxo do projeto `Specify → Rust → JSON-RPC → UI → testes`:

1. **Core Rust** (em `src/openhuman/mcp_registry/`):
   - Novo módulo `setup.rs` dono de `SETUP_SECRETS` (map de ref in-memory com
     TTL) e helpers `mint_ref`, `resolve_refs(env_refs) -> Vec<(K,V)>`,
     `consume_refs(env_refs)`.
   - Novo módulo `setup_ops.rs` com os quatro handlers.
   - Wire schemas em `schemas.rs`, controllers em `core/all.rs`.
2. **Ponte tool-side** para que o agent harness veja as quatro tools como
   defs de tool regulares. Reuse o controller-to-tool generator já
   usado em outros pontos.
3. **UI**: componente de prompt de secret out-of-band (provavelmente um modal
   `chat`-pinado escutando um novo socket event `mcp_setup_request_secret`),
   submit POSTs o valor para um Tauri command que chama o core para
   registrar o ref.
4. **Archetype** + system prompt em `app/src/lib/ai/agents/mcp_setup.toml`.
5. **Testes**:
   - Unit: ciclo de vida do ref (mint → resolve → consume → expiração de TTL).
   - Integration (estilo `tests/mcp_registry_e2e.rs`): fluxo completo contra
     o binário existente `test-mcp-stub`, assertando que refs somem após
     install + que falhas de test-connect deixam refs intactos.

---

## Perguntas em aberto para quem implementar

- Valor de TTL — 15 min é um chute; calibre contra fluxo típico de install.
- `test_connection` deve aceitar env_refs parciais (alguns refs, alguns
  literal-by-name) para iteração? Design atual diz só refs, o que
  força consistência.
- A registry oficial MCP retorna servers com **múltiplos package
  ecosystems** (`packages: [{ registry_name: "npm" | "pypi" | … }]`). O
  setup agent precisa ou escolher um ou perguntar ao usuário. Adicionar um
  passo `package_choice` ou default para npm?
- Telemetry: logar chamadas `mcp_setup_*` (`tracing::info!` é ok) mas
  nunca logar valores de ref, nunca logar valores de env, só key names.

---

## Anti-objetivos

- O setup agent **não** é uma superfície genérica de "perguntar ao usuário qualquer dado".
  Sua tool de prompt é escopada para env values MCP, ponto.
- Ele **não** persiste nada até `install_and_connect` ter sucesso.
  Sem linhas meio-instaladas em `mcp_servers` ou `mcp_client_env`.
- Ele **não** lê secrets de volta. Uma vez persistidos em `mcp_client_env`
  eles são write-only da perspectiva do agent; só o path de spawn de
  subprocess em `connections::connect` os lê.
