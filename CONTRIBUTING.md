# CONTRIBUTING.md

# Copacabana Arena — Contribution Guidelines

## 1. Purpose

This document defines contribution standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize development workflows
- reduce operational risk
- preserve architectural consistency
- improve collaboration
- improve maintainability
- support incremental evolution

These guidelines apply to:
- backend services
- frontend applications
- infrastructure
- documentation
- AI agents
- future contributors

---

# 2. Contribution Philosophy

The ecosystem evolves through:
- small changes
- incremental improvements
- validated iterations
- controlled deployments

Core principles:
- simplicity before complexity
- consistency before speed
- maintainability before shortcuts
- validation before deployment

Large uncontrolled changes should be avoided whenever possible.

---

# 3. Preferred Workflow

Recommended workflow:

```text
create branch
↓
implement small change
↓
test locally
↓
validate behavior
↓
commit
↓
push
↓
review
↓
merge
↓
deploy
```

This workflow reduces:
- regressions
- operational risk
- hidden side effects
- deployment failures

---

# 4. Branch Strategy

## 4.1 Main Branch

The `main` branch should:
- remain stable
- remain deployable
- avoid experimental code
- contain validated changes only

Direct commits to `main` should be avoided.

---

## 4.2 Feature Branches

Feature branches are recommended for:
- new features
- fixes
- refactors
- documentation
- experiments

Examples:

```text
feature/pix-frontend-flow
fix/payment-webhook
docs/api-standards
refactor/reserva-service
```

---

# 5. Commit Standards

Commits should:
- remain small
- remain focused
- describe intent clearly

Avoid:
- giant commits
- unrelated changes
- mixed responsibilities

---

## 5.1 Recommended Commit Prefixes

Examples:

```text
feat:
fix:
refactor:
docs:
test:
chore:
```

Examples:

```text
feat: add pix payment polling
fix: validate duplicated webhook
docs: add backend guidelines
refactor: simplify reservation validation
```

---

# 6. Incremental Development

Preferred strategy:

```text
small change
↓
test
↓
validation
↓
commit
```

Benefits:
- easier rollback
- easier debugging
- lower deployment risk
- clearer history

Large refactors should only happen when operationally justified.

---

# 7. Pull Request Standards

Pull requests should:
- remain focused
- explain intent clearly
- describe risks
- describe affected flows
- avoid unrelated modifications

Recommended PR content:
- objective
- changed files
- risks
- testing performed
- screenshots when applicable

---

# 8. Testing Expectations

Contributors should validate:
- business behavior
- critical flows
- payment consistency
- authentication
- frontend behavior

Critical flows include:
- reservations
- payments
- webhooks
- credits
- authentication

---

# 9. Financial Changes

Financial modifications require additional care.

Examples:
- Pix processing
- payment status
- credits
- webhook handling
- reservation confirmation

Financial changes should:
- explain impact clearly
- preserve idempotency
- preserve consistency
- tolerate retries

Financial correctness has priority over convenience.

---

# 10. Backend Contribution Standards

Backend changes should:
- preserve contracts
- use DTOs
- preserve validation
- avoid exposing internals
- maintain separation of responsibilities

Business rules belong in services, not controllers.

---

# 11. Frontend Contribution Standards

Frontend changes should:
- preserve usability
- preserve responsiveness
- improve clarity
- provide loading states
- provide error feedback

Frontend applications must never:
- define financial truth
- bypass backend validation
- expose secrets

---

# 12. Documentation Standards

Documentation is considered part of the product.

Contributors should:
- update affected documentation
- preserve consistency
- document important architectural decisions
- explain operational impacts

Important documentation areas:
- architecture
- payments
- APIs
- security
- environment configuration

---

# 13. AI Agent Collaboration

AI agents must follow:
- AGENTS.md
- .agents/

AI-generated changes should:
- remain incremental
- be reviewed carefully
- avoid large uncontrolled refactors
- preserve architectural consistency

AI output must always be validated before deployment.

---

# 14. Code Review Principles

Code reviews should prioritize:
- readability
- maintainability
- consistency
- operational safety
- security
- financial correctness

Reviews should avoid:
- unnecessary complexity
- hidden side effects
- unclear behavior
- duplicated logic

---

# 15. Refactor Guidelines

Refactors should:
- improve clarity
- reduce complexity
- preserve behavior
- remain incremental

Avoid:
- giant rewrites
- architecture changes without justification
- mixing refactor and feature work unnecessarily

---

# 16. Security Expectations

Contributors must:
- avoid exposing secrets
- validate backend behavior
- preserve authorization
- protect financial operations

Never commit:
- API keys
- JWT secrets
- database passwords
- access tokens

---

# 17. Environment Standards

Contributors should:
- use environment variables
- avoid hardcoded URLs
- preserve environment isolation
- avoid local-only assumptions

The same codebase should work across environments through configuration.

---

# 18. Logging Standards

Important operational events should remain traceable.

Sensitive information must never be logged.

Forbidden examples:
- passwords
- JWT tokens
- API keys
- payment credentials

---

# 19. Deployment Philosophy

Deployments should:
- remain predictable
- remain incremental
- minimize operational risk

Recommended:
- small deploys
- isolated deploys
- rollback readiness

---

# 20. Architectural Consistency

Contributors should preserve:
- service boundaries
- low coupling
- explicit contracts
- clear responsibilities

Avoid:
- unnecessary coupling
- hidden dependencies
- architecture drift

---

# 21. Operational Awareness

Contributors should consider:
- user impact
- operational impact
- scalability
- financial consistency
- maintainability

Technical decisions affect:
- operators
- clients
- infrastructure
- future development

---

# 22. Contribution Scope

A contribution should ideally solve:
- one problem
- one feature
- one refactor
- one improvement area

Smaller scopes improve:
- review quality
- rollback safety
- debugging
- maintainability

---

# 23. Evolution Philosophy

The ecosystem evolves progressively.

Goals:
- stability
- clarity
- maintainability
- operational safety
- sustainable growth

Complexity should only be introduced when justified by real operational needs.

---

# 24. Recommended Contributor Mindset

Contributors should think in terms of:
- long-term maintainability
- operational safety
- explicit behavior
- user experience
- incremental improvement

Avoid:
- shortcuts that increase future complexity
- hidden assumptions
- uncontrolled abstractions

---

# 25. Core Contribution Principles

Primary principle:

```text
Small validated changes scale better than large uncontrolled changes.
```

Secondary principles:

```text
Maintainability is a long-term productivity multiplier.
```

```text
Consistency reduces operational and architectural risk.
```
