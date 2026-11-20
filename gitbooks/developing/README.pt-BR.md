> 🇧🇷 Tradução pt-BR. Original: [README.md](README.md)

---
description: Build, run, test e ship do OpenHuman a partir do source.
icon: code-branch
---

# Overview

OpenHuman é open source sob GPLv3 em [github.com/tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman). Esta seção é para contribuidores e qualquer um rodando OpenHuman a partir do source.

Se você só quer usar o app, vá para [Getting Started](../overview/getting-started.md). Se está aqui para ler a arquitetura, mexer numa feature ou mergear um PR, você está no lugar certo.

***

## Onde as coisas moram

| Path        | O que tem lá                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------ |
| `app/`      | pnpm workspace `openhuman-app`. Frontend Vite + React (`app/src/`) e o Tauri desktop host (`app/src-tauri/`).      |
| `src/`      | Crate Rust `openhuman_core` e o binário CLI `openhuman-core`. Domains, JSON-RPC, MCP routing.                      |
| `gitbooks/` | Este site (a docs voltada ao público).                                                                             |
| `docs/`     | Referências profundas mais antigas ainda não migradas para o GitBook (diagramas do pipeline de memória, agent flows etc.). |

`CLAUDE.md` na raiz do repo é a fonte de verdade para agentes AI trabalhando na codebase. As mesmas regras valem para humanos.

***

## Comece aqui

Se é sua primeira vez puxando o repo:

1. [**Getting Set Up**](getting-set-up.md) — Toolchain, dependências, o Tauri CLI vendado, sidecar staging — tudo que `pnpm dev` precisa para realmente iniciar.
2. [**Building the Rust Core**](building-rust-core.md) — Setup de máquina nova só para a crate Rust da raiz do repo: toolchain pinada, pacotes do SO e comandos `cargo` exatos.
3. [**Architecture**](architecture.md) — Como o app desktop, o sidecar Rust core, a ponte JSON-RPC e os dual sockets se encaixam. Leia antes de fazer mudanças não-triviais.
4. [**Frontend**](architecture/frontend.md) e [**Tauri Shell**](architecture/tauri-shell.md) — O app React e o desktop host que o envolve.
5. [**MCP Server**](mcp-server.md) — Modo MCP stdio opt-in para expor tools de memória OpenHuman read-only a clients locais.

***

## Testing

OpenHuman vem com três camadas de teste. Saiba a qual sua mudança pertence:

* [**Testing Strategy**](testing-strategy.md) — Quando escrever Vitest vs cargo tests vs WDIO.
* [**E2E Testing**](e2e-testing.md) — specs WDIO/Appium, setup dual-platform (Linux tauri-driver, macOS Appium Mac2) e como rodar uma única spec local.
* [**Agent Observability**](agent-observability.md) — A camada de artifact-capture que torna E2E e runs de agente debugáveis depois do fato.

PRs devem passar pelo gate de **≥ 80% de cobertura em linhas alteradas**. Adicione testes para novo comportamento, não só para o happy path.

***

## Shipping

* [**Release Policy**](release-policy.md) — Política de versão, cadência de release, regras de OAuth + installer.
* [**Cloud Deploy**](../features/cloud-deploy.md) — Deploy do lado backend/cloud quando uma mudança cruza a fronteira do desktop.

***

## Indo mais fundo

* [**Agent Harness**](architecture/agent-harness.md) — A superfície de tools focada em código do agente e como estendê-la.
* [**Chromium Embedded Framework**](cef.md) — Como webviews de provider embarcadas funcionam, por que não rodam JS injetado e o que os scanners por provider fazem em vez disso.

Para features ainda em construção, a página [Subconscious Loop](../features/subconscious.md) cobre o sistema de avaliação de tasks em background de ponta a ponta.

***

## Contribuindo

* Abra issues e PRs em [tinyhumansai/openhuman](https://github.com/tinyhumansai/openhuman).
* PRs miram `main`. Faça push para seu fork, não para upstream.
* Siga [`CONTRIBUTING.md`](../../CONTRIBUTING.md) e os templates de issue/PR.
* Mantenha as mudanças focadas. Um bug fix não precisa de cleanup ao redor; uma operação one-shot não precisa de um helper.

Ajudar a construir rumo a AGI não precisa significar shippar um kernel — bugfixes, docs, integrações e testes todos mexem na régua.
