> 🇧🇷 Tradução pt-BR. Original: [platform.md](platform.md)

---
description: >-
  O que o OpenHuman ship (app desktop nativo React + Tauri v2 com Rust core),
  plataformas suportadas, e o que está em escopo hoje.
icon: layer-plus
---

# Platform & Availability

OpenHuman é uma aplicação desktop nativa, não uma extensão de browser, não um wrapper Electron. Construído em **React + Tauri v2** com **Rust core**, ship pequeno, inicia rápido e fica fora do caminho.

***

## Plataformas suportadas

| Plataforma  | Arquiteturas         | Distribuição                                   |
| ----------- | -------------------- | ---------------------------------------------- |
| **macOS**   | Intel, Apple Silicon | `.dmg` installer, Homebrew                     |
| **Windows** | x64, ARM64           | `.msi` installer                               |
| **Linux**   | x64                  | AppImage, `.deb`, AUR recipe (`openhuman-bin`) |

### Notas do Linux AppImage

O Linux AppImage é construído para desktops x64 e é o asset default selecionado
pelo curl installer. Em distros mais novas, especialmente builds que apertam
namespaces de usuário não privilegiados ou defaults AppArmor, o startup do AppImage
pode falhar antes do OpenHuman alcançar seu próprio crash reporter. Sintomas conhecidos incluem:

- `unshare: write failed /proc/self/uid_map: Operation not permitted`
- `Interpreter not found!`
- `cannot execute binary file`

Quando isso acontece, prefira o pacote `.deb` em sistemas Debian/Ubuntu. Para
Fedora, openSUSE e outras distros não-Debian, inclua a versão da distro, versão do
kernel, stack GPU/driver e o filename exato do AppImage ao reportar a issue para
mantenedores distinguirem restrições do host de runtime de AppImage mal empacotado.

***

## Por que nativo importa

OpenHuman é construído como aplicação nativa em vez de wrapper web por três razões.

**Footprint pequeno.** Uma fração do tamanho de tools típicas de comunicação. Inicia em menos de um segundo e usa memória mínima.

**Startup rápido.** Sem engine de browser para inicializar. Pronto para aceitar requisições imediatamente.

**Segurança em nível de SO.** Credenciais vivem no keychain seguro da sua plataforma — macOS Keychain, Windows Credential Manager, Linux Secret Service. Dados sensíveis nunca ficam em browser storage ou arquivos em texto claro. O banco SQLite da Memory Tree local vive na sua pasta workspace, possuído por você.

***

## Arquitetura num relance

```
┌──────────────────────────────────────────────────┐
│ Tauri shell - windowing, integração SO │
└──────────────────────────────────────────────────┘
 │ JSON-RPC ↕
┌──────────────────────────────────────────────────┐
│ Rust core (`openhuman` sidecar) │
│ • Memory Tree, integrações, auto-fetch │
│ • Model router, TokenJuice, native tools │
│ • Voz (STT in, TTS out, agente Meet) │
└──────────────────────────────────────────────────┘
 │
┌──────────────────────────────────────────────────┐
│ React frontend - telas, navegação │
└──────────────────────────────────────────────────┘
```

O shell é um delivery vehicle (windowing, lifecycle de processo, IPC). Toda a lógica de produto vive no Rust core. O React frontend fala com o core via JSON-RPC. Veja [Architecture](../developing/architecture/) para o quadro completo.

***

## Uso remoto/headless

Servidores Linux podem hospedar o Rust core sem uma sessão desktop. O formato
de produção é um serviço JSON-RPC `openhuman-core` remoto mais um cliente desktop
local configurado com aquela URL de core e bearer token.

Uma UI de browser privada é possível para development/preview servindo o
frontend Vite e apontando-o para o core remoto, mas não é substituto pleno
para o shell desktop. Deep links nativos, controles de tray, acesso ao keychain
do SO, scanners de conta CEF e integrações screen/window ainda exigem o app Tauri.
Veja [Cloud Deploy](cloud-deploy.md#remote-ui-choices) para o setup atual de UI remota.

***

## Comunicação em tempo real

O app desktop mantém conexão persistente com o backend OpenHuman. Respostas streamam conforme são geradas; outputs aparecem progressivamente, não depois de um hang. Se a rede cai, o app reconecta automaticamente com backoff progressivo.

***

## Comportamento offline

Seu estado local persiste no seu dispositivo. Preferências, configurações e configs de sources conectadas permanecem disponíveis offline. A Memory Tree local é totalmente acessível — você pode navegar pelo [cofre Obsidian](obsidian-wiki/) e ler suas notas existentes sem nenhuma conexão de rede.

Auto-fetch e chamadas LLM ao vivo exigem conectividade. Quando a rede volta, o próximo tick de 20 minutos retoma de onde parou.

***

## Auto-update

O shell desktop se auto-atualiza via o plugin de updater do Tauri contra um manifest publicado em GitHub Releases. O sidecar core do OpenHuman vem dentro do mesmo bundle, então um update de shell atualiza ambos.
