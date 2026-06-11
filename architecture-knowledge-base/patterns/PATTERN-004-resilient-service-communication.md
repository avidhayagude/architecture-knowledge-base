---
id: PATTERN-004
title: Resilient Service Communication
category: reliability
status: approved
version: 1.0
owner: Platform Architecture
tags:
  - resilience
  - timeout
  - retry
  - circuit-breaker
  - idempotency
related_principles:
  - PRINCIPLE-003
  - PRINCIPLE-005
---

# Intent

Prevent a slow or failing dependency from causing widespread service degradation.

# Use when

- A component calls a remote service or managed platform.
- Partial failures and transient errors are possible.
- High availability or predictable response time is required.
- Retries could cause duplicate processing or traffic amplification.

# Avoid when

- The call is entirely in-process.
- Failure must be surfaced immediately without retry.
- Recovery behaviour has not been defined with the business owner.

# Structure

```text
Caller
  → timeout
  → bounded retry with backoff and jitter
  → circuit breaker
  → fallback or controlled failure
```

# Key design decisions

- Set a timeout shorter than the caller's remaining latency budget.
- Retry only transient and safe operations.
- Make retried write operations idempotent.
- Limit retry attempts and add exponential backoff with jitter.
- Use circuit breakers to stop repeated calls to an unhealthy dependency.
- Apply bulkheads to isolate pools, queues, tenants, or workloads.
- Define fallbacks only when they preserve business correctness.

# Benefits

- Reduced cascading failure
- Faster recovery
- Controlled resource usage
- More predictable user experience

# Risks

- Incorrect retries can duplicate transactions.
- Excessive retries can amplify outages.
- Fallbacks can return stale or misleading data.
- Misconfigured circuit breakers can hide dependency recovery.

# Recommended controls

- Resilience tests
- Failure injection
- Dependency-specific dashboards
- Retry and timeout metrics
- Idempotency keys
- Runbooks for degraded modes
