# Operação

## Dois modos

| | Compose | Kubernetes (kind) |
|---|---|---|
| Para quê | desenvolver rápido, numa máquina só | o lab completo: réplicas, HPA, failover, observabilidade compartilhada |
| Sobe | API, Postgres, Collector, Mimir, Tempo, Loki, Grafana | cluster `vida` (API + Postgres CNPG + Prometheus) ligado ao cluster `obs` |
| API | http://localhost:8080 | http://localhost:8081 |
| Grafana | http://localhost:3000 (sem login) | http://localhost:3300 (plataforma) |

### Compose

```bash
docker compose up --build -d                  # tudo
docker compose --profile carga run --rm k6    # tráfego de teste
docker compose down                           # para (os volumes ficam)
```

### Kubernetes

```bash
bash ../plataforma-observabilidade/scripts/subir.sh   # 1. cluster "obs"
bash deploy/subir.sh                                  # 2. cluster "vida"
bash deploy/enviar-observabilidade.sh                 # 3. SLOs e dashboards → plataforma
```

Os scripts são idempotentes: rodar de novo só aplica o que mudou.

## Configuração (variáveis de ambiente)

| Variável | Padrão | Uso |
|---|---|---|
| `DATABASE_URL` | obrigatória | conexão com o Postgres (no Kubernetes vem do Secret `vida-db-app`, gerado pelo CNPG) |
| `PORT` | `8080` | porta HTTP |
| `VERSAO` | — | versão no recurso do OTel |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | — | para onde mandar traces, métricas e logs |
| `OTEL_EXPORTER_OTLP_HEADERS` | — | no Kubernetes: `X-Scope-OrgID=vida-da-bruna` (tenant) |
| `OTEL_METRIC_EXPORT_INTERVAL` | — | `10000` (métricas a cada 10 s) |
| `OTEL_RESOURCE_ATTRIBUTES` | — | no Kubernetes: cluster, namespace e pod |

## Ciclo de vida do pod

| Mecanismo | Configuração | Por quê |
|---|---|---|
| Probes | `startup`, `livez` (liveness), `readyz` (readiness) | não matar pod que só está sem banco; não mandar tráfego antes de pronto |
| `preStop` | 5 s | dar tempo do Service tirar o pod da rotação antes de desligar |
| Desligamento gracioso | 10 s para terminar as requisições | zero erro em rollout |
| HPA | 2 a 5 réplicas, CPU 70% do request | aguentar pico |
| PDB | `minAvailable: 1` | manutenção do nó não derruba tudo |
| Segurança | UID 65532, não-root, FS somente leitura | menor superfície |

## Testes e CI

```bash
go vet ./...
go test ./...   # integração precisa de TEST_DATABASE_URL
```

No Windows com Smart App Control, rodar os testes num container (comando no [AGENTS.md](../AGENTS.md)).

CI (GitHub Actions): `go vet` · testes com `-race` contra Postgres real · golangci-lint · build da imagem · `promtool check rules` · validação do Collector · JSON dos dashboards · `helm lint` + kubeconform.

## Runbooks e game days

| Situação | Runbook |
|---|---|
| Banco fora do ar / muitos 5xx | [runbooks/banco-fora.md](runbooks/banco-fora.md) |
| Experimentos de caos no Kubernetes | [runbooks/gameday-kubernetes.md](runbooks/gameday-kubernetes.md) |

## Problemas comuns

| Sintoma | Causa provável | Ação |
|---|---|---|
| `readyz` 503 | Postgres fora ou failover em andamento | `kubectl -n vida get cluster.postgresql.cnpg.io`; esperar a promoção |
| Sem dados no Grafana da plataforma | cluster `obs` fora ou IP do nó mudou | rodar `plataforma/scripts/subir.sh` e de novo `deploy/subir.sh` (recria o EndpointSlice) |
| App local "trava" carregando | muitas conexões SSE | usar `/v1/stream` multiplexado (é o padrão do `apiStore`) |
| Flag `-config.file=` quebra no PowerShell | parsing do PowerShell | usar Git Bash ou aspas |
