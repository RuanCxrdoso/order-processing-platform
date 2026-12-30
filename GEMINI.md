# Order Processing Platform — GEMINI.md

## 1. Essência e Objetivo do Projeto

Plataforma distribuída de processamento de pedidos desenvolvida em **Python 3.12+** como projeto vitrine de engenharia de software backend, arquitetura distribuída, segurança de APIs e DevOps/SRE.

O sistema demonstra, em escopo controlado e sem _overengineering_ artificial:

- Arquitetura de microsserviços com **Database-per-Service** (3 instâncias isoladas de PostgreSQL).
- Comunicação assíncrona orientada a eventos com **Saga Coreografada** via **RabbitMQ**.
- **Clean Architecture** (Robert C. Martin) e **SOLID** aplicados com rigor.
- **API Gateway (Traefik v3)** com segmentação de redes L7/Docker.
- Armazenamento seguro de documentos (PDF de notas fiscais) no **AWS S3** via **Pre-signed URLs**.
- Observabilidade ponta a ponta (**OpenTelemetry + Prometheus + Tempo + Grafana**) e esteira **CI/CD**.

**Modo de Colaboração:** Este repositório também é usado para estudo aprofundado. Antes de aplicar mudanças arquiteturais relevantes ou alterar contratos de eventos, explique brevemente o _porquê_ da decisão técnica (trade-offs, RFCs ou padrões aplicados). Nunca mascare erros, nunca desative linters/type-checkers e nunca faça alterações destrutivas sem confirmação explícita.

---

## 2. Bounded Contexts e Máquina de Estados

