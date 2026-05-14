# API-STANDARDS.md

# Copacabana Arena — API Standards

## 1. Purpose

This document defines the API standards used across the Copacabana Arena ecosystem.

Its purpose is to:
- standardize API design
- improve maintainability
- reduce integration inconsistencies
- improve developer experience
- preserve compatibility between services
- improve readability and predictability

These standards apply to:
- Backend Principal
- Payment Service
- AI Service
- future services

---

# 2. Architectural Principles

All APIs should follow these principles:

- consistency
- predictability
- simplicity
- explicit contracts
- backward compatibility
- clear error handling
- secure communication
- low coupling
- maintainable evolution

APIs are considered long-term contracts.

Breaking changes must be avoided whenever possible.

---

# 3. Communication Standards

## 3.1 Protocol

Current communication protocol:

```text
HTTP REST
```

---

## 3.2 Payload Format

All APIs must use:

```text
application/json
```

---

## 3.3 Character Encoding

UTF-8 must be used for all requests and responses.

---

# 4. Endpoint Naming Standards

## 4.1 Resource-Oriented Design

Endpoints should represent resources.

Correct examples:

```text
/auth/login
/reservas
/reservas/{id}
/usuarios/me
/pagamentos/{id}
```

Avoid:
- verbs in endpoint names
- ambiguous naming
- inconsistent pluralization

---

## 4.2 Naming Conventions

Use:
- lowercase
- kebab-case when necessary
- plural resources when appropriate

Examples:

```text
/reservas
/payment-status
/creditos
```

Avoid:

```text
/GetReservas
/listaUsuarios
/paymentStatus
```

---

# 5. HTTP Methods

## 5.1 GET

Used for:
- retrieval
- search
- listing

Examples:

```text
GET /reservas
GET /usuarios/me
```

GET requests must not mutate state.

---

## 5.2 POST

Used for:
- resource creation
- authentication
- complex actions

Examples:

```text
POST /auth/login
POST /reservas
POST /pagamentos/pix
```

---

## 5.3 PATCH

Used for:
- partial updates
- state transitions

Examples:

```text
PATCH /reservas/{id}/cancelar
PATCH /reservas/{id}/quitar
```

PATCH should be preferred over PUT for partial updates.

---

## 5.4 PUT

Used for:
- full resource replacement

Use only when appropriate.

---

## 5.5 DELETE

Used for:
- resource deletion

Deletion strategies should consider:
- soft delete
- auditability
- financial integrity

---

# 6. HTTP Status Codes

## 6.1 Success Responses

| Status | Meaning |
|---|---|
| `200 OK` | Successful request |
| `201 Created` | Resource created |
| `204 No Content` | Successful request without body |

---

## 6.2 Client Errors

| Status | Meaning |
|---|---|
| `400 Bad Request` | Validation error |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | Access denied |
| `404 Not Found` | Resource not found |
| `409 Conflict` | Business conflict |
| `422 Unprocessable Entity` | Semantic validation error |

---

## 6.3 Server Errors

| Status | Meaning |
|---|---|
| `500 Internal Server Error` | Unexpected server failure |
| `502 Bad Gateway` | External integration failure |
| `503 Service Unavailable` | Temporary service unavailability |

---

# 7. Response Standards

## 7.1 Success Response

Standard success response:

```json
{
  "data": {}
}
```

Alternative lightweight responses are acceptable when simplicity improves readability.

---

## 7.2 Error Response

Standard error structure:

```json
{
  "erro": "Mensagem amigável"
}
```

Optional extended structure:

```json
{
  "erro": "Validation failed",
  "timestamp": "2026-05-13T10:00:00",
  "path": "/reservas",
  "status": 400
}
```

---

# 8. DTO Standards

DTOs are mandatory for:
- requests
- responses
- external contracts

Entities must not be exposed directly through APIs.

Benefits:
- contract stability
- decoupling
- controlled exposure
- safer evolution

---

# 9. Validation Standards

