---
name: observability-devops
description: Padrões de API Gateway (Traefik v3), segmentação de redes Docker, observabilidade com OpenTelemetry/Prometheus/Tempo/Grafana, logs JSON estruturados e pipelines CI/CD no GitHub Actions.
---

# Skill: API Gateway (Traefik v3), Observabilidade & CI/CD

## 1. API Gateway (Traefik v3) & Segmentação de Redes Docker

### 1.1 Topologia de Redes
- **`edge_net` (bridge padrão):** conecta exclusivamente o **Traefik** e os 3 microsserviços FastAPI (`orders`, `payments`, `invoices`). **Apenas** as portas `80`/`443` do Traefik são publicadas no host.
- **`internal_net` (`internal: true`):** rede sem saída externa e inacessível ao host. Conecta os 3 microsserviços às 3 instâncias PostgreSQL, RabbitMQ, LocalStack, OTel Collector, Prometheus, Tempo e Grafana.
- **Portas de UI Administrativa (dev apenas):** se expostas localmente (Grafana `3000`, RabbitMQ UI `15672`, Traefik Dashboard `8080`), fazer bind estrito em `127.0.0.1:<porta>` e nunca habilitar `--api.insecure=true` em produção.
- **Posicionamento do Authelia:** conecta-se à `edge_net` (exposto via Traefik em `https://auth.<domínio>` para fluxos OIDC/login) e à `internal_net` (permitindo que `orders`, `payments` e `invoices` consultem `http://authelia:9091/jwks.json` sem sair da rede isolada).

### 1.2 Configuração Estática (`infra/traefik/traefik.yml`)
- Definir `providers.docker.exposedByDefault: false` (princípio do menor privilégio: apenas containers com label `traefik.enable=true` são roteados).
- Habilitar `metrics.prometheus` e `tracing.otlp.grpc` apontando para o OTel Collector para que o Traefik inicie o *root span* (`traceparent`).

```yaml
entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
  websecure:
    address: ":443"

providers:
  docker:
    exposedByDefault: false
    network: edge_net
  file:
    directory: /etc/traefik/dynamic
    watch: true

metrics:
  prometheus:
    addEntryPointsLabels: true
    addRoutersLabels: true
    addServicesLabels: true

tracing:
  serviceName: traefik-gateway
  otlp:
    grpc:
      endpoint: otel-collector:4317
      insecure: true
```

### 1.3 Middlewares Dinâmicos (`infra/traefik/dynamic/middlewares.yml`)
Configurar middlewares reutilizáveis e anexá-los via labels nos serviços:
- **`security-headers`:** `stsSeconds: 31536000`, `contentTypeNosniff: true`, `frameDeny: true`, `customResponseHeaders: { Server: "", X-Powered-By: "" }`.
- **`api-rate-limit`:** `average: 50`, `burst: 100`, `period: 1s`.
- **`api-retry`:** `attempts: 3`, `initialInterval: 100ms` (aplicar com cautela em endpoints idempotentes).
- **`strip-prefix`:** remover `/api/v1/orders` (ou manter `/api/v1` se o router FastAPI já usar o prefixo — manter a convenção consistente nos 3 serviços).
- **TLS Local (`infra/traefik/dynamic/tls.yml`):** carregar certificados gerados com `mkcert` (ex: `*.order-platform.local`) em `tls.certificates` para habilitar HTTPS válido localmente sem alertas no navegador nem falhas no OIDC do Authelia.
- **`authelia-forward-auth` (Opcional para UIs):** middleware `forwardAuth` apontando para `http://authelia:9091/api/authz/forward-auth` para proteger rotas administrativas (Dashboard do Traefik e Grafana) na borda.

---

## 2. Observabilidade (Os 3 Pilares com OpenTelemetry)

### 2.1 Traces Distribuídos (OTel SDK -> OTel Collector -> Grafana Tempo)
- Instrumentar cada microsserviço no `lifespan` do FastAPI com:
  - `Resource.create({"service.name": settings.service_name, "deployment.environment": settings.env})`
  - `TracerProvider` + `BatchSpanProcessor(OTLPSpanExporter(endpoint=settings.otel_exporter_otlp_endpoint))`
  - Auto-instrumentação: `FastAPIInstrumentor.instrument_app(app)` e `SQLAlchemyInstrumentor().instrument(engine=engine.sync_engine)`.
