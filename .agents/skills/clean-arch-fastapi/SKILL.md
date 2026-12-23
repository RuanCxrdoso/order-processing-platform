---
name: clean-arch-fastapi
description: Padrões obrigatórios de Clean Architecture, SOLID, Python 3.12+, FastAPI, Pydantic v2 e SQLAlchemy 2.0 async para implementação dos microsserviços orders, payments e invoices.
---

# Skill: Clean Architecture & FastAPI (Python 3.12+)

## 1. Regra de Dependência e Fronteiras de Camada

As importações devem apontar **estritamente de fora para dentro**:
`presentation -> infrastructure -> application -> domain`

| Camada | Pode Importar | Proibido Importar | Responsabilidade |
| :--- | :--- | :--- | :--- |
| `domain/` | Apenas biblioteca padrão do Python (`dataclasses`, `decimal`, `datetime`, `enum`, `uuid`, `typing`) | FastAPI, Pydantic, SQLAlchemy, `aioboto3`, `aio-pika`, `application`, `infrastructure`, `presentation` | Entidades, Value Objects, máquina de estados, invariantes e exceções de domínio. |
| `application/` | `domain/` e biblioteca padrão | FastAPI, SQLAlchemy, `aioboto3`, `aio-pika`, `infrastructure`, `presentation` | Use Cases, DTOs internos, Ports (`Protocol`) e Unit of Work (`Protocol`). |
| `infrastructure/` | `domain/`, `application/` e bibliotecas de infra | `presentation/` (routers, schemas HTTP) | Modelos ORM, mappers ORM<->Domínio, repositórios, mensageria, S3, configurações (`pydantic-settings`). |
| `presentation/` | Todas as camadas (atua como *Composition Root* via `dependencies.py`) | — | Routers FastAPI, schemas Pydantic v2 HTTP, tradução de exceções (RFC 9457), autenticação/DI. |

---

## 2. Convenções por Camada

### 2.1 Domain (`src/<svc>/domain/`)
- **Entidades:** `@dataclass(slots=True)` com identidade (`UUID`) e métodos que encapsulam transições de estado e invariantes. Nunca expor setters públicos que quebrem a máquina de estados.
- **Value Objects:** `@dataclass(frozen=True, slots=True)` com validação no `__post_init__` (ex: `Money` usando `Decimal`, nunca `float`).
- **Enums:** usar `enum.StrEnum` (Python 3.11+).
- **Datas e Valores:** sempre `datetime.now(UTC)` (nunca `datetime.utcnow()`) e `decimal.Decimal` para valores monetários.
- **Exceções:** hierarquia herdando de uma `DomainError(Exception)` base (ex: `InvalidStateTransitionError`, `EntityNotFoundError`, `DuplicateOrderPaymentError`).

```python
from dataclasses import dataclass, field
from datetime import UTC, datetime
from decimal import Decimal
from enum import StrEnum
from uuid import UUID, uuid4


class OrderStatus(StrEnum):
    PENDING = "PENDING"
    PAID = "PAID"
    CANCELLED = "CANCELLED"
    COMPLETED = "COMPLETED"


class DomainError(Exception):
    pass


class InvalidOrderTransitionError(DomainError):
    pass


@dataclass(slots=True)
class Order:
    customer_id: UUID
    total_amount: Decimal
    id: UUID = field(default_factory=uuid4)
    status: OrderStatus = OrderStatus.PENDING
    created_at: datetime = field(default_factory=lambda: datetime.now(UTC))

    def __post_init__(self) -> None:
        if self.total_amount <= Decimal("0"):
            raise DomainError("Order total_amount must be greater than zero.")

    def mark_as_paid(self) -> None:
        if self.status != OrderStatus.PENDING:
            raise InvalidOrderTransitionError(
                f"Cannot transition order from {self.status} to {OrderStatus.PAID}."
            )
        self.status = OrderStatus.PAID
```

### 2.2 Application (`src/<svc>/application/`)
- **Ports (DIP + ISP):** definir contratos com `typing.Protocol` (PEP 544) usando `@runtime_checkable` apenas se houver inspeção em runtime. Segregar portas por responsabilidade (ex: `OrderRepositoryPort`, `EventPublisherPort`, `InvoiceStoragePort`).
- **Unit of Work (UoW):** abstrair fronteiras transacionais com `UnitOfWorkPort` (`__aenter__`, `__aexit__`, `commit`, `rollback`) para que o Use Case controle atomicidade sem conhecer `AsyncSession` do SQLAlchemy.
- **Use Cases (SRP):** 1 classe por caso de uso com construtor recebendo Ports e um único método público `async def execute(self, input_dto: ...) -> OutputDTO`.
- **DTOs de Aplicação:** `@dataclass(frozen=True, slots=True)` para isolar `application/` dos schemas HTTP do Pydantic.

