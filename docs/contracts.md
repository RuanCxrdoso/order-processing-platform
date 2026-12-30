# Contratos Oficiais — Order Processing Platform

Este documento define os contratos técnicos oficiais entre API Gateway, Identity Provider, microsserviços (`orders`, `payments`, `invoices`), bancos de dados e broker de mensageria da **Order Processing Platform**.

---

## 1. Domínios Locais e Roteamento (Traefik v3 + HTTPS/mkcert)

Todo tráfego externo entra exclusivamente pelo **Traefik v3** nas portas `80` (redirecionamento permanente para HTTPS) e `443` (TLS encerrado na borda com certificados locais gerados via `mkcert` para `*.order-platform.local`).

### 1.1 Mapa de Roteamento e Redes Docker

| Domínio / Prefixo                                  | Destino Interno | Rede de Borda (`edge_net`) | Rede Isolada (`internal_net`) | Middlewares Traefik                  |
| :------------------------------------------------- | :-------------- | :------------------------- | :---------------------------- | :----------------------------------- |
| `https://api.order-platform.local/api/v1/orders`   | `orders:8000`   | Sim                        | Sim                           | `security-headers`, `api-rate-limit` |
| `https://api.order-platform.local/api/v1/payments` | `payments:8000` | Sim                        | Sim                           | `security-headers`, `api-rate-limit` |
| `https://api.order-platform.local/api/v1/invoices` | `invoices:8000` | Sim                        | Sim                           | `security-headers`, `api-rate-limit` |
| `https://auth.order-platform.local`                | `authelia:9091` | Sim                        | Sim                           | `security-headers`                   |

- **Convenção de Prefixo:** Os routers FastAPI montam diretamente `/api/v1/orders`, `/api/v1/payments` e `/api/v1/invoices`; o Traefik encaminha o path integral sem `stripPrefix`.
- **Isolamento de Infraestrutura:** `orders_db`, `payments_db`, `invoices_db`, `rabbitmq`, `localstack`, `otel-collector`, `prometheus`, `tempo` e `grafana` residem exclusivamente na `internal_net` (`internal: true`).
  - **Exceção restrita ao ambiente de desenvolvimento local:** `rabbitmq` (`127.0.0.1:15672`) e `localstack` (`127.0.0.1:4566`) podem fazer bind exclusivo em `127.0.0.1` (loopback do host, nunca `0.0.0.0`) para acesso local à Management UI e download de Pre-signed URLs, mantendo isolamento total na `internal_net` em produção.
- **Exposição por Princípio do Menor Privilégio:** `providers.docker.exposedByDefault: false` no Traefik; apenas containers explicitamente anotados com `traefik.enable=true` são roteados.

### 1.2 Autenticação OIDC 1.0 e Validação JWT via JWKS

- **Identity Provider:** Authelia (`https://auth.order-platform.local`) operando como provedor OIDC 1.0 com emissão de _Access Tokens_ JWT assinados com **`RS256`** (RFC 7519 / RFC 8725 / RFC 9068).
- **Fluxos OAuth 2.0 Permitidos:**
  - _Authorization Code + PKCE_ (clientes interativos, Swagger UI, Postman).
  - _Client Credentials_ (chamadas serviço-a-serviço e testes automatizados).
  - _Resource Owner Password Grant_ é proibido.
- **Endpoint Interno JWKS:** `http://authelia:9091/jwks.json` (consumido exclusivamente via `internal_net` pelos 3 microsserviços com `PyJWT[crypto]` e `PyJWKClient(..., cache_keys=True, lifespan=3600)` executado via `asyncio.to_thread`).
- **Transporte do Token:** Exclusivamente no header HTTP `Authorization: Bearer <token>`. Tokens em _query string_ são proibidos e o header `Authorization` nunca é registrado em logs.

### 1.3 Claims JWT Obrigatórias

A validação local nos microsserviços fixa `algorithms=["RS256"]` e exige a presença e validade das seguintes claims:

