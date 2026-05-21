# Copacabana Arena Ecosystem

Central documentation repository for the Copacabana Arena ecosystem.

This repository documents the architecture, standards, flows, guidelines and technical decisions that define the evolution of the platform.

> This repository does not contain production code.  
> Its purpose is to centralize technical knowledge, architectural decisions and development standards.
> It is also the main guidance source for AI agents and developers when creating, reviewing or updating code in the independent Copacabana Arena repositories.

Every `copacabana-*` service is an independent repository with its own lifecycle. Copies of those services may exist locally in this workspace only for integrated documentation, technical review and ecosystem alignment.

---

# 1. About the Project

Copacabana Arena is a software ecosystem designed to manage sports arena operations, including:

- reservations
- Pix payments
- financial workflows
- administrative operations
- customer experience
- intelligent assistance with AI

The platform was designed with modularity and incremental evolution in mind, allowing services to evolve independently while maintaining clear architectural boundaries.

---

# 2. Ecosystem Overview

The ecosystem is composed of multiple independent services.

Each service has:
- its own repository
- isolated deployment
- isolated environment variables
- clearly defined responsibilities
- independent lifecycle

The architecture prioritizes:
- operational simplicity
- low coupling
- scalability
- financial consistency
- maintainability
- progressive evolution

---

# 3. Services

| Service | Responsibility |
|---|---|
| `copacabana-backend` | Core business logic, authentication, reservations, credits and operational rules |
| `copacabana-payment-service` | Pix generation, Mercado Pago integration, payment processing and webhooks |
| `copacabana-ai-service` | AI assistant, RAG workflows, embeddings and contextual responses |
| `copacabana-frontend-cliente` | Client-facing reservation and payment experience |
| `copacabana-frontend-admin` | Administrative and operational management |
| `copacabana-landing-page` | Public presentation and conversion pages |
| `copacabana-ecosystem` | Central architecture and documentation repository |

---

# 4. High-Level Architecture

```text
Client
↓
Frontend Cliente
↓
Backend Principal
↓
Payment Service
↓
Mercado Pago

Backend Principal
↓
AI Service
↓
OpenAI / RAG
```

Current communication strategy:
- HTTP REST APIs
- JSON payloads
- JWT authentication where required

Future evolution may include:
- asynchronous messaging
- event-driven architecture
- RabbitMQ
- distributed workflows

The system intentionally evolves gradually to avoid premature complexity.

---

# 5. Technology Stack

## Backend

- Java 21
- Spring Boot
- Spring Security
- JWT
- Maven
- MySQL
- JPA / Hibernate

## Payment Service

- Spring Boot
- Mercado Pago
- Pix
- Webhooks
- REST APIs

## AI Service

- NestJS
- OpenAI
- RAG
- embeddings
- vector retrieval

## Frontends

- React
- Vite
- JavaScript / TypeScript
- Tailwind / CSS
- REST APIs

## Infrastructure

- Railway
- GitHub
- Independent deployments
- Environment isolation

---

# 6. Core Flows

## Reservations

The client selects:
- court
- date
- available schedule

Reservations are initially created with status:

```text
PENDING
```

Business validation is handled by the backend.

---

## Payments

Pix payments are generated through the Payment Service.

Reservation confirmation depends on successful payment validation.

Important rules:
- frontend never confirms payments
- webhook is authoritative
- retries must be tolerated
- financial operations must remain traceable

---

## Webhooks

Mercado Pago sends asynchronous notifications to the Payment Service.

The Payment Service:
1. validates the event
2. validates the payment
3. synchronizes the payment status with the Backend Principal

Webhook processing must be idempotent.

---

## Credits

Reservation cancellations may generate credits for future use according to backend business rules.

---

## AI Assistant

The AI Service uses RAG-based workflows to answer questions using internal documents and contextual retrieval.

Principles:
- avoid hallucinations
- prioritize retrieved context
- graceful fallback
- fast responses

---

# 7. Architectural Principles

The ecosystem follows these principles:

- simplicity before complexity
- incremental evolution
- independent deployments
- low coupling
- clear service boundaries
- financial consistency
- security-first mindset
- maintainable systems
- observable operations
- documentation-driven development

---

# 8. Deployment Strategy

Each service is deployed independently on Railway.

Benefits:
- isolated failures
- independent scaling
- independent rollback
- operational flexibility
- reduced deployment risk

Each repository owns:
- its environment variables
- its deployment lifecycle
- its operational configuration

---

# 9. Security Principles

Security is treated as a fundamental architectural concern.

Core principles:
- backend validation first
- JWT authentication
- role-based authorization
- isolated secrets
- protected internal APIs
- secure webhook handling

The frontend must never be considered authoritative for:
- payment validation
- financial state
- reservation confirmation
- permissions

---

# 10. Environment Isolation

Environment variables must remain isolated per service.

Examples:

```text
JWT_SECRET
DATABASE_URL
MERCADO_PAGO_ACCESS_TOKEN
OPENAI_API_KEY
PAYMENT_SERVICE_URL
AI_SERVICE_URL
```

Rules:
- never commit secrets
- isolate production credentials
- separate environments
- use least privilege whenever possible

---

# 11. Documentation Structure

| Document | Purpose |
|---|---|
| `ARCHITECTURE.md` | Ecosystem architecture |
| `PAYMENT-ARCHITECTURE.md` | Financial architecture and Pix flows |
| `API-STANDARDS.md` | API conventions and standards |
| `SECURITY-GUIDELINES.md` | Security policies and rules |
| `SECURITY-ROADMAP.md` | Future security hardening plan |
| `docs/security/current-security-posture.md` | Current security posture summary |
| `BACKEND-GUIDELINES.md` | Backend development standards |
| `FRONTEND-GUIDELINES.md` | Frontend development standards |
| `ENVIRONMENT-STANDARDS.md` | Environment variable conventions |
| `CONTRIBUTING.md` | Contribution workflow |
| `ROADMAP.md` | Product and technical roadmap |

---

# 12. Development Philosophy

The Copacabana Arena ecosystem should evolve as a real software product.

Every technical decision must consider:
- maintainability
- operational impact
- financial integrity
- developer experience
- user experience
- scalability
- security
- future evolution

Complexity should only be introduced when justified by real operational needs.

---

# 13. Incremental Development Strategy

The ecosystem evolves through small and validated iterations.

Preferred workflow:

```text
plan
↓
implement
↓
test
↓
validate
↓
commit
↓
deploy
```

Large and risky changes should be avoided whenever possible.

---

# 14. AI Agents

AI agents follow the rules defined in:

```text
AGENTS.md
.agents/
AGENT-GUARDRAILS.md
```

All agents must:
- analyze before editing
- preserve contracts
- avoid unnecessary refactors
- explain impacts
- suggest tests
- prioritize security and consistency

Before changing any independent service repository, agents must read the required documentation listed in `AGENT-GUARDRAILS.md` for the type of change being made.

---

# 15. Current Priorities

Current platform priorities include:

- Pix integration improvements
- frontend payment experience
- centralized documentation
- API standardization
- observability preparation
- progressive hardening of security
- operational improvements
- scalability preparation

---

# 16. Long-Term Vision

The ecosystem is designed to evolve progressively into a scalable and maintainable platform.

Future possibilities include:
- API Gateway
- asynchronous communication
- distributed events
- queue systems
- observability stack
- automated testing pipelines
- advanced analytics
- multi-tenant support

The architecture intentionally avoids premature complexity and prioritizes sustainable growth.
