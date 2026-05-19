# FRONTEND-GUIDELINES.md

# Copacabana Arena — Frontend Guidelines

## 1. Purpose

This document defines frontend development standards for the Copacabana Arena ecosystem.

Its purpose is to:
- standardize frontend architecture
- improve maintainability
- improve user experience
- reduce inconsistencies
- improve scalability
- preserve usability
- guide long-term frontend evolution

These guidelines apply to:
- Frontend Cliente
- Frontend Admin
- Landing Page
- future frontend applications

---

# 2. Frontend Philosophy

Frontend applications are responsible for:
- user interaction
- visual communication
- user experience
- operational clarity
- interface responsiveness
- feedback visibility

Core principles:
- clarity before complexity
- usability first
- predictable behavior
- responsive interfaces
- visible feedback
- maintainable components
- progressive enhancement
- low friction

Frontend applications should guide users clearly through every flow.

---

# 3. Architectural Principles

Frontend architecture should prioritize:
- component reusability
- separation of concerns
- maintainable structure
- explicit state handling
- predictable flows
- centralized API communication

Recommended structure:

```text
src/
├── components/
├── pages/
├── services/
├── hooks/
├── utils/
├── contexts/
├── layouts/
└── config/
```

---

# 4. Component Standards

## 4.1 Reusable Components

Components should:
- remain reusable
- avoid duplicated logic
- remain focused
- have explicit responsibilities

Examples:
- buttons
- modals
- cards
- loaders
- alerts
- form fields

---

## 4.2 Component Responsibilities

Components should avoid:
- excessive business logic
- direct financial validation
- tightly coupled behavior
- hidden side effects

Critical rules belong to the backend.

---

# 5. State Management

Frontend state should remain predictable.

Principles:
- isolate local state
- centralize shared state carefully
- avoid unnecessary complexity
- avoid deeply nested state

Loading and error states must always be explicit.

---

# 6. API Communication Standards

## 6.1 Centralized Services

API communication should be centralized.

Recommended:

```text
services/
```

Examples:
- authService
- reservaService
- pagamentoService

---

## 6.2 Environment Variables

API URLs must use environment variables.

Examples:

```text
VITE_API_URL
VITE_PAYMENT_API_URL
VITE_AI_API_URL
```

Hardcoded URLs should be avoided.

---

# 7. User Experience Principles

The frontend must prioritize:
- clarity
- responsiveness
- predictability
- accessibility
- feedback visibility

Users should always understand:
- current state
- next action
- loading status
- error conditions
- payment status

---

# 8. Loading States

Loading states are mandatory for:
- API requests
- reservation creation
- payment generation
- authentication
- dashboard loading

Users should never feel that the interface is frozen.

Examples:
- skeleton loaders
- loading buttons
- progress indicators
- disabled actions during processing

---

# 9. Error Handling

Error handling must:
- remain user-friendly
- avoid technical jargon
- provide actionable guidance
- preserve operational clarity

Avoid:
- raw stack traces
- generic failures without explanation
- silent failures

Examples:
- payment failed
- reservation conflict
- session expired
- unavailable schedule

---

# 10. Forms and Validation

## 10.1 Frontend Validation

Frontend validation exists to improve UX.

Examples:
- required fields
- invalid formats
- immediate feedback
- input masks

---

## 10.2 Backend Validation

The backend remains the authoritative validation layer.

Critical rules:
- payments
- permissions
- financial consistency
- reservation approval

must always be validated server-side.

---

# 11. Reservation Flow Guidelines

Reservation flows should:
- remain intuitive
- minimize friction
- show availability clearly
- show pricing clearly
- explain financial rules clearly

Users should always understand:
- selected court
- selected schedule
- reservation status
- payment requirements

---

# 12. Payment UX Standards

Payment flows require special care.

The user must clearly understand:
- payment creation
- Pix generation
- QR Code visibility
- payment pending state
- approval state
- expiration state

The interface must never create ambiguity around payment state.

---

# 13. Mobile-First Strategy

Frontend applications should prioritize:
- mobile usability
- touch interaction
- responsive layouts
- readable typography
- simplified navigation

Mobile experience is considered critical.

---