| Claim    | Tipo                   | Valor / Formato Esperado                     | Uso nos Microsserviços                                                                                    |
| :------- | :--------------------- | :------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| `sub`    | `string` (UUID v4/v7)  | Ex: `"f1e2d3c4-5678-4abc-9def-0123456789ab"` | Identidade do usuário autenticado (`customer_id` / `user_id`).                                            |
| `iss`    | `string` (URI)         | `"https://auth.order-platform.local"`        | Validação estrita do emissor do token.                                                                    |
| `aud`    | `string` ou `string[]` | `"order-platform-api"`                       | Validação estrita da audiência destinada à API.                                                           |
| `exp`    | `integer` (Unix epoch) | TTL curto (ex: `900` segundos / 15 min)      | Rejeição automática de tokens expirados.                                                                  |
| `groups` | `string[]`             | Ex: `["customers"]` ou `["admin"]`           | Autorização RBAC/BFLA; o grupo `"admin"` permite acesso administrativo além da regra de propriedade BOLA. |

---

## 2. Contratos REST (HTTP)

### 2.1 Convenções Globais

- **Serialização:** JSON UTF-8 (`Content-Type: application/json`).
- **Valores Monetários:** Sempre representados como `string` decimal com 2 casas decimais (ex: `"199.90"`), nunca `float`.
- **Datas e Horários:** ISO 8601 em UTC com sufixo `Z` (ex: `"2026-12-26T22:15:00Z"`).
- **Anti-Mass Assignment (OWASP API3:2023):** Todos os DTOs Pydantic v2 de entrada usam `ConfigDict(extra="forbid")`. Qualquer campo desconhecido ou não editável (como `customer_id`, `status` ou `id` na criação) resulta em `422 Unprocessable Entity`.
- **Prevenção de BOLA (OWASP API1:2023):** Em todos os endpoints por recurso (`{order_id}`, `{payment_id}`, `{invoice_id}`), a camada `application/` valida `resource.customer_id == current_user.user_id` (exceto quando `"admin" in current_user.groups`).
  - **Política de resposta:** `404 Not Found` para recurso inexistente ou pertencente a outro usuário em consultas por ID (evitando enumeração de UUIDs — BOLA), reservando `403 Forbidden` estritamente para negação de grupo/função (BFLA).
- **Rastreabilidade:** Propagação de `traceparent` (W3C Trace Context) e `X-Correlation-ID` em todas as requisições e respostas.

### 2.2 Serviço `orders` (`/api/v1/orders`)

#### `POST /api/v1/orders`

Cria um pedido no estado inicial `PENDING` para o usuário autenticado (`sub`) e dispara o evento `order.created`.

- **Autenticação:** Obrigatória (`Bearer JWT`).
- **Request Body (`application/json`, `extra="forbid"`):**

```json
{
  "total_amount": "199.90",
  "currency": "BRL"
}
```

- `total_amount`: obrigatório, decimal positivo (`> 0.00`), máximo 12 dígitos totais e 2 decimais.
- `currency`: opcional, padrão `"BRL"`, código ISO 4217 de 3 letras maiúsculas (`^[A-Z]{3}$`).
- **Response `201 Created`:**

```json
{
  "id": "a1b2c3d4-1111-4222-8333-444455556666",
  "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
  "total_amount": "199.90",
  "currency": "BRL",
  "status": "PENDING",
  "created_at": "2026-12-26T22:15:00Z",
  "updated_at": "2026-12-26T22:15:00Z"
}
```

- **Códigos de Erro:** `401`, `422`, `500`.

#### `GET /api/v1/orders/{order_id}`

Consulta os detalhes de um pedido específico.

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA.
- **Path Param:** `order_id` (`UUID`).
- **Response `200 OK`:** Mesmo payload retornado em `POST /api/v1/orders`.
- **Códigos de Erro:** `401`, `404` (não encontrado ou pertencente a outro usuário — BOLA), `422` (UUID inválido).

