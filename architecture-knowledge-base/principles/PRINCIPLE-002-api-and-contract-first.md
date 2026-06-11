---
id: PRINCIPLE-002
title: API and Contract First
category: integration
status: approved
version: 1.0
owner: Enterprise Architecture
tags:
  - api
  - integration
  - contracts
  - interoperability
---

# Statement

Interfaces shall be designed as explicit, versioned contracts before implementation.

# Rationale

Contract-first design enables parallel development, reduces integration ambiguity, improves consumer confidence, and makes backward compatibility testable.

# Implications

- Define REST APIs using OpenAPI before implementation.
- Define event schemas using an approved schema format and registry.
- Use business-oriented resource and event names.
- Define validation rules, errors, idempotency behaviour, and security requirements.
- Treat published contracts as products with owners and lifecycle management.
- Avoid breaking changes. Introduce a new version when compatibility cannot be preserved.
- Provide consumer examples and automated contract tests.
- Do not expose internal database or implementation structures directly.
- Record material deviations through an ADR.

# Evidence expected

- Approved API or event contract
- Versioning strategy
- Contract tests
- Consumer compatibility assessment
- Deprecation plan, where applicable