## 9.1 Backend Validation

Backend validation is mandatory.

Frontend validation exists only to improve UX.

The backend is the authoritative validation layer.

---

## 9.2 Validation Examples

Examples:
- required fields
- date validation
- financial validation
- reservation conflicts
- authorization rules

---

# 10. Authentication Standards

## 10.1 Authentication Strategy

Current authentication method:

```text
JWT Bearer Token
```

---

## 10.2 Authorization Header

Standard format:

```text
Authorization: Bearer <token>
```

---

## 10.3 Protected Routes

Protected endpoints must validate:
- JWT signature
- token expiration
- user permissions
- roles

---

# 11. Authorization Standards

Current roles:

| Role | Responsibility |
|---|---|
| `ADMIN` | Full administrative access |
| `OPERADOR` | Operational management |
| `CLIENTE` | Client-facing operations |

Authorization must always be enforced server-side.

---

# 12. Pagination Standards

Endpoints returning collections should support pagination when necessary.

Recommended query parameters:

```text
?page=0
&size=10
&sort=dataCriacao,desc
```

---

# 13. Filtering Standards

Filtering should use query parameters.

Examples:

```text
/reservas?status=CONFIRMADA
/reservas?data=2026-05-13
```

Filtering must remain predictable and explicit.

---

# 14. Date and Time Standards

Preferred standards:
- ISO-8601
- UTC where applicable

Examples:

```text
2026-05-13
2026-05-13T15:30:00
```

Timezone handling must be explicit and predictable.

---

# 15. Financial API Standards

Financial endpoints require additional care.

Rules:
- frontend is not authoritative
- idempotency must exist
- webhook validation is mandatory
- operations must be traceable
- retries must be tolerated

Payment confirmation must never rely exclusively on frontend state.

---

# 16. AI API Standards

AI endpoints should:
- validate input length
- sanitize content when necessary
- preserve response consistency
- avoid excessive latency
- use graceful fallback strategies

Example:

```text
POST /assistente/chat
```

---

# 17. Logging Standards

Important API events that should be logged:
- authentication attempts
- payment events
- webhook processing
- authorization failures
- integration failures

Sensitive data must never be logged.

Examples:
- passwords
- JWT tokens
- API keys
- access tokens

---

# 18. Versioning Strategy

Current APIs may operate without explicit versioning during early evolution.

Future recommendation:

```text
/api/v1
/api/v2
```

Versioning becomes mandatory when:
- breaking changes appear
- multiple consumers exist
- long-term compatibility becomes critical

---

# 19. Backward Compatibility

Breaking changes should be avoided.

Preferred strategies:
- additive changes
- optional fields
- deprecation periods
- migration strategies

APIs are contracts and should evolve conservatively.

---

# 20. Error Philosophy

Error responses should:
- be predictable
- be readable
- help debugging
- avoid exposing internals
- remain consistent

Frontend users should receive:
- actionable messages
- clear validation feedback
- understandable errors

---

# 21. Timeout and Retry Strategy

Distributed systems may fail temporarily.

APIs should tolerate:
- retries
- network instability
- delayed responses
- temporary outages

Critical integrations should:
- implement retries
- support idempotency
- preserve consistency

---

# 22. Security Principles

Core security principles:
- never trust frontend state
- validate everything server-side
- isolate secrets
- protect internal endpoints
- validate webhook origins
- minimize exposed data

Security must be considered part of API design.

---

# 23. Documentation Standards

All critical APIs should be documented.

Documentation should include:
- endpoint purpose
- request examples
- response examples
- validation rules
- authentication requirements
- business rules

Recommended locations:

```text
docs/contracts/
docs/flows/
```

---

# 24. API Evolution Philosophy

APIs should evolve gradually.

Goals:
- stability
- maintainability
- operational predictability
- developer experience

Complexity should only be introduced when justified by real operational requirements.

Core principle:

```text
Simple and predictable APIs scale better than overly complex APIs.
```
