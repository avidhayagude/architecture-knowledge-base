---
id: PRINCIPLE-003
title: Loose Coupling and High Cohesion
category: application-architecture
status: approved
version: 1.0
owner: Enterprise Architecture
tags:
  - modularity
  - domain-boundaries
  - maintainability
  - coupling
---

# Statement

Solutions shall minimise dependencies between components while keeping closely related business responsibilities together.

# Rationale

Loose coupling allows components to evolve, scale, deploy, and fail independently. High cohesion improves clarity, ownership, testing, and maintainability.

# Implications

- Define module and service boundaries around business capabilities.
- Avoid shared databases across independently owned services.
- Exchange information through explicit APIs or events.
- Prevent cyclic dependencies.
- Keep business rules close to the domain that owns them.
- Prefer stable contracts over direct access to internal implementation details.
- Avoid creating distributed systems when a well-structured modular application is sufficient.
- Measure coupling before splitting a system into microservices.
- Record shared ownership or cross-domain exceptions through an ADR.

# Evidence expected

- Component or context diagram
- Dependency analysis
- Ownership model
- Interface contracts
- Rationale for service boundaries
