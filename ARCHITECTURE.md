# ARCHITECTURE.md

# Copacabana Arena — Architecture Documentation

## 1. Purpose

This document describes the architectural foundations of the Copacabana Arena ecosystem.

Its objective is to:
- document system structure
- define responsibilities between services
- standardize architectural decisions
- reduce coupling
- facilitate scalability
- support onboarding
- guide future evolution

This architecture prioritizes:
- simplicity
- incremental evolution
- independent deployments
- financial consistency
- operational clarity
- maintainability

---

# 2. Architectural Overview

The Copacabana Arena ecosystem is based on a distributed services architecture.

Each service is responsible for a specific domain and may evolve independently.

Current architecture characteristics:

- multiple repositories
- independent deployments
- isolated environments
- separated responsibilities
- HTTP REST communication
- modular evolution
- centralized documentation

---

# 3. High-Level Architecture

```text
                          ┌──────────────────────┐
                          │  Landing Page        │
                          └──────────┬───────────┘
                                     │
                                     ▼
                          ┌──────────────────────┐
                          │ Frontend Cliente     │
                          └──────────┬───────────┘
                                     │
                          HTTP REST APIs
                                     │
                                     ▼
                    ┌────────────────────────────────┐
                    │      Backend Principal         │
                    │--------------------------------│
                    │ - usuários                     │
                    │ - autenticação                 │
                    │ - reservas                     │
                    │ - quadras                      │
                    │ - créditos                     │
                    │ - regras de negócio            │
                    └──────────┬───────────┬─────────┘
                               │           │
                               │           │
                               ▼           ▼
                ┌──────────────────┐   ┌──────────────────┐
                │ Payment Service  │   │ AI Service       │
                │------------------│   │------------------│
                │ Pix              │   │ RAG              │
                │ Mercado Pago     │   │ OpenAI           │
                │ Webhooks         │   │ Embeddings       │
                │ Pagamentos       │   │ Atendimento IA   │
                └────────┬─────────┘   └──────────────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Mercado Pago     │
                └──────────────────┘
```

---

# 4. Architectural Principles

## 4.1 Separation of Responsibilities

Each service must have a clearly defined responsibility.

Responsibilities should not overlap unnecessarily.

Examples:

| Service | Responsibility |
|---|---|
| Backend Principal | Core business rules |
| Payment Service | Financial processing |
| AI Service | Intelligent assistance |
| Frontend Cliente | Client interaction |
| Frontend Admin | Operational management |

---

## 4.2 Independent Deployments

Each service must:
- be deployable independently
- have isolated environment variables
- support rollback independently
- minimize impact on other services

This approach reduces operational risk and increases flexibility.

---

## 4.3 Incremental Evolution

The architecture must evolve in small and controlled steps.

Large refactors should be avoided whenever possible.

Preferred approach:

```text
small change
↓
validation
↓
testing
↓
commit
↓
deploy
```

---

## 4.4 Financial Consistency

Financial integrity is considered a critical architectural requirement.

Rules:
- payment confirmation must never depend on frontend validation
- webhooks are authoritative sources
- financial operations must be traceable
- idempotency must be respected
- payment flows must tolerate retries and failures

---

## 4.5 Low Coupling

Services should communicate through stable contracts.

Internal implementation details must not leak between services.

The system should tolerate:
- temporary service unavailability
- retries
- partial failures
- future protocol evolution

---

# 5. Services

---

## 5.1 Backend Principal

Repository:
```text
copacabana-backend
```

### Responsibilities

- authentication
- authorization
- reservation management
- courts management
- credits management
- business rules
- users
- operational validation
- reservation lifecycle

### Stack

- Java 21
- Spring Boot
- Spring Security
- JWT
- MySQL
- Maven
- JPA/Hibernate

### Important Rules

- reservations start as PENDING
- business validation belongs to backend
- frontend is not trusted for critical operations
- all financial states must be validated server-side

---

## 5.2 Payment Service

Repository:
```text
copacabana-payment-service
```

### Responsibilities

