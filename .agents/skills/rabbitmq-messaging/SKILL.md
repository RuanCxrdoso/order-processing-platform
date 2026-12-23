---
name: rabbitmq-messaging
description: Padrões de mensageria assíncrona com RabbitMQ (AMQP 0-9-1), Topic Exchanges, Saga coreografada, idempotência, manual ACK/NACK, DLQ e propagação de contexto W3C Trace Context via aio-pika.
---

# Skill: Mensageria Assíncrona & Saga Coreografada (RabbitMQ)

## 1. Topologia AMQP 0-9-1 (Exchanges, Filas e DLQs)

Produtores **nunca** publicam diretamente em filas; publicam em **Topic Exchanges** duráveis. Consumidores declaram suas próprias filas duráveis, fazem o *bind* com a `routing_key` necessária e configuram Dead Letter Exchange (DLX) e Dead Letter Queue (DLQ).

| Produtor | Topic Exchange | Routing Key | Consumidor | Fila Principal (`durable=True`) | DLX / DLQ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `orders` | `orders.events` | `order.created` | `payments` | `payments.order_created.q` | `payments.dlx` / `payments.order_created.dlq` |
| `payments` | `payments.events` | `payment.approved` | `orders` | `orders.payment_events.q` | `orders.dlx` / `orders.payment_events.dlq` |
| `payments` | `payments.events` | `payment.failed` | `orders` | `orders.payment_events.q` | `orders.dlx` / `orders.payment_events.dlq` |
| `payments` | `payments.events` | `payment.approved` | `invoices` | `invoices.payment_approved.q` | `invoices.dlx` / `invoices.payment_approved.dlq` |
| `invoices` | `invoices.events` | `invoice.issued` | `orders` | `orders.invoice_issued.q` | `orders.dlx` / `orders.invoice_issued.dlq` |

> **Regra de Binding:** `orders.payment_events.q` faz bind em `payments.events` com a routing key `payment.*` (ou bindings explícitos para `payment.approved` e `payment.failed`). `invoices.payment_approved.q` faz bind exclusivamente em `payment.approved`.

---

## 2. Contrato de Envelope de Evento

Toda mensagem publicada no RabbitMQ deve trafegar em JSON UTF-8 (`content_type="application/json"`) seguindo um envelope versionado e imutável:

```json
{
  "event_id": "0194b8c0-7a1d-7f2a-9e11-2a3b4c5d6e7f",
  "event_type": "order.created",
  "event_version": "1.0",
  "occurred_at": "2026-12-22T15:00:00Z",
  "correlation_id": "9f8e7d6c-5b4a-3210-fedc-ba9876543210",
  "producer": "orders-service",
  "payload": {
    "order_id": "a1b2c3d4-...",
    "customer_id": "f1e2d3c4-...",
    "total_amount": "199.90",
    "currency": "BRL"
  }
}
```

- **Valores monetários no payload:** trafegar como `string` decimal (ex: `"199.90"`), nunca como `float` JSON, preservando precisão exata na desserialização para `Decimal`.
- **Evolução de contrato:** apenas mudanças retrocompatíveis (adição de campos opcionais) mantêm `event_version: "1.0"`. Quebras de contrato exigem nova versão (`"2.0"`).

---

## 3. Garantias de Entrega, Idempotência e Resiliência

### 3.1 Idempotência Obrigatória (*At-Least-Once Delivery*)
O RabbitMQ garante entrega *pelo menos uma vez*. Quedas de rede ou reinício de pods antes do `ACK` causam reentrega da mesma mensagem.
- **`payments`:** tabela `payments` possui constraint `UNIQUE (order_id)`. Ao receber `order.created` duplicado, capturar `IntegrityError` (ou consultar previamente), registrar log estruturado (`event="duplicate_event_ignored"`) e enviar **`ACK`** para remover da fila sem cobrar duas vezes.
- **`invoices`:** tabela `invoices` possui constraint `UNIQUE (order_id)`. Mesmo comportamento: evitar geração/upload duplicado no S3 e dar `ACK`.
- **`orders`:** transições já aplicadas (ex: receber `payment.approved` para um pedido já `PAID` ou `COMPLETED`) devem ser tratadas como *no-op* idempotente com `ACK`, nunca como erro que reencaminha à fila.

