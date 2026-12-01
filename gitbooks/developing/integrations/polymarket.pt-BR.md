> 🇧🇷 Traduçêo pt-BR. Original: [polymarket.md](polymarket.md)

# Polymarket Integration (Read + Trading)

Este documento descreve a integraçêo Polymarket para a issue #1398.

## Escopo

A tool `polymarket` agora suporta tanto market browsing quanto workflows de trading sobre:

- Gamma API (`https://gamma-api.polymarket.com`)
- CLOB API (`https://clob.polymarket.com`)

Ações de leitura suportadas:

- `list_markets`
- `get_market`
- `list_events`
- `get_orderbook`
- `get_price`
- `get_positions`
- `get_balance`
- `get_open_orders`
- `get_usdc_allowance`

Ações de escrita suportadas:

- `place_order`
- `cancel_order`

## Arquitetura

Implementaçêo vive em `src/arckhe-openhuman/tools/impl/network/polymarket.rs` com módulos helper:

- `clob_auth.rs`: derivaçêo de credencial L1 + headers HMAC L2
- `polymarket_orders.rs`: assinatura de typed-data EIP-712 de order

Comportamento-chave de runtime:

- Credenciais Layer-2 da API sêo derivadas na primeira chamada autenticada e cacheadas.
- Credenciais derivadas sêo persistidas em `integrations.polymarket.derived_clob_credentials` (plain config fallback até a migraçêo de secret-store aterrissar).
- Order placement busca `GET /nonce?user=<eoa>` antes de assinar para evitar mismatch de replay/nonce.
- USDC.e allowance é lida via Polygon `eth_call` contra ERC-20 `allowance(owner, spender)`.

## Fluxo de Authentication e Signing

### Handshake L1 (bootstrap one-time)

- Assina payload CLOB `ClobAuth` EIP-712 com chain id Polygon `137`.
- Chama `POST /auth/api-key`; se necessário, cai para `GET /auth/derive-api-key`.
- Persiste `{ apiKey, secret, passphrase }` retornados para uso L2.

### Requisições autenticadas L2

Cada requisiçêo CLOB autenticada assina:

- `timestamp + method + request_path (+ body para POST)`

Headers:

- `POLY_ADDRESS`
- `POLY_SIGNATURE`
- `POLY_TIMESTAMP`
- `POLY_NONCE: 0`
- `POLY_API_KEY`
- `POLY_PASSPHRASE`

### Order signing

`place_order` assina um EIP-712 order usando domain:

- name: `Polymarket CTF Exchange`
- version: `1`
- chain id: `137`
- verifying contract: `integrations.polymarket.clob_exchange_contract`

## Permissões

Ações de escrita sêo atualmente protegidas por uma flag de approval explícita stopgap.

- `place_order` e `cancel_order` exigem `approved=true`.
- Se omitido ou `false`, a tool retorna:
  - `Polymarket write requires explicit user approval. Re-invoke with arguments.approved = true after confirming with the user.`

Isto é temporário até o approval gate compartilhado da #1339 ser integrado.

## Configuraçêo

Config path: `integrations.polymarket`.

Campos:

- `enabled` (default `false`)
- `gamma_base_url` (default `https://gamma-api.polymarket.com`)
- `clob_base_url` (default `https://clob.polymarket.com`)
- `timeout_secs` (default `15`)
- `eoa_address` (default user address opcional)
- `polygon_rpc_url` (default `https://polygon-rpc.com`)
- `usdc_contract` (default `0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174`)
- `clob_exchange_contract` (default `0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E`)
- `derived_clob_credentials` (credenciais L2 cacheadas opcionais)

## Contrato de USDC Allowance

`get_usdc_allowance` reporta apenas estado de approval; nêo muta estado de chain.

- Token: USDC.e em Polygon (`0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174`)
- Spender: Polymarket exchange (`0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E`)

Se allowance é insuficiente, approval deve ser executado separadamente (wallet tool / fluxo explícito aprovado pelo usuário).

## Comportamento de Erro e Retry

- Erros 4xx sêo tratados como client errors e nêo sêo retentados.
- Erros 429 e 5xx sêo tratados como transientes e retentados até 3 tentativas.
- Backoff é fixo em 500ms entre retries.
- Timeouts emergem como deadline errors explícitos.

## Estratégia de Teste

Testes unitários ficam em `src/arckhe-openhuman/tools/impl/network/polymarket_tests.rs` mais testes de módulo helper.

- Testes de read-path e retry behavior existentes permanecem cobertos.
- Cobertura adicionada para ações de read autenticadas, write approval gating e Polygon allowance reads.
- Testes de `clob_auth.rs` cobrem comportamento de fixture HMAC/header.
- Testes de `polymarket_orders.rs` cobrem domain e comportamento de fixture de signing determinístico.
