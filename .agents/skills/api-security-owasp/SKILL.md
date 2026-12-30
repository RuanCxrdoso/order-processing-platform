---
name: api-security-owasp
description: Padrões de segurança para APIs baseados no OWASP API Security Top 10 (2023), autenticação OIDC/JWT RS256 via Authelia (JWKS), prevenção de BOLA/IDOR, AWS S3 com Pre-signed URLs e hardening de containers Docker.
---

# Skill: Segurança de APIs (OWASP API Top 10:2023), Authelia OIDC, S3 & Docker Hardening

## 1. Autenticação Assimétrica via Authelia (OIDC 1.0 + JWT RS256 — RFC 7519 / RFC 8725 / RFC 9068)

- **Papel do Authelia (`infra/authelia/`):** atua como Identity Provider (IdP) centralizado em container único, emitindo _Access Tokens_ em formato JWT assinados com `RS256` (`access_token_signed_response_alg: RS256`, RFC 9068) e expondo as chaves públicas em `/jwks.json`.
- **Fluxos OAuth 2.0 Permitidos:**
  - **Usuários humanos / Swagger UI / Postman:** _Authorization Code + PKCE_.
  - **Serviço-a-serviço / Testes automatizados:** _Client Credentials_.
  - **Proibido:** _Resource Owner Password Grant_ (depreciado no OAuth 2.1).
- **Biblioteca obrigatória nos microsserviços:** `PyJWT[crypto]` (usa `cryptography`). **Proibido** usar `python-jose` (sem manutenção ativa e com vulnerabilidades conhecidas).
- **Validação Local via JWKS:** `orders`, `payments` e `invoices` **nunca** armazenam a chave privada. Instanciam um único `jwt.PyJWKClient(uri=settings.jwks_url, cache_keys=True, lifespan=3600)` no `lifespan` do FastAPI apontando para o endpoint interno do Authelia (`http://authelia:9091/jwks.json` na `internal_net`).
- **Event Loop Safety:** como `PyJWKClient` faz I/O síncrono (`urllib`) em _cache miss_ ou rotação de chave (`kid`), envolver `get_signing_key_from_jwt` em `asyncio.to_thread`.
- **Validação Estrita (RFC 8725):** sempre fixar `algorithms=["RS256"]` (previne _algorithm confusion_ `RS256 -> HS256` e `alg: none`) e exigir validação de `exp`, `iss`, `aud` e `sub`.
- **Sigilo de Tokens:** nunca aceitar JWT via _query string_ (`?token=...`) e nunca registrar o header `Authorization` ou payload de tokens nos logs.

```python
import asyncio
from dataclasses import dataclass
from typing import Annotated
from uuid import UUID

import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

bearer_scheme = HTTPBearer(auto_error=True)


@dataclass(frozen=True, slots=True)
class AuthenticatedUser:
    user_id: UUID
    groups: frozenset[str]


async def get_current_user(
    credentials: Annotated[HTTPAuthorizationCredentials, Depends(bearer_scheme)],
    jwks_client: Annotated[jwt.PyJWKClient, Depends(get_jwks_client)],
    settings: Annotated[SecuritySettings, Depends(get_security_settings)],
) -> AuthenticatedUser:
    try:
        signing_key = await asyncio.to_thread(
            jwks_client.get_signing_key_from_jwt,
            credentials.credentials,
        )
        payload = jwt.decode(
            credentials.credentials,
            signing_key.key,
            algorithms=["RS256"],
            audience=settings.jwt_audience,
            issuer=settings.jwt_issuer,
            options={"require": ["exp", "sub", "iss", "aud"]},
        )
        return AuthenticatedUser(
            user_id=UUID(payload["sub"]),
            groups=frozenset(payload.get("groups", [])),
        )
    except (jwt.PyJWTError, KeyError, ValueError) as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired authentication token.",
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc
```

---

## 2. Mitigação Sistemática do OWASP API Security Top 10 (2023)

| Risco OWASP                                                       | Regra Obrigatória no Projeto                                                                                                                                                                                                                                                                                                                               |
| :---------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **API1:2023 — BOLA (Broken Object Level Authorization)**          | Todo endpoint que acessa um recurso por ID (`GET /orders/{id}`, `GET /payments/{id}`, `GET /invoices/{id}/download`) **deve** validar na camada `application/` se `resource.customer_id == current_user.user_id` (exceto se `"admin" in current_user.groups`). Retornar `404 Not Found` (evita enumeração de IDs) ou `403 Forbidden` de forma consistente. |
| **API2:2023 — Broken Authentication**                             | _Access Tokens_ emitidos pelo Authelia com TTL curto (ex: 15 min), senhas em Argon2 no backend do Authelia e validação estrita de `RS256`, `iss` e `aud` via JWKS conforme Seção 1.                                                                                                                                                                        |
| **API3:2023 — BOPLA (Mass Assignment & Excessive Data Exposure)** | Schemas Pydantic de entrada devem usar `ConfigDict(extra="forbid")` e expor apenas campos editáveis pelo cliente (nunca aceitar `status`, `customer_id` ou `paid_at` no body de criação). Schemas de resposta devem ser explícitos (nunca serializar modelos ORM diretamente).                                                                             |
| **API4:2023 — Unrestricted Resource Consumption**                 | Aplicar _Rate Limiting_ no Traefik, limitar tamanho de payload HTTP, impor paginação obrigatória com teto (`limit: int = Query(default=20, ge=1, le=100)`) e definir timeouts explícitos em chamadas de DB, S3 e RabbitMQ.                                                                                                                                 |
| **API5:2023 — BFLA (Broken Function Level Authorization)**        | Endpoints administrativos ou operacionais exigem dependência explícita de grupo (`require_group("admin")`).                                                                                                                                                                                                                                                |
| **API8:2023 — Security Misconfiguration**                         | CORS com lista explícita de origens permitidas (proibido `allow_origins=["*"]` com `allow_credentials=True`). Em `ENV=production`, desabilitar documentação interativa (`docs_url=None`, `redoc_url=None`, `openapi_url=None`). Erros inesperados retornam HTTP 500 em formato RFC 9457 sem _stack trace_.                                                 |