#### `GET /api/v1/orders`

Lista pedidos do usuário autenticado (ou todos, se grupo `"admin"`), ordenados por `created_at DESC`.

- **Autenticação:** Obrigatória (`Bearer JWT`).
- **Query Params:**
  - `limit`: inteiro, obrigatório respeitar faixa `1 <= limit <= 100` (padrão `20`).
  - `offset`: inteiro `>= 0` (padrão `0`).
- **Response `200 OK`:**

```json
{
  "items": [
    {
      "id": "a1b2c3d4-1111-4222-8333-444455556666",
      "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
      "total_amount": "199.90",
      "currency": "BRL",
      "status": "COMPLETED",
      "created_at": "2026-12-26T22:15:00Z",
      "updated_at": "2026-12-26T22:15:05Z"
    }
  ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```

- **Códigos de Erro:** `401`, `422` (`limit` fora de `1..100` ou `offset < 0`).

### 2.3 Serviço `payments` (`/api/v1/payments`)

#### `GET /api/v1/payments/{payment_id}`

Consulta uma transação de pagamento pelo seu ID.

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA (`payment.customer_id == sub` ou `"admin"`).
- **Path Param:** `payment_id` (`UUID`).
- **Response `200 OK`:**

```json
{
  "id": "b2c3d4e5-2222-4333-8444-555566667777",
  "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
  "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
  "amount": "199.90",
  "currency": "BRL",
  "status": "APPROVED",
  "failure_reason": null,
  "processed_at": "2026-12-26T22:15:02Z",
  "created_at": "2026-12-26T22:15:02Z"
}
```

- **Códigos de Erro:** `401`, `404` (não encontrado ou pertencente a outro usuário — BOLA), `422`.

#### `GET /api/v1/payments/by-order/{order_id}`

Consulta a transação de pagamento associada a um `order_id`.

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA.
- **Path Param:** `order_id` (`UUID`).
- **Response `200 OK`:** Mesmo payload de `GET /api/v1/payments/{payment_id}`.
- **Códigos de Erro:** `401`, `404` (pagamento ainda não processado, inexistente ou pertencente a outro usuário — BOLA), `422`.

### 2.4 Serviço `invoices` (`/api/v1/invoices`)

#### `GET /api/v1/invoices/{invoice_id}`

Consulta os metadados de uma nota fiscal emitida (não expõe `s3_key` nem nome de bucket interno).

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA (`invoice.customer_id == sub` ou `"admin"`).
- **Path Param:** `invoice_id` (`UUID`).
- **Response `200 OK`:**

```json
{
  "id": "c3d4e5f6-3333-4444-8555-666677778888",
  "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
  "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
  "amount": "199.90",
  "currency": "BRL",
  "issued_at": "2026-12-26T22:15:04Z",
  "created_at": "2026-12-26T22:15:04Z"
}
```

- **Códigos de Erro:** `401`, `404` (não encontrado ou pertencente a outro usuário — BOLA), `422`.

#### `GET /api/v1/invoices/by-order/{order_id}`

Consulta os metadados da nota fiscal associada a um `order_id`.

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA (`invoice.customer_id == sub` ou `"admin"`).
- **Path Param:** `order_id` (`UUID`).
- **Response `200 OK`:** Mesmo payload de `GET /api/v1/invoices/{invoice_id}`.
- **Códigos de Erro:** `401`, `404` (nota fiscal ainda não emitida, inexistente ou pertencente a outro usuário — BOLA), `422`.

#### `GET /api/v1/invoices/{invoice_id}/download`

Gera uma **Pre-signed URL** temporária (TTL fixo de **`300` segundos**) no bucket S3 privado para download seguro do PDF da nota fiscal, com `ResponseContentType="application/pdf"` e `ResponseContentDisposition='attachment; filename="invoice-{invoice_id}.pdf"'`.

- **Autenticação:** Obrigatória (`Bearer JWT`) + validação BOLA.
- **Path Param:** `invoice_id` (`UUID`).
- **Response `200 OK`:**