### 3.2 Manual ACK, Backpressure e Política de DLQ
- **Persistência:** publicar mensagens com `delivery_mode=DeliveryMode.PERSISTENT` e confirmar publicação (*Publisher Confirms*, habilitado por padrão no canal do `aio-pika`).
- **Backpressure:** configurar `await channel.set_qos(prefetch_count=10)` em todos os consumidores para impedir saturação de memória.
- **Classificação de Erros no Consumer:**
  - **Erro Permanente** (`ValidationError`, JSON malformado, violação de regra de domínio): chamar `await message.reject(requeue=False)` imediatamente. A mensagem vai para a DLQ sem causar loop infinito (*poison pill*).
  - **Erro Transitório** (timeout de banco, falha temporária no S3/rede): verificar header `x-retry-count` (máximo `3`). Se `< 3`, republicar com backoff/delay ou fila de retry incrementando `x-retry-count` e dar `ACK` na original; se `>= 3`, chamar `await message.reject(requeue=False)` para encaminhar à DLQ e gerar alerta.

### 3.3 Consistência entre Banco e Broker (*Dual-Write*)
Publicar no RabbitMQ logo após o `commit` no PostgreSQL cria uma janela de falha (*dual-write*).
- **Padrão recomendado:** quando o escopo exigir garantia estrita, aplicar o padrão **Transactional Outbox** (salvar o evento na tabela `outbox_events` na mesma transação do domínio e um relay assíncrono publica no RabbitMQ).
- **Quando usar publicação direta:** apenas se documentado em ADR, garantindo `commit` antes do `publish` com *Publisher Confirms* ativo e tratamento explícito de falha.

---

## 4. Propagação de Rastreamento Distribuído (W3C Trace Context)

Todo publisher e consumer deve propagar `traceparent` e `tracestate` nos `headers` AMQP para manter o trace contínuo no Grafana Tempo:

```python
from typing import Any
import aio_pika
from opentelemetry import propagate, trace

tracer = trace.get_tracer(__name__)


async def publish_event(
    exchange: aio_pika.abc.AbstractExchange,
    routing_key: str,
    body: bytes,
    correlation_id: str,
    event_id: str,
) -> None:
    headers: dict[str, Any] = {}
    propagate.inject(headers)  # Injeta W3C traceparent/tracestate nos headers AMQP

    message = aio_pika.Message(
        body=body,
        content_type="application/json",
        delivery_mode=aio_pika.DeliveryMode.PERSISTENT,
        message_id=event_id,
        correlation_id=correlation_id,
        headers=headers,
    )
    await exchange.publish(message, routing_key=routing_key)
```

No consumidor, extrair o contexto antes de criar o span de processamento:

```python
async def on_message(message: aio_pika.abc.AbstractIncomingMessage) -> None:
    carrier = dict(message.headers or {})
    ctx = propagate.extract(carrier)

    with tracer.start_as_current_span(
        f"consume {message.routing_key}",
        context=ctx,
        kind=trace.SpanKind.CONSUMER,
    ):
        try:
            # 1. Validar envelope/payload (Pydantic)
            # 2. Invocar Use Case (application/)
            await message.ack()
        except PermanentProcessingError:
            await message.reject(requeue=False)  # Vai para DLQ
```

---

## 5. Declaração de Filas com DLX e Conexão Robusta (`aio-pika`)

- Usar `aio_pika.connect_robust(settings.rabbitmq_url)` para reconexão automática após reinício do broker.
- Declarar DLX/DLQ antes da fila principal, passando `x-dead-letter-exchange` e `x-dead-letter-routing-key` nos `arguments`:

```python
dlx = await channel.declare_exchange("payments.dlx", aio_pika.ExchangeType.DIRECT, durable=True)
dlq = await channel.declare_queue("payments.order_created.dlq", durable=True)
await dlq.bind(dlx, routing_key="payments.order_created.dlq")

orders_exchange = await channel.declare_exchange(
    "orders.events", aio_pika.ExchangeType.TOPIC, durable=True
)
queue = await channel.declare_queue(
    "payments.order_created.q",
    durable=True,
    arguments={
        "x-dead-letter-exchange": "payments.dlx",
        "x-dead-letter-routing-key": "payments.order_created.dlq",
    },
)
await queue.bind(orders_exchange, routing_key="order.created")
```

- **Clean Architecture:** todo código `aio-pika` reside exclusivamente em `infrastructure/messaging/`. A camada `application/` depende apenas de `EventPublisherPort` (`Protocol`).

## 6. Referências Técnicas
- AMQP 0-9-1 Model & RabbitMQ Reliability Guide (Publisher Confirms, Consumer Acknowledgements, Dead Letter Exchanges).
- Chris Richardson — *Microservices Patterns* (Saga Choreography, Idempotent Consumer, Transactional Outbox).
- Gregor Hohpe & Bobby Woolf — *Enterprise Integration Patterns* (Dead Letter Channel, Message Envelope).
- W3C Trace Context Specification & OpenTelemetry Messaging Semantic Conventions.