| Microsserviço | Rota no Traefik    | Banco Dedicado                  | Responsabilidades                                                                                                                                    |
| :------------ | :----------------- | :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orders`      | `/api/v1/orders`   | `orders_db` (PostgreSQL)        | Criação e consulta de pedidos; controle da máquina de estados (`PENDING -> PAID \| CANCELLED -> COMPLETED`); publicação de `order.created`.          |
| `payments`    | `/api/v1/payments` | `payments_db` (PostgreSQL)      | Processamento/simulação idempotente de pagamentos (`UNIQUE order_id`); consulta de transações; publicação de `payment.approved` ou `payment.failed`. |
| `invoices`    | `/api/v1/invoices` | `invoices_db` (PostgreSQL) + S3 | Emissão assíncrona de PDF de nota fiscal; upload para bucket S3 privado; geração de _Pre-signed URL_ autenticada; publicação de `invoice.issued`.    |

### Fluxo da Saga Coreografada (RabbitMQ — AMQP 0-9-1)

- Produtores publicam exclusivamente em **Topic Exchanges** (`orders.events`, `payments.events`, `invoices.events`), nunca diretamente em filas.
- Filas são duráveis, com **manual `ACK`/`NACK`** e **Dead Letter Exchanges/Queues (DLX/DLQ)** para tratamento de falhas persistentes (_poison pills_).
- **Sequência de eventos:**
  1. `orders` cria pedido (`PENDING`) e publica `order.created`.
  2. `payments` consome `order.created`, valida idempotência (`order_id` único), processa e publica `payment.approved` ou `payment.failed`.
  3. `orders` consome `payment.approved` (`-> PAID`) ou `payment.failed` (`-> CANCELLED`).
  4. `invoices` consome **apenas** `payment.approved`, gera o PDF, faz upload no S3, persiste metadados e publica `invoice.issued`.
  5. `orders` consome `invoice.issued` e finaliza o pedido (`-> COMPLETED`).

---

## 3. Stack Tecnológica Obrigatória

- **Linguagem & Tooling:** Python 3.12+, `uv` (um `pyproject.toml` e `uv.lock` por serviço; sem `pyproject.toml` na raiz), `ruff` (lint + format), `mypy --strict`.
- **Framework Web:** FastAPI + Pydantic v2 (`ConfigDict(extra="forbid")` em DTOs de entrada HTTP).
- **Identity Provider (AuthN):** Authelia (container único em Go, configuração declarativa YAML em `infra/authelia/`) atuando como provedor **OIDC 1.0** com emissão de _Access Tokens_ JWT `RS256` (RFC 9068) e endpoint `/jwks.json` consumido internamente pelos microsserviços.
- **Persistência:** PostgreSQL 16+, SQLAlchemy 2.0 (estilo `async` com `select()`, `Mapped[]`, `mapped_column()`), `asyncpg`, Alembic (template `async` independente por serviço).
- **Mensageria:** RabbitMQ com cliente assíncrono (`aio-pika` ou `FastStream`).
- **Object Storage:** AWS S3 via `aioboto3` (LocalStack em dev/CI via `AWS_ENDPOINT_URL` para acesso interno e `S3_PUBLIC_ENDPOINT_URL` em dev local para assinatura de _Pre-signed URLs_). Bucket 100% privado; entrega de PDF exclusivamente por _Pre-signed URL_ com TTL curto.
- **API Gateway & Redes:** Traefik v3 com segmentação em duas redes Docker:
  - `edge_net`: conecta Traefik, Authelia e os 3 microsserviços FastAPI (somente portas `80`/`443` do Traefik expostas ao host).
  - `internal_net` (`internal: true`): isola PostgreSQL (3x), RabbitMQ, LocalStack e stack de observabilidade.
- **Observabilidade:** OpenTelemetry (OTLP) -> OTel Collector -> Prometheus (métricas) + Grafana Tempo (traces) + Grafana (dashboards provisionados via código). Logs estruturados em JSON contendo `correlation_id` e `trace_id`.
- **Testes:** `pytest`, `pytest-asyncio`, `httpx` (`AsyncClient`) e `testcontainers` (PostgreSQL + RabbitMQ) para testes de integração.

---

## 4. Estrutura do Monorepo

```text
order-processing-platform/
├── .agents/
│   ├── skills/              # Conhecimento procedural carregado sob demanda
│   └── agents/              # Subagentes especializados (subagent: true)
├── .github/workflows/       # Pipelines CI/CD com path filters por serviço
├── docs/                    # ADRs e documentação arquitetural
├── infra/
|   ├── authelia/            # configuration.yml e users_database.yml (OIDC/JWKS)
│   ├── docker/              # Scripts de bootstrap de containers/DB/RabbitMQ
│   ├── localstack/          # Inicialização do bucket S3 privado
│   ├── observability/       # OTel Collector, Prometheus, Tempo e Grafana
│   └── traefik/             # Configuração estática e middlewares dinâmicos
├── services/
│   ├── orders/src/orders/{domain,application,infrastructure,presentation}/
│   ├── payments/src/payments/{domain,application,infrastructure,presentation}/
│   └── invoices/src/invoices/{domain,application,infrastructure,presentation}/
├── compose.yml       # Orquestração completa com edge_net e internal_net
├── Makefile                 # Atalhos de dev, lint, testes e migrations
└── .env.example             # Template de variáveis (sem segredos reais)
```

---

## 5. Regras Arquiteturais Não Negociáveis

1. **Regra de Dependência (Clean Architecture):** Dependências apontam estritamente para dentro (`presentation -> infrastructure -> application -> domain`). As camadas `domain/` e `application/` **não podem importar** FastAPI, Pydantic, SQLAlchemy, `aioboto3` ou `aio-pika`.
2. **Isolamento de Microsserviços:** É proibido importar código entre `services/orders`, `services/payments` e `services/invoices`, assim como compartilhar tabelas ou bancos de dados.
3. **Inversão de Dependência (DIP):** `application/` define contratos via `typing.Protocol` (PEP 544) ou `ABC`. `infrastructure/` implementa os adaptadores e converte modelos ORM em entidades de domínio antes de retornar.
4. **Event Loop Não Bloqueante:** Todo I/O deve ser `async`. Operações CPU-bound (ex: geração de PDF em `invoices`) devem executar fora do event loop principal (`asyncio.to_thread` ou worker dedicado).
5. **Segurança (OWASP API Security Top 10:2023):**
   - Autenticação via **Authelia (OIDC 1.0)** emitindo JWT assimétrico (`RS256`), validado localmente nos microsserviços via `JWKS` (`http://authelia:9091/jwks.json` na `internal_net`), com TLS na borda via Traefik (`mkcert` em dev).
   - Autorização por propriedade do recurso em todos os endpoints (prevenção de BOLA/IDOR).
   - Erros HTTP padronizados em **Problem Details (RFC 9457)**, sem vazamento de _stack traces_ ou detalhes internos.
   - Dockerfiles _multi-stage_ rodando com usuário _non-root_.
6. **Rastreamento Distribuído:** Propagar o header W3C Trace Context (`traceparent`) tanto nas chamadas HTTP quanto nos _headers_ das mensagens AMQP do RabbitMQ.

---

## 6. Protocolo de Uso de Skills e Subagentes

### Skills (`.agents/skills/`) — Carregar sob demanda antes de implementar

- `clean-arch-fastapi`: ao criar/alterar entidades, use cases, ports, repositórios SQLAlchemy, schemas Pydantic ou routers FastAPI.
- `rabbitmq-messaging`: ao implementar publishers, consumers, contratos de eventos, idempotência ou políticas de DLQ.
- `api-security-owasp`: ao atuar em JWT/RS256, autorização (BOLA), integração S3 (_Pre-signed URLs_), middlewares de segurança ou Dockerfiles.
- `observability-devops`: ao configurar Traefik v3, `compose.yml`, OpenTelemetry, Prometheus, Tempo, Grafana ou pipelines GitHub Actions.

### Subagentes (`.agents/agents/`) — Delegar via `invoke_subagent`

- `architect-reviewer`: acionar **sempre** após implementar ou refatorar módulos de código de produção para auditar Clean Architecture, SOLID e isolamento entre serviços.
- `security-auditor`: acionar após alterar endpoints, autenticação/autorização, integração S3, consumers ou arquivos de infraestrutura/Docker.
- `test-engineer`: acionar após aprovação estrutural para gerar/revisar testes unitários (fakes em memória) e testes de integração (`testcontainers`).
