> 🇧🇷 Traduçêo pt-BR. Original: [agent-observability.md](agent-observability.md)

---
description: Camada de artifact-capture que torna testes E2E debugáveis. Logs, traces, screenshots.
icon: eye
---

# Agent Observability para E2E

Este doc descreve a camada de artifact-capture que torna o app desktop
inspecionável por agentes de coding (Codex, Claude Code, Cursor) pelo
harness existente WDIO/Appium/tauri-driver.

É intencionalmente estreito: um fluxo canônico de onboarding + privacy com
screenshots em disco, dumps de page-source e logs de requisições do mock backend.
Veja `AGENT_OBSERVABILITY_PLAN.md` na raiz do repo para o plano mais amplo.

## TL;DR

```bash
bash app/scripts/e2e-agent-review.sh
```

Artefatos caem em:

```
app/test/e2e/artifacts/<ISO-timestamp>-agent-review/
  01-welcome.png
  01-welcome.source.xml
  02-post-welcome.png
  02-post-welcome.source.xml
  03-post-onboarding.png
  03-post-onboarding.source.xml
  04-privacy-panel.png
  04-privacy-panel.source.xml
  mock-requests-after-welcome.json
  mock-requests-after-onboarding.json
  mock-requests-after-privacy.json
  failure-<test>.png              # só em falha
  failure-<test>.source.xml       # só em falha
  meta.json                       # metadata do run + checkpoint index
```

O script imprime o diretório de artifact resolvido no final.

## Peças

| Peça | Path | Papel |
|-------|------|------|
| Helper | `app/test/e2e/helpers/artifacts.ts` | Run dir, `captureCheckpoint`, `captureFailureArtifacts`, `saveMockRequestLog` |
| WDIO hook | `app/test/wdio.conf.ts` (`afterTest`) | Sempre dumpa screenshot + source em qualquer teste falhando |
| Spec canônica | `app/test/e2e/specs/agent-review.spec.ts` | Welcome → onboarding → privacy panel com checkpoints nomeados |
| Wrapper script | `app/scripts/e2e-agent-review.sh` | Build + run + print artifact dir |
| Selectors estáveis | `data-testid` em `OnboardingNextButton`, overlay `Onboarding` + skip button, `WelcomeStep`, `PrivacyPanel` | Âncoras de navegaçêo confiáveis para agente |

## Overrides de ambiente

| Variável | Efeito |
|----------|--------|
| `E2E_ARTIFACT_DIR` | Força um run dir específico (pula nome auto-timestamped) |
| `E2E_ARTIFACT_ROOT` | Dir pai para run dirs auto-gerados (default: `app/test/e2e/artifacts`) |
| `E2E_ARTIFACT_LABEL` | Label usado no nome auto-gerado de run dir (default: `run`; wrapper seta `agent-review`) |

## Usando o helper de novas specs

```ts
import {
  captureCheckpoint,
  saveMockRequestLog,
} from '../helpers/artifacts';
import { getRequestLog } from '../mock-server';

await captureCheckpoint('after-connect-click');
saveMockRequestLog('after-connect-click', getRequestLog());
```

`captureCheckpoint` numera capturas para o run dir ler cronologicamente.
`captureFailureArtifacts` está plugado em `wdio.conf.ts` e dispara
automaticamente em qualquer teste falhando — specs nêo devem chamar diretamente.

## O que está intencionalmente fora de escopo

- Baselines visuais / diffs de imagem em todo estado de componente.
- Captura de screenshot em todo clique (barulhento demais).
- Integrações ao vivo (Gmail, Notion, Telegram); só mock server.
- Novo framework de teste / reporter.

Amplie para mais fluxos só depois que este loop comprovar.