```json
{
  "invoice_id": "c3d4e5f6-3333-4444-8555-666677778888",
  "download_url": "https://s3.amazonaws.com/order-platform-invoices/invoices/f1e2d3c4-.../a1b2c3d4-.../c3d4e5f6-....pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=300&...",
  "expires_in": 300,
  "expires_at": "2026-12-26T22:20:04Z"
}
```

- **Códigos de Erro:** `401`, `404` (não encontrado ou pertencente a outro usuário — BOLA), `422`, `503` (indisponibilidade do S3).

### 2.5 Endpoints Operacionais (Todos os Serviços)

Expostos sem exigência de JWT para probes de infraestrutura (Docker healthcheck / orquestrador):

| Endpoint            | Comportamento                                                                 | Resposta `200 OK`                                                                          | Falha                                                  |
| :------------------ | :---------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- | :----------------------------------------------------- |
| `GET /health/live`  | Verifica apenas que o processo/event loop responde (sem I/O externo).         | `{"status": "alive", "service": "orders"}`                                                 | Timeout / sem resposta                                 |
| `GET /health/ready` | Valida conectividade real com PostgreSQL (`SELECT 1`) e canal RabbitMQ ativo. | `{"status": "ready", "service": "orders", "checks": {"database": "ok", "rabbitmq": "ok"}}` | `503 Service Unavailable` (`application/problem+json`) |

### 2.6 Códigos HTTP e Formato Padrão de Erro (RFC 9457)

Todas as respostas de erro (`4xx` e `5xx`) utilizam **`Content-Type: application/problem+json`** (RFC 9457), sem exposição de _stack traces_ ou detalhes internos de banco/infraestrutura.

| Código HTTP                | `type`                                                        | `title`               | Quando Aplicar                                                                                                                      |
| :------------------------- | :------------------------------------------------------------ | :-------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `200 OK`                   | —                                                             | —                     | Consultas e geração de Pre-signed URL bem-sucedidas.                                                                                |
| `201 Created`              | —                                                             | —                     | Criação de pedido (`POST /api/v1/orders`).                                                                                          |
| `401 Unauthorized`         | `https://api.order-platform.local/errors/unauthorized`        | `Unauthorized`        | Token ausente, malformado, expirado ou assinatura/claims (`iss`, `aud`, `sub`) inválidas. Inclui header `WWW-Authenticate: Bearer`. |
| `403 Forbidden`            | `https://api.order-platform.local/errors/forbidden`           | `Forbidden`           | Usuário autenticado sem permissão de grupo/função (BFLA).                                                                           |
| `404 Not Found`            | `https://api.order-platform.local/errors/not-found`           | `Resource Not Found`  | Recurso inexistente ou pertencente a outro usuário em consulta por ID (prevenção de enumeração BOLA).                               |
| `422 Unprocessable Entity` | `https://api.order-platform.local/errors/validation-error`    | `Validation Error`    | Falha de validação Pydantic v2 (incluindo campos extras rejeitados por `extra="forbid"`) ou violação de invariante de domínio.      |
| `503 Service Unavailable`  | `https://api.order-platform.local/errors/service-unavailable` | `Service Unavailable` | Falha em `/health/ready` ou dependência crítica indisponível (DB, RabbitMQ ou S3).                                                  |

**Exemplo — `422 Unprocessable Entity` (`extra="forbid"`):**

```json
{
  "type": "https://api.order-platform.local/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "Request payload failed validation.",
  "instance": "/api/v1/orders",
  "errors": [
    {
      "loc": ["body", "status"],
      "msg": "Extra inputs are not permitted",
      "type": "extra_forbidden"
    }
  ]
}
```

**Exemplo — `503 Service Unavailable` (`/health/ready`):**

```json
{
  "type": "https://api.order-platform.local/errors/service-unavailable",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "One or more critical dependencies are unavailable.",
  "instance": "/health/ready",
  "checks": {
    "database": "ok",
    "rabbitmq": "error"
  }
}
```

