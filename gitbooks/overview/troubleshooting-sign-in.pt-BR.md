> 🇧🇷 Traduçêo pt-BR. Original: [troubleshooting-sign-in.md](troubleshooting-sign-in.md)

---
description: >-
  Diagnostica falhas de sign-in, callbacks OAuth que nêo completam e problemas
  de autenticaçêo RPC do core remoto.
icon: key
---

# Troubleshooting Sign-In

Use este checklist quando o social sign-in trava, volta para a tela welcome, ou o core loga uma requisiçêo nêo autorizada em `/auth`.

## Verifique a alcançabilidade do backend

Da mesma rede que o app desktop, verifique os endpoints públicos do OpenHuman:

```bash
curl -I https://tinyhumans.ai/
curl -I https://api.tinyhumans.ai/health
```

Se o site carrega mas o endpoint da API falha, o app desktop pode nêo conseguir trocar callbacks OAuth por uma sessêo. Capture o status HTTP, a regiêo e o resultado de DNS no report de issue.

## Verifique o core selecionado

Se você usa o modo remote-core **Advanced**, confirme tanto a URL RPC quanto o bearer token antes de iniciar OAuth:

```bash
curl -sS https://your-core.example/rpc \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer CORE_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"core.ping","params":{}}'
```

Uma resposta `401` significa que o token do desktop e o token do core remoto nêo casam. Corrija isso antes de retentar sign-in do Google ou GitHub.

## Verifique o callback de deep-link

OAuth desktop bem-sucedido termina com um callback `openhuman://auth?...`. Se o browser mostra essa URL mas o app fica na tela welcome:

1. Garanta que apenas uma instância desktop do OpenHuman está rodando.
2. Reinicie o app, mantenha as mesmas configs de remote-core e retente sign-in.
3. Se estiver usando core remoto, verifique se o core recebe `openhuman.auth_store_session`.

Para um core remoto, uma injeçêo manual temporária pode confirmar que o core está saudável de resto:

```bash
curl -sS https://your-core.example/rpc \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer CORE_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"openhuman.auth_store_session","params":{"token":"JWT_FROM_CALLBACK"} }'
```

Nêo cole JWTs reais em issues públicas do GitHub. Redija tokens e anexe apenas status codes, hostnames, versêo do app, SO e as linhas de log relevantes.

## O que incluir num bug report

* Versêo do app e SO.
* Se o core mode é local ou remoto.
* O host da URL RPC, status do token redigido e resultado de `core.ping`.
* O provider OAuth usado.
* Se uma URL `openhuman://auth` apareceu no browser.
* A primeira linha de log nêo autorizada, se presente.
