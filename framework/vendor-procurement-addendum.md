# Vendor and Procurement Review Addendum

Version: 1.0 working draft
Date: 2026-06-14

## Purpose

This addendum helps public-sector procurement, legal, privacy, cybersecurity, and program leaders evaluate AI-enabled products and services before purchase, renewal, expansion, or activation of embedded AI features.

The addendum is designed for resource-constrained agencies that may encounter AI through SaaS platforms, managed services, middleware, analytics tools, security products, productivity suites, records systems, case-management systems, public safety platforms, grants systems, procurement platforms, or vendor-provided copilots.

## Procurement Principle

Do not treat AI as a routine feature toggle when it changes data exposure, decision influence, system access, external communication, or action capability.

AI-enabled vendor features should trigger review when they:

- Process agency data, resident data, protected data, security telemetry, or operational records.
- Use agency prompts, files, logs, records, or outputs for training, product improvement, analytics, or telemetry.
- Depend on third-party model providers, plugins, subcontractors, or hosted services.
- Connect to agency systems through middleware, APIs, retrieval pipelines, or workflow automation.
- Produce outputs used in official records, public communications, benefits, enforcement, grants, procurement, public safety, emergency response, cybersecurity, or operational directives.
- Can write, modify, approve, send, trigger, execute, delete, or otherwise act.

## Minimum Vendor Questions

### 1. Product and Model Boundaries

- What AI features are included, optional, enabled by default, or planned for future release?
- Which model providers, hosted services, plugins, or AI subsystems are used?
- Is the AI capability developed by the vendor, a subcontractor, a model provider, or another third party?
- Can the agency disable AI features without disrupting core product functionality?
- Are model, retrieval, plugin, and workflow boundaries documented?

### 2. Data Use and Retention

- What agency data can the AI feature access?
- Are prompts, outputs, files, logs, embeddings, retrieval indexes, or telemetry retained?
- Is agency data used for model training, fine-tuning, product improvement, analytics, evaluation, or debugging?
- Can the agency opt out of training or product-improvement use?
- How long are prompts, outputs, logs, embeddings, and derived data retained?
- How are data deletion, export, and return handled at contract termination?

### 3. Identity, Access, and Permissions

- What user, role, service account, API key, token, or delegated permission does the AI system use?
- Does the AI feature inherit end-user permissions?
- Can permissions be limited by user group, data source, record type, or action type?
- Can the agency enforce read-only mode?
- Are write, send, approve, trigger, execute, delete, or external communication capabilities separately approved and logged?

### 4. Integrations and Middleware

- What connectors, APIs, plugins, retrieval systems, automation tools, or middleware are used?
- Which integrations are read-only and which are write-capable?
- Can the AI feature send data to external systems or third-party services?
- How are failed actions, partial actions, and authorization errors handled?
- Can unused connectors be disabled?

### 5. Security Testing and Prompt Injection

- Has the vendor tested for direct and indirect prompt injection?
- Has the vendor tested untrusted content sources such as documents, emails, web pages, tickets, logs, applications, vendor submissions, or public comments?
- How does the system separate instructions, retrieved content, user data, tool outputs, and system prompts?
- What controls prevent untrusted content from triggering tool use or data disclosure?
- Are test results, summaries, or attestations available to the agency?

### 6. Logging, Monitoring, and Auditability

- What logs are available to the agency?
- Do logs show prompts, outputs, retrieval sources, tool calls, user identity, service identity, actions, approvals, and failures?
- Can logs be exported to the agency's monitoring or records systems?
- Are logs protected as sensitive records?
- Can the agency audit why an AI output or action occurred?

### 7. Official Records and External Communications

- Can AI outputs become official records?
- Can the AI feature draft, send, route, or publish communications to residents, applicants, vendors, partner agencies, or the public?
- Can the agency require human approval before external communications?
- Does the system preserve source traceability for generated summaries, notices, alerts, reports, and recommendations?
- How does the vendor support public records, discovery, audit, or evidentiary obligations?

### 8. Incident Response and Suspension

- How can the agency disable the AI feature quickly?
- Can the agency revoke connectors, tokens, service accounts, and write permissions without disrupting unrelated systems?
- What incident notification commitments apply to AI-related data exposure, unauthorized action, model failure, prompt injection, or vendor compromise?
- Does the vendor provide a rollback process for AI-generated actions or records?
- Are support timelines defined for high-impact failures?

### 9. Subcontractors and Supply Chain

- Which subcontractors, model providers, infrastructure providers, and managed service providers support the AI feature?
- Where is agency data processed and stored?
- Are subcontractor changes disclosed in advance?
- Are security vulnerabilities, model changes, material feature changes, and data-handling changes reported to the agency?
- Does the contract include flow-down obligations for privacy, security, incident notification, deletion, and audit support?

## Contract Clauses To Consider

- AI feature disclosure and change notification.
- Agency opt-out from model training and product improvement.
- Data retention, deletion, export, and return.
- Subcontractor disclosure and flow-down requirements.
- Security incident and AI failure notification.
- Prompt, output, log, embedding, and telemetry handling.
- Human approval for external communication and consequential action.
- Read-only default for pilots and Tier 3 deployments.
- Separate approval for write/action capabilities.
- Source traceability and audit log access.
- Right to disable AI features.
- Exit and transition support.

## Go / No-Go Triggers

### Proceed

- AI features are disclosed and can be disabled.
- Data use is documented and agency data is not used for training or product improvement without approval.
- Identity and permissions are least privilege and auditable.
- Integrations are inventoried and write/action capabilities are separately approved.
- Logs, source traceability, retention, and deletion are sufficient for the risk tier.
- Human approval exists for official records, external communications, and consequential actions.

### Pause

- Vendor cannot explain model, data, integration, or subcontractor boundaries.
- Agency data may be used for training or product improvement without clear opt-out.
- Logs are unavailable or insufficient for audit.
- AI features cannot be disabled.
- Write/action capabilities are bundled with read-only features.
- Prompt injection, data leakage, or excessive agency testing is not addressed.

### Do Not Proceed Without Exception

- Protected data is processed by unmanaged or unapproved AI features.
- The system can take consequential action without accountable human approval.
- The vendor cannot support incident notification, data deletion, or audit needs.
- Broad unsupervised permissions are required.
- The agency cannot stop, roll back, or monitor AI-enabled actions.

## Suggested Procurement Intake Question

Does the product, service, renewal, integration, or feature activation include AI capability that can process agency data, generate official work product, connect to agency systems, communicate externally, influence decisions, or take actions?

If yes, route the procurement through the AI Deployment Risk tiering model before approval.
