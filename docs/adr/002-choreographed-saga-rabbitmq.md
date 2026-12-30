# ADR 002: Saga Coreografada sobre RabbitMQ, Idempotência e Trade-off de Dual-Write

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Engenharia de Backend / Arquitetura
- **Referências:** `GEMINI.md`, `docs/contracts.md`, `docs/adr/001-clean-architecture-and-microservices.md`, AMQP 0-9-1 / RabbitMQ Reliability Guide, Chris Richardson (*Microservices Patterns*), W3C Trace Context.

---

## Contexto

Com a separação da plataforma em 3 microsserviços independentes e *Database-per-Service* (ADR 001), o fluxo completo de um pedido (`PENDING -> PAID | CANCELLED -> COMPLETED`) atravessa `orders`, `payments` e `invoices` sem transações ACID distribuídas (2PC).

Precisamos de um mecanismo de coordenação entre serviços que:
1. Desacople temporalmente a criação do pedido do processamento de pagamento e da geração CPU-bound de PDF + upload no S3.
2. Tolere falhas parciais, reinícios de containers e reentrega de mensagens (*at-least-once delivery*) sem gerar cobranças duplicadas nem notas fiscais duplicadas.
3. Preserve rastreabilidade ponta a ponta (W3C `traceparent`) e mantenha complexidade operacional proporcional ao escopo de 3 serviços.

---

## Decisão

Adotamos **Saga Coreografada assíncrona sobre RabbitMQ (AMQP 0-9-1)** com cliente `aio-pika` (`connect_robust`), idempotência estrutural em banco/domínio e publicação pós-commit com Publisher Confirms para a v1 (com caminho limpo de evolução para *Transactional Outbox*).

### 1. Saga Coreografada sobre RabbitMQ (Topologia e Confiabilidade)

- **Publicação exclusiva em Topic Exchanges duráveis (`durable=True`):** `orders.events`, `payments.events` e `invoices.events`. Produtores nunca publicam diretamente em filas, permitindo que novos consumidores se inscrevam nos eventos sem alterar o produtor.
- **Filas duráveis e isolamento de consumo:** cada serviço declara suas próprias filas duráveis (`payments.order_created.q`, `orders.payment_events.q`, `invoices.payment_approved.q`, `orders.invoice_issued.q`) com bindings explícitos conforme `docs/contracts.md` (Seção 4.1). Em particular, `invoices` consome exclusivamente `payment.approved`.
- **Durabilidade e confirmação no produtor:** toda mensagem é publicada em JSON UTF-8 (`content_type="application/json"`) com envelope versionado (`event_version: "1.0"`), `delivery_mode=2` (`PERSISTENT`) e **Publisher Confirms** habilitado no canal `aio-pika`.
- **Backpressure e Manual `ACK`/`NACK`:** todos os consumidores configuram `prefetch_count=10` para evitar saturação de memória e confirmam manualmente (`ACK`) apenas após conclusão do Use Case.
- **Política de Retries e DLX/DLQ:**
  - **Erros permanentes** (JSON malformado, `ValidationError`, conflitos reais de máquina de estados como `payment.failed` em pedido `PAID`/`COMPLETED` ou `payment.approved`/`invoice.issued` em `CANCELLED`): encaminhamento imediato à DLQ via `reject(requeue=False)`, evitando loops infinitos (*poison pills*).
  - **Erros transitórios** (timeout de DB/S3 ou chegada fora de ordem de `invoice.issued` enquanto `Order` ainda está `PENDING`): reprocessamento até o limite de **3 tentativas** controladas pelo header `x-retry-count`; excedido o limite, encaminhamento à respectiva DLQ (`*.dlq`) via `reject(requeue=False)`.
- **Rastreamento distribuído:** todo publisher injeta `traceparent` (e `tracestate`, quando presente) nos headers AMQP via OpenTelemetry (`propagate.inject`), e todo consumer extrai o contexto (`propagate.extract`) antes de iniciar o span `SpanKind.CONSUMER`.

### 2. Estratégia para Entrega *At-Least-Once* (Idempotência)

Como o RabbitMQ garante entrega *pelo menos uma vez* (quedas de rede ou reinício de worker antes do `ACK` provocam reentrega), a idempotência é garantida em duas frentes complementares:

- **Idempotência no banco de dados (`payments` e `invoices`):**
  - `payments_db.payments` define `CONSTRAINT uq_payments_order_id UNIQUE (order_id)`.
  - `invoices_db.invoices` define `CONSTRAINT uq_invoices_order_id UNIQUE (order_id)`.
  - Ao receber um evento duplicado (`order.created` ou `payment.approved`), o consumidor verifica existência prévia ou captura `IntegrityError`, registra log estruturado (`event="duplicate_event_ignored"`) e envia **`ACK`** — impedindo cobrança dupla e geração/upload duplicado no S3.
- **Transições idempotentes na máquina de estados (`orders`):**
  - Reentregas já aplicadas ou superadas (`payment.approved` em `PAID`/`COMPLETED`, `payment.failed` em `CANCELLED`, `invoice.issued` em `COMPLETED`) são tratadas como ***no-op* idempotente** com `ACK` imediato, sem alterar o estado persistido nem encaminhar à DLQ.

