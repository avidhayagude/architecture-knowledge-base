---
id: PATTERN-005
title: Agentic Application with Governed Tools
category: artificial-intelligence
status: approved
version: 1.0
owner: AI Architecture
tags:
  - agent
  - llm
  - tools
  - human-in-the-loop
  - guardrails
related_principles:
  - PRINCIPLE-001
  - PRINCIPLE-002
  - PRINCIPLE-003
  - PRINCIPLE-005
---

# Intent

Enable a language-model-based agent to reason over a task, use approved tools, maintain controlled state, and request human approval for consequential actions.

# Use when

- The task requires multi-step reasoning or dynamic tool selection.
- Inputs are partly unstructured.
- The exact execution path cannot be fully predetermined.
- Human review can be introduced for high-impact actions.
- Tool outputs can be validated and audited.

# Avoid when

- A deterministic workflow or rules engine is sufficient.
- The task requires guaranteed repeatability.
- Required data cannot be shared with the selected model or platform.
- Consequential actions cannot be safely reviewed, reversed, or constrained.
- There is no reliable way to evaluate output quality.

# Structure

```text
User
  → Agent Orchestrator
      → Model
      → Retrieval Tool
      → Business Tools
      → State Store
      → Guardrails
      → Human Approval
      → Tracing and Evaluation
```

# Key design decisions

- Start with one agent and a small set of narrowly scoped tools.
- Define structured inputs and outputs for every tool.
- Separate read tools from write or execution tools.
- Require approval before irreversible, external, financial, or security-sensitive actions.
- Ground recommendations in approved knowledge sources.
- Limit context, iterations, execution time, and tool permissions.
- Treat model output as untrusted until validated.
- Capture prompts, tool calls, outputs, decisions, and approvals for audit.
- Define evaluation datasets before scaling autonomy.

# Benefits

- Handles variable multi-step tasks
- Combines natural-language reasoning with deterministic tools
- Can improve productivity for knowledge-intensive workflows
- Supports human oversight at defined checkpoints

# Risks

- Hallucination and unsupported conclusions
- Prompt injection
- Excessive autonomy
- Tool misuse
- Data leakage
- Non-deterministic behaviour
- Cost and latency variability

# Recommended controls

- Allow-listed tools
- Least-privilege credentials
- Structured tool schemas
- Input and output validation
- Retrieval citations
- Human approval gates
- Iteration and cost limits
- Prompt-injection defences
- Trace review and automated evaluations
