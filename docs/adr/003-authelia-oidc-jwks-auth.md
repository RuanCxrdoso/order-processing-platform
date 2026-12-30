# ADR 003: Autenticação OIDC 1.0 / JWT RS256 via Authelia (JWKS), Separação AuthN/AuthZ e HTTPS Local

- **Status:** Aceito
- **Data:** 2026-12-29
- **Decisores:** Engenharia de Backend / Segurança
- **Referências:** `GEMINI.md`, `docs/contracts.md`, OWASP API Security Top 10 (2023), RFC 7519 (JWT), RFC 8725 (JWT Best Current Practices), RFC 9068 (JWT Profile for OAuth 2.0 Access Tokens), OAuth 2.1 Draft.

---

## Contexto

A **Order Processing Platform** expõe APIs multiusuário em 3 microsserviços independentes (`orders`, `payments`, `invoices`) atrás do Traefik v3. Precisamos de uma arquitetura de autenticação e autorização que:

1. Demonstre padrões modernos de segurança de APIs (OWASP API Top 10:2023) com criptografia assimétrica (`RS256`) e descoberta de chaves públicas via **JWKS**, sem compartilhar chaves privadas ou segredos simétricos (`HS256`) entre microsserviços.
2. Funcione de forma 100% reprodutível e declarativa no `compose.yml` de desenvolvimento e CI, sem consumir recursos excessivos em máquinas locais.
3. Desacople a validação de identidade (**AuthN**) das regras de autorização por recurso e função (**AuthZ** — BOLA e BFLA) em cada Bounded Context.

---

## Decisão

Adotamos o **Authelia** como Identity Provider (IdP) **OIDC 1.0** em container único, emitindo _Access Tokens_ JWT `RS256` (RFC 9068) validados localmente pelos microsserviços via endpoint `/jwks.json` na `internal_net`, com TLS encerrado na borda pelo Traefik v3 (`mkcert` em dev).

### 1. Authelia como Identity Provider OIDC 1.0 (`RS256` + JWKS)

- **Leveza e Infraestrutura como Código:** o Authelia roda em um único binário Go (~30–64 MB de RAM em execução) configurado integralmente por arquivos YAML versionados em `infra/authelia/` (`configuration.yml` e `users_database.yml` com hashes Argon2; segredos e chave privada OIDC injetados via variáveis/volumes fora do Git).
- **Emissão de Access Tokens (RFC 9068):** configurado com `access_token_signed_response_alg: RS256` e TTL curto (ex: `900s` / 15 minutos), emitindo obrigatoriamente as claims `sub` (UUID do cliente), `iss` (`https://auth.order-platform.local`), `aud` (`order-platform-api`), `exp` e `groups` (`["customers"]`, `["admin"]`).
- **Exposição segmentada por rede:**
  - Na `edge_net` via Traefik: `https://auth.order-platform.local` para login, descoberta OIDC (`.well-known/openid-configuration`) e endpoints de token.
  - Na `internal_net`: `http://authelia:9091/jwks.json` acessado diretamente pelos microsserviços sem atravessar a rede externa nem o API Gateway.

### 2. Separação Estrita entre AuthN (Validação Local JWKS) e AuthZ (BOLA/BFLA)

- **AuthN — Validação Local Assíncrona (`presentation/` + `infrastructure/`):**
  - Nenhum microsserviço armazena a chave privada de assinatura. Cada serviço instancia um único `jwt.PyJWKClient(uri="http://authelia:9091/jwks.json", cache_keys=True, lifespan=3600)` no `lifespan` do FastAPI.
  - **Biblioteca obrigatória:** `PyJWT[crypto]` (baseado em `cryptography`). É proibido usar `python-jose` (sem manutenção ativa e com vulnerabilidades conhecidas).
  - **Proteção do Event Loop:** como `PyJWKClient.get_signing_key_from_jwt` realiza I/O síncrono (`urllib`) em _cache miss_ ou rotação de `kid`, a chamada é executada obrigatoriamente via `await asyncio.to_thread(...)`.
  - **Hardening de validação (RFC 8725):** fixar `algorithms=["RS256"]` (previne _algorithm confusion_ `RS256 -> HS256` e `alg: none`), exigir `options={"require": ["exp", "sub", "iss", "aud"]}`, aceitar o token exclusivamente no header `Authorization: Bearer <token>` (proibido via _query string_) e nunca registrar tokens em logs. Falhas de AuthN retornam `401 Unauthorized` (`application/problem+json` + `WWW-Authenticate: Bearer`).
