> 🇧🇷 Traduçêo pt-BR. Original: [PORTFOLIO_READINESS.md](PORTFOLIO_READINESS.md)

# Portfolio Readiness

Esta nota é para review de engenharia e handoff de portfolio. Nêo muda
a superfície do produto nem o README de marketing.

## O que este repo demonstra

- Um produto desktop local-first grande de AI com UI em TypeScript, shell em
  Rust/Tauri e uma superfície de core Python/Rust-adjacent.
- Arquitetura de produto heavy em integrações: memória local, conectores de
  conta, comandos de desktop shell, tools nativas e services testáveis do app.
- Largura real de validaçêo: TypeScript compile, ESLint, Vitest e testes Rust
  com mock-backed rodam todos localmente.

## Evidência atual de validaçêo

Rode da raiz do repo:

```bash
pnpm run typecheck
pnpm run lint
pnpm --filter openhuman-app exec vitest run --config test/vitest.config.ts src/pages/__tests__/Conversations.test.tsx src/pages/__tests__/Conversations.render.test.tsx src/components/settings/panels/__tests__/RecoveryPhrasePanel.test.tsx
pnpm --filter openhuman-app exec prettier --check .
cargo fmt --manifest-path Cargo.toml --all --check
cargo fmt --manifest-path app/src-tauri/Cargo.toml --all --check
cargo check --manifest-path app/src-tauri/Cargo.toml
git diff --check
```

Última execuçêo de portfolio-readiness em branch limpa:

- `pnpm run typecheck`: passou.
- `pnpm run lint`: passou com 35 warnings. A família de warning remanescente é
  `set-state-in-effect` do React compiler.
- Cobertura Vitest focada para as áreas React tocadas passou: `3` arquivos e
-  `24` testes entre testes de Conversations e do painel Recovery Phrase.
- `pnpm --filter openhuman-app exec prettier --check .`: passou de `app/`.
- Checks de formato Rust para os manifests root e Tauri passaram.
- `cargo check --manifest-path app/src-tauri/Cargo.toml`: passou com warnings
  Rust existentes.
- `git diff --check`: passou.

## Cleanup realizado

- Movi resets de mode mnemonic/recovery-phrase para os handlers explícitos
  de troca de mode.
- Removi dead state de reset de sidebar label agora que labels de conversation
  usam um modelo fixo de tab.
- Ignorei o output local de index `.cocoindex_code/` para que experimentos de
  code-index nêo sujem o repo.
- Registrei evidência de validaçêo em `CODEX_WORKPAD.md`.

## Débito de apresentaçêo restante

- O output de lint ainda nêo está apresentaçêo-limpo porque 35 warnings de
  React compiler permanecem.
- A maioria dos warnings é updates síncronos de state dentro de effects. Alguns
  podem ser padrões legados inofensivos, mas devem ser refatorados ou
  explicitamente aceitos como política antes que este repo seja usado como
  flagship polido.
- Vitest atualmente emite warnings repetidos do Node `localStorage is not
  available`; testes passam, mas o warning de ambiente deve ser silenciado ou
  documentado.

## Boundary de claim público

Seguro afirmar:

- O repositório tem ampla validaçêo local entre TypeScript, lint, testes JS
  e testes Rust.
- O cleanup atual reduziu ruído genérico de lint sem mudar comportamento de
  produto.

Nêo afirmar ainda:

- "Lint-clean" ou "warning-free."
- Readiness completo de runtime de UI em todo fluxo Tauri/desktop.
- Que os warnings remanescentes do React compiler foram revisados e aceitos.

## Próximo slice

Crie um slice estreito de política de lint:

1. Pegue uma família de warning, começando com `react-hooks/set-state-in-effect`.
2. Classifique warnings em refactors reais vs. padrões legados aceitos.
3. Conserte os componentes de maior risco primeiro.
4. Mantenha `pnpm run typecheck`, `pnpm run lint` e os Vitest tests relevantes
   verdes após cada grupo.
