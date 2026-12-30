# ADR 001: Arquitetura de Microsserviços com Database-per-Service e Clean Architecture Estrita

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Engenharia de Backend / Arquitetura
- **Referências:** `GEMINI.md`, `docs/contracts.md`, Clean Architecture (Robert C. Martin), *Architecture Patterns with Python* (Percival & Gregory), PEP 544, PyPA `src` layout.

---

## Contexto

A **Order Processing Platform** processa pedidos em múltiplas etapas assíncronas (criação de pedido, processamento idempotente de pagamento e emissão de nota fiscal em PDF no AWS S3). O sistema precisa atender simultaneamente a três requisitos estruturais:

1. **Fronteiras claras de domínio (Bounded Contexts):** `orders`, `payments` e `invoices` possuem ciclos de vida, perfis de carga (I/O HTTP/DB vs. geração CPU-bound de PDF + upload S3) e regras de idempotência distintos.
2. **Desacoplamento tecnológico e testabilidade:** regras de negócio críticas (máquina de estados de `Order`, validação de propriedade BOLA, cálculos monetários exatos) devem ser testáveis sem dependência de PostgreSQL, RabbitMQ, S3 ou FastAPI.
3. **Evolução e entrega independentes em monorepo:** alterações em um serviço não devem quebrar dependências, migrações ou pipelines de CI/CD dos demais.

---

## Decisão

Adotamos uma arquitetura de **3 microsserviços independentes** combinada com **Clean Architecture estrita em 4 camadas** e **Database-per-Service**.

### 1. Isolamento em 3 Microsserviços, Database-per-Service e `uv` por Serviço

- **Bounded Contexts isolados:** `services/orders`, `services/payments` e `services/invoices`. É estritamente proibido importar código entre serviços ou criar pacotes Python compartilhados que acoplem seus ciclos de release. A comunicação ocorre exclusivamente por contratos versionados (REST e eventos AMQP documentados em `docs/contracts.md`).
- **Database-per-Service (PostgreSQL 16):** cada serviço possui sua própria instância de banco (`orders_db`, `payments_db`, `invoices_db`) isolada na `internal_net`, com histórico de migrações **Alembic (`async`)** independente. Não existem chaves estrangeiras nem tabelas compartilhadas entre serviços; atributos necessários para validação local de BOLA (como `customer_id`) são replicados nos eventos de domínio.
- **Gestão de dependências com `uv` isolado:** cada serviço mantém seu próprio `pyproject.toml` e `uv.lock` (sem `pyproject.toml` na raiz do monorepo), permitindo builds Docker *multi-stage* reprodutíveis (`uv sync --frozen --no-dev`), árvores de dependências mínimas (ex: bibliotecas de PDF e `aioboto3` existem apenas em `invoices`) e CI com *path filters* por serviço.

### 2. Clean Architecture em 4 Camadas com PyPA `src` Layout

Cada serviço segue o **PyPA `src` layout** (`services/<svc>/src/<svc>/`), prevenindo imports acidentais a partir do diretório raiz durante a execução de testes e garantindo que apenas o pacote instalado seja importado:

```text
services/<svc>/
├── pyproject.toml
├── uv.lock
├── alembic/
└── src/<svc>/
    ├── domain/          # Entidades, Value Objects, StrEnum, invariantes e DomainError
    ├── application/     # Use Cases (SRP), DTOs internos, Ports (Protocol) e UnitOfWorkPort
    ├── infrastructure/  # SQLAlchemy 2.0 ORM, mappers, repositórios, aio-pika, S3, config
    └── presentation/    # Routers FastAPI, schemas Pydantic v2, DI (Composition Root), RFC 9457
```

- **Regra de Dependência estrita:** as importações apontam exclusivamente de fora para dentro (`presentation -> infrastructure -> application -> domain`).
  - `domain/` importa apenas a biblioteca padrão do Python (`dataclasses`, `decimal`, `datetime`, `enum`, `uuid`, `typing`).
  - `application/` importa apenas `domain/` e biblioteca padrão — sem FastAPI, Pydantic, SQLAlchemy, `aio-pika` ou `aioboto3`.
  - `infrastructure/` implementa os contratos de `application/` sem importar `presentation/`.
  - `presentation/` atua como *Composition Root* (`dependencies.py`), montando adaptadores e Use Cases via injeção de dependências do FastAPI (`Annotated[..., Depends(...)]`).
- **Inversão de Dependência (DIP) e Segregação de Interfaces (ISP):** `application/` define portas granulares com `typing.Protocol` (PEP 544), como `OrderRepositoryPort`, `EventPublisherPort` e `InvoiceStoragePort`, evitando acoplamento por herança nominal.
- **Unit of Work (UoW):** fronteiras transacionais são abstraídas por `UnitOfWorkPort` (`__aenter__`, `__aexit__`, `commit`, `rollback`), permitindo que cada Use Case (1 classe por caso de uso, método único `async def execute(...)`) garanta atomicidade sem conhecer `AsyncSession`.