- **AuthZ — Regras de Domínio/Aplicação (`application/`):**
  - O token validado é convertido em um objeto imutável `AuthenticatedUser(user_id: UUID, groups: frozenset[str])` passado aos Use Cases.
  - **Prevenção de BOLA (OWASP API1:2023):** todos os endpoints de consulta/download por ID (`orders`, `payments`, `invoices`) validam na camada `application/` se `resource.customer_id == current_user.user_id` (exceto se `"admin" in current_user.groups`). Conforme `docs/contracts.md`, falhas de propriedade em lookup por ID retornam **`404 Not Found`** para impedir enumeração de UUIDs.
  - **Prevenção de BFLA (OWASP API5:2023):** operações restritas a grupos/papéis administrativos validam `current_user.groups` explicitamente e retornam **`403 Forbidden`** em caso de acesso negado.

### 3. HTTPS na Borda (Traefik v3 + `mkcert`) e Fluxos OAuth 2.1

- **TLS obrigatório mesmo em desenvolvimento:** o Traefik v3 encerra TLS na porta `443` com certificados locais gerados via `mkcert` (`*.order-platform.local`, carregados em `infra/traefik/dynamic/tls.yml`) e redireciona `:80 -> :443`.
- **Conformidade OIDC / OAuth 2.1:** o Authelia e os clientes OIDC modernos exigem HTTPS para cookies `Secure`, sessões de consentimento e _redirect URIs_ válidas sem desabilitar verificações de segurança.
- **Fluxos permitidos:**
  - **Authorization Code + PKCE:** para usuários humanos, Swagger UI e Postman.
  - **Client Credentials:** para chamadas serviço-a-serviço e suítes de testes automatizados.
  - **Proibido:** _Resource Owner Password Grant_ (depreciado no OAuth 2.1).

---

## Alternativas Consideradas

### 1. Keycloak ou Authentik como Identity Provider

- **Prós:** ecossistema enterprise completo (UI administrativa rica, federação SAML/LDAP, políticas avançadas de fluxo).
- **Motivo da rejeição:** consumo excessivo de recursos para o escopo da plataforma (Keycloak em JVM + banco dedicado ou Authentik com múltiplos containers Python/Redis frequentemente ultrapassam 500 MB–1,5 GB de RAM) e maior complexidade de provisionamento declarativo em CI/dev comparado ao YAML simples do Authelia (~30–64 MB de RAM).

### 2. Script CLI Estático Gerando JWTs com Par de Chaves Local

- **Prós:** zero containers adicionais de identidade; configuração trivial.
- **Motivo da rejeição:** não exercita um Identity Provider OIDC 1.0 real, elimina os fluxos OAuth 2.1 (_Auth Code + PKCE_ e _Client Credentials_), não testa busca/cache/rotação de chaves via `/jwks.json` e distancia o projeto de arquiteturas de produção reais.

### 3. Validação Centralizada por Introspecção ou `ForwardAuth` em Toda Requisição da API

- **Prós:** revogação imediata de sessões no gateway sem validação JWT nos serviços.
- **Motivo da rejeição:** adiciona uma chamada de rede síncrona ao IdP no caminho crítico de cada requisição da API (acoplamento de disponibilidade e latência) e não elimina a necessidade de os microsserviços lerem `sub` e `groups` para aplicar BOLA/BFLA. O middleware `authelia-forward-auth` no Traefik fica restrito (opcionalmente) a UIs administrativas como Grafana e Dashboard do Traefik.

---

## Consequências e Trade-offs

### Positivas

- **Baixo footprint e reprodutibilidade:** o IdP sobe em segundos no `docker compose`, consome ~30–64 MB de RAM e tem configuração 100% declarativa e auditável em Git.
- **Segurança _defense-in-depth_:** assinatura assimétrica `RS256` garante que o comprometimento de um microsserviço não expõe a chave privada de emissão de tokens; a validação local em memória (cache JWKS) mantém latência sub-milissegundo e suporta rotação de chaves (`kid`).
- **Autorização testável sem IdP:** como `application/` recebe `AuthenticatedUser`, testes unitários de BOLA (`404`) e BFLA (`403`) executam sem subir Authelia nem gerar JWTs reais.
- **Paridade com produção:** HTTPS local via `mkcert` + Traefik v3 permite exercitar _Authorization Code + PKCE_ e _Client Credentials_ sob as mesmas restrições de segurança de produção.

### Negativas / Trade-offs

- **Janela de revogação de JWTs _stateless_:** um _Access Token_ válido permanece aceito pelos microsserviços até expirar (`exp`). Mitigado mantendo TTL curto (15 minutos).
- **Setup inicial de certificados locais:** desenvolvedores precisam instalar a CA local do `mkcert` e mapear `api.order-platform.local` e `auth.order-platform.local` em `/etc/hosts` (automatizável via `Makefile`).
- **Duplicação controlada do middleware JWT:** cada microsserviço mantém seu próprio módulo de validação JWKS em `infrastructure/`/`presentation/` (alinhado ao isolamento da ADR 001), exigindo consistência rigorosa das regras de validação (`RS256`, `iss`, `aud`, `exp`, `sub`) verificada pelo `security-auditor` e pelos testes automatizados.
