> 🇧🇷 Tradução pt-BR. Original: [OPERATIONS.md](OPERATIONS.md)

# Operações e Monitoramento

Este documento descreve a estratégia de monitoramento, políticas de alerta e procedimentos de resposta a incidentes para o backend do OpenHuman.

## Monitoramento de Uptime

O OpenHuman usa monitores externos de uptime para garantir que serviços críticos do backend estejam disponíveis e operando dentro de thresholds aceitáveis.

### Endpoints críticos

Os seguintes endpoints são monitorados quanto a uptime:

| Ambiente | Endpoint | Propósito | Sinal de Saúde |
|-------------|----------|---------|---------------|
| **Production** | `https://api.tinyhumans.ai/health` | Liveness da API pública | HTTP 200 = saudável; HTTP 503 = um ou mais componentes em estado de erro (alerta) |
| **Staging** | `https://staging-api.tinyhumans.ai/health` | Liveness da API de staging | HTTP 200 = saudável; HTTP 503 = um ou mais componentes em estado de erro (alerta) |

### Provedores de monitoramento

1. **Pingdom (Planejado — ainda não configurado)**:
   - Planejado para bater nos endpoints `/health` a cada 1 minuto, a partir de múltiplas regiões (US, EU, Ásia).
   - Alertas a serem disparados após 2 falhas consecutivas.
   - Não existe configuração de Pingdom neste repositório; nenhum alerta será enviado até que esteja configurado.

2. **GitHub Actions (Ativo)**:
   - Workflow agendado (`.github/workflows/uptime-monitor.yml`) roda a cada 5 minutos.
   - Serve como sinal independente do pipeline de deploy.
   - Ao detectar uma queda, cria automaticamente um GitHub Issue rotulado (`bug`, `critical`, `ops`) intitulado **"CRITICAL: Backend Outage Detected"** e o fecha quando os serviços se recuperam, gerando um log durável de incidentes no repositório.

## Alertas e Escalonamento

### Destinos de alerta

- **Slack/Discord**: Alertas são enviados ao webhook configurado (ex.: `#ops-alerts`) quando o GitHub secret `ALERT_WEBHOOK_URL` está setado. Configure esse secret nas settings do repositório apontando para sua URL de incoming webhook do Slack ou de webhook de servidor Discord. Alertas são pulados silenciosamente se o secret não estiver configurado.
- **Email** *(planejado)*: Alertas por email para `ops@tinyhumans.ai` ainda não estão integrados ao workflow automatizado. Até que uma integração de email seja adicionada, o webhook `ALERT_WEBHOOK_URL` é o único canal ativo de notificação.

### Caminho de escalonamento

1. **Nível 1 (Imediato)**: Notificação para `#ops-alerts`. Engenheiro on-call confirma o recebimento.
2. **Nível 2 (15 minutos)**: Page para o lead backend engineer.
3. **Nível 3 (30 minutos)**: Escalonamento para o CTO.

## Resposta a Incidentes (Runbook)

Quando um monitor dispara:

1. **Verifique a queda**: Cheque o endpoint manualmente ou via `curl -I <endpoint>`.
2. **Cheque o Status da Cloud**: Cheque [DigitalOcean Status](https://status.digitalocean.com/) ou outros providers upstream.
3. **Revise os logs**: Acesse os runtime logs via console da DigitalOcean ou seu container runtime (ex.: `docker logs <container>` ou logs de pod do Kubernetes para containers oriundos de `ghcr.io`).
4. **Determine o escopo**: É uma queda total ou degradação de performance? É específico de uma região?
5. **Mitigação**: Reinicie o serviço via console da cloud ou faça redeploy da última tag conhecida como saudável.
6. **Comunicação**: Atualize o status interno e notifique stakeholders se a queda exceder 5 minutos.

## Testando Alertas

Para testar o pipeline de alerta do GitHub Actions com segurança, sem causar uma queda real:
1. Em `.github/workflows/uptime-monitor.yml`, mude temporariamente a URL de um endpoint para um caminho inexistente (ex.: `/health-test-trigger`) e dispare o workflow manualmente via `workflow_dispatch`.
2. Verifique se um GitHub Issue é criado e se um alerta chega no canal `#ops-alerts`.
3. Reverta a mudança da URL e dispare o workflow novamente; verifique se a issue é fechada e uma notificação de recovery é enviada.

Para testar o monitor do Pingdom, use o recurso built-in de test-alert do Pingdom direto no dashboard em vez de alterar a URL monitorada.

## Manutenção

Durante manutenções planejadas, os monitores devem ser pausados para evitar falsos positivos. Isso é tratado via "Maintenance Mode" do provider ou desabilitando temporariamente o GitHub Action.
