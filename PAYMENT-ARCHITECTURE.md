# PAYMENT-ARCHITECTURE.md

# Copacabana Arena — Payment Architecture

## 1. Purpose

This document defines the financial architecture of the Copacabana Arena ecosystem.

Its purpose is to:
- document payment flows
- define financial responsibilities
- standardize payment processing
- document Pix integration
- define webhook behavior
- preserve financial consistency
- reduce operational risk

The payment architecture is considered a critical component of the ecosystem.

Financial correctness always has priority over convenience or speed.

---

# 2. Core Principles

The payment system follows these principles:

- backend validation first
- financial consistency
- idempotent processing
- traceable operations
- isolated payment responsibilities
- secure integrations
- tolerance to retries and failures
- asynchronous confirmation
- frontend is not authoritative

---

# 3. High-Level Payment Flow

Current payment flow:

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
↓
Webhook Notification
↓
Payment Service
↓
Backend Principal
↓
Reservation Confirmation
```

The architecture intentionally separates payment processing from the core business system.

This separation improves:
- security
- maintainability
- scalability
- financial isolation
- operational clarity

---

# 4. Payment Service Responsibilities

Repository:

```text
copacabana-payment-service
```

Main responsibilities:
- Pix generation
- Mercado Pago integration
- payment status validation
- webhook processing
- payment synchronization
- financial event handling
- payment tracking
- idempotency handling

The Payment Service is the only service responsible for direct communication with Mercado Pago.

---

# 5. Backend Principal Responsibilities

Repository:

```text
copacabana-backend
```

Main responsibilities:
- reservation lifecycle
- business validation
- financial rules
- reservation status
- credits
- user permissions
- operational consistency

The Backend Principal never trusts frontend payment confirmation.

All financial state transitions must be validated server-side.

---

# 6. Frontend Responsibilities

Repository:

```text
copacabana-frontend-cliente
```

Frontend responsibilities:
- display Pix information
- display QR Code
- display payment states
- display loading and errors
- poll payment status when necessary
- guide the user through the payment process

The frontend must never:
- confirm payments
- alter financial states
- bypass backend validation
- define reservation approval

---

# 7. Reservation Lifecycle

Current reservation lifecycle:

```text
PENDING
↓
AWAITING_PAYMENT
↓
CONFIRMED
↓
CANCELLED
```

Possible variations may include:
- EXPIRED
- REFUNDED
- PARTIALLY_PAID

The reservation lifecycle is controlled by backend business rules.

---

# 8. Payment Types

Current supported payment types:

| Type | Description |
|---|---|
| `ADIANTAMENTO` | Partial upfront payment |
| `INTEGRAL` | Full reservation payment |

Rules:
- partial payments may generate open balances
- full payments require complete settlement
- reservation confirmation depends on business validation

---

# 9. Pix Flow

## 9.1 Pix Creation

Flow:

```text
Reservation Created
↓
Frontend requests payment
↓
Backend requests Pix generation
↓
Payment Service creates Pix
↓
Mercado Pago returns payment data
↓
Payment Service returns QR Code
↓
Frontend displays Pix
```

Returned information may include:
- paymentId
- externalPaymentId
- qrCode
- qrCodeBase64
- amount
- status

---

## 9.2 Pix Status

Pix status examples:

| Status | Meaning |
|---|---|
| `PENDING` | Waiting for payment |
| `APPROVED` | Payment confirmed |
| `REJECTED` | Payment failed |
| `CANCELLED` | Payment cancelled |
| `EXPIRED` | Payment expired |

The authoritative payment status comes from the Payment Service and Mercado Pago.

---

# 10. Webhook Architecture

## 10.1 Purpose

Webhooks allow Mercado Pago to asynchronously notify the system about payment events.

The webhook is considered the source of truth for payment confirmation.

---

## 10.2 Webhook Flow

```text
Mercado Pago
↓
Webhook Endpoint
↓
Payment Validation
↓
Payment Status Update
↓
Synchronization with Backend Principal
↓
Reservation Update
```

---

## 10.3 Webhook Principles

Webhook processing must:
- be idempotent
- tolerate retries
- tolerate duplicated events
- tolerate delayed delivery
- preserve consistency

The system must never assume:
- events arrive once
- events arrive in order
- network communication is stable

---

# 11. Idempotency

Idempotency is mandatory for financial operations.

Examples:
- duplicated webhooks
- duplicated retries
- repeated status synchronization
- temporary network failures

Financial operations must produce consistent results even when repeated.

---

# 12. Financial Consistency

Financial consistency rules:

- payments cannot be confirmed by frontend
- reservation confirmation depends on backend validation
- webhook processing must be validated
- all operations must be traceable
- retries must not generate duplicated effects

Important principle:

```text
financial consistency > convenience
```

---

# 13. Credits Architecture

Reservation cancellations may generate credits.

Credit properties:
- original value
- available balance
- originating reservation
- creation timestamp

Credits may be partially consumed.

Credits are controlled exclusively by backend business rules.

---

# 14. Error Handling

The payment architecture must tolerate:
- Mercado Pago temporary failures
- network instability
- duplicated events
- delayed webhooks
- synchronization failures

Frontend users must receive:
- clear messages
- retry guidance
- visible payment state
- operational feedback

---

# 15. Security Principles

Core security rules:

- frontend is not trusted
- backend validation is mandatory
- internal APIs must be protected
- webhook validation must exist
- secrets must remain isolated
- logs must not expose sensitive information

Sensitive data includes:
- access tokens
- JWTs
- API keys
- Pix internal metadata

---

# 16. Logging Strategy

Critical events that must be logged:
- payment creation
- webhook reception
- status changes
- synchronization failures
- duplicated webhook detection
- financial inconsistencies

Logs must support:
- auditing
- debugging
- operational monitoring
- incident investigation

Sensitive information must never be logged.

---

# 17. Retry Strategy

Retries are expected in distributed systems.

The architecture must tolerate:
- repeated webhook delivery
- repeated API requests
- temporary downtime
- synchronization retries

Retries must never create duplicated financial effects.

---

# 18. Scalability Strategy

The current architecture prioritizes:
- simplicity
- operational clarity
- correctness

Future scalability possibilities:
- asynchronous messaging
- RabbitMQ
- event-driven architecture
- distributed queues
- payment event streaming
- financial audit pipelines

Complexity should only be introduced when operationally justified.

---

# 19. Future Improvements

Potential future improvements:

- automatic expiration handling
- payment timeout jobs
- asynchronous synchronization
- observability dashboards
- fraud detection
- reconciliation reports
- financial analytics
- automated alerts

---

# 20. Architectural Philosophy

The payment architecture must evolve conservatively.

Financial systems prioritize:
- correctness
- traceability
- predictability
- consistency
- security

New features must never compromise financial integrity.

Core principle:

```text
A payment system must be reliable before being sophisticated.
```
