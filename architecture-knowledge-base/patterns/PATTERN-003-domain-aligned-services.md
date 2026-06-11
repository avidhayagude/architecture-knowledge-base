---
id: PATTERN-003
title: Domain-Aligned Services
category: application-architecture
status: approved
version: 1.0
owner: Application Architecture
tags:
  - microservices
  - domain-driven-design
  - modularity
  - bounded-context
related_principles:
  - PRINCIPLE-003
  - PRINCIPLE-005
---

# Intent

Organise modules or independently deployable services around stable business capabilities and ownership boundaries.

# Use when

- Business capabilities have distinct ownership and change independently.
- Teams require independent release and scaling.
- The domain boundaries are sufficiently understood.
- Operational maturity supports distributed systems.

# Avoid when

- The domain is small or boundaries are unclear.
- A modular monolith meets the delivery and scaling needs.
- The team cannot operate multiple deployable services reliably.
- Services would share the same data model and release lifecycle.

# Structure

```text
Business Capability A → Service A → Data Store A
Business Capability B → Service B → Data Store B
                         ↕ API or events
```

# Key design decisions

- Define bounded contexts and ownership.
- Keep each service's data private.
- Integrate using explicit contracts.
- Avoid services that are only technical layers or CRUD wrappers.
- Choose service granularity based on business change, data ownership, and operational independence.
- Use a modular monolith as the default when independent deployment is not required.

# Benefits

- Clear ownership
- Independent change and deployment
- Targeted scaling
- Better alignment between software and business capabilities

# Risks

- Distributed data consistency
- Increased platform and operational complexity
- Network latency and partial failures
- Excessively fine-grained services

# Recommended controls

- Domain modelling workshops
- Architecture fitness functions
- Service ownership catalogue
- API and event contract testing
- Standard observability and deployment templates
