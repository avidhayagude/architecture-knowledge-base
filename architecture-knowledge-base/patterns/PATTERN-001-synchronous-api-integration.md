---
id: PATTERN-001
title: Synchronous API Integration
category: integration
status: approved
version: 1.0
owner: Integration Architecture
tags:
  - rest
  - api
  - synchronous
  - request-response
related_principles:
  - PRINCIPLE-002
  - PRINCIPLE-003
  - PRINCIPLE-005
---

# Intent

Use a synchronous request-response interaction when the caller requires an immediate result before continuing.

# Use when

- The consumer requires an immediate response.
- The operation is short-lived and has predictable latency.
- Strong consistency is required at the interaction boundary.
- The number of dependencies in the user request path is controlled.

# Avoid when

- The work is long-running.
- Temporary consumer unavailability should not block the producer.
- Replay or fan-out to multiple independent consumers is required.
- The workflow would create a long chain of synchronous dependencies.

# Structure

```text
Consumer → API Gateway → Service → Data Store
                     ↘ Identity Provider
```

# Key design decisions

- Define the interface using OpenAPI.
- Use OAuth 2.0 or an approved workload identity mechanism.
- Set explicit connection and request timeouts.
- Make retryable operations idempotent.
- Use consistent error responses and correlation identifiers.
- Apply rate limits and input validation at appropriate boundaries.
- Avoid exposing internal service topology to consumers.

# Benefits

- Simple interaction model
- Immediate feedback
- Easier transactional reasoning within a bounded operation
- Broad platform and tooling support

# Risks

- Temporal coupling between caller and provider
- Cascading latency and failures
- Retry storms
- Tight coupling to response models

# Recommended controls

- Timeout budgets
- Bounded retries with backoff and jitter
- Circuit breakers
- Bulkheads
- Idempotency keys
- Distributed tracing
- Consumer-driven contract tests