### 3. Trade-off de *Dual-Write* (Publicação Pós-Commit na v1 vs. Transactional Outbox)

Persistir no PostgreSQL e publicar no RabbitMQ envolve dois recursos transacionais distintos (*dual-write*). Se o processo cair após o `commit` no PostgreSQL e antes da confirmação do `publish` no RabbitMQ, o estado fica salvo no banco sem o evento correspondente emitido.

- **Decisão pragmática para a v1:** executar `commit` da transação no PostgreSQL **antes** de chamar `publish` no RabbitMQ com **Publisher Confirms** ativo. Em caso de falha na publicação, o erro não é mascarado (é logado com `order_id`/`payment_id`/`invoice_id`, `correlation_id` e `trace_id` e propagado para observabilidade/alerta). Essa escolha evita introduzir tabelas `outbox_events` e workers de relay/CDC na primeira versão, mantendo o escopo enxuto e focado na arquitetura central da Saga.
- **Evolução para Transactional Outbox (v2) sem quebra de contratos:** graças à inversão de dependência (ADR 001), a camada `application/` depende exclusivamente de `EventPublisherPort` (`Protocol`) e `UnitOfWorkPort`, sem conhecer `aio-pika`. Para migrar para Outbox:
  1. Adicionar a tabela `outbox_events` (com o mesmo envelope JSON versionado e `traceparent`) nas migrações Alembic do serviço.
  2. Substituir, em `infrastructure/`, a implementação de `EventPublisherPort` por um `OutboxEventPublisher` que grava o evento na `outbox_events` **dentro da mesma transação** do `UnitOfWork`.
  3. Introduzir um processo relay assíncrono (polling com `SELECT ... FOR UPDATE SKIP LOCKED` ou CDC via Debezium) publicando no mesmo Topic Exchange com os mesmos headers AMQP.
  - `domain/`, `application/`, os contratos de eventos (`docs/contracts.md`) e todos os consumidores permanecem **inalterados**.

---

## Alternativas Consideradas

### 1. Chamadas HTTP/REST Síncronas em Cadeia (`orders -> payments -> invoices`)
- **Prós:** fluxo linear mais simples de depurar inicialmente; resposta síncrona de erro imediato.
- **Motivo da rejeição:** acoplamento temporal forte (indisponibilidade de `payments` ou lentidão na geração de PDF em `invoices` derruba ou esgota timeouts de `POST /api/v1/orders`), baixa resiliência a picos de carga e dificuldade de compensação em falhas parciais.

### 2. Saga Orquestrada (Orquestrador Central ou Temporal/Camunda)
- **Prós:** visão centralizada do estado global do workflow; facilita compensações complexas com muitos passos e ramificações.
- **Motivo da rejeição:** *overengineering* para uma Saga linear de 3 serviços e 4 eventos; introduz um componente adicional de estado/coordenação para operar e acopla o orquestrador ao conhecimento explícito de todos os comandos dos serviços participantes.

### 3. Transactional Outbox Completo já na v1
- **Prós:** elimina integralmente a janela de *dual-write* entre PostgreSQL e RabbitMQ desde o primeiro dia.
- **Motivo da rejeição:** adiciona 3 tabelas de outbox, 3 loops de relay/polling (ou stack Debezium/Kafka Connect) e gestão de limpeza/retenção de eventos no bootstrap inicial. Como a fronteira `EventPublisherPort` + `UnitOfWorkPort` já isola a troca, adiar o Outbox para a v2 é uma decisão reversível de baixo custo.

---

## Consequências e Trade-offs

### Positivas
- **Desacoplamento temporal e resiliência:** `POST /api/v1/orders` responde rapidamente em `201 Created` (`PENDING`), enquanto pagamento e geração de PDF/S3 ocorrem de forma assíncrona com buffer absorvido pelas filas duráveis do RabbitMQ.
- **Segurança contra duplicidade:** constraints `UNIQUE (order_id)` no banco e transições *no-op* em `orders` garantem correção sob *at-least-once delivery*.
- **Isolamento de falhas (*poison pills*):** erros permanentes vão direto para DLQs dedicadas sem bloquear o consumo das demais mensagens.
- **Observabilidade contínua:** a propagação de `traceparent` via headers AMQP unifica HTTP e mensageria em um único trace distribuído no Grafana Tempo.

### Negativas / Trade-offs
- **Consistência eventual:** o cliente recebe `PENDING` na criação do pedido e precisa consultar o estado atualizado (`GET /api/v1/orders/{order_id}`) até a conclusão da Saga.
- **Janela residual de *dual-write* na v1:** uma queda abrupta do container exatamente entre o `commit` no PostgreSQL e o *Publisher Confirm* do RabbitMQ pode deixar um registro persistido sem evento publicado, exigindo alerta/reconciliação até a adoção do Outbox na v2.
- **Condição de corrida em eventos paralelos:** como `orders` e `invoices` consomem `payment.approved` concorrentemente, `invoice.issued` pode chegar antes de `PENDING -> PAID`, exigindo tratamento explícito como erro transitório com retry (`x-retry-count <= 3`).
- **Visibilidade distribuída do fluxo:** sem um orquestrador central, acompanhar o progresso ponta a ponta exige disciplina estrita de `correlation_id`, logs JSON estruturados e tracing distribuído (OpenTelemetry + Tempo).
