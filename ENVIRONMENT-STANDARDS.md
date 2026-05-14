# ENVIRONMENT-STANDARDS.md

# Copacabana Arena — Environment Standards

## 1. Purpose

This document defines environment configuration standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize environment variables
- improve operational consistency
- reduce deployment risks
- improve maintainability
- isolate environments safely
- reduce secret exposure
- guide infrastructure evolution

These standards apply to:
- Backend Principal
- Payment Service
- AI Service
- Frontend applications
- future services

---

# 2. Environment Philosophy

Environment configuration is considered part of architecture.

Core principles:
- environment isolation
- explicit configuration
- secure defaults
- reproducible deployments
- minimal hardcoding
- secret separation
- operational predictability

Applications should behave differently through configuration, not through source-code modifications.

---

# 3. Environment Isolation

The ecosystem should maintain isolated environments for:

| Environment | Purpose |
|---|---|
| `development` | Local development |
| `staging` | Validation and homologation |
| `production` | Real production environment |

Each environment must have:
- isolated credentials
- isolated secrets
- isolated databases
- isolated tokens
- isolated URLs

Production credentials must never be reused locally.

---

# 4. Configuration Strategy

Environment variables are the standard configuration mechanism.

Configuration must not:
- be hardcoded
- depend on source-code modifications
- expose secrets
- rely on developer-specific settings

---

# 5. Naming Standards

Environment variables should:
- use uppercase
- use underscores
- remain explicit
- avoid ambiguous naming

Correct examples:

```text
JWT_SECRET
DATABASE_URL
OPENAI_API_KEY
PAYMENT_SERVICE_URL
```

Avoid:

```text
secret
db
token
api
```

---

# 6. Frontend Environment Variables

Frontend variables must use the frontend prefix convention.

Example for Vite:

```text
VITE_API_URL
VITE_PAYMENT_API_URL
VITE_AI_API_URL
```

Only variables intentionally exposed to the frontend should use the public prefix.

Sensitive secrets must never be exposed to frontend applications.

---

# 7. Backend Environment Variables

Backend services should externalize:
- secrets
- database credentials
- API keys
- service URLs
- operational flags

Examples:

```text
DATABASE_URL
JWT_SECRET
MERCADO_PAGO_ACCESS_TOKEN
OPENAI_API_KEY
INTERNAL_API_KEY
```

---

# 8. Secret Management

Sensitive credentials include:
- JWT secrets
- API keys
- access tokens
- database passwords
- webhook secrets

Rules:
- never commit secrets
- never expose secrets in logs
- never expose secrets in frontend code
- rotate secrets when necessary
- isolate secrets per environment

---

# 9. .env File Standards

Recommended local files:

```text
.env
.env.local
.env.development
.env.production
```

Sensitive files should:
- remain outside version control
- use .gitignore
- remain isolated per developer when necessary

---

# 10. Git Ignore Standards

Sensitive files that should not be committed:

```text
.env
.env.*
application-local.yml
secrets.json
```

Never commit:
- production secrets
- private keys
- tokens
- API credentials

---

# 11. Service URL Standards

Internal services should use explicit URLs.

Examples:

```text
PAYMENT_SERVICE_URL
AI_SERVICE_URL
BACKEND_API_URL
```

URLs should remain configurable and environment-dependent.

Hardcoded production URLs should be avoided.

---

# 12. Database Configuration Standards

Database configuration should include:
- host
- port
- username
- password
- database name
- connection pool configuration

Example:

```text
DATABASE_URL
DATABASE_USERNAME
DATABASE_PASSWORD
```

---

# 13. Frontend Configuration Standards

Frontend configuration should include:
- API base URLs
- feature flags
- analytics identifiers
- public integrations

Sensitive backend credentials must never exist in frontend environments.

---

# 14. Infrastructure Configuration

Infrastructure-related variables may include:
- deployment mode
- logging configuration
- monitoring settings
- queue configuration
- service ports

Examples:

```text
SERVER_PORT
LOG_LEVEL
RAILWAY_ENVIRONMENT
```

---

# 15. Deployment Standards

Deployments should:
- use isolated environment variables
- avoid manual secret exposure
- remain reproducible
- avoid code modification per environment

The same artifact should support multiple environments through configuration only.

---

# 16. Railway Standards

Current deployment platform:

```text
Railway
```

Each service should maintain:
- isolated variables
- isolated deployment lifecycle
- isolated operational configuration

Benefits:
- independent deployments
- isolated rollback
- operational flexibility

---

# 17. Local Development Standards

Local development environments should:
- remain reproducible
- avoid production secrets
- support onboarding simplicity

Recommended:
- example environment templates
- onboarding documentation
- minimal setup complexity

---

# 18. Example Environment Templates

Recommended example files:

```text
.env.example
.env.payment.example
.env.ai.example
```

Templates should:
- document required variables
- avoid sensitive values
- improve onboarding

Example:

```text
JWT_SECRET=your-secret
DATABASE_URL=your-database-url
```

---

# 19. Feature Flag Standards

Feature flags may be used for:
- progressive rollout
- testing
- experimental features
- operational control

Examples:

```text
ENABLE_PIX_FLOW=true
ENABLE_AI_ASSISTANT=true
```

Feature flags should remain explicit and documented.

---

# 20. Logging Configuration

Logging configuration should remain environment-dependent.

Examples:

```text
LOG_LEVEL=INFO
LOG_LEVEL=DEBUG
```

Production environments should avoid excessive debug logging.

Sensitive information must never appear in logs.

---

# 21. Security Principles

Environment configuration must prioritize:
- secret isolation
- minimal exposure
- operational safety
- environment separation

The environment layer is part of system security.

---

# 22. Operational Principles

Configuration changes should:
- remain traceable
- remain predictable
- avoid hidden dependencies
- minimize operational surprises

Infrastructure behavior should remain explicit.

---

# 23. Scalability Strategy

Environment configuration should support future scalability.

Possible future evolution:
- centralized secret management
- vault systems
- infrastructure orchestration
- containerized environments
- Kubernetes
- distributed observability

Complexity should only be introduced when operationally justified.

---

# 24. Developer Experience

Environment configuration should improve:
- onboarding
- local setup
- deployment predictability
- operational understanding

A developer should understand required configuration quickly.

---

# 25. Core Environment Principles

Primary principle:

```text
Configuration belongs outside the application code.
```

Secondary principles:

```text
Secrets must remain isolated and protected.
```

```text
The same application artifact should work across environments through configuration only.
```
