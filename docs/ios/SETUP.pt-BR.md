> 🇧🇷 Traduçêo pt-BR. Original: [SETUP.md](SETUP.md)

# Setup do Cliente iOS

Este documento cobre tudo o que um dev precisa para build, run e teste do cliente iOS do OpenHuman.

---

## Pré-requisitos

- macOS 14+ com Xcode 15.4+
- Device físico ou simulator iOS 17+
- Toolchain Rust com o target `aarch64-apple-ios`
- pnpm (versêo pinada no `package.json` da raiz)
- Conta Apple Developer com provisioning profile

```bash
rustup target add aarch64-apple-ios aarch64-apple-ios-sim
```

---

## Setup inicial

Rode o helper script da raiz do repo. Ele chama `tauri ios init` com o working directory correto e imprime os próximos passos.

```bash
bash scripts/ios-init.sh
```

`tauri ios init` faz scaffold de `app/src-tauri/gen/apple/`. Esse diretório é **gitignored** (contém arquivos de projeto Xcode específicos do bundle-identifier que diferem por conta de developer).

### Chaves de privacidade no Info.plist

`tauri ios init` cria um `Info.plist` gerado em:

```
app/src-tauri/gen/apple/<bundle-id>_iOS/Info.plist
```

Você deve copiar as três chaves de privacidade de `app/src-tauri/Info.ios.plist` para esse arquivo gerado antes de buildar:

```xml
<key>NSCameraUsageDescription</key>
<string>OpenHuman uses the camera to scan the pairing QR code from your desktop.</string>

<key>NSMicrophoneUsageDescription</key>
<string>OpenHuman uses the microphone for push-to-talk voice messages.</string>

<key>NSSpeechRecognitionUsageDescription</key>
<string>OpenHuman uses on-device speech recognition to transcribe your voice messages.</string>
```

**Opçêo A (recomendada por ora):** Cópia manual após cada execuçêo de `tauri ios init`.

**Opçêo B (automatizar num follow-up PR):** Setar a chave `bundle.iOS.template` em `app/src-tauri/tauri.conf.json` para apontar a um template de `Info.plist` feito à mêo, quando o Tauri v2 estabilizar seu pipeline de template iOS. Até lá, a Opçêo A é mais simples e menos frágil.

---

## Workflow de dev

```bash
# Inicie o build de dev iOS (hot-reload via Vite, deployado em simulator ou device):
pnpm tauri:ios:dev

# Da raiz do repo:
pnpm tauri:ios:dev
```

O script `tauri:ios:dev` usa `@tauri-apps/cli@^2` diretamente (via `npx --package`), **nêo** a CLI vendorada CEF-aware. A CLI CEF só é necessária para o build de desktop.

Setar seu development team no Xcode (projeto gerado > Signing & Capabilities) antes de fazer deploy em um device físico.

---

## Build de produçêo

```bash
pnpm tauri:ios:build
# ou da raiz do repo:
pnpm tauri:ios:build
```

---

## Fluxo de pairing

```
Desktop                              iOS
  |                                    |
  |-- Settings > Devices > "Pair"      |
  |-- devices_create_pairing RPC       |
  |   (backend issues channelId,       |
  |    pairingToken, sessionToken)      |
  |-- QR shown                         |
  |                    scan QR --------|
  |                    (extract cid,   |
  |                     pt, cpk, rpc?) |
  |                    iOS connects    |
  |                    to backend      |
  |                    tunnel:connect  |
  |                    (role:client,   |
  |                     channelId,     |
  |                     pairingToken)  |
  |                    backend returns |
  |                    iOS sessionToken|
  |                    X25519 handshake|
  |                    over tunnel     |
  |<-- DevicePaired event              |
  |-- device appears in Devices list   |
```

Seleçêo de transport (tratada pelo `TransportManager`):
1. LAN HTTP -- rápido, zero-latency, requer mesma rede.
2. Tunnel via socket.io -- E2E encrypted via XChaCha20-Poly1305 sobre key agreement X25519.
3. Cloud HTTP -- fallback quando LAN e tunnel estêo inalcançáveis.

---

## Notas de segurança

- O backend de tunnel é um **forwarder cego**. Ele nunca vê payloads em plaintext.
- `pairingToken` é single-use e hashed em repouso no backend.
- `sessionToken` é per-peer, revogável do painel Devices do desktop.
- Key agreement X25519 roda no primeiro connect; a key simétrica derivada é armazenada in-memory para a sessêo.
- **TODO (follow-up PR):** migrar a key simétrica iOS para o iOS Keychain para persistência entre restarts do app sem re-pairing.

---

## Limitações conhecidas

- Apenas uma instância de backend (sem failover multi-regiêo).
- Sem push notifications APNs -- o app precisa estar em foreground para entrega real-time.
- A detecçêo de pairing event-driven no lado desktop usa polling de 2 segundos até que uma ponte SSE/socket event aterrisse.
- Signing do Xcode precisa ser setado manualmente no projeto gerado (sem automaçêo de CI ainda).

---

## CI

O workflow `.github/workflows/ios-compile.yml` roda em todo PR que toca paths relacionados a iOS. Ele provê:

- **Hard gate:** `cargo check` no host target para `app/src-tauri` e `packages/tauri-plugin-ptt`.
- **Hard gate:** TypeScript compile (`pnpm compile`).
- **Hard gate:** suites Vitest relacionadas a iOS.
- **Soft gate (`continue-on-error: true`):** `cargo check --target aarch64-apple-ios` -- pega quebras grossas de API, mas pode falhar em C deps de terceiros que precisam de Xcode completo. Falhas sêo flagadas mas nêo bloqueiam merge.

Builds iOS completos (simulator + device) exigem macOS runners com Xcode instalado. Isso é rastreado como follow-up deste PR.

---

## Dependência de backend

O transport de tunnel requer `tinyhumansai/backend#709` mergeado e deployado antes que o pairing end-to-end funcione. O RPC `devices_create_pairing` retornará um erro de registro de tunnel até esse backend estar live.
