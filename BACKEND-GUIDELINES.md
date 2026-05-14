# BACKEND-GUIDELINES.md

# Copacabana Arena — Backend Guidelines

## 1. Purpose

This document defines backend development standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize backend architecture
- improve maintainability
- reduce coupling
- preserve consistency
- improve scalability
- improve readability
- guide long-term evolution

These guidelines apply to:
- Backend Principal
- Payment Service
- future backend services

---

# 2. Backend Philosophy

Backend services are responsible for:
- business rules
- validation
- financial consistency
- authorization
- operational integrity

Core principles:
- backend validation first
- explicit business rules
- clear separation of responsibilities
- maintainable architecture
- predictable behavior
- low coupling
- incremental evolution

The frontend must never be considered authoritative for critical operations.

---

# 3. Preferred Architecture

Current architectural pattern:

```text
controller
↓
service
↓
repository
↓
database
```

Responsibilities must remain separated.

---

# 4. Layer Responsibilities

## 4.1 Controllers

Controllers are responsible for:
- receiving requests
- validating DTOs
- delegating to services
- returning responses
- handling HTTP concerns

Controllers should remain thin.

Controllers must not:
- contain business rules
- access repositories directly
- contain financial logic
- contain complex processing

---

## 4.2 Services

Services are responsible for:
- business rules
- orchestration
- validations
- financial consistency
- transactional logic

Services are the core of backend behavior.

---

## 4.3 Repositories

Repositories are responsible for:
- persistence
- database interaction
- queries
- entity retrieval

Repositories should not contain business logic.

---

# 5. DTO Standards

DTOs are mandatory for:
- request bodies
- responses
- external contracts

Benefits:
- decoupling
- safer evolution
- explicit contracts
- controlled exposure

Entities must not be exposed directly through APIs.

---

# 6. Entity Standards

Entities should represent domain concepts clearly.

Principles:
- explicit naming
- minimal coupling
- domain clarity
- persistence responsibility only

Entities should avoid:
- HTTP concerns
- controller concerns
- frontend concerns

---

# 7. Naming Conventions

## 7.1 Classes

Use:
- PascalCase
- explicit names

Examples:

```text
ReservaService
UsuarioController
PagamentoRepository
```

---

## 7.2 Variables

Use:
- camelCase
- descriptive names

Avoid:
- abbreviations without meaning
- ambiguous naming

---

## 7.3 Methods

Method names should:
- describe behavior
- remain explicit
- avoid ambiguity

Examples:

```text
criarReserva()
cancelarReserva()
processarPagamento()
```

---

# 8. Validation Standards

Backend validation is mandatory.

Validation examples:
- required fields
- reservation conflicts
- date validation
- financial validation
- authorization
- ownership checks

The backend is always the source of truth.

---

# 9. Exception Handling

## 9.1 Custom Exceptions

Prefer custom exceptions for:
- business rules
- validation
- authorization
- financial operations

Examples:

```text
ReservaConflitanteException
PagamentoInvalidoException
UsuarioNaoEncontradoException
```

---

## 9.2 Exception Responses

Responses should:
- remain predictable
- avoid exposing internals
- provide readable messages

Avoid:
- stack traces in APIs
- infrastructure details
- SQL exposure

---

# 10. Transaction Standards

Critical operations should be transactional.

Examples:
- reservation confirmation
- credit usage
- payment synchronization
- financial updates

Transactions must preserve consistency.

---

# 11. Financial Consistency

Financial operations require additional care.

Rules:
- frontend is not authoritative
- payment confirmation must be validated server-side
- retries must be tolerated
- idempotency must exist
- operations must remain traceable

Consistency is more important than convenience.

---

# 12. Authentication and Authorization

## 12.1 Authentication

Current standard:

```text
JWT Bearer Token
```

Authentication validation must include:
- signature validation
- expiration validation
- permission validation

---

## 12.2 Authorization

Authorization must:
- remain server-side
- validate roles
- validate ownership
- protect administrative endpoints

---

# 13. Logging Standards

Important backend events that should be logged:
- authentication attempts
- payment events
- reservation lifecycle changes
- webhook processing
- integration failures

Sensitive information must never be logged.

Forbidden examples:
- passwords
- JWT tokens
- API keys
- access tokens

---

# 14. API Integration Standards

External integrations should:
- isolate providers
- tolerate retries
- tolerate temporary failures
- preserve consistency

Examples:
- Mercado Pago
- OpenAI
- future providers

Integration code should remain isolated from business rules whenever possible.

---

# 15. Configuration Standards

Configurations must:
- use environment variables
- remain isolated per environment
- avoid hardcoded secrets

Examples:

```text
JWT_SECRET
DATABASE_URL
OPENAI_API_KEY
MERCADO_PAGO_ACCESS_TOKEN
```

Secrets must never be committed.

---

# 16. Database Standards

Backend services should:
- preserve relational integrity
- use explicit relationships
- use indexes where appropriate
- preserve auditability

Recommended:
- timestamps
- foreign keys
- explicit constraints

---

# 17. Service Communication Standards

Current communication strategy:
- HTTP REST
- JSON payloads

Future evolution may include:
- asynchronous messaging
- RabbitMQ
- distributed events

Communication contracts should remain explicit and stable.

---

# 18. Idempotency

Critical operations should tolerate repeated execution.

Examples:
- webhook processing
- payment synchronization
- retries
- external callbacks

Repeated execution must not create inconsistent states.

---

# 19. Retry Strategy

Distributed systems may fail temporarily.

Backend services should tolerate:
- temporary downtime
- delayed responses
- network instability
- repeated requests

Retries must preserve consistency.

---

# 20. Security Standards

Backend services must:
- validate everything server-side
- isolate secrets
- protect internal APIs
- avoid exposing internals
- minimize attack surface

Security is part of architecture.

---

# 21. Scalability Philosophy

Current focus:
- correctness
- simplicity
- maintainability
- operational clarity

Scalability should evolve gradually.

Avoid:
- premature micro-optimizations
- unnecessary abstractions
- unjustified complexity

---

# 22. Code Quality Standards

Backend code should prioritize:
- readability
- maintainability
- explicit behavior
- predictable flow

Prefer:
- smaller methods
- explicit names
- separated responsibilities
- incremental improvements

Avoid:
- giant services
- hidden side effects
- duplicated logic
- excessive abstractions

---

# 23. Testing Philosophy

Critical flows should be testable.

Important flows:
- reservations
- authentication
- financial operations
- payment synchronization
- credits

Testing priorities:
- business rules
- consistency
- integration behavior

---

# 24. Evolution Strategy

Backend evolution should happen incrementally.

Preferred workflow:

```text
small change
↓
test
↓
validation
↓
commit
↓
deploy
```

Large refactors should be avoided unless operationally justified.

---

# 25. Backend Development Principles

Core principles:

```text
Business rules belong to the backend.
```

```text
Consistency is more important than convenience.
```

```text
Simple and maintainable systems scale better than overengineered systems.
```