- Propagação entre HTTP e RabbitMQ segue o padrão **W3C Trace Context** (`traceparent` / `tracestate`), garantindo um trace único ponta a ponta no Grafana Tempo.

### 2.2 Métricas (Prometheus)
- **Scrape Targets (`infra/observability/prometheus.yml`):**
  1. `traefik:8080/metrics` (latência L7, throughput, códigos 4xx/5xx por rota).
  2. `otel-collector:8889/metrics` (métricas OTel exportadas pelos 3 microsserviços).
  3. `rabbitmq:15692/metrics` (via plugin `rabbitmq_prometheus`: profundidade de filas, taxa de ACK/NACK e mensagens em DLQ).
- **Métricas Customizadas de Negócio (OTel Meter):**
  - `orders_created_total` (Counter)
  - `payments_processed_total` com atributo `status="approved|failed"` (Counter)
  - `invoices_issued_total` (Counter)
  - `invoice_pdf_generation_duration_seconds` (Histogram)

### 2.3 Logs Estruturados em JSON (`structlog`)
- Todos os logs vão para `stdout` em formato JSON (12-Factor App). **Proibido** usar `print()`.
- Processador obrigatório injetando `trace_id` e `span_id` do span OpenTelemetry ativo + `correlation_id` da requisição/evento:

```python
import structlog
from opentelemetry import trace


def add_otel_context(
    _logger: object, _method_name: str, event_dict: structlog.types.EventDict
) -> structlog.types.EventDict:
    span = trace.get_current_span()
    ctx = span.get_span_context()
    if ctx.is_valid:
        event_dict["trace_id"] = format(ctx.trace_id, "032x")
        event_dict["span_id"] = format(ctx.span_id, "016x")
    return event_dict
```

### 2.4 Healthchecks & Grafana Provisioning
- **Endpoints de Saúde em cada serviço:**
  - `GET /health/live`: retorna `200 OK` imediatamente (sem I/O externo). Usado para detectar deadlock/crash.
  - `GET /health/ready`: valida conectividade real com o PostgreSQL (`SELECT 1`) e canal RabbitMQ. Retorna `503 Service Unavailable` se alguma dependência crítica falhar.
- **Observability as Code:** provisionar datasources (`Prometheus` + `Tempo` com correlação `tracesToMetrics`) e dashboards JSON automaticamente via `infra/observability/grafana/provisioning/{datasources,dashboards}/`.

---

## 3. Pipeline CI/CD (GitHub Actions — Monorepo)

### 3.1 Workflows de CI por Serviço (`ci-orders.yml`, `ci-payments.yml`, `ci-invoices.yml`)
- Usar `paths:` filter (`services/<svc>/**` e `.github/workflows/ci-<svc>.yml`) para rodar apenas o que foi alterado.
- **Ordem obrigatória de jobs (fail-fast):**
  1. **Quality & Static Security:** `uv sync --frozen`, `ruff check .`, `ruff format --check .`, `mypy --strict src/`.
  2. **Unit Tests:** `uv run pytest tests/unit --cov=src --cov-fail-under=80`.
  3. **Integration Tests:** `uv run pytest tests/integration` (utilizando `testcontainers` para PostgreSQL e RabbitMQ reais).
  4. **Docker Build & Vulnerability Scan:** `docker/build-push-action` (com `load: true` em PRs) seguido de `aquasecurity/trivy-action` falhando o build em vulnerabilidades `HIGH,CRITICAL` (`exit-code: 1`, `ignore-unfixed: true`).

### 3.2 Workflow de CD (`cd-deploy.yml`)
- Acionado apenas após aprovação do CI na branch `main`.
- Faz push das imagens alteradas para o registry (GHCR) com tag imutável `sha-<short_sha>` (nunca depender apenas de `:latest`).
- No servidor alvo (ou ambiente de staging), executa `docker compose pull <svc> && docker compose up -d --no-deps <svc>` e valida `GET /health/ready` antes de concluir o deploy.

## 4. Referências Técnicas
- Traefik v3 Official Documentation (Docker Provider, Middlewares, Prometheus & OTLP Tracing).
- OpenTelemetry Specification & Python SDK (OTLP, W3C Trace Context, Semantic Conventions).
- Prometheus Instrumentation Best Practices (RED Method: Rate, Errors, Duration).
- The Twelve-Factor App (Config, Backing Services, Disposability, Logs).