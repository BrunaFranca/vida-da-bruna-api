# Referência da API

Base: `http://localhost:8080` (Compose) ou `http://localhost:8081` (Kubernetes). Sem autenticação: só roda local, com as portas presas em `127.0.0.1`.

## Regras gerais

| Item | Regra |
|---|---|
| Nomes de coleção e id | `^[A-Za-z0-9_-]{1,100}$`; fora disso → `400` |
| Corpo | objeto JSON, até **1 MiB**; senão → `400` |
| Resposta de documento | os dados do documento + o campo `id` |
| Erros | `{"erro": "mensagem"}` com `400`, `404`, `500` (ou `503` no `readyz`) |
| Timeout | as rotas REST têm timeout por requisição; streams não |

## Saúde

| Rota | Resposta |
|---|---|
| `GET /livez` | `200 {"status":"ok"}`: o processo está vivo |
| `GET /readyz` | `200` se o banco responde; `503 {"status":"banco indisponível"}` se não. O Service só manda tráfego para pod pronto. |

## Documentos

| Rota | Faz | Sucesso |
|---|---|---|
| `GET /v1/{col}` | lista a coleção | `200 [ {...,"id"} ]` |
| `POST /v1/{col}` | cria com id gerado | `201 {"id": "..."}` |
| `GET /v1/{col}/{id}` | lê um documento | `200 {...,"id"}` · `404` se não existe |
| `PUT /v1/{col}/{id}` | cria ou **substitui** | `204` |
| `PATCH /v1/{col}/{id}` | **mescla** os campos (raso: chave de primeiro nível) | `204` |
| `DELETE /v1/{col}/{id}` | apaga (idempotente: apagar o que não existe também dá certo) | `204` |

```bash
curl -s -X POST localhost:8080/v1/eventos -d '{"titulo":"Piano","data":"2026-12-10","tipo":"tarefa"}'
curl -s -X PATCH localhost:8080/v1/eventos/<id> -d '{"feito":true}'
curl -s localhost:8080/v1/eventos
```

## Tempo real (SSE)

| Rota | Observa |
|---|---|
| `GET /v1/stream?w=<col>&w=<col>/<id>…` | **vários itens numa conexão só** (até 50). É o que o app usa. |
| `GET /v1/{col}/stream` | uma coleção |
| `GET /v1/{col}/{id}/stream` | um documento (`null` se não existe) |

- Ao conectar, recebe o estado atual; depois, um evento a cada mudança.
- Formato no stream multiplexado: `data: {"w": "<item>", "v": <dados>}`.
- Batimento periódico mantém a conexão viva atrás de proxies.
- Falha ao reler: `event: erro`.
- Rajadas de mudanças viram um aviso só (o cliente relê o estado).

```bash
curl -N "localhost:8080/v1/stream?w=eventos&w=config/main"
```

**Por que multiplexado:** navegadores limitam 6 conexões HTTP/1.1 por origem. Com uma conexão por coleção (o app observa 14), a tela travava.

## Como o tempo real funciona por dentro

```mermaid
sequenceDiagram
  participant C as Cliente (SSE)
  participant A as API (qualquer réplica)
  participant H as Hub aovivo
  participant P as Postgres

  C->>A: GET /v1/stream?w=eventos
  A->>H: Assinar("eventos")
  A->>P: SELECT coleção
  A-->>C: data: {"w":"eventos","v":[...]}
  Note over P: outra réplica grava em docs
  P-->>H: NOTIFY docs {colecao:"eventos", id}
  H-->>A: Mudanca
  A->>P: SELECT coleção
  A-->>C: data: {"w":"eventos","v":[...]}
```