### 3. Isolamento entre Modelos ORM e Entidades de Domínio

- **Entidades de domínio puras:** modeladas com `@dataclass(slots=True)` (e Value Objects com `@dataclass(frozen=True, slots=True)`), expondo métodos explícitos para transições de estado (ex: `mark_as_paid()`) em vez de setters livres.
- **Precisão temporal e monetária:** valores monetários usam exclusivamente `decimal.Decimal` (persistidos como `NUMERIC(12,2)`, nunca `float`), timestamps usam `datetime.now(UTC)` (`TIMESTAMPTZ` em UTC) e estados usam `enum.StrEnum`.
- **SQLAlchemy 2.0 `async` confinado em `infrastructure/`:** modelos ORM utilizam apenas `DeclarativeBase`, `Mapped[]`, `mapped_column()`, consultas com `select()` e `async_sessionmaker(engine, expire_on_commit=False, autoflush=False)`.
- **Mapeamento explícito:** modelos ORM (`*Model`) nunca atravessam a fronteira de `infrastructure/`. Repositórios convertem explicitamente entre ORM e entidades de domínio via funções/mappers dedicados (`_to_domain` / `_to_orm`), garantindo `mypy --strict` em toda a base.

---

## Alternativas Consideradas

### 1. Monólito Modular com Banco PostgreSQL Único
- **Prós:** menor overhead operacional (1 container, 1 banco, 1 Alembic), possibilidade de transações ACID locais entre pedidos, pagamentos e notas fiscais, menos boilerplate de contratos entre módulos.
- **Motivo da rejeição:** não demonstra isolamento real de falhas, deploy independente, *Database-per-Service* nem consistência eventual via Saga coreografada — objetivos centrais da plataforma.

### 2. Active Record / Modelos SQLAlchemy + Pydantic Compartilhados Diretamente no Domínio (ex: SQLModel ou ORM direto nos routers)
- **Prós:** desenvolvimento inicial mais rápido, sem necessidade de mappers ORM <-> Domínio nem DTOs internos de aplicação.
- **Motivo da rejeição:** acopla regras de negócio ao ciclo de vida da sessão SQLAlchemy (`DetachedInstanceError`, *lazy loading* acidental em contexto `async`), dificulta testes unitários puros sem banco e aumenta o risco de *Excessive Data Exposure* e *Mass Assignment* (OWASP API3:2023).

### 3. Monorepo Python com `pyproject.toml` Único na Raiz (Workspace Compartilhado)
- **Prós:** um único ambiente virtual local para lint e testes.
- **Motivo da rejeição:** tende a inflar imagens Docker com dependências desnecessárias entre serviços (ex: gerador de PDF e `aioboto3` em `orders`/`payments`) e enfraquece a barreira contra imports acidentais entre microsserviços.

---

## Consequências

### Positivas
- **Testabilidade rápida e determinística:** `domain/` e `application/` são testados integralmente com *fakes* em memória implementando os `Protocol`s, sem subir PostgreSQL, RabbitMQ ou servidor HTTP.
- **Baixo acoplamento tecnológico:** trocar ORM, driver de mensageria ou biblioteca de PDF restringe-se à camada `infrastructure/` de um único serviço.
- **Segurança estrutural:** a separação entre schemas Pydantic (`ConfigDict(extra="forbid")`), DTOs de aplicação e modelos ORM reduz a superfície de *Mass Assignment* e vazamento de campos internos (como `s3_key`).
- **Isolamento de falhas e escala independente:** gargalos CPU-bound na geração de PDF em `invoices` não degradam a criação de pedidos em `orders` nem a disponibilidade do `orders_db`.
- **Qualidade verificável estaticamente:** `mypy --strict` e `ruff` validam fronteiras, tipos e ausência de chamadas bloqueantes (`ASYNC`) de forma isolada por serviço.

### Negativas / Trade-offs
- **Maior boilerplate inicial:** exigência de manter entidades de domínio, DTOs de aplicação, schemas HTTP, modelos ORM e mappers explícitos em cada serviço.
- **Complexidade operacional ampliada:** necessidade de orquestrar 3 bancos PostgreSQL, 3 cadeias independentes de migração Alembic, 3 `uv.lock` e observabilidade distribuída.
- **Ausência de JOINs e transações ACID distribuídas:** consultas cruzadas e consistência entre serviços dependem de eventos assíncronos (Saga coreografada), idempotência (`UNIQUE (order_id)`) e replicação controlada de metadados (como `customer_id`).
- **Custo de duplicação controlada:** pequenos utilitários de infraestrutura (ex: validação JWKS, configuração OTel, handler RFC 9457) são mantidos por serviço em vez de em uma biblioteca compartilhada, priorizando autonomia de deploy sobre DRY entre contextos.