---

## 3. Segurança na Integração com AWS S3 (`invoices`)

- **Bucket Privado por Padrão:** `BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy` e `RestrictPublicBuckets` todos habilitados. Nenhum objeto de nota fiscal pode ter URL pública direta.
- **Chave Segura (Anti-Path Traversal):** nunca usar strings fornecidas pelo usuário no nome do objeto S3. Gerar a chave exclusivamente a partir de UUIDs validados:
  `invoices/{customer_id}/{order_id}/{invoice_id}.pdf`
- **Criptografia em Repouso:** passar `ServerSideEncryption="AES256"` no `put_object`.
- **Entrega via _Pre-signed URL_:** ao receber `GET /api/v1/invoices/{invoice_id}/download`, validar autenticação + BOLA (`invoice.customer_id == current_user.user_id`) antes de gerar a URL com expiração curta (`ExpiresIn=300` — 5 minutos).
- **Headers de Download Seguro:** forçar `ResponseContentType="application/pdf"` e `ResponseContentDisposition=f'attachment; filename="invoice-{invoice_id}.pdf"'` na assinatura para mitigar _XSS via stored file_.

```python
from typing import Any
import aioboto3


class S3StorageAdapter:
    def __init__(
        self,
        bucket_name: str,
        region_name: str,
        endpoint_url: str | None = None,
    ) -> None:
        self._bucket = bucket_name
        self._region = region_name
        self._endpoint_url = endpoint_url
        self._session = aioboto3.Session()

    def _client_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"region_name": self._region}
        if self._endpoint_url:
            kwargs["endpoint_url"] = self._endpoint_url
        return kwargs

    async def upload_pdf(self, object_key: str, content: bytes) -> None:
        async with self._session.client("s3", **self._client_kwargs()) as s3:
            await s3.put_object(
                Bucket=self._bucket,
                Key=object_key,
                Body=content,
                ContentType="application/pdf",
                ServerSideEncryption="AES256",
            )

    async def generate_presigned_url(
        self, object_key: str, filename: str, expires_in: int = 300
    ) -> str:
        async with self._session.client("s3", **self._client_kwargs()) as s3:
            url: str = await s3.generate_presigned_url(
                ClientMethod="get_object",
                Params={
                    "Bucket": self._bucket,
                    "Key": object_key,
                    "ResponseContentType": "application/pdf",
                    "ResponseContentDisposition": f'attachment; filename="{filename}"',
                },
                ExpiresIn=expires_in,
            )
            return url
```

---

## 4. Hardening de Containers Docker

Todo `Dockerfile` de microsserviço deve seguir o padrão **multi-stage + non-root**:

```dockerfile
# Stage 1: Builder com uv
FROM ghcr.io/astral-sh/uv:0.6-python3.12-bookworm-slim AS builder

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY src ./src
RUN uv sync --frozen --no-dev

# Stage 2: Runtime mínimo e non-root
FROM python:3.12-slim-bookworm AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --shell /usr/sbin/nologin --no-create-home appuser

WORKDIR /app
COPY --from=builder --chown=appuser:appgroup /app/.venv /app/.venv
COPY --from=builder --chown=appuser:appgroup /app/src /app/src

USER appuser
EXPOSE 8000

CMD ["uvicorn", "orders.presentation.main:app", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]
```

- **Segurança no `compose.yml`:** adicionar `security_opt: ["no-new-privileges:true"]` e `cap_drop: ["ALL"]` nos containers da aplicação.
- **Gestão de Segredos:** nunca commitar `.env`, senhas de banco, credenciais AWS ou chaves privadas (incluindo a chave privada OIDC e `client_secret` do Authelia); nunca passar segredos via `ARG` ou `ENV` hardcoded no `Dockerfile`.
- **`.dockerignore` obrigatório:** excluir `.venv`, `.git`, `tests/`, `__pycache__`, `.pytest_cache`, `.mypy_cache` e `.env*`.

## 5. Referências Técnicas

- OWASP API Security Top 10 (2023).
- RFC 7519 (JSON Web Token), RFC 8725 (JWT Best Current Practices) & RFC 9068 (JWT Profile for OAuth 2.0 Access Tokens).
- Authelia OpenID Connect 1.0 Documentation & AWS S3 Security Best Practices.
- CIS Docker Benchmark (Non-root users, multi-stage builds, Linux capabilities).
