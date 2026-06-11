---
id: PRINCIPLE-004
title: Managed Services Preferred
category: platform
status: approved
version: 1.0
owner: Enterprise Architecture
tags:
  - cloud
  - managed-services
  - operations
  - platform
---

# Statement

Use managed platform services when they satisfy security, regulatory, functional, reliability, and commercial requirements.

# Rationale

Managed services can reduce undifferentiated operational work such as patching, backup management, high-availability configuration, and routine platform maintenance.

# Implications

- Compare managed and self-managed options using total cost of ownership.
- Assess service limits, portability, data residency, lock-in, and exit strategy.
- Prefer services supported by the organisation's approved cloud and platform teams.
- Configure managed services through infrastructure as code.
- Apply organisational security, observability, backup, and resilience controls.
- Do not select a managed service only because it is easy to provision.
- Document material lock-in or exception decisions through an ADR.

# Evidence expected

- Option assessment
- Total cost analysis
- Service-limit review
- Security and compliance assessment
- Portability or exit considerations