---

## 3. Contratos de Persistência (Database-per-Service — PostgreSQL 16)

Cada microsserviço possui sua própria instância PostgreSQL 16 e seu próprio histórico de migrações **Alembic (`async`)**. É proibido compartilhar tabelas, schemas ou criar chaves estrangeiras entre bancos distintos.

**Regras de Tipagem Obrigatórias:**

- Identificadores: `UUID`.
- Valores monetários: `NUMERIC(12,2)` (nunca `FLOAT` ou `DOUBLE PRECISION`).
- Estados: `VARCHAR(20)` com `CHECK` constraint (ou `ENUM` nativo alinhado ao `StrEnum` do domínio).
- Datas/horas: `TIMESTAMPTZ` armazenadas e manipuladas estritamente em **UTC**.

### 3.1 `orders_db` — Tabela `orders`

| Coluna         | Tipo PostgreSQL | Restrições / Índices                                                                            | Descrição                                      |
| :------------- | :-------------- | :---------------------------------------------------------------------------------------------- | :--------------------------------------------- |
| `id`           | `UUID`          | `PRIMARY KEY`                                                                                   | Identificador único do pedido.                 |
| `customer_id`  | `UUID`          | `NOT NULL`, índice `ix_orders_customer_created (customer_id, created_at DESC)`                  | UUID (`sub`) do cliente proprietário.          |
| `total_amount` | `NUMERIC(12,2)` | `NOT NULL`, `CHECK (total_amount > 0)`                                                          | Valor total do pedido.                         |
| `currency`     | `VARCHAR(3)`    | `NOT NULL DEFAULT 'BRL'`                                                                        | Moeda ISO 4217.                                |
| `status`       | `VARCHAR(20)`   | `NOT NULL DEFAULT 'PENDING'`, `CHECK (status IN ('PENDING', 'PAID', 'CANCELLED', 'COMPLETED'))` | Estado atual da máquina de estados.            |
| `created_at`   | `TIMESTAMPTZ`   | `NOT NULL DEFAULT NOW()`                                                                        | Timestamp UTC de criação.                      |
| `updated_at`   | `TIMESTAMPTZ`   | `NOT NULL DEFAULT NOW()`                                                                        | Timestamp UTC da última atualização de estado. |

### 3.2 `payments_db` — Tabela `payments`

| Coluna           | Tipo PostgreSQL | Restrições / Índices                                            | Descrição                                                         |
| :--------------- | :-------------- | :-------------------------------------------------------------- | :---------------------------------------------------------------- |
| `id`             | `UUID`          | `PRIMARY KEY`                                                   | Identificador único da transação de pagamento.                    |
| `order_id`       | `UUID`          | `NOT NULL`, `CONSTRAINT uq_payments_order_id UNIQUE (order_id)` | Garante idempotência (no máximo 1 pagamento por pedido).          |
| `customer_id`    | `UUID`          | `NOT NULL`, índice `ix_payments_customer_id (customer_id)`      | Replicado do evento `order.created` para validação local de BOLA. |
| `amount`         | `NUMERIC(12,2)` | `NOT NULL`, `CHECK (amount > 0)`                                | Valor processado.                                                 |
| `currency`       | `VARCHAR(3)`    | `NOT NULL DEFAULT 'BRL'`                                        | Moeda ISO 4217.                                                   |
| `status`         | `VARCHAR(20)`   | `NOT NULL`, `CHECK (status IN ('APPROVED', 'FAILED'))`          | Resultado do processamento.                                       |
| `failure_reason` | `VARCHAR(255)`  | `NULL`                                                          | Motivo da recusa quando `status = 'FAILED'`.                      |
| `processed_at`   | `TIMESTAMPTZ`   | `NOT NULL`                                                      | Timestamp UTC da conclusão do processamento.                      |
| `created_at`     | `TIMESTAMPTZ`   | `NOT NULL DEFAULT NOW()`                                        | Timestamp UTC de persistência.                                    |

