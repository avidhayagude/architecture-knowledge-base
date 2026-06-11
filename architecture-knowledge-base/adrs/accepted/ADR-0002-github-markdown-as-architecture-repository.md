---
id: ADR-0002
title: Use GitHub Markdown as the Initial Architecture Repository
status: accepted
date: 2026-06-11
decision_owner: Architecture Practice
business_domain: Enterprise Architecture
systems:
  - architecture-decision-assistant
tags:
  - github
  - adr
  - knowledge-base
  - markdown
related_principles:
  - PRINCIPLE-001
  - PRINCIPLE-002
  - PRINCIPLE-003
  - PRINCIPLE-005
related_patterns:
  - PATTERN-005
supersedes: null
superseded_by: null
review_date: 2027-01-15
---

# Context

The Architecture Decision Assistant requires a governed source containing architecture principles, patterns, technology standards, and previous ADRs.

The first release is a learning application. The repository must be easy for architects to maintain, simple for the agent to search, version controlled, and capable of supporting human approval before a proposed ADR becomes accepted.

The initial content volume is expected to be fewer than 500 Markdown documents.

# Decision drivers

- Low setup effort
- Human-readable content
- Machine-readable metadata
- Version history
- Pull-request review and approval
- Easy agent integration
- Portability
- Ability to add semantic search later

# Options considered

## Option 1: GitHub repository with Markdown and YAML metadata

### Advantages

- Simple authoring and review
- Native version history and pull requests
- Easy integration through GitHub APIs or a cloned repository
- Portable text format
- Supports architecture-as-code practices

### Disadvantages

- Basic search is less capable than dedicated knowledge platforms
- Metadata discipline must be enforced
- Rich visual modelling requires an additional tool

## Option 2: Confluence

### Advantages

- Familiar collaborative authoring
- Rich pages and comments
- Broad adoption in many organisations

### Disadvantages

- Content structure can become inconsistent
- Version-control and branching workflows are weaker for architecture-as-code
- Agent retrieval and permission handling are more complex
- Export and portability require additional effort

## Option 3: Vector database as the primary repository

### Advantages

- Strong semantic retrieval
- Suitable for large document collections
- Efficient similarity search

### Disadvantages

- Not a good human authoring or approval system
- Requires ingestion, chunking, metadata, synchronisation, and re-indexing
- Does not independently provide a reliable source of truth
- Adds unnecessary complexity for the first release

# Decision

Use a private GitHub repository containing Markdown documents with YAML front matter as the system of record for the initial architecture library and ADRs.

Use pull requests for review. The assistant may create or update content only on a dedicated branch. A human reviewer must approve and merge changes.

The first release will search a locally cloned copy of the repository. A semantic index may be added later as a derived retrieval layer, but GitHub remains the source of truth.

# Rationale

GitHub provides the simplest combination of human authoring, audit history, API access, branching, and human approval. It supports the learning objective without introducing a separate content platform or retrieval infrastructure.

A vector database is valuable as an index but should not be the authoritative repository.

# Consequences

## Positive

- Architecture content is version controlled.
- Proposed ADRs are reviewable before acceptance.
- The agent can use simple read and write tools.
- Documents are portable and easy to inspect.
- Future tools can derive indexes from the repository.

## Negative

- Search quality depends on document structure and metadata.
- Repository conventions must be governed.
- Diagrams require text-based formats or separate rendering.
- Fine-grained content permissions may require repository separation later.

## Neutral or follow-on actions

- Add automated validation for YAML metadata and identifiers.
- Add a pull-request template for architecture review.
- Add a generated index of principles, patterns, and ADRs.
- Evaluate semantic retrieval after the corpus grows or search quality declines.
- Consider Structurizr for C4 models and diagram rendering.

# Risks and mitigations

| Risk | Impact | Mitigation | Owner |
|---|---|---|---|
| Agent writes directly to the default branch | High | Use branch protection and least-privilege credentials | Repository administrator |
| Inconsistent metadata | Medium | Add schema validation in CI | Architecture practice |
| Sensitive information is committed | High | Define content rules, secret scanning, and human review | Content owners |
| Poor retrieval quality | Medium | Use consistent templates, tags, and later add a derived semantic index | Agent product owner |
| Repository becomes too broad | Medium | Introduce domain folders or repositories when ownership and permissions require it | Enterprise Architecture |

# Security and privacy considerations

- Keep the repository private.
- Use a least-privilege GitHub App or token.
- Separate read and write tool permissions.
- Prevent the agent from merging pull requests.
- Enable branch protection, secret scanning, and audit logging.
- Exclude credentials, personal data, and confidential client details unless explicitly approved.

# Operational considerations

- Clone or synchronise the repository for local retrieval.
- Detect and handle merge conflicts.
- Log repository reads, writes, branches, commits, and pull requests.
- Back up or mirror the repository according to organisational policy.
- Monitor API rate limits if direct API search is introduced.

# Compliance with architecture guidance

| Guidance | Alignment |
|---|---|
| PRINCIPLE-001 | Private access, least privilege, scanning, and human approval are required. |
| PRINCIPLE-002 | YAML metadata and templates provide explicit content contracts. |
| PRINCIPLE-003 | The repository is separated from the agent runtime and accessed through narrow tools. |
| PRINCIPLE-005 | Reads, writes, approvals, and failures will be traced. |
| PATTERN-005 | The agent uses governed retrieval and write tools with a human approval gate. |
| STANDARD-001 | Git, structured agent tools, traceability, and human approval align with the technology standard. |

# Validation

A prototype demonstrated that the agent can:

- Search documents by metadata and text
- Retrieve relevant principles and patterns
- Generate an ADR using the approved template
- Create a branch and proposed ADR
- Open a pull request without merging it
- Cite the source files used in the recommendation

# Approval

| Role | Name | Status | Date |
|---|---|---|---|
| Decision owner | Architecture Practice Lead | Approved | 2026-06-11 |
| Architecture reviewer | Enterprise Architect | Approved | 2026-06-11 |
| Security reviewer | Platform Security Lead | Approved | 2026-06-11 |
