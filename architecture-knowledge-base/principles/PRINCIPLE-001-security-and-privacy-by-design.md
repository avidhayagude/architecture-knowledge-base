---
id: PRINCIPLE-001
title: Security and Privacy by Design
category: security
status: approved
version: 1.0
owner: Enterprise Architecture
tags:
  - security
  - privacy
  - compliance
  - zero-trust
---

# Statement

Security and privacy requirements shall be designed into every solution from the beginning rather than added after implementation.

# Rationale

Late security remediation is expensive, delays delivery, and often leaves residual risk. Designing security and privacy controls alongside functional requirements improves resilience, regulatory compliance, and stakeholder trust.

# Implications

- Perform threat modelling for new systems and material changes.
- Apply least privilege to users, workloads, and service identities.
- Encrypt sensitive data in transit and at rest.
- Do not store secrets in source code, logs, or configuration files.
- Classify data and apply retention, masking, and access controls accordingly.
- Validate authentication and authorization at every trust boundary.
- Log security-relevant events without exposing sensitive data.
- Review third-party dependencies and services for security risk.
- Include security tests in the delivery pipeline.
- Record approved exceptions through an ADR with an owner and expiry date.

# Evidence expected

- Threat model
- Data classification
- Authentication and authorization design
- Security test results
- Dependency and vulnerability scan results
- Exception ADRs, where applicable
