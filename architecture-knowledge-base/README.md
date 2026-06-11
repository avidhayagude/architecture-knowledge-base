# Architecture Knowledge Base

A lightweight, Git-based architecture library for use by architects, engineering teams, and an ADR Assistant.

The repository contains:

- Architecture principles that guide decisions
- Reusable architecture patterns
- Approved technology standards
- An ADR template
- Sample Architecture Decision Records

## Repository structure

```text
architecture-knowledge-base/
├── principles/
├── patterns/
├── standards/
├── templates/
└── adrs/
    ├── proposed/
    ├── accepted/
    ├── rejected/
    └── superseded/
```

## How an ADR Assistant should use this repository

1. Search existing accepted ADRs for related decisions.
2. Retrieve relevant architecture principles.
3. Retrieve applicable architecture patterns.
4. Check the technology standards.
5. Identify conflicts, constraints, and exceptions.
6. Generate a proposed ADR using the repository template.
7. Create the ADR under `adrs/proposed/`.
8. Submit the change through a pull request.
9. Move the ADR to `adrs/accepted/` only after human approval.

## ADR lifecycle

```text
proposed → accepted → superseded
         ↘ rejected
```

## Naming conventions

- Principles: `PRINCIPLE-###-short-title.md`
- Patterns: `PATTERN-###-short-title.md`
- ADRs: `ADR-####-short-title.md`

## Guidance for contributors

- Keep documents concise and actionable.
- Use YAML front matter for machine-readable metadata.
- State when guidance applies and when it does not.
- Record exceptions through an ADR.
- Do not modify an accepted ADR to rewrite history. Create a new ADR that supersedes it.
