<h1 align="center">OpenHuman</h1>

> 🇧🇷 Traduçêo pt-BR. Original em inglês: [README.md](README.md)

<p align="center">
 <img src="./gitbooks/.gitbook/assets/demo.png" alt="The Tet" />
</p>

<p align="center" style="display: inline-block">
	<a href="https://trendshift.io/repositories/23680" target="_blank" style="display: inline-block">
		<img src="https://trendshift.io/api/badge/repositories/23680" alt="tinyhumansai%2Fopenhuman | Trendshift" style="width: 250px; height: 55px;" width="250" height="55"/>
	</a>
	<a href="https://www.producthunt.com/products/openhuman?embed=true&amp;utm_source=badge-top-post-badge&amp;utm_medium=badge&amp;utm_campaign=badge-openhuman" target="_blank" rel="noopener noreferrer">
		<img alt="OpenHuman - An open source AI harness built with the human in mind | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=1136902&amp;theme=light&amp;period=daily&amp;t=1778916022823">
		</a>
		<a href="https://www.producthunt.com/products/openhuman?embed=true&amp;utm_source=badge-top-post-badge&amp;utm_medium=badge&amp;utm_campaign=badge-openhuman" target="_blank" rel="noopener noreferrer">
			<img alt="OpenHuman - An open source AI harness built with the human in mind | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/top-post-badge.svg?post_id=1136902&amp;theme=light&amp;period=weekly&amp;t=1779351403565">
		</a>
</p>
<p align="center" style="display: inline-block">
 <a href="https://www.producthunt.com/products/openhuman?embed=true&amp;utm_source=badge-top-post-topic-badge&amp;utm_medium=badge&amp;utm_campaign=badge-openhuman" target="_blank" rel="noopener noreferrer">
  <img alt="OpenHuman - An open source AI harness built with the human in mind | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/top-post-topic-badge.svg?post_id=1136902&amp;theme=light&amp;period=weekly&amp;topic_id=268&amp;t=1779351808756">
  </a>
  <a href="https://www.producthunt.com/products/openhuman?embed=true&amp;utm_source=badge-top-post-topic-badge&amp;utm_medium=badge&amp;utm_campaign=badge-openhuman" target="_blank" rel="noopener noreferrer">
   <img alt="OpenHuman - An open source AI harness built with the human in mind | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/top-post-topic-badge.svg?post_id=1136902&amp;theme=light&amp;period=weekly&amp;topic_id=46&amp;t=1779351808756">
   </a>
 </p>


<p align="center">
 <strong>OpenHuman é a sua superinteligência de IA pessoal: memória local, serviços gerenciados onde for necessário, simples e poderoso.</strong>
</p>


<p align="center">
 <a href="https://discord.tinyhumans.ai/">Discord</a> •
 <a href="https://www.reddit.com/r/tinyhumansai/">Reddit</a> •
 <a href="https://x.com/intent/follow?screen_name=tinyhumansai">X/Twitter</a> •
 <a href="https://tinyhumans.gitbook.io/arckhe-openhuman/">Documentaçêo</a> •
 <a href="https://x.com/intent/follow?screen_name=senamakel">Siga @senamakel (Criador)</a>
</p>

<p align="center">
  🇺🇸 <a href="./README.md">English</a> | 🇨🇳 <a href="./README.zh-CN.md">简体中文</a> | 🇯🇵 <a href="./README.ja-JP.md">日本語</a> | 🇰🇷 <a href="./README.ko.md">한국어</a> | 🇩🇪 <a href="./README.de.md">Deutsch</a> | 🇧🇷 <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>


