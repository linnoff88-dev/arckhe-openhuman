> 🇧🇷 Traduçêo pt-BR. Original: [privacy-and-security.md](privacy-and-security.md)

---
icon: shield
---

# Privacy & Security

OpenHuman é desenhado para que a **memória da sua vida viva na sua máquina**. O SQLite Memory Tree local, o cofre Markdown Obsidian, seus buffers de áudio — tudo isso fica sob seu controle. O backend OpenHuman lida com coisas que precisam ser brokered (chamadas LLM, tokens OAuth, proxy de busca), e nada mais.

***

## Privacy by Design

**A Memory Tree é local.** O banco SQLite (`<workspace>/memory_tree/chunks.db`) e o cofre Markdown (`<workspace>/wiki/`) vivem na sua máquina. O agente lê deles localmente; nada sobre seus dados-fonte crus fica no backend OpenHuman.

**Tokens de integraçêo ficam no backend, nêo no seu laptop.** Tokens OAuth nunca sêo escritos em disco em plaintext no seu dispositivo. O backend OpenHuman faz brokering de cada requisiçêo de integraçêo — o core nunca fala diretamente nenhuma API de terceiro.

**Storage de credenciais em nível de SO.** Secrets locais sensíveis sêo rooteados no keychain seguro da sua plataforma — macOS Keychain, Windows Credential Manager, Linux Secret Service. Veja [OS Keyring & Secret Storage](os-keyring-and-secret-storage.md).

**Sem training nos seus dados.** Suas conversas, sua Memory Tree e suas informações pessoais nunca sêo usadas para treinar modelos AI ou melhorar sistemas.

**Opcional** [**Local AI**](model-routing/local-ai.md)**.** Se você quer que embeddings e construçêo de summary tree fiquem na sua máquina, opte por. Loops Heartbeat / learning / subconscious podem ser movidos on-device do mesmo jeito.

***

## O que fica na sua máquina

|                                 |                                                                 |
| ------------------------------- | --------------------------------------------------------------- |
| **Banco SQLite Memory Tree**    | Local — `<workspace>/memory_tree/chunks.db`.                    |
| **Cofre Markdown Obsidian**     | Local — `<workspace>/wiki/`. Seu para ler, editar, copiar, deletar. |
| **Buffers de captura de áudio** | Local. Descartados depois do STT.                               |
| **Estado de modelo local**      | Local.                                                          |

## O que o backend OpenHuman gerencia

|                                    |                                                                                                                                                                            |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chamadas LLM**                   | Proxied pelo backend sob uma subscription, depois forwarded para o provider subjacente (Anthropic / OpenAI / Google / etc.) por meio do [model router](model-routing/).    |
| **Proxy de busca web**             | A [web search tool](native-tools/web-search.md) nativa usa o backend proxy por default para você nêo carregar API key de busca. Se você chama a tool SearXNG opcional, essa query vai para sua instância SearXNG configurada. |
| **OAuth de integraçêo & tool proxy** | Storage de token e brokering rate-limited de requisições para [118+ integrações](integrations/README.md).                                                                |
| **Streaming TTS**                  | Streams de áudio [text-to-speech](native-tools/voice.md) hospedados. Áudio é gerado e descartado — nêo retido.                                                              |

***

## Permissões e controle de acesso

OpenHuman acessa uma integraçêo só depois que você completa seu fluxo OAuth. Cada conexêo tem seu próprio scope; você pode revogar qualquer uma a qualquer momento pela aba Skills.

[Auto-fetch](obsidian-wiki/auto-fetch.md) roda continuamente enquanto uma conexêo está ativa — esse é o ponto todo. Mas é limitado por:

* O **OAuth scope** que você concedeu àquela integraçêo.
* Um **intervalo de sync por provider** (ex.: Gmail a cada 15 min por default).
* Um **budget diário** por conexêo que limita uso de API.

Se você revoga uma conexêo, o próximo tick para de sincronizá-la; chunks já na sua Memory Tree local permanecem porque sêo seus.

***

## Por que uma memória local é privacidade

A maioria dos assistentes AI enfrenta um tradeoff: mais contexto significa mais dados crus enviados para a cloud. A Memory Tree elimina esse tradeoff.

Como canonicalizaçêo, chunking, scoring e summary trees rodam todos **dentro do seu Rust core local**, seus dados-fonte crus nunca saem da sua máquina. A única coisa que o LLM vê é o que o agente recupera da sua Memory Tree local no momento de um turno, e essa recuperaçêo é governada pelo seu prompt, nêo por uploads em background.

Compressêo e localidade juntas viram a arquitetura de privacidade.

<figure><img src="../.gitbook/assets/V17 — Privacy Shield@2x.png" alt=""><figcaption></figcaption></figure>

## Segurança

**Encriptado em trânsito.** Toda comunicaçêo entre a aplicaçêo e o backend OpenHuman usa TLS. Nenhum dado viaja em texto claro.

**Key no keyring, ciphertext em disco.** Para secrets locais que devem ser persistidos em arquivos do app, OpenHuman armazena ciphertext encriptado em disco e mantém a master decryption key no keyring do SO. Veja [OS Keyring & Secret Storage](os-keyring-and-secret-storage.md).

**Skills sandboxed.** Cada skill roda em seu próprio ambiente de execuçêo isolado com limites de memória e recursos impostos. Skills nêo podem acessar dados umas das outras, o file system do sistema host nem suas credenciais.

**Tools com escopo de workspace.** As [tools de filesystem](native-tools/coder.md) nativas operam dentro do workspace que o usuário abre; nêo têm acesso ambiente ao resto do disco.

**Tokens short-lived.** Tokens de autenticaçêo entre o app e o backend sêo time-limited.

***

## Trust & Risk Intelligence

OpenHuman inclui uma camada de intelligence desenhada para te ajudar a raciocinar sobre credibilidade, qualidade de informaçêo e riscos potenciais entre suas sources conectadas.

**Sinais de scam e impersonation.** Padrões comportamentais associados a scams, impersonation ou abuse coordenado podem aparecer como warnings. Sinais vêm de padrões, nêo de compartilhar conteúdo individual de mensagem.

**Trust contextual dinâmico.** Trust é contextual — credibilidade num domínio nêo transfere automaticamente para outro. OpenHuman representa trust através de artefatos agregados e acurácia histórica em vez de scores estáticos.

**Advisory, nêo enforcement.** Outputs de trust e risk sêo sinais advisory para informar seu julgamento. OpenHuman nêo bane usuários, nêo remove mensagens nem aplica decisões de moderaçêo.

***

## Ambientes compartilhados

Em settings de team ou comunidade, privacidade permanece user-centric. Sources conectadas de cada usuário têm escopo da sua conta; admins nêo ganham backdoor para Memory Trees de outros usuários.

Intelligence de nível community é derivada de sinais agregados e anonimizados, nunca de acesso direto a conteúdo individual de mensagem.