### 3.3 `invoices_db` — Tabela `invoices`

| Coluna        | Tipo PostgreSQL | Restrições / Índices                                            | Descrição                                                                                                     |
| :------------ | :-------------- | :-------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| `id`          | `UUID`          | `PRIMARY KEY`                                                   | Identificador único da nota fiscal.                                                                           |
| `order_id`    | `UUID`          | `NOT NULL`, `CONSTRAINT uq_invoices_order_id UNIQUE (order_id)` | Garante idempotência (no máximo 1 nota fiscal por pedido).                                                    |
| `customer_id` | `UUID`          | `NOT NULL`, índice `ix_invoices_customer_id (customer_id)`      | Replicado do evento `payment.approved` para validação local de BOLA e composição da `s3_key`.                 |
| `amount`      | `NUMERIC(12,2)` | `NOT NULL`, `CHECK (amount > 0)`                                | Valor faturado.                                                                                               |
| `currency`    | `VARCHAR(3)`    | `NOT NULL DEFAULT 'BRL'`                                        | Moeda ISO 4217.                                                                                               |
| `s3_key`      | `VARCHAR(255)`  | `NOT NULL UNIQUE`                                               | Caminho imutável no bucket S3 privado no formato exato: `invoices/{customer_id}/{order_id}/{invoice_id}.pdf`. |
| `issued_at`   | `TIMESTAMPTZ`   | `NOT NULL`                                                      | Timestamp UTC de emissão da nota fiscal.                                                                      |
| `created_at`  | `TIMESTAMPTZ`   | `NOT NULL DEFAULT NOW()`                                        | Timestamp UTC de persistência.                                                                                |

---

## 4. Contratos de Mensageria (RabbitMQ — AMQP 0-9-1)

Produtores publicam exclusivamente em **Topic Exchanges** duráveis (`durable=True`) com `delivery_mode=2` (`PERSISTENT`), `content_type="application/json"` e **Publisher Confirms** habilitado. Consumidores usam `prefetch_count=10`, **manual `ACK`/`NACK`** e encaminham _poison pills_ (erros permanentes ou após 3 tentativas transitórias via `x-retry-count`) para suas respectivas DLQs com `reject(requeue=False)`.

### 4.1 Topologia de Exchanges, Filas, Bindings e DLX/DLQ

| Produtor   | Topic Exchange (`durable=True`) | Routing Key        | Consumidor | Fila Durável (`durable=True`) | Binding Key        | DLX (`direct`, `durable=True`) | DLQ (`durable=True`)            |
| :--------- | :------------------------------ | :----------------- | :--------- | :---------------------------- | :----------------- | :----------------------------- | :------------------------------ |
| `orders`   | `orders.events`                 | `order.created`    | `payments` | `payments.order_created.q`    | `order.created`    | `payments.dlx`                 | `payments.order_created.dlq`    |
| `payments` | `payments.events`               | `payment.approved` | `orders`   | `orders.payment_events.q`     | `payment.approved` | `orders.dlx`                   | `orders.payment_events.dlq`     |
| `payments` | `payments.events`               | `payment.failed`   | `orders`   | `orders.payment_events.q`     | `payment.failed`   | `orders.dlx`                   | `orders.payment_events.dlq`     |
| `payments` | `payments.events`               | `payment.approved` | `invoices` | `invoices.payment_approved.q` | `payment.approved` | `invoices.dlx`                 | `invoices.payment_approved.dlq` |
| `invoices` | `invoices.events`               | `invoice.issued`   | `orders`   | `orders.invoice_issued.q`     | `invoice.issued`   | `orders.dlx`                   | `orders.invoice_issued.dlq`     |

> **Argumentos obrigatórios de DLX nas filas principais:** `x-dead-letter-exchange: "<svc>.dlx"` e `x-dead-letter-routing-key: "<nome_da_dlq>"`.

