# vida-da-bruna-api

[![ci](https://github.com/BrunaFranca/vida-da-bruna-api/actions/workflows/ci.yml/badge.svg)](https://github.com/BrunaFranca/vida-da-bruna-api/actions/workflows/ci.yml)

API em Go do meu app pessoal **Vida da Bruna** (agenda, tarefas, hábitos e finanças), construída como um **laboratório de SRE**: do código ao Kubernetes, com observabilidade, SLOs, alertas de burn rate e game days documentados.

> O app em si (React + TypeScript) fica num repo privado; a observabilidade, num cluster compartilhado do repo [plataforma-observabilidade](https://github.com/BrunaFranca/plataforma-observabilidade).

```mermaid
flowchart LR
  B(["Usuária<br/>PC ou celular"]) --> APP["App<br/>React + TS"]
  APP -- "REST + SSE" --> API["API Go<br/>2 a 5 réplicas"]
  API -- "SQL · LISTEN/NOTIFY" --> PG[("Postgres<br/>primário + réplica")]
  API -- "OTLP" --> OBS["Plataforma de observabilidade<br/>Mimir · Loki · Tempo · Grafana"]
  OBS -- "alertas de SLO" --> SRE(["SRE"])
```

## Destaques

| Área | O que tem |
|---|---|
| **API em Go** | só biblioteca padrão + pgx; desligamento gracioso; `livez` × `readyz` |
| **Tempo real** | SSE multiplexado + `LISTEN/NOTIFY`, funcionando com várias réplicas |
| **Banco** | Postgres JSONB; migrations embutidas com advisory lock; CloudNativePG com failover |
| **OpenTelemetry** | traces (HTTP + queries), métricas com exemplars, logs com `trace_id` |
| **SLOs como código** | 99,5% de disponibilidade e 95% < 300 ms; burn rate multijanela |
| **Kubernetes** | Helm chart com probes, HPA, PDB, `preStop`, não-root, FS somente leitura |
| **Plataforma** | observabilidade multi-tenant em cluster separado ("você constrói, você opera") |
| **CI** | vet, testes `-race` contra Postgres real, lint, imagem, promtool, kubeconform |

## Game days

| Experimento | Resultado |
|---|---|
| Banco fora do ar (Compose) | alerta **critical** de burn rate com 100% de 5xx; resolveu sozinho ~6 min após a volta |
| Carga de ~255 req/s | HPA escalou de **2 para 5 réplicas** |
| Matar um pod da API | sem impacto visível |
| Derrubar o primário do Postgres | **failover automático** para a réplica |
| **Total no Kubernetes** | **76.392 requisições, 0,02% de erro, p95 ≈ 5 ms** |

## Começar

```bash
docker compose up --build -d                  # API :8080 · Grafana :3000
docker compose --profile carga run --rm k6    # tráfego de teste
```

Kubernetes e o resto: [operação](docs/operacao.md).

## Documentação

| | |
|---|---|
| [Arquitetura](docs/arquitetura.md) | visão de negócio, jornada de um pedido, componentes, dados, infraestrutura |
| [Referência da API](docs/referencia-api.md) | rotas, códigos, SSE |
| [SLOs e observabilidade](docs/slos-e-observabilidade.md) | sinais, SLOs, burn rate, dashboards |
| [Operação](docs/operacao.md) | subir, configurar, testar, problemas comuns |
| [Runbooks](docs/runbooks/) | [banco fora](docs/runbooks/banco-fora.md) · [game day no Kubernetes](docs/runbooks/gameday-kubernetes.md) |
| [ADRs](docs/adr/) | [0001: plano e etapas do lab](docs/adr/0001-lab-sre-api-go.md) |

**Próximo passo:** levar para a nuvem (Cloud Run + Postgres gerenciado + Terraform), para o app usar a API no PC e no celular.
