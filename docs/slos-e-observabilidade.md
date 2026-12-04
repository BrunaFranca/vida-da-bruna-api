# SLOs e observabilidade

## Sinais

```mermaid
flowchart LR
  API["API Go<br/>OTel SDK"] -- "traces" --> T[("Tempo")]
  API -- "métricas (10 s)" --> M[("Mimir")]
  API -- "logs com trace_id" --> L[("Loki")]
  M -- "exemplars" --> T
  L -- "trace_id" --> T
  M & L & T --> G["Grafana"]
  M -- "ruler: SLOs e alertas" --> AM["Alertmanager"]
```

| Sinal | O quê | Detalhe |
|---|---|---|
| Traces | cada requisição HTTP + cada query SQL | `otelhttp` + `otelpgx` |
| Métricas | `http_server_request_duration_seconds` com rota e status; conexões SSE abertas; duração das queries | `livez`/`readyz` fora |
| Logs | `slog` em JSON com `trace_id` | do log abre o trace no Grafana |
| Exemplars | ponto do gráfico de latência → trace daquele pedido | |

## SLOs (janela de 30 dias)

Definidos pela dona do projeto em 21/11/2026.

| SLO | Meta | Error budget | SLI |
|---|---|---|---|
| **Disponibilidade** | 99,5% das requisições `/v1` sem 5xx | 0,5% | razão de 5xx |
| **Latência** | 95% das requisições `/v1` abaixo de 300 ms | 5% | 1 − (bucket `le="0.3"` / total) |

Fora do SLO: health checks e streams SSE (conexão longa de propósito, não é lentidão).

## Alertas de burn rate (multijanela)

Burn rate = velocidade de gasto do budget (1 = gasta tudo em exatamente 30 dias). Método do *SRE Workbook*, cap. 5.

| Alerta | Condição | Significa | Severidade |
|---|---|---|---|
| `DisponibilidadeBudgetQueimandoRapido` | burn > 14,4 em 1 h **e** em 5 min | 2% do budget mensal em 1 h | critical |
| `DisponibilidadeBudgetQueimandoDevagar` | burn > 6 em 6 h **e** em 30 min | 5% do budget em 6 h | warning |
| `LatenciaBudgetQueimandoRapido` | burn > 14,4 em 1 h **e** em 5 min | idem, para latência | critical |
| `LatenciaBudgetQueimandoDevagar` | burn > 6 em 6 h **e** em 30 min | idem | warning |

A janela curta faz o alerta **parar** logo que o problema acaba. Cada alerta aponta para um runbook.

## Como código

| Arquivo | Conteúdo |
|---|---|
| `observabilidade/mimir/regras/anonymous/slo.yaml` | recording rules dos SLIs + alertas (validar com `promtool check rules`) |
| `observabilidade/grafana/dashboards/api.json` | RED: taxa por rota, % de 5xx, p50/p95/p99 com exemplars, queries, SSE, logs |
| `observabilidade/grafana/dashboards/slo.json` | SLI de 30 dias, budget restante, burn rate com as linhas 6x e 14,4x, alertas |
| `observabilidade/collector/config.yaml` | Collector do modo Compose |

**Editar o JSON, não a UI.** No Kubernetes, `bash deploy/enviar-observabilidade.sh` envia regras (API do ruler) e dashboards (API do Grafana) para a [plataforma](https://github.com/BrunaFranca/plataforma-observabilidade), no tenant `vida-da-bruna`.
