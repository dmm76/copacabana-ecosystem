# ERROR-STANDARDS.md

# Copacabana Arena — Error Standards

## 1. Purpose

This document defines error handling standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize error responses
- improve operational predictability
- improve frontend integration
- improve debugging
- reduce ambiguity
- preserve security
- improve user experience

These standards apply to:
- Backend Principal
- Payment Service
- AI Service
- future backend services

---

# 2. Error Handling Philosophy

Errors are part of system behavior and must be treated as first-class operational events.

Core principles:
- predictability
- consistency
- readability
- operational clarity
- secure exposure
- traceability

Error handling should:
- help debugging
- improve observability
- guide frontend behavior
- avoid exposing internals

---

# 3. Standard Error Response

## 3.1 Minimal Structure

Standard error format:

```json
{
  "erro": "Mensagem amigável"
}
```

This structure prioritizes:
- simplicity
- frontend readability
- operational clarity

---

## 3.2 Extended Structure

Extended structure for richer operational visibility:

```json
{
  "erro": "Reservation conflict",
  "status": 409,
  "timestamp": "2026-05-13T10:00:00",
  "path": "/reservas",
  "details": []
}
```

Fields should remain:
- explicit
- predictable
- consistent

---

# 4. HTTP Status Standards

## 4.1 Success Responses

| Status | Meaning |
|---|---|
| `200 OK` | Successful request |
| `201 Created` | Resource created |
| `204 No Content` | Successful request without response body |

---

## 4.2 Client Errors

| Status | Meaning |
|---|---|
| `400 Bad Request` | Validation or malformed request |
| `401 Unauthorized` | Authentication required |
| `403 Forbidden` | Access denied |
| `404 Not Found` | Resource not found |
| `409 Conflict` | Business conflict |
| `422 Unprocessable Entity` | Semantic validation failure |

---

## 4.3 Server Errors

| Status | Meaning |
|---|---|
| `500 Internal Server Error` | Unexpected backend failure |
| `502 Bad Gateway` | External provider failure |
| `503 Service Unavailable` | Temporary unavailability |

---

# 5. Validation Errors

Validation errors should:
- remain readable
- explain what failed
- guide frontend correction

Example:

```json
{
  "erro": "Horário já reservado"
}
```

Avoid:
- technical jargon
- stack traces
- framework-specific messages

---

# 6. Authentication Errors

Authentication failures should remain predictable.

Examples:
- invalid token
- expired token
- missing token

Example response:

```json
{
  "erro": "Token inválido"
}
```

Avoid exposing:
- internal validation details
- JWT internals
- security implementation details

---

# 7. Authorization Errors

Authorization errors occur when:
- the user lacks permissions
- access is restricted
- ownership validation fails

Example:

```json
{
  "erro": "Acesso negado"
}
```

Authorization failures must always be enforced server-side.

---

# 8. Business Rule Errors

Business rule violations should remain explicit.

Examples:
- reservation conflicts
- invalid cancellation
- insufficient credit
- invalid payment state

Example:

```json
{
  "erro": "A reserva só pode ser cancelada com 3 horas de antecedência"
}
```

Business messages should prioritize operational clarity.

---

# 9. Financial Errors

Financial operations require special care.

Financial errors should:
- preserve consistency
- avoid ambiguity
- remain traceable

Examples:
- duplicated payment
- invalid Pix
- expired payment
- webhook inconsistency

Sensitive financial details should never leak publicly.

---

# 10. External Integration Errors

External provider failures may include:
- Mercado Pago failures
- OpenAI failures
- temporary network issues

Frontend users should receive:
- controlled feedback
- retry guidance when applicable
- operational clarity

Avoid exposing:
- provider stack traces
- raw provider payloads
- infrastructure internals

---

# 11. AI Service Errors

AI-related failures may include:
- timeout
- retrieval failure
- OpenAI unavailability
- context generation failure

Example:

```json
{
  "erro": "Assistente temporariamente indisponível"
}
```

The AI service should fail gracefully.

---

# 12. Frontend Error Handling Expectations

Frontend applications should:
- display readable messages
- preserve operational clarity
- avoid silent failures
- show loading and retry states

Frontend applications must not:
- expose raw backend errors
- expose stack traces
- expose provider internals

---

# 13. Exception Handling Standards

## 13.1 Custom Exceptions

Custom exceptions are preferred for:
- business rules
- financial flows
- authorization
- operational validation

Examples:

```text
ReservaConflitanteException
PagamentoInvalidoException
CreditoInsuficienteException
```

---

## 13.2 Generic Exceptions

Generic exceptions should:
- be logged internally
- produce controlled responses
- avoid leaking infrastructure details

Unexpected failures should return controlled `500` responses.

---

# 14. Logging Standards

Errors should remain traceable internally.

Important error events:
- payment failures
- webhook inconsistencies
- authorization failures
- integration failures
- transaction failures

Sensitive information must never appear in logs.

Forbidden examples:
- passwords
- API keys
- JWT tokens
- access tokens

---

# 15. Stack Trace Exposure

Stack traces must never be exposed publicly.

Stack traces may:
- reveal infrastructure
- expose frameworks
- expose vulnerabilities
- leak implementation details

Stack traces belong only in internal logs.

---

# 16. Retry Strategy

Some failures are temporary and should tolerate retries.

Examples:
- webhook delivery
- provider timeouts
- temporary network failures

Retries should:
- preserve idempotency
- preserve consistency
- avoid duplicated side effects

---

# 17. Idempotency Errors

Financial and distributed operations must tolerate repeated execution.

Examples:
- duplicated webhook
- repeated payment callback
- frontend retries

Repeated requests should not create inconsistent states.

---

# 18. Timeout Standards

Timeouts should:
- remain controlled
- avoid indefinite waiting
- provide graceful fallback

Frontend users should receive:
- operational feedback
- retry guidance
- clear loading states

---

# 19. Monitoring and Observability

Important error metrics:
- authentication failures
- payment failures
- webhook retries
- API failures
- AI failures
- database failures

Observability improves:
- debugging
- operational response
- incident detection

---

# 20. Error Categorization

Errors may be categorized as:

| Category | Description |
|---|---|
| Validation | Input or request problems |
| Authorization | Access restriction |
| Financial | Payment and financial consistency |
| Integration | External provider failures |
| Operational | Unexpected system failures |

Categorization improves observability and debugging.

---

# 21. Database Error Handling

Database errors should:
- remain controlled
- avoid leaking SQL details
- preserve consistency

Avoid exposing:
- raw SQL
- schema internals
- connection details

Database failures should produce controlled server errors.

---

# 22. Security Principles

Error handling must preserve security.

Rules:
- never expose secrets
- never expose internal architecture
- never expose provider credentials
- never expose sensitive metadata

Security is more important than verbose debugging output.

---

# 23. API Consistency

All APIs should:
- use consistent error formats
- use predictable status codes
- remain operationally readable

Consistency improves:
- frontend integration
- debugging
- developer experience

---

# 24. Evolution Strategy

Error handling standards should evolve incrementally.

Goals:
- maintainability
- operational predictability
- observability
- security

Avoid:
- inconsistent error structures
- uncontrolled exception exposure
- ambiguous operational behavior

---

# 25. Core Error Principles

Primary principle:

```text
Errors should help operations without exposing internals.
```

Secondary principles:

```text
Readable and predictable errors improve system maintainability.
```

```text
Security is more important than verbose debugging responses.
```
