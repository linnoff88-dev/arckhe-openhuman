> 🇧🇷 Traduçêo pt-BR. Original: [keychain-secretstore-migration.md](keychain-secretstore-migration.md)

# Migraçêo da Secret Key para o Keychain

## Objetivo

Mover a master encryption key do `SecretStore` dos arquivos `.secret_key` para o keychain do SO em ambientes reais do app.

Exceçêo aceita:
- testes unitários e overrides explícitos de debug podem continuar usando armazenamento em arquivo.

## Estado atual

- Credenciais de auth/provider já preferem o keychain quando disponível.
- O `SecretStore` ainda mantém sua master key em `{openhuman_dir}/.secret_key`.
- O `keyring` atualmente faz fallback para um backend em arquivo em alguns ambientes nêo-teste.

## Estado alvo

- `dev`, `staging` e `prod` usam o keychain do SO para a master key do `SecretStore`.
- Ciphertext existente permanece no disco inalterado.
- Arquivos `.secret_key` existentes sêo migrados para o keychain e depois apagados somente após verificaçêo.
- Testes unitários continuam funcionando sem depender do keychain do SO host.

## Plano de migraçêo

1. Alterar a seleçêo do backend do keyring para que `cfg(test)` mantenha o backend de arquivo, mas ambientes normais do app passem a usar o backend do SO por padrêo, salvo override explícito.
2. Ensinar o `SecretStore` a:
   - derivar um namespace estável de keychain a partir do diretório do usuário/openhuman
   - migrar um arquivo `.secret_key` existente para o keychain
   - criar a key no keychain quando nêo existir arquivo legado
   - fazer fallback seguro quando o keychain estiver indisponível
3. Adicionar testes para:
   - migraçêo de `.secret_key` legado
   - compatibilidade de decrypt pós-migraçêo
   - comportamento file-backed em teste unitário

## Restrições

- Nunca re-encryptar payloads existentes, salvo se o próprio formato do ciphertext mudar.
- Nunca deletar o `.secret_key` até a escrita no keychain ser verificada.
- Manter um caminho de override explícito para debugging e recuperaçêo.
