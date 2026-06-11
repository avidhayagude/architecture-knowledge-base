---
id: PATTERN-002
title: Event-Driven Architecture
category: integration
status: approved
version: 1.0
owner: Integration Architecture
tags:
  - events
  - kafka
  - asynchronous
  - streaming
related_principles:
  - PRINCIPLE-002
  - PRINCIPLE-003
  - PRINCIPLE-005
---

# Intent

Publish business events so that producers and consumers can evolve, scale, and operate independently.

# Use when

- Multiple consumers need the same business event.
- Replay or event history is required.
- Producers must continue when consumers are temporarily unavailable.
- Workloads have variable throughput.
- Eventual consistency is acceptable.

# Avoid when

- The caller requires an immediate authoritative response.
- The business transaction must complete synchronously.
- The organisation cannot support event governance and operations.
- A simple in-process or synchronous design is sufficient.

# Structure

```text
Producer → Event Broker → Consumer A
                       → Consumer B
                       → Consumer C
```

# Key design decisions

- Publish business facts, not technical commands disguised as events.
- Define event schemas and compatibility rules.
- Select partition keys based on ordering and scale requirements.
- Design consumers to be idempotent.
- Define retention, replay, and dead-letter handling.
- Include event identifiers, timestamps, source, schema version, and correlation identifiers.
- Decide how eventual consistency is communicated to users and downstream systems.

# Benefits

- Loose temporal coupling
- Independent scaling
- Fan-out to multiple consumers
- Replay and audit possibilities
- Improved resilience to temporary consumer outages

# Risks

- Eventual consistency
- Duplicate or out-of-order processing
- Schema evolution complexity
- Harder end-to-end debugging
- Operational overhead

# Recommended controls

- Schema registry
- Compatibility checks
- Idempotent consumers
- Retry and dead-letter topics
- Consumer lag monitoring
- Distributed tracing
- Data ownership and event catalogue