- Pix generation
- Mercado Pago integration
- payment status synchronization
- webhook processing
- payment confirmation
- financial events

### Architectural Goals

- financial isolation
- payment traceability
- webhook idempotency
- secure integrations

### Important Rules

- frontend never confirms payments
- webhook is the source of truth
- retries must be tolerated
- duplicated events must not break consistency

---

## 5.3 AI Service

Repository:
```text
copacabana-ai-service
```

### Responsibilities

- intelligent assistance
- RAG workflows
- embeddings
- contextual retrieval
- customer support automation

### Stack

- NestJS
- OpenAI
- embeddings
- vector retrieval
- RAG architecture

### Principles

- avoid hallucinations
- prioritize retrieved context
- fallback gracefully
- maintain fast responses

---

## 5.4 Frontend Cliente

Repository:
```text
copacabana-frontend-cliente
```

### Responsibilities

- reservation flow
- payment interaction
- client dashboard
- reservation visualization
- user experience

### Architectural Priorities

- mobile-first
- feedback visibility
- low friction
- clear payment states
- intuitive flows

---

## 5.5 Frontend Admin

Repository:
```text
copacabana-frontend-admin
```

### Responsibilities

- operational management
- reservation monitoring
- financial visualization
- administrative workflows
- operational efficiency

### Priorities

- operational clarity
- fast filtering
- efficient navigation
- visibility of critical information

---

## 5.6 Landing Page

Repository:
```text
copacabana-landing-page
```

### Responsibilities

- public presentation
- marketing
- conversion
- institutional communication

---

# 6. Communication Between Services

Current communication strategy:

- HTTP REST APIs
- JSON payloads
- JWT authentication where necessary

Future evolution may include:
- asynchronous communication
- event-driven workflows
- RabbitMQ
- distributed events

The architecture intentionally evolves gradually to avoid premature complexity.

---

# 7. Deployment Strategy

Each service is deployed independently on Railway.

Benefits:
- isolated environments
- independent scaling
- isolated failures
- isolated rollbacks
- operational simplicity

Each repository contains:
- its own environment variables
- its own deployment pipeline
- its own lifecycle

---

# 8. Environment Isolation

Environment variables must remain isolated per service.

Examples:

```text
JWT_SECRET
MERCADO_PAGO_ACCESS_TOKEN
OPENAI_API_KEY
DATABASE_URL
PAYMENT_SERVICE_URL
AI_SERVICE_URL
```

Rules:
- never commit secrets
- never reuse production credentials locally
- isolate environments
- use different credentials per service when possible

---

# 9. Security Architecture

Security principles:

- backend validation first
- JWT authentication
- role-based authorization
- isolated secrets
- protected internal APIs
- secure webhook processing

The frontend must never be considered authoritative for:
- payments
- permissions
- reservation confirmation
- financial states

---

# 10. Scalability Strategy

The architecture is designed for progressive scalability.

Current focus:
- stability
- correctness
- operational simplicity

Future scalability options:
- API Gateway
- distributed cache
- asynchronous processing
- queue systems
- observability stack
- horizontal scaling

Scalability should only be introduced when justified by operational needs.

---

# 11. Architectural Decisions

Important architectural decisions are documented through ADRs.

Location:

```text
docs/adrs/
```

Examples:
- multi-repository strategy
- separated payment service
- RAG adoption
- Railway deployment strategy

---

# 12. Documentation Structure

Important documentation files:

| Document | Purpose |
|---|---|
| README.md | Ecosystem overview |
| PAYMENT-ARCHITECTURE.md | Financial flows |
| API-STANDARDS.md | API conventions |
| SECURITY-GUIDELINES.md | Security rules |
| BACKEND-GUIDELINES.md | Backend standards |
| FRONTEND-GUIDELINES.md | Frontend standards |
| CONTRIBUTING.md | Contribution workflow |

---

# 13. Evolution Philosophy

The Copacabana Arena ecosystem should evolve as a real software product.

Every architectural decision must consider:
- maintainability
- operational impact
- financial consistency
- user experience
- security
- future scalability
- developer experience

Complexity must only be introduced when justified by real needs.
