# LOGGING-STANDARDS.md

# Copacabana Arena — Logging Standards

## 1. Purpose

This document defines logging standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize logging behavior
- improve observability
- improve debugging
- support operational monitoring
- preserve traceability
- reduce incident investigation time
- improve maintainability

These standards apply to:
- Backend Principal
- Payment Service
- AI Service
- frontend applications when applicable
- future services

---

# 2. Logging Philosophy

Logs are considered operational assets.

Core principles:
- clarity
- traceability
- consistency
- security
- observability
- operational usefulness

Logs should:
- help debugging
- support incident investigation
- improve monitoring
- explain operational behavior
- preserve financial traceability

Logging should avoid:
- unnecessary noise
- sensitive information exposure
- ambiguous events

---

# 3. Log Categories

Recommended log categories:

| Category | Purpose |
|---|---|
| INFO | Normal operational events |
| WARN | Unexpected but recoverable situations |
| ERROR | Failures requiring attention |
| DEBUG | Detailed development information |
| TRACE | Deep internal execution tracing |

Production environments should minimize excessive DEBUG and TRACE logging.

---

# 4. Structured Logging

Structured logs are preferred whenever possible.

Recommended fields:
- timestamp
- service
- operation
- status
- correlationId
- requestId

Example:

```json
{
  "timestamp": "2026-05-13T10:00:00",
  "service": "payment-service",
  "operation": "create_pix",
  "status": "SUCCESS"
}
```

Structured logging improves:
- filtering
- observability
- monitoring
- debugging

---

# 5. Important Operational Events

Important events that should be logged:
- authentication attempts
- reservation creation
- reservation cancellation
- payment creation
- webhook reception
- payment approval
- integration failures
- authorization failures

Critical business operations should remain traceable.

---

# 6. Financial Logging Standards

Financial operations require special logging care.

Critical financial events:
- Pix generation
- payment approval
- payment rejection
- webhook retries
- synchronization failures
- credit usage
- reservation confirmation

Financial logs improve:
- auditing
- debugging
- operational reliability

---

# 7. Sensitive Data Rules

Sensitive information must never be logged.

Forbidden examples:
- passwords
- JWT tokens
- access tokens
- API keys
- OpenAI secrets
- Mercado Pago credentials
- internal Pix metadata

Security is more important than verbose logging.

---

# 8. Authentication Logging

Authentication-related events should be logged carefully.

Recommended:
- login success
- login failure
- token expiration
- authorization denial

Avoid:
- password exposure
- token exposure
- raw authentication payloads

---

# 9. Authorization Logging

Authorization failures should remain traceable.

Examples:
- forbidden access
- role validation failure
- unauthorized operations

These events improve:
- operational visibility
- security monitoring
- incident detection

---

# 10. Webhook Logging

Webhook processing should remain highly observable.

Recommended webhook logs:
- webhook reception
- duplicated webhook detection
- payment synchronization
- invalid payloads
- retry processing

Webhook systems must remain traceable for financial consistency.

---

# 11. Integration Logging

External integrations should log:
- request attempts
- failures
- retries
- timeout events
- provider errors

Examples:
- Mercado Pago
- OpenAI
- future providers

Integration logs improve operational debugging.

---

# 12. Error Logging

Errors should:
- remain traceable
- preserve debugging context
- avoid exposing sensitive information

Recommended:
- controlled stack traces internally
- correlation identifiers
- operation context

Avoid:
- noisy repeated logs
- duplicated stack traces
- excessive logging storms

---

# 13. Correlation IDs

Distributed operations should use correlation identifiers when possible.

Benefits:
- request tracing
- distributed debugging
- operational visibility

Examples:
- payment flow tracing
- webhook synchronization tracing
- AI request tracing

---

# 14. Request Logging

HTTP requests may log:
- method
- endpoint
- response status
- execution time

Avoid:
- sensitive payload logging
- token exposure
- secret exposure

---

# 15. Performance Logging

Performance-related logs may include:
- slow queries
- slow requests
- external API latency
- AI response latency

Performance observability helps identify bottlenecks.

---

# 16. AI Logging Standards

AI-related logs may include:
- response latency
- fallback usage
- retrieval failures
- OpenAI failures
- timeout events

AI logs must avoid:
- exposing sensitive prompts
- exposing secrets
- leaking internal context unnecessarily

---

# 17. Database Logging

Database-related logs may include:
- transaction failures
- deadlocks
- slow queries
- connection pool issues

Avoid:
- raw credential exposure
- excessive SQL dumping in production

---

# 18. Frontend Logging Standards

Frontend logging should remain minimal.

Recommended:
- operational errors
- API failures
- UX-critical issues

Avoid:
- excessive console logs
- production debug spam
- sensitive data exposure

Production frontends should remain clean and controlled.

---

# 19. Log Retention Strategy

Retention policies should consider:
- operational usefulness
- storage cost
- compliance needs
- auditability

Critical financial logs may require longer retention.

---

# 20. Observability Integration

Logs should support future observability systems.

Potential future integrations:
- Grafana
- Loki
- Prometheus
- centralized dashboards

Structured logs improve observability scalability.

---

# 21. Logging Levels by Environment

## Development

Recommended:
- INFO
- DEBUG

Focus:
- debugging
- feature development
- operational visibility

---

## Production

Recommended:
- INFO
- WARN
- ERROR

Avoid excessive DEBUG logging in production.

---

# 22. Noise Reduction

Logging should prioritize signal over noise.

Avoid:
- repetitive logs
- duplicated messages
- unnecessary request spam
- excessive stack traces

Excessive logging reduces operational visibility.

---

# 23. Incident Investigation

Logs should help answer:
- what happened
- when it happened
- which service failed
- which operation failed
- what was affected

Logs are critical for incident response.

---

# 24. Scalability Strategy

Logging architecture should evolve gradually.

Future possibilities:
- centralized logging
- distributed tracing
- alert pipelines
- anomaly detection

Complexity should only be introduced when operationally justified.

---

# 25. Operational Principles

Operational logging should prioritize:
- traceability
- readability
- predictability
- debugging usefulness

Logs are operational tools, not debugging noise.

---

# 26. Recommended Logging Mindset

Developers should ask:
- will this log help future debugging?
- is this exposing sensitive information?
- is this operationally useful?
- is this creating unnecessary noise?

Good logging improves long-term maintainability.

---

# 27. Core Logging Principles

Primary principle:

```text
Logs should improve observability without exposing sensitive information.
```

Secondary principles:

```text
Operational clarity is more important than excessive verbosity.
```

```text
Structured and consistent logs scale better than uncontrolled logs.
```