# 14. Accessibility Guidelines

Interfaces should:
- remain readable
- maintain visual contrast
- support keyboard navigation when applicable
- provide accessible interaction patterns

Accessibility improves usability for all users.

---

# 15. Design Consistency

UI consistency should include:
- spacing patterns
- typography hierarchy
- color consistency
- predictable interactions
- reusable visual patterns

The interface should feel cohesive across all applications.

---

# 15.1 Calendar Dashboard Pattern

Reservation dashboards, schedule views and agenda-like screens should follow the calendar dashboard pattern documented in:

```text
docs/frontend/client-calendar-dashboard-pattern.md
```

Use this pattern when a frontend screen needs to show reservations or operational events by date.

Core requirements:
- preserve a clean operational layout with light background, white cards and clear status colors
- use a calendar grid for date-driven reservation visibility
- keep a detail panel for the selected day or selected reservation
- preserve horizontal scrolling on mobile calendars instead of compressing the full month into an unreadable grid
- show loading, error, empty states and actionable feedback
- display financial state only from backend data
- never let the frontend confirm payment, settlement or reservation approval by local state

This pattern applies especially to:
- client dashboard
- client reservations
- new reservation date selection
- admin reservation calendar
- future operational agenda screens

---

# 16. Frontend Security

Frontend applications must:
- avoid exposing secrets
- avoid trusting client state
- protect authenticated routes
- sanitize interactions when necessary

Sensitive operations must always depend on backend validation.

---

# 17. Authentication UX

Authentication flows should:
- remain simple
- provide clear feedback
- handle session expiration gracefully
- avoid confusing redirects

Users should understand:
- authentication state
- session expiration
- permission restrictions

---

# 18. Performance Guidelines

Frontend applications should prioritize:
- fast rendering
- reduced unnecessary requests
- optimized loading
- lightweight interactions

Avoid:
- unnecessary rerenders
- oversized bundles
- excessive dependencies
- duplicated requests

---

# 19. Routing Standards

Routing should:
- remain predictable
- use protected routes where necessary
- support navigation clarity

Examples:
- authenticated routes
- admin-only routes
- fallback routes

---

# 20. Notification Standards

Notifications should:
- remain concise
- provide actionable feedback
- avoid excessive interruption

Examples:
- success alerts
- payment status
- reservation confirmation
- validation errors

---

# 21. Frontend Logging

Frontend logging should remain minimal.

Sensitive information must never be logged.

Avoid:
- JWT exposure
- payment metadata
- API secrets
- internal stack traces

---

# 22. Frontend Admin Guidelines

The admin interface should prioritize:
- operational efficiency
- visibility of critical information
- filtering and search
- low operational friction

Operators should resolve tasks quickly.

---

# 23. Landing Page Guidelines

The landing page should prioritize:
- clarity
- conversion
- responsiveness
- loading performance
- clear CTAs

Avoid excessive complexity.

---

# 24. Code Quality Standards

Frontend code should prioritize:
- readability
- maintainability
- explicit behavior
- reusable patterns

Prefer:
- smaller components
- reusable hooks
- centralized services
- incremental improvements

Avoid:
- giant components
- duplicated logic
- hidden side effects
- deeply coupled state

---

# 25. Styling Standards

Styling should:
- remain consistent
- avoid duplication
- support scalability

Preferred:
- reusable utility patterns
- centralized theme configuration
- responsive spacing systems

---

# 26. Scalability Philosophy

Frontend scalability should evolve gradually.

Current priorities:
- usability
- maintainability
- operational clarity
- performance
- responsiveness

Avoid premature complexity.

Examples:
- unnecessary state libraries
- excessive abstractions
- overengineered architecture

---

# 27. Frontend Evolution Strategy

Frontend evolution should happen incrementally.

Preferred workflow:

```text
small change
↓
test
↓
validate
↓
commit
↓
deploy
```

Large UI rewrites should be avoided unless justified.

---

# 28. Core Frontend Principles

Primary frontend principle:

```text
Users should always understand what is happening.
```

Secondary principles:

```text
Frontend improves user experience, but backend preserves consistency.
```

```text
Simple and predictable interfaces scale better than visually complex interfaces.
```