<p align="center">
 <img src="https://img.shields.io/badge/status-early%20beta-orange" alt="Early Beta" />
 <a href="https://github.com/tinyhumansai/arckhe-openhuman/releases/latest"><img src="https://img.shields.io/github/v/release/tinyhumansai/openhuman?label=latest" alt="Latest Release" /></a>
 <a href="https://github.com/tinyhumansai/arckhe-openhuman/stargazers"><img src="https://img.shields.io/github/stars/tinyhumansai/openhuman?style=flat" alt="GitHub Stars" /></a>
 <a href="./LICENSE"><img src="https://img.shields.io/github/license/tinyhumansai/openhuman" alt="License" /></a>
 <a href="./README.zh-CN.md"><img src="https://img.shields.io/badge/lang-简体中文-blue" alt="简体中文" /></a>
 <a href="./README.ja-JP.md"><img src="https://img.shields.io/badge/lang-日本語-blue" alt="日本語" /></a>
 <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-한국어-blue" alt="한국어" /></a>
 <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-blue" alt="Deutsch" /></a>
</p>

> **Beta Inicial**: Em desenvolvimento ativo. Espere arestas a aparar.

> **Local + serviços gerenciados, com transparência:** o OpenHuman armazena sua Memory Tree, o vault Markdown no estilo Obsidian, a configuraçêo do workspace e o estado de runtime local na sua máquina. A experiência gerenciada padrêo ainda usa serviços hospedados pela OpenHuman para login de conta, roteamento de modelos, proxy de busca na web e fluxos gerenciados de integraçêo/OAuth via camada de conectores Composio. Escolha as configurações custom/local se quiser trazer seu próprio modelo, busca ou credenciais do Composio; alguns gatilhos em tempo real e recursos hospedados ainda exigem o backend gerenciado.

# Instalaçêo

