# DATABASE-STANDARDS.md

# Copacabana Arena — Database Standards

## 1. Purpose

This document defines database standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize database structure
- improve maintainability
- preserve data consistency
- improve scalability
- reduce operational risk
- improve query predictability
- guide long-term database evolution

These standards apply to:
- Backend Principal
- Payment Service
- future services using relational databases

---

# 2. Database Philosophy

The database layer is responsible for:
- persistence
- consistency
- relational integrity
- auditability
- transactional reliability

Core principles:
- consistency before convenience
- explicit relationships
- predictable schemas
- traceable operations
- maintainable structures
- incremental evolution

The database is considered a critical operational asset.

---

# 3. Current Database Strategy

Current architecture primarily uses:

```text
MySQL
```

The relational model is preferred due to:
- transactional consistency
- relational integrity
- operational predictability
- financial reliability

---

# 4. Naming Conventions

## 4.1 Tables

Table names should:
- use snake_case
- remain plural
- remain explicit

Correct examples:

```text
usuarios
reservas
creditos
pagamentos
```

Avoid:
- mixed casing
- abbreviations without meaning
- ambiguous naming

---

## 4.2 Columns

Column names should:
- use snake_case
- remain descriptive
- remain explicit

Correct examples:

```text
data_criacao
valor_total
hora_inicio
saldo_disponivel
```

Avoid:

```text
dt
vlr
x
```

---

## 4.3 Primary Keys

Primary keys should:
- use bigint
- remain numeric
- use auto-increment when appropriate

Standard:

```text
id BIGINT
```

---

# 5. Timestamp Standards

Important entities should include timestamps.

Recommended fields:

```text
data_criacao
data_atualizacao
```

Benefits:
- auditability
- debugging
- operational visibility

Financial operations should always remain traceable.

---

# 6. Relational Integrity

Relational integrity is mandatory.

Recommended:
- foreign keys
- explicit relationships
- referential integrity
- controlled cascading

Relationships should remain explicit and predictable.

---

# 7. Foreign Key Standards

Foreign keys should:
- remain explicit
- preserve consistency
- improve readability

Examples:

```text
usuario_id
reserva_id
quadra_id
```

Avoid ambiguous references.

---

# 8. Constraint Standards

Recommended constraints:
- NOT NULL
- UNIQUE
- FOREIGN KEY
- CHECK constraints when appropriate

Constraints improve:
- consistency
- validation
- operational safety

Business-critical rules should still be validated server-side.

---

# 9. Financial Data Standards

Financial data requires additional care.

Rules:
- use decimal types
- avoid floating-point precision issues
- preserve auditability
- preserve traceability

Recommended:

```text
DECIMAL(10,2)
```

Avoid:
- float
- double for monetary values

---

# 10. Status Standards

Status fields should:
- remain explicit
- use enums when appropriate
- preserve readability

Examples:

```text
PENDENTE
CONFIRMADA
CANCELADA
EXPIRADA
```

Avoid ambiguous numeric status representations when readability matters.

---

# 11. Indexing Standards

Indexes should support:
- critical queries
- filtering
- relational access
- operational performance

Recommended indexes:
- foreign keys
- frequently filtered columns
- frequently searched columns

Examples:
- email
- data
- status
- external_payment_id

Avoid unnecessary indexing.

---

# 12. Query Standards

Queries should prioritize:
- readability
- predictability
- performance
- maintainability

Avoid:
- unnecessary complexity
- hidden side effects
- unbounded queries

Pagination should be used when appropriate.

---

# 13. Transaction Standards

Critical operations should remain transactional.

Examples:
- payment confirmation
- reservation creation
- credit consumption
- financial synchronization

Transactions should preserve:
- consistency
- atomicity
- integrity

---

# 14. Soft Delete Strategy

Soft delete may be preferred for:
- auditability
- financial operations
- operational traceability

Possible strategy:

```text
ativo BOOLEAN
```

or

```text
data_remocao
```

Hard delete should be used carefully.

---

# 15. Migration Strategy

Schema evolution should remain controlled.

Recommended future strategy:

```text
Flyway
```

Benefits:
- versioned migrations
- reproducible environments
- deployment consistency

Database changes should never happen manually in production without traceability.

---

# 16. Auditability

Important operations should remain auditable.

Examples:
- payments
- credits
- reservation status changes
- cancellations

Auditability improves:
- debugging
- operational trust
- financial verification

---

# 17. Performance Philosophy

Current priorities:
- correctness
- maintainability
- predictable queries

Optimization should occur only when:
- bottlenecks are measurable
- operational impact exists
- profiling justifies changes

Avoid premature optimization.

---

# 18. Environment Isolation

Development, staging and production databases must remain isolated.

Rules:
- isolated credentials
- isolated data
- isolated backups
- isolated access control

Production data should never be used carelessly in development environments.

---

# 19. Backup Strategy

Databases should support:
- periodic backups
- recovery procedures
- operational resilience

Critical financial data requires:
- reliable backup procedures
- recovery validation
- operational traceability

---

# 20. Security Standards

Database security principles:
- least privilege access
- isolated credentials
- protected connections
- restricted administrative access

Sensitive information must remain protected.

---

# 21. Sensitive Data Handling

Sensitive data examples:
- passwords
- access tokens
- JWT secrets
- financial metadata

Rules:
- never store plain-text passwords
- avoid unnecessary sensitive storage
- isolate secrets outside the database when possible

Passwords must always be hashed.

---

# 22. Service Ownership

Each service should own its own persistence boundaries whenever possible.

Examples:
- Payment Service owns payment-related persistence
- Backend Principal owns reservation lifecycle

This reduces:
- coupling
- operational risk
- schema conflicts

---

# 23. Scalability Strategy

Current architecture prioritizes:
- relational consistency
- maintainability
- operational clarity

Future possibilities:
- read replicas
- partitioning
- caching
- event-driven synchronization

Complexity should only be introduced when operationally justified.

---

# 24. Observability

Important database metrics:
- slow queries
- connection usage
- transaction failures
- deadlocks
- storage growth

Observability improves:
- debugging
- optimization
- operational reliability

---

# 25. Testing Standards

Database-related testing should validate:
- transactional consistency
- relational integrity
- business-critical queries
- financial consistency

Critical flows include:
- reservations
- payments
- credits
- synchronization

---

# 26. Development Guidelines

Developers should:
- preserve schema clarity
- avoid unnecessary complexity
- document important changes
- preserve consistency

Schema changes should remain incremental.

---

# 27. Evolution Strategy

Database evolution should:
- remain controlled
- remain incremental
- preserve backward compatibility when possible

Avoid:
- giant schema rewrites
- uncontrolled migrations
- hidden database behavior

---

# 28. Core Database Principles

Primary principle:

```text
Data consistency is more important than convenience.
```

Secondary principles:

```text
Financial operations must remain traceable and auditable.
```

```text
Simple and explicit schemas scale better than overly complex schemas.
```
