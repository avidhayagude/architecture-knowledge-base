---
id: ADR-0001
title: Use Managed Kafka for Real-Time Claim Events
status: accepted
date: 2026-06-11
decision_owner: Claims Platform Team
business_domain: Insurance Claims
systems:
  - claims-platform
  - fraud-detection
tags:
  - kafka
  - events
  - streaming
  - claims
related_principles:
  - PRINCIPLE-002
  - PRINCIPLE-003
  - PRINCIPLE-004
  - PRINCIPLE-005
related_patterns:
  - PATTERN-002
  - PATTERN-004
supersedes: null
superseded_by: null
review_date: 2027-06-11
---

# Context

The claims platform must publish claim lifecycle events to fraud detection, customer notification, analytics, and downstream servicing systems.

The expected initial throughput is 500 events per second, with growth to 2,000 events per second. Consumers must be independently scalable. Events must be retained for replay, and a temporary consumer outage must not block claim processing.

The organisation operates primarily on AWS and prefers managed services where security and commercial requirements are met.

# Decision drivers

- Independent consumers
- Event replay
- Horizontal scalability
- High availability
- Ordered processing for events belonging to the same claim
- Reduced platform operations
- End-to-end observability

# Options considered

## Option 1: Synchronous REST calls from the claims platform

### Advantages

- Simple request-response model
- Immediate acknowledgement from each consumer
- Familiar development approach

### Disadvantages

- Couples claim processing availability to every consumer
- Creates cascading latency and failure risk
- Does not provide native replay
- Adding consumers requires changes to the producer

## Option 2: Self-managed Apache Kafka

### Advantages

- Full platform control
- Mature event-streaming capabilities
- Supports retention, replay, partitions, and consumer groups

### Disadvantages

- Requires specialised operational capability
- Increases patching, scaling, monitoring, and recovery responsibility
- Higher undifferentiated operational effort

## Option 3: Managed Kafka service

### Advantages

- Retains Kafka ecosystem and programming model
- Supports replay, consumer groups, partitions, and independent scaling
- Reduces infrastructure operations
- Aligns with the managed-services principle

### Disadvantages

- Introduces cloud-service dependency
- Requires careful capacity and cost management
- Some broker-level configuration is constrained

# Decision

Use an approved managed Kafka service as the strategic event-streaming platform for claim lifecycle events.

Create domain-oriented topics with claim identifier as the default partition key where per-claim ordering is required. Consumers shall use independent consumer groups.

# Rationale

Managed Kafka satisfies replay, throughput, fan-out, ordering, and independent-consumer requirements while reducing operational burden compared with a self-managed cluster.

Synchronous REST integration was rejected because it would place multiple downstream dependencies in the claim-processing path.

# Consequences

## Positive

- Claim processing is decoupled from downstream consumer availability.
- New consumers can subscribe without modifying the producer.
- Events can be replayed within the approved retention period.
- Consumers can scale independently.
- Platform operations are reduced.

## Negative

- Consumers must handle eventual consistency.
- Duplicate delivery is possible.
- Teams require event-schema and consumer-lag governance.
- Platform cost must be actively monitored.

## Neutral or follow-on actions

- Establish a schema registry and compatibility policy.
- Define topic naming, retention, partitioning, and access standards.
- Implement idempotent consumers.
- Create replay and dead-letter procedures.
- Establish dashboards for broker health and consumer lag.

# Risks and mitigations

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| Duplicate event processing | High | Require idempotent consumers and event identifiers | Consumer teams |
| Incompatible schema changes | High | Enforce compatibility checks in CI/CD | Platform team |
| Hot partitions | Medium | Validate partition key distribution and monitor throughput | Claims platform team |
| Uncontrolled retention cost | Medium | Define retention by event classification and review usage | Platform owner |
| Delayed consumers | Medium | Monitor lag and alert against agreed thresholds | Operations team |

# Security and privacy considerations

- Authenticate producers and consumers using approved workload identities.
- Authorize access at topic or equivalent resource level.
- Encrypt traffic and stored event data.
- Do not place unnecessary sensitive personal data in events.
- Apply approved retention and deletion requirements.
- Audit administrative and data-access activities.

# Operational considerations

- Deploy across multiple availability zones.
- Monitor throughput, storage, errors, partition health, and consumer lag.
- Maintain tested procedures for replay, credential rotation, and incident recovery.
- Use infrastructure as code for platform and access configuration.

# Compliance with architecture guidance

| Guidance | Alignment |
|---|---|
| PRINCIPLE-002 | Event contracts will be defined and versioned before producer and consumer implementation. |
| PRINCIPLE-003 | Producers and consumers are temporally decoupled and independently owned. |
| PRINCIPLE-004 | A managed service is selected after assessing capability and operational responsibility. |
| PRINCIPLE-005 | Broker, producer, and consumer telemetry are mandatory. |
| PATTERN-002 | The solution follows the event-driven architecture pattern. |
| PATTERN-004 | Consumers will use bounded retries, dead-letter handling, and idempotency. |
| STANDARD-001 | Uses the preferred event-streaming and schema-governance standards. |

# Validation

A proof of concept validated:

- Sustained throughput above the initial target
- Per-claim ordering using the selected partition key
- Consumer recovery after a temporary outage
- Replay from a selected offset
- Trace correlation between claim submission and downstream processing

# Approval

| Role | Name | Status | Date |
|---|---|---|---|
| Decision owner | Claims Platform Lead | Approved | 2026-06-11 |
| Architecture reviewer | Enterprise Architect | Approved | 2026-06-11 |
| Security reviewer | Cloud Security Architect | Approved | 2026-06-11 |
