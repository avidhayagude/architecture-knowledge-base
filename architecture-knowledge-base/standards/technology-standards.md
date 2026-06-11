---
id: STANDARD-001
title: Application Technology Standards
category: technology
status: approved
version: 1.0
owner: Enterprise Architecture
review_cycle: annual
last_reviewed: 2026-06-11
tags:
  - technology
  - standards
  - application
  - platform
---

# Purpose

This document defines the preferred technology choices for new application development. It is an opinionated starter standard and should be adapted to organisational licensing, skills, cloud strategy, and regulatory requirements.

An exception requires an ADR that documents the rationale, risks, compensating controls, owner, and review date.

## Classification

- **Preferred**: default choice for new solutions.
- **Allowed**: supported when justified by context.
- **Restricted**: requires an approved exception ADR.
- **Retire**: no new usage; migration should be planned.

# 1. Application development

| Area | Preferred | Allowed | Restricted |
|---|---|---|---|
| Backend language | Java 21 LTS | Python 3.12+, TypeScript/Node.js for suitable services | Unsupported or end-of-life runtimes |
| Java framework | Spring Boot 3.x | Quarkus where platform-approved | Legacy Java EE for new development |
| Frontend | React with TypeScript | Angular where team/platform standard exists | New JavaScript applications without TypeScript |
| Mobile | Flutter | Native iOS/Android for platform-specific needs | Unmaintained cross-platform frameworks |
| API style | REST with OpenAPI | GraphQL for justified consumer-driven use cases | Undocumented proprietary interfaces |
| Background processing | Managed queues and workers | Scheduled jobs for bounded use cases | Long-running work inside request threads |

# 2. Integration and messaging

| Area | Preferred | Allowed | Restricted |
|---|---|---|---|
| Event streaming | Apache Kafka or approved managed Kafka service | Cloud-native streaming service where justified | Custom broker implementation |
| Messaging | Approved managed queue service | RabbitMQ where existing operational capability exists | Database tables used as general-purpose queues |
| Event schema | Avro or JSON Schema with registry | Protobuf where ecosystem support exists | Unversioned event payloads |
| API gateway | Organisation-approved gateway | Cloud-native gateway | Direct unmanaged public exposure of internal services |
| API specification | OpenAPI 3.x | AsyncAPI for asynchronous interfaces | Interfaces without machine-readable contracts |

# 3. Data

| Area | Preferred | Allowed | Restricted |
|---|---|---|---|
| Relational database | PostgreSQL-compatible managed service | Approved commercial relational database | Shared database across independently owned services |
| Cache | Redis-compatible managed service | In-process cache for local, non-critical data | Cache as the authoritative data store |
| Object storage | Cloud object storage | Approved on-premises object storage | Local server filesystem for durable shared data |
| Search | OpenSearch/Elasticsearch-compatible managed service | Database-native search for limited needs | Custom search engine |
| Schema changes | Version-controlled migrations | Platform-managed migration tooling | Manual production schema changes |

# 4. Security and identity

| Area | Preferred standard |
|---|---|
| User authentication | OpenID Connect |
| Authorization | Policy or role-based authorization with least privilege |
| Service identity | Managed workload identity or short-lived credentials |
| Secrets | Approved secrets manager |
| Encryption in transit | TLS 1.2 or higher; prefer TLS 1.3 where supported |
| Encryption at rest | Platform-managed encryption with approved key management |
| Supply-chain security | Dependency scanning, secret scanning, signed or traceable build artifacts |
| Sensitive data | Classification, minimisation, masking, retention, and audited access |

# 5. Platform and delivery

| Area | Preferred | Allowed | Restricted |
|---|---|---|---|
| Packaging | OCI-compatible containers | Serverless packaging where suitable | Manually configured application servers |
| Orchestration | Managed Kubernetes for suitable workloads | Managed serverless or platform services | Self-managed orchestration without platform approval |
| Infrastructure | Terraform or approved infrastructure-as-code platform | Cloud-native templates where standardised | Manual production provisioning |
| CI/CD | Organisation-approved pipeline platform | GitHub Actions or equivalent where approved | Manual production deployment |
| Source control | Git | — | Unversioned source code |
| Configuration | Externalised, environment-specific configuration | Feature flags | Secrets in configuration files |

# 6. Observability

| Capability | Preferred standard |
|---|---|
| Telemetry | OpenTelemetry |
| Metrics | Prometheus-compatible metrics or approved managed equivalent |
| Dashboards | Grafana or approved managed equivalent |
| Logging | Structured JSON logs with correlation identifiers |
| Tracing | Distributed tracing across service boundaries |
| Alerting | SLO and symptom-based alerts with runbook links |
| Audit | Immutable or protected audit trail for sensitive actions |

# 7. Testing and quality

Required for production services:

- Unit tests for business logic
- Integration tests for persistence and external adapters
- Contract tests for published APIs and events
- Security and dependency scanning
- Static analysis and formatting
- Performance testing for critical workloads
- Resilience testing for important remote dependencies
- Automated regression tests for critical business journeys

# 8. Agentic and generative AI applications

| Area | Preferred standard |
|---|---|
| Agent design | Single agent first; add multiple agents only when independently valuable |
| Tool access | Narrow, allow-listed, structured tools |
| Knowledge grounding | Approved repository or retrieval source with citations |
| State | Explicit, minimal, and classified |
| Model output | Validated before use in deterministic systems |
| Write actions | Human approval for consequential operations |
| Evaluation | Curated test set, task-success metrics, safety checks, and trace review |
| Security | Prompt-injection controls, data filtering, least-privilege credentials |
| Observability | Capture model calls, tool calls, latency, cost, failures, and approvals |

# 9. Exception process

A technology exception ADR must include:

1. Business and technical context
2. Standard being deviated from
3. Options considered
4. Reason the preferred standard is unsuitable
5. Security, operational, and commercial risks
6. Compensating controls
7. Accountable owner
8. Review or expiry date