### 4.2 Headers AMQP e Propagação de Trace (W3C Trace Context)

Toda mensagem AMQP deve transportar as propriedades e headers abaixo:

- **Propriedades AMQP:** `content_type="application/json"`, `delivery_mode=2`, `message_id=<event_id>`, `correlation_id=<correlation_id>`.
- **Header `traceparent` (obrigatório — W3C Trace Context):** injetado pelo publisher via OpenTelemetry (`propagate.inject`) e extraído pelo consumer (`propagate.extract`) antes de abrir o span `SpanKind.CONSUMER`.
  - Formato: `00-<trace-id-32-hex>-<parent-span-id-16-hex>-<trace-flags-2-hex>`
  - Exemplo: `traceparent: "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"`
- **Header `tracestate` (opcional):** propagado quando presente no contexto OpenTelemetry.
- **Header `x-retry-count` (opcional, inteiro):** controlado pelo mecanismo de retry para falhas transitórias (limite `3`).

### 4.3 Envelope JSON Versionado e Exemplos dos 4 Eventos

Todos os eventos compartilham o mesmo envelope imutável (`event_id`, `event_type`, `event_version`, `occurred_at`, `correlation_id`, `payload`). Valores monetários são sempre serializados como `string` decimal.

#### 1) `order.created` (Exchange: `orders.events` | Routing Key: `order.created`)

```json
{
  "event_id": "0194b8c0-7a1d-7f2a-9e11-2a3b4c5d6e7f",
  "event_type": "order.created",
  "event_version": "1.0",
  "occurred_at": "2026-12-26T22:15:00Z",
  "correlation_id": "9f8e7d6c-5b4a-4210-8edc-ba9876543210",
  "payload": {
    "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
    "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
    "total_amount": "199.90",
    "currency": "BRL"
  }
}
```

#### 2) `payment.approved` (Exchange: `payments.events` | Routing Key: `payment.approved`)

```json
{
  "event_id": "0194b8c1-12ab-7c3d-8f22-3b4c5d6e7f80",
  "event_type": "payment.approved",
  "event_version": "1.0",
  "occurred_at": "2026-12-26T22:15:02Z",
  "correlation_id": "9f8e7d6c-5b4a-4210-8edc-ba9876543210",
  "payload": {
    "payment_id": "b2c3d4e5-2222-4333-8444-555566667777",
    "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
    "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
    "amount": "199.90",
    "currency": "BRL",
    "processed_at": "2026-12-26T22:15:02Z"
  }
}
```

#### 3) `payment.failed` (Exchange: `payments.events` | Routing Key: `payment.failed`)

```json
{
  "event_id": "0194b8c1-12ab-7c3d-8f22-4c5d6e7f8091",
  "event_type": "payment.failed",
  "event_version": "1.0",
  "occurred_at": "2026-12-26T22:15:02Z",
  "correlation_id": "9f8e7d6c-5b4a-4210-8edc-ba9876543210",
  "payload": {
    "payment_id": "b2c3d4e5-2222-4333-8444-555566667777",
    "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
    "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
    "amount": "199.90",
    "currency": "BRL",
    "failure_reason": "INSUFFICIENT_FUNDS",
    "processed_at": "2026-12-26T22:15:02Z"
  }
}
```

#### 4) `invoice.issued` (Exchange: `invoices.events` | Routing Key: `invoice.issued`)

```json
{
  "event_id": "0194b8c2-98fe-7d4e-9a33-5d6e7f8091a2",
  "event_type": "invoice.issued",
  "event_version": "1.0",
  "occurred_at": "2026-12-26T22:15:04Z",
  "correlation_id": "9f8e7d6c-5b4a-4210-8edc-ba9876543210",
  "payload": {
    "invoice_id": "c3d4e5f6-3333-4444-8555-666677778888",
    "order_id": "a1b2c3d4-1111-4222-8333-444455556666",
    "customer_id": "f1e2d3c4-5678-4abc-9def-0123456789ab",
    "amount": "199.90",
    "currency": "BRL",
    "issued_at": "2026-12-26T22:15:04Z"
  }
}
```