```python
from dataclasses import dataclass
from decimal import Decimal
from typing import Protocol
from uuid import UUID

from orders.domain.entities import Order


class OrderRepositoryPort(Protocol):
    async def save(self, order: Order) -> None: ...
    async def get_by_id(self, order_id: UUID) -> Order | None: ...


class EventPublisherPort(Protocol):
    async def publish_order_created(self, order: Order) -> None: ...


@dataclass(frozen=True, slots=True)
class CreateOrderInput:
    customer_id: UUID
    total_amount: Decimal


class CreateOrderUseCase:
    def __init__(
        self,
        repository: OrderRepositoryPort,
        publisher: EventPublisherPort,
    ) -> None:
        self._repository = repository
        self._publisher = publisher

    async def execute(self, data: CreateOrderInput) -> Order:
        order = Order(customer_id=data.customer_id, total_amount=data.total_amount)
        await self._repository.save(order)
        await self._publisher.publish_order_created(order)
        return order
```

### 2.3 Infrastructure (`src/<svc>/infrastructure/`)
- **SQLAlchemy 2.0 (Async):**
  - Usar apenas `DeclarativeBase`, `Mapped[]`, `mapped_column()` e consultas com `select()`. Proibido usar API legada `session.query()`.
  - Configurar `async_sessionmaker(engine, expire_on_commit=False, autoflush=False)`.
  - **Mapeamento explícito:** modelos ORM (`*Model`) nunca saem de `infrastructure/`. Sempre converter via funções/mappers dedicados (`_to_domain`, `_to_orm`).
  - **Alembic:** inicializado com `alembic init -t async alembic`. Cada serviço gerencia exclusivamente suas próprias migrações.
- **Concorrência e Event Loop:**
  - Todo I/O deve ser `async` (`asyncpg`, `aio-pika`, `aioboto3`).
  - Operações CPU-bound (ex: renderização de PDF com `WeasyPrint`/`ReportLab` em `invoices`) devem ser delegadas a `await asyncio.to_thread(...)` ou worker dedicado para nunca bloquear o event loop do `uvicorn`.
- **Configuração:** `pydantic-settings` (`BaseSettings`) centralizado em `infrastructure/config.py`, falhando no startup (*fail-fast*) se variáveis críticas estiverem ausentes.

### 2.4 Presentation (`src/<svc>/presentation/`)
- **Schemas Pydantic v2:** todos os DTOs de entrada HTTP devem declarar `model_config = ConfigDict(extra="forbid")` para mitigar *Mass Assignment* (OWASP API3:2023).
- **Injeção de Dependências:** usar `Annotated[CreateOrderUseCase, Depends(get_create_order_use_case)]`. Routers não contêm lógica de negócio nem manipulação direta de sessão de banco.
- **Ciclo de Vida:** usar `lifespan` context manager no `FastAPI(lifespan=lifespan)` para inicializar/encerrar engine SQLAlchemy, conexão RabbitMQ e instrumentação OTel. Proibido usar `@app.on_event` (depreciado).
- **Tratamento de Erros (RFC 9457 — Problem Details):** registrar `exception_handlers` globais traduzindo exceções de domínio para JSON com `Content-Type: application/problem+json`:

```python
from fastapi import Request
from fastapi.responses import JSONResponse

async def domain_error_handler(request: Request, exc: DomainError) -> JSONResponse:
    return JSONResponse(
        status_code=422,
        media_type="application/problem+json",
        content={
            "type": "[https://api.order-platform.local/errors/domain-rule-violation](https://api.order-platform.local/errors/domain-rule-violation)",
            "title": "Domain Rule Violation",
            "status": 422,
            "detail": str(exc),
            "instance": str(request.url.path),
        },
    )
```

---

## 3. Qualidade, Tipagem e Tooling

- **Gerenciador:** `uv` isolado por serviço (`services/<svc>/pyproject.toml` + `uv.lock`).
- **Tipagem:** 100% compatível com `mypy --strict`. Evitar `Any`; quando inevitável em fronteiras externas, isolar em `infrastructure/` com comentário justificando.
- **Lint/Format:** `ruff check` e `ruff format` com regras mínimas `["E", "F", "I", "B", "UP", "ASYNC", "S", "N"]` (`UP` garante sintaxe Python 3.12+; `ASYNC` detecta chamadas bloqueantes em corrotinas; `S` ativa checagens de segurança estilo Bandit).
- **Testes de Domínio e Aplicação:** testar `domain/` e `application/` com *fakes* em memória implementando os `Protocol`s — sem subir banco nem FastAPI.

## 4. Referências Técnicas
- Robert C. Martin — *Clean Architecture: A Craftsman's Guide to Software Structure and Design*.
- Harry Percival & Bob Gregory — *Architecture Patterns with Python* (Repository, Unit of Work, DIP).
- PEP 544 (Protocols), PEP 621 (`pyproject.toml`), RFC 9457 (Problem Details for HTTP APIs).
- Documentação oficial: FastAPI, Pydantic v2, SQLAlchemy 2.0 AsyncIO, Alembic Async.