Baixe os instaladores em [tinyhumans.ai/openhuman](https://tinyhumans.ai/openhuman?utm_source=github&utm_medium=readme) ou na página de [GitHub Releases](https://github.com/tinyhumansai/arckhe-openhuman/releases/latest). Para instalações pelo terminal, os caminhos de pacotes nativos abaixo sêo preferidos — eles aproveitam a cadeia de assinatura do gerenciador de pacotes do seu SO.

## Instalaçêo recomendada (pacotes nativos)

Estes caminhos verificam o artefato pela cadeia de assinatura do gerenciador de pacotes do seu SO (hash de bottle do Homebrew, repositório apt assinado, assinatura MSI).

**macOS (tap do Homebrew):**

```bash
brew tap tinyhumansai/openhuman
brew install openhuman
```

**Linux (Debian/Ubuntu — repositório apt assinado):**

```bash
sudo apt-get install -y --no-install-recommends gnupg2 curl ca-certificates
curl -fsSL https://tinyhumansai.github.io/arckhe-openhuman/apt/KEY.gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/openhuman.gpg
echo "deb [signed-by=/etc/apt/keyrings/openhuman.gpg arch=amd64] \
  https://tinyhumansai.github.io/arckhe-openhuman/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/openhuman.list
sudo apt-get update
sudo apt-get install -y openhuman
```

**Linux (Arch — AUR):** a [receita AUR `openhuman-bin`](./packages/arch/openhuman-bin/) está no repositório. Após publicada, usuários Arch poderêo instalar com `yay -S openhuman-bin`.

**Windows:** baixe o `.msi` assinado a partir da [release mais recente](https://github.com/tinyhumansai/arckhe-openhuman/releases/latest) e execute.

**`.dmg` / `.deb` / `.AppImage` / `.msi` manuais:** pegue o instalador para sua plataforma direto na [página da última release](https://github.com/tinyhumansai/arckhe-openhuman/releases/latest).

> **Linux:** o AppImage pode travar ao iniciar sob Wayland (e em distros baseadas em Arch com `sharun: Interpreter not found!`) — veja [#2463](https://github.com/tinyhumansai/arckhe-openhuman/issues/2463) para a causa e variáveis de ambiente como contorno. O pacote `.deb` acima evita esses modos de falha em Debian/Ubuntu.

## Alternativa: instalaçêo por script (sem verificaçêo de integridade)

> **Aviso — instalaçêo nêo verificada.** Estes scripts sêo servidos ao vivo de `raw.githubusercontent.com` e **nêo** trazem assinatura separada, entêo `curl … | bash` e `irm … | iex` nêo têm como detectar adulteraçêo dos bytes do script. Prefira sempre os caminhos de **pacotes nativos** acima. Se precisar usar o script, veja "Instalaçêo por script verificada" abaixo.

```bash
# macOS ou Linux x64
curl -fsSL https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.sh | bash

# Windows (PowerShell)
irm https://raw.githubusercontent.com/tinyhumansai/arckhe-openhuman/main/scripts/install.ps1 | iex
```

## Instalaçêo por script verificada (em breve)

O PR2 de [#2620](https://github.com/tinyhumansai/arckhe-openhuman/issues/2620) vai publicar `install.sh.asc` / `install.ps1.asc` como artefatos de release e documentar o fluxo `gpg --verify` (e equivalente Windows) aqui, para que o caminho de script passe a ter verificaçêo de integridade ponta a ponta.

# O que é o OpenHuman?

OpenHuman é um assistente agêntico open-source projetado para integrar-se a você no seu dia a dia. Cada item abaixo aponta para um texto mais profundo na [documentaçêo](https://tinyhumans.gitbook.io/arckhe-openhuman/).

- **Simples, focado em UI & Humano** Uma experiência desktop limpa e fluxos curtos de onboarding levam você da instalaçêo a um agente funcional em poucos cliques — sem setup baseado em config, sem terminal necessário. O agente tem [uma face](https://tinyhumans.gitbook.io/arckhe-openhuman/features/mascot): um mascote de desktop que fala, reage ao ambiente, [entra nas suas reuniões do Google Meet](https://tinyhumans.gitbook.io/arckhe-openhuman/features/mascot/meeting-agents) como participante real, lembra de você por semanas e continua pensando em segundo plano mesmo quando você parou de digitar.

- **[118+ integrações de terceiros](https://tinyhumans.gitbook.io/arckhe-openhuman/features/integrations) com [auto-fetch](https://tinyhumans.gitbook.io/arckhe-openhuman/features/obsidian-wiki/auto-fetch)**: conecte ao Gmail, Notion, GitHub, Slack, Stripe, Calendar, Drive, Linear, Jira e o restante da sua stack com **OAuth de um clique**. Cada conexêo é exposta ao agente como uma ferramenta tipada, e a cada vinte minutos o core percorre cada conexêo ativa e puxa dados novos para a [memory tree](https://tinyhumans.gitbook.io/arckhe-openhuman/features/integrations/auto-fetch). Sem prompts, sem loops de polling para você escrever, entêo o agente já tem o contexto de amanhê hoje de manhê.

  As integrações gerenciadas usam a camada de conectores Composio do OpenHuman. Handshakes OAuth e chamadas de ferramentas de integraçêo passam por proxy no backend gerenciado por padrêo. Se quiser rodar o Composio direto, configure o modo direto com sua própria API key do Composio; os webhooks de trigger em tempo real entêo precisam ser hospedados e ligados por você.

- **[Memory Tree](https://tinyhumans.gitbook.io/arckhe-openhuman/features/memory-tree) + [Obsidian Wiki](https://tinyhumans.gitbook.io/arckhe-openhuman/features/obsidian-wiki)**: uma base de conhecimento local-first construída a partir dos seus dados e da sua atividade. Tudo que você conecta é canonicalizado em chunks Markdown de ≤3k tokens, pontuado e dobrado em árvores hierárquicas de resumo armazenadas em **SQLite na sua máquina**. Os mesmos chunks viram arquivos `.md` em um vault compatível com Obsidian que você pode abrir, navegar e editar, inspirado pelo [workflow obsidian-wiki do Karpathy](https://x.com/karpathy/status/2039805659525644595).

- **Baterias incluídas**: busca na web, um [scraper](https://tinyhumans.gitbook.io/arckhe-openhuman/features/native-tools) de web-fetch, um toolset completo de coder (filesystem, git, lint, test, grep) e [voz nativa](https://tinyhumans.gitbook.io/arckhe-openhuman/features/voice) (STT na entrada, ElevenLabs TTS na saída, lip-sync do mascote, agente ao vivo no Google Meet) já vêm conectados por padrêo. Por padrêo, o [roteamento de modelos](https://tinyhumans.gitbook.io/arckhe-openhuman/features/model-routing) usa o backend OpenHuman para selecionar e fazer proxy do LLM certo para cada workload (raciocínio, rápido ou visêo). Uma assinatura inclui todos os modelos. Sem atrito do tipo "instale um plugin para ler arquivos". Use [IA local opcional via Ollama](https://tinyhumans.gitbook.io/arckhe-openhuman/features/model-routing/local-ai) para workloads suportadas no dispositivo.

- **[Compressêo inteligente de tokens (TokenJuice)](https://tinyhumans.gitbook.io/arckhe-openhuman/features/token-compression)**: toda chamada de ferramenta, resultado de scrape, corpo de email e payload de busca passa por uma camada de compressêo de tokens antes de tocar qualquer modelo LLM. HTML vira Markdown, URLs longas sêo encurtadas, e saída verbosa de ferramentas é deduplicada e resumida via overlay de regras configurável etc... CJK, emoji e outros textos multi-byte sêo preservados grafema por grafema — nunca removidos. Você obtém a mesma informaçêo a uma fraçêo dos tokens. Reduzindo custo & latência em até 80%.

- **[Canais de mensageria](https://tinyhumans.gitbook.io/arckhe-openhuman/features/integrations#messaging-channels)** e **[privacidade & segurança](https://tinyhumans.gitbook.io/arckhe-openhuman/features/privacy-and-security)**: entrada/saída pelos canais que você já usa, com dados de workflow que permanecem no dispositivo, criptografados localmente, tratados como seus.

## Contribuindo a partir do código-fonte

Novo na contribuiçêo? Comece por [`CONTRIBUTING.md`](./CONTRIBUTING.md) para o fluxo de fork/PR e comandos de validaçêo local, ou use o prompt copy-paste para agente de IA em [`CONTRIBUTING-BEGINNERS.md`](./CONTRIBUTING-BEGINNERS.md#optional-let-an-ai-coding-agent-guide-you). O caminho curto é:

1. Instale Git, Node.js 24+, pnpm 10.10.0, Rust 1.93.0 (`rustfmt` + `clippy`), CMake, Ninja, ripgrep e os pré-requisitos de build desktop da plataforma.
2. Faça fork e clone o repositório, depois rode `git submodule update --init --recursive` antes de `pnpm install` para que as sources Tauri/CEF vendorizadas estejam presentes.
3. Use `pnpm dev` para trabalho de UI somente-web, `pnpm --filter openhuman-app dev:app` para o shell desktop, e checks focados como `pnpm typecheck`, `pnpm format:check` e `cargo check -p openhuman --lib` antes de abrir um PR.

Docs mais aprofundadas: [Arquitetura](https://tinyhumans.gitbook.io/arckhe-openhuman/developing/architecture) · [Getting Set Up](https://tinyhumans.gitbook.io/arckhe-openhuman/developing/getting-set-up) · [Cloud Deploy](./gitbooks/features/cloud-deploy.md).

## Contexto em minutos, nêo em semanas

O OpenHuman é o primeiro agent harness que conhece você em minutos. Inspirado pelo [LLM Knowledgebase do Karpathy](https://x.com/karpathy/status/2039805659525644595). A maioria dos agentes começa fria. O Hermes aprende observando você trabalhar; o OpenClaw espera plugins trazerem contexto. De qualquer forma, você gasta dias ou semanas antes que o agente saiba o suficiente sobre sua stack para ser genuinamente útil.

<p align="center">
 <img src="./gitbooks/.gitbook/assets/image (1).png" alt="Diagrama de construçêo de contexto do OpenHuman">
</p>

> O OpenHuman resume e comprime todos os seus documentos, emails & chats; e cria um grafo de memória que deixa seu agente lembrar de tudo sobre você.

O OpenHuman pula a espera. Conecte suas contas, deixe o [auto-fetch](https://tinyhumans.gitbook.io/arckhe-openhuman/features/integrations/auto-fetch) puxar dados localmente em loop de 20 minutos, e entêo deixe as [Memory Trees](https://tinyhumans.gitbook.io/arckhe-openhuman/features/memory-tree) comprimirem tudo em arquivos Markdown armazenados de forma inteligente em um [Obsidian wiki estilo Karpathy](https://tinyhumans.gitbook.io/arckhe-openhuman/features/obsidian-wiki).

Em uma única passagem de sync, o agente tem contexto completo (comprimido) do seu inbox, seu calendário, seus repos, seus docs, suas mensagens. Sem período de treino. Sem "dê algumas semanas". Ele se torna você, controlado por você.

Já faz self-host de [agentmemory](https://github.com/rohitg00/agentmemory) em outros agentes de coding? O OpenHuman traz um backend opcional `Memory` que faz proxy para ele — defina `memory.backend = "agentmemory"` em `config.toml` e o mesmo store durável passa a alimentar o OpenHuman ao lado do Claude Code, Cursor, Codex e OpenCode. Veja a página [agentmemory backend](https://tinyhumans.gitbook.io/arckhe-openhuman/features/obsidian-wiki/agentmemory-backend) para setup.

## OpenHuman vs Outros Agent Harnesses

Comparaçêo de alto nível (produtos evoluem, entêo verifique com cada fornecedor). O OpenHuman foi construído para **minimizar sprawl de fornecedores**, manter **conhecimento de workflow no dispositivo** e dar ao agente uma **memória persistente** dos seus dados, nêo só do chat.

|                     | Claude Cowork     | OpenClaw          | Hermes Agent      | OpenHuman                          |
| ------------------- | ----------------- | ----------------- | ----------------- | ---------------------------------- |
| **Open-source**     | 🚫 Proprietário   | ✅ MIT            | ✅ MIT            | ✅ GNU                             |
| **Simples de iniciar** | ✅ Desktop + CLI  | ⚠️ Terminal-first | ⚠️ Terminal-first | ✅ UI limpa, minutos               |
| **Custo**           | ⚠️ Sub + add-ons  | ⚠️ BYO models     | ⚠️ BYO models     | ✅ Uma sub + TokenJuice            |
| **Memória**         | ✅ Escopo de chat | ⚠️ Depende de plugin | ✅ Self-learning  | 🚀 Memory Tree + vault Obsidian, backend opcional [agentmemory](https://github.com/rohitg00/agentmemory) |
| **Integrações**     | ⚠️ Poucos conectores | ⚠️ BYO         | ⚠️ BYO            | 🚀 118+ via OAuth                  |
| **Auto-fetch**      | 🚫 Nenhum         | 🚫 Nenhum         | 🚫 Nenhum         | ✅ Sync de 20 min na memória       |
| **Sprawl de API**   | 🚫 Chaves extras  | 🚫 BYOK           | 🚫 Multi-vendor   | ✅ Uma conta                       |
| **Roteamento de modelo** | 🚫 Modelo único | ⚠️ Manual         | ⚠️ Manual         | ✅ Built-in                        |
| **Ferramentas nativas** | ✅ Só código   | ✅ Só código      | ✅ Só código      | ✅ Código + busca + scraper + voz  |

# Dê uma estrela no GitHub

_Construindo rumo à AGI e à consciência artificial? Dê uma estrela ao repositório e ajude outros a encontrarem o caminho._

<p align="center">
 <a href="https://www.star-history.com/#tinyhumansai/openhuman&type=date&legend=top-left">
 <picture>
 <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=tinyhumansai/openhuman&type=date&theme=dark&legend=top-left" />
 <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=tinyhumansai/openhuman&type=date&legend=top-left" />
 <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=tinyhumansai/openhuman&type=date&legend=top-left" />
 </picture>
 </a>
</p>

# Hall da Fama dos Contribuidores

Mostre amor e apareça no hall da fama. Contribuidores ganham merch grátis e acesso especial ao nosso [Discord](https://discord.tinyhumans.ai/).

<a href="https://github.com/tinyhumansai/arckhe-openhuman/graphs/contributors">
 <img src="https://contrib.rocks/image?repo=tinyhumansai/openhuman" alt="Contribuidores do OpenHuman" />
</a>
