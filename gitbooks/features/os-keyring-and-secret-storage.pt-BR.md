> 🇧🇷 Traduçêo pt-BR. Original: [os-keyring-and-secret-storage.md](os-keyring-and-secret-storage.md)

---
icon: key
---

# OS Keyring & Secret Storage

OpenHuman usa o **credential store seguro do sistema operacional** para proteger os secrets que precisam viver no seu dispositivo.

Em builds desktop, isso significa:

* **macOS:** Keychain
* **Windows:** Credential Manager
* **Linux:** Secret Service / libsecret

Esta é a raiz de trust para material de secret local. OpenHuman nêo depende de um arquivo `.env` plaintext nem de um arquivo de config local plaintext para credenciais de usuário.

***

## O que vai para o OS keyring

OpenHuman usa o OS keyring para dois tipos de material de secret local:

### 1. Entries de credencial

Quando uma feature precisa de um slot de credencial local, OpenHuman armazena no keyring da plataforma em vez de escrever o secret cru num arquivo de config normal.

Exemplos incluem:

* API keys de provider armazenadas localmente
* tokens de sessêo e bearer que devem permanecer on-device
* material de secret de wallet onde aplicável

Estas entries têm escopo sob o próprio namespace de key do OpenHuman para nêo colidirem com apps nêo relacionados.

### 2. A master encryption key

Alguns valores sensíveis ainda precisam viver **dentro de arquivos locais** porque a config da aplicaçêo em si é baseada em arquivo.

OpenHuman lida com isso dividindo o storage em dois:

* o **valor secret em disco** é armazenado como ciphertext encriptado
* a **master key usada para decriptá-lo** vive no OS keyring

Isso significa que seus arquivos de config e state locais podem conter valores encriptados sem a decryption key ficar ao lado em plaintext.

***

## O que fica encriptado em disco

Quando OpenHuman precisa persistir application settings sensíveis localmente, escreve o **ciphertext** em disco e mantém a key no OS keyring.

Isso cobre secrets locais como:

* BYO API keys para providers suportados
* channel e webhook secrets armazenados em config local
* outros settings de secret persistidos localmente exigidos por features desktop

O formato de encryption é authenticated, entêo OpenHuman pode detectar tampering em vez de aceitar silenciosamente ciphertext modificado.

Na prática, o modelo de segurança é:

* **key no keyring**
* **ciphertext em arquivo**
* **plaintext só em memória quando necessário**

***

## Por que isso é melhor que config plaintext

Se sua máquina tem backup de workspace local, pasta de sync ou support bundle, secrets em plaintext em arquivos de config sêo uma vulnerabilidade.

Usar o OS keyring como root secret store dá ao OpenHuman uma divisêo mais segura:

* arquivos de config podem ser copiados sem expor credenciais cruas
* inspeçêo acidental de log ou arquivo é menos provável de revelar secrets
* a decryption key é delegada ao credential system da plataforma em vez de um arquivo plaintext gerenciado pelo app

Isto nêo substitui full-disk encryption nem segurança de conta de SO. É uma maneira mais estreita e forte de lidar com secrets de aplicaçêo.

***

## Integrações gerenciadas vs secrets locais

Nem todo secret segue o mesmo path.

### Integrações gerenciadas

Para o fluxo default de integraçêo gerenciada, tokens OAuth de terceiros sêo gerenciados pelo backend OpenHuman. Seu app local **nêo** precisa persistir esses tokens de provider em plaintext na sua máquina.

### Credenciais BYO locais

Quando você escolhe um path bring-your-own-key ou direct-mode, OpenHuman trata essas credenciais como **secrets locais** e as protege usando o OS keyring mais storage local encrypted-at-rest onde necessário.

***

## Migraçêo de instalações antigas

Versões mais antigas podiam manter material de encryption local em formato baseado em arquivo.

Builds desktop atuais migram esse material para o OS keyring e mantêm os payloads encriptados em disco. O objetivo é mover o root secret para fora de arquivos comuns e para o credential store da plataforma, sem exigir que usuários reentrem cada secret à mêo.

***

## Nota de plataforma

Esta página descreve **desktop** OpenHuman: o app Tauri em macOS, Windows e Linux.

Em ambientes de development e test, o repositório pode usar overrides específicos de test para que runs automatizados nêo dependam de um keychain interativo do SO. Isso é uma conveniência de developer, nêo o modelo de segurança desktop do usuário final.

***

## Veja também

* [Privacy & Security](privacy-and-security.md)
* [Third-party Integrations](integrations/README.md)
* [Local AI (optional)](model-routing/local-ai.md)