---

## 5. Máquina de Estados de `Order`

O agregado `Order` no serviço `orders` é a única fonte de verdade do ciclo de vida do pedido. Os estados válidos são: `PENDING` (inicial), `PAID`, `CANCELLED` (terminal) e `COMPLETED` (terminal).

### 5.1 Transições Permitidas

| Estado Atual | Evento Recebido    | Próximo Estado | Descrição                                                                    |
| :----------- | :----------------- | :------------- | :--------------------------------------------------------------------------- |
| `PENDING`    | `payment.approved` | `PAID`         | Pagamento confirmado; pedido aguarda emissão da nota fiscal.                 |
| `PENDING`    | `payment.failed`   | `CANCELLED`    | Pagamento recusado; fluxo da Saga encerrado (nenhuma nota fiscal é emitida). |
| `PAID`       | `invoice.issued`   | `COMPLETED`    | Nota fiscal emitida e armazenada no S3; pedido concluído.                    |

```text
          payment.approved              invoice.issued
PENDING ───────────────────► PAID ───────────────────────► COMPLETED
   │
   │ payment.failed
   ▼
CANCELLED
```

### 5.2 Idempotência (_No-Op_) e Reentrega de Eventos

Como o RabbitMQ opera com garantia _at-least-once_, o consumidor de `orders` deve tratar reentregas duplicadas ou fora de ordem já superadas como **operações idempotentes (_no-op_)**, enviando **`ACK`** sem erro e registrando log estruturado (`event="duplicate_event_ignored"`):

| Estado Atual | Evento Recebido    | Comportamento                                           | Ação AMQP |
| :----------- | :----------------- | :------------------------------------------------------ | :-------- |
| `PAID`       | `payment.approved` | _No-op_ idempotente (transição já aplicada).            | `ACK`     |
| `COMPLETED`  | `payment.approved` | _No-op_ idempotente (pedido já avançou além de `PAID`). | `ACK`     |
| `CANCELLED`  | `payment.failed`   | _No-op_ idempotente (transição já aplicada).            | `ACK`     |
| `COMPLETED`  | `invoice.issued`   | _No-op_ idempotente (transição já aplicada).            | `ACK`     |

### 5.3 Transições Inválidas, Chegada Fora de Ordem e Conflitos

Combinações fora das tabelas 5.1 e 5.2 violam as invariantes do domínio (`InvalidOrderTransitionError`), mas possuem tratamentos distintos no consumer conforme sua natureza na Saga coreografada:

- **Chegada fora de ordem — Erro Transitório (`invoice.issued` em estado `PENDING`):** como `orders` e `invoices` consomem `payment.approved` em paralelo, `invoice.issued` pode chegar antes que `orders` finalize a transição `PENDING -> PAID`.
  - O estado persistido **não é alterado**.
  - O consumer classifica a falha como **erro transitório**, incrementa o header `x-retry-count` e reprocessa a mensagem até o limite de **3 tentativas**; caso o limite seja atingido sem que o pedido tenha avançado para `PAID`, executa `reject(requeue=False)` para encaminhamento à DLQ (`orders.invoice_issued.dlq`).
- **Conflitos reais — Erro Permanente Imediato (`payment.failed` em `PAID`/`COMPLETED`, `payment.approved` em `CANCELLED` ou `invoice.issued` em `CANCELLED`):** representam inconsistências reais e irreconciliáveis de estado.
  - O estado persistido **não é alterado**.
  - O consumer classifica a falha como **erro permanente**, registra log estruturado de inconsistência com `order_id`, `current_status`, `event_type`, `event_id` e `correlation_id`, e executa `reject(requeue=False)` imediatamente para a respectiva DLQ (`orders.payment_events.dlq` ou `orders.invoice_issued.dlq`).
