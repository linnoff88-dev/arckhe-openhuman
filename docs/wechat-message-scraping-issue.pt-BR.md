> 🇧🇷 Tradução pt-BR. Original: [wechat-message-scraping-issue.md](wechat-message-scraping-issue.md)

# Adicionar scraping de mensagens do WeChat ao contexto e memória

## Resumo

Ingerir mensagens da webview do WeChat embutida no OpenHuman para que o agent possa usar conversas recentes do WeChat como contexto e persistir histórico útil em memória.

## Problema

Conseguimos embutir o WeChat Web no shell do Tauri para sign-in e uso manual, mas o OpenHuman ainda não extrai dados de mensagens dessa superfície. Isso deixa uma lacuna para usuários que se coordenam pelo WeChat, especialmente para comunidades e times baseados na China. O trabalho precisa respeitar os limites da plataforma do WeChat Web, evitar scraping amplo do DOM (que quebra facilmente) e manter o conteúdo privado das mensagens restrito a superfícies explícitas do produto e a caminhos de armazenamento consentidos.

## Solução (opcional)

Adicionar um caminho dedicado de ingestão por webview do WeChat, seguindo o modelo Franz-style de conta existente, mas com extração específica do provider para chats, mensagens, estado de não-lidos e identificadores estáveis de conta/chat. O escopo deve cobrir:

- Tauri/app shell:
  Adicionar um caminho de extrator específico do WeChat para a webview embutida, com tratamento claro de load-state e retries limitados quando o estado de login/sessão muda.
- Core:
  Definir um contrato de ingestão de webview do WeChat que possa escrever snapshots normalizados de mensagens em namespaces de context/memory, semelhante a outros providers de webview-account.
- Salvaguardas de produto:
  Gatear a persistência atrás das superfícies de memória/escrita existentes, documentar o que é armazenado e tornar fácil desabilitar ou purgar.

## Critérios de aceitação

- [ ] **Extração do WeChat embutido** — O OpenHuman consegue detectar a superfície ativa de chat do WeChat e extrair dados normalizados de mensagens da webview embutida.
- [ ] **Ingestão em context + memory** — Mensagens extraídas do WeChat podem ser escritas no pipeline existente de context/memory com proveniência por provider/conta.
- [ ] **Superfícies de unread/respond** — Atividade não-lida ou acionável do WeChat aparece nos mesmos fluxos de provider-surface/respond-queue usados por outras integrações de mensageria, quando aplicável.
- [ ] **Privacidade + controle** — Usuários podem entender, desabilitar e purgar dados derivados do WeChat usando os controles existentes de conta/memória ou adições claramente delimitadas.
- [ ] **Testes** — adicionar cobertura focada de Vitest e Rust para o caminho do provider WeChat, incluindo pelo menos um caso de falha/edge.
- [ ] **Diff coverage ≥ 80%** — o PR de implementação atende ao gate de cobertura por linhas alteradas (Vitest + cargo-llvm-cov, enforçado por [`.github/workflows/coverage.yml`](../.github/workflows/coverage.yml)).

- Avaliar se o WeChat precisa de um caminho de scanner nativo, bridge injetada ou abordagem híbrida após validar o que o cliente web embutido expõe em runtime.

## Relacionado

- Segue o suporte inicial à webview do WeChat no Tauri adicionado em `feat/wechat-webview-support`.
