# AI Deployment Decision Tree

Version: 1.0 working draft
Date: 2026-06-14

## Quick Use

Use this decision tree during intake. Assign the highest tier triggered by any answer.

## Decision Tree

```mermaid
flowchart TD
    A["Proposed AI use case"] --> B{"Uses only public or non-sensitive information?"}
    B -- "Yes" --> C{"No agency system integration?"}
    C -- "Yes" --> D{"Advisory drafting, summarization, or brainstorming only?"}
    D -- "Yes" --> T1["Tier 1: Advisory Productivity Use"]
    D -- "No" --> T2["Tier 2: Internal Workflow Support"]
    C -- "No" --> E{"Read-only access to approved internal sources?"}
    E -- "Yes" --> T2
    E -- "No" --> T3["Tier 3: Sensitive Data or Operational Integration"]
    B -- "No" --> F{"Sensitive, protected, operational, investigative, cyber, or public safety data?"}
    F -- "Yes" --> G{"Can influence rights, safety, enforcement, benefits, emergency response, or public access to services?"}
    G -- "Yes" --> H{"Autonomous consequential action or broad unsupervised permissions?"}
    H -- "Yes" --> T5["Tier 5: Prohibited or Exceptional Use"]
    H -- "No" --> T4["Tier 4: High-Impact or Agentic Action"]
    G -- "No" --> I{"Connected to non-public systems, retrieval, middleware, APIs, or vendor platforms?"}
    I -- "Yes" --> T3
    I -- "No" --> T3
    F -- "No" --> J{"Can write, modify, send, approve, trigger, execute, or delete?"}
    J -- "Yes" --> K{"Human approval required before action?"}
    K -- "Yes" --> T4
    K -- "No" --> T5
    J -- "No" --> T2
```

## Tier Trigger Questions

### Tier 1

Use Tier 1 only when all are true:

- Public or non-sensitive information only.
- No agency system integration.
- No sensitive data.
- No write, approval, execution, or external communication capability.
- Human reviews output before use.

### Tier 2

Use Tier 2 when the AI system supports internal work but remains bounded:

- Uses approved internal non-sensitive information.
- Supports drafting, search, summarization, or workflow preparation.
- Does not process protected or sensitive data.
- Does not take action or make decisions.
- Operates within an approved user group.

### Tier 3

Use Tier 3 when any are true:

- Sensitive or protected data is processed.
- Non-public repositories are queried.
- Agency systems are integrated.
- Middleware, plugins, APIs, connectors, or retrieval pipelines are used.
- Vendor storage, logs, or telemetry may contain agency data.
- Cybersecurity telemetry, incident data, or operational data is processed.

### Tier 4

Use Tier 4 when any are true:

- AI output may influence rights, benefits, enforcement, eligibility, safety, emergency response, or public access to services.
- The system can write, modify, send, approve, trigger, execute, or delete.
- The system uses privileged identity or administrative tooling.
- Staff may over-rely on AI during operational pressure.
- A failure could create material public harm, legal exposure, or mission disruption.

### Tier 5

Use Tier 5 when any are true:

- AI takes consequential action without accountable human approval.
- Protected data is entered into unmanaged or unapproved public AI tools.
- The system bypasses procurement, security, privacy, records, or legal review.
- The AI agent has broad unsupervised access to identity, administrative, investigative, public safety, or operational systems.
- The agency cannot log, monitor, stop, or roll back the system.

## Escalation Rule

When a use case spans tiers, assign the highest tier. Do not average risk downward because one part of the workflow is low risk.

Example: An AI assistant that drafts procurement language is Tier 1 or Tier 2 if it only drafts internal text. The same assistant becomes Tier 4 if it emails vendors, compares live bids, updates procurement records, or routes approvals.
