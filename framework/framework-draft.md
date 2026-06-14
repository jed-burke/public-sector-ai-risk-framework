# AI Deployment Risk and Public-Sector Adoption Framework

Version: 0.2 working draft
Date: 2026-06-14

## 1. Purpose

This framework provides a practical method for assessing AI deployment risk in resource-constrained public-sector organizations. It is intended for CISOs, homeland security officials, public safety leaders, CIOs, privacy officers, legal counsel, procurement officials, and agency executives evaluating responsible AI adoption.

The framework focuses on applied deployment risk: what happens when AI tools are introduced into real agency environments with legacy systems, sensitive data, limited staffing, third-party services, and urgent operational demands.

## 2. Guiding Principle

AI deployment risk is not only model risk. It is system risk.

An AI tool that drafts public-facing text from non-sensitive information may be low risk. The same model connected to email, identity systems, case records, emergency operations platforms, procurement workflows, or investigative databases may become high risk because of what it can access, influence, expose, or trigger.

## 3. Public-Sector Constraint Lens

This framework assumes many agencies operate with:

- Limited cybersecurity, privacy, legal, and procurement staff.
- Legacy identity and access management.
- Siloed data systems and inconsistent data classification.
- Public records, privacy, civil liberties, and evidentiary obligations.
- Emergency operations and public safety pressure.
- Heavy reliance on vendors, managed service providers, SaaS platforms, and middleware.
- Uneven AI literacy across departments.
- Limited budget for dedicated AI governance tooling.

The framework therefore emphasizes minimum viable controls, decision clarity, and realistic approval pathways.

## 4. Deployment Risk Domains

### 4.1 Identity and Access Management

Key concern: AI systems may inherit or misuse permissions that were designed for humans, administrators, service accounts, or legacy applications.

Assessment questions:

- What user, role, service account, or API identity does the AI system use?
- Can the AI system access files, email, databases, case records, command systems, or administrative consoles?
- Are permissions scoped to the use case?
- Is privileged access separated from normal user activity?
- Are AI actions attributable to a human sponsor, service identity, and system log?

Minimum control direction:

- Use least privilege.
- Separate human and AI service identities.
- Require multi-factor authentication for administrative access.
- Prohibit shared credentials.
- Log AI-mediated access and actions.

### 4.2 Middleware and Third-Party Integrations

Key concern: The integration layer may create more risk than the AI model itself.

Assessment questions:

- What connectors, plugins, APIs, retrieval systems, or workflow tools are attached?
- Can the integration read from or write to agency systems?
- Can it send information to external services?
- Who maintains the connector?
- How are errors, malicious inputs, and authorization failures handled?

Minimum control direction:

- Inventory every integration.
- Separate read-only and write-capable connections.
- Require explicit approval for external data transfer.
- Monitor integration logs.
- Disable unused connectors.

### 4.3 AI Supply Chain and Vendor Exposure

Key concern: Agencies may depend on vendors, models, subcontractors, hosted services, training data, plugins, or update channels they cannot inspect.

Assessment questions:

- Who provides the model, application, hosting, integration, and support?
- Is agency data used for training or product improvement?
- Are subcontractors involved?
- Are model or system updates documented?
- Are security incidents, vulnerabilities, and data handling practices contractually reportable?

Minimum control direction:

- Require vendor data-use commitments.
- Require security, privacy, and incident notification clauses.
- Ask for model, application, integration, and hosting boundaries.
- Include exit and data deletion requirements.
- Align procurement with agency risk tiering.

### 4.4 Prompt Injection and Untrusted Content

Key concern: AI systems that process untrusted content can be manipulated by instructions embedded in documents, websites, emails, records, tickets, or retrieved text.

Assessment questions:

- Does the AI system ingest external or user-submitted content?
- Can retrieved content influence system behavior?
- Can the AI tool access other systems after reading untrusted content?
- Are instructions, data, and tool outputs separated?
- Is there a human review step before sensitive actions?

Minimum control direction:

- Treat retrieved and user-provided content as untrusted.
- Limit tool access after processing untrusted inputs.
- Require human approval for sensitive actions.
- Use output validation for structured actions.
- Test indirect prompt injection scenarios before deployment.

### 4.5 Data Leakage

Key concern: Sensitive agency data may leak through prompts, logs, model outputs, retrieval indexes, shared workspaces, vendor telemetry, or third-party integrations.

Assessment questions:

- What data classifications can the AI system process?
- Are prompts and outputs logged?
- Who can view logs and conversation history?
- Is sensitive data retained, indexed, or reused?
- Can outputs reveal protected information, investigative details, or operational plans?

Minimum control direction:

- Define approved and prohibited data categories.
- Disable or restrict vendor training on agency data.
- Apply retention limits.
- Protect logs as sensitive records.
- Require human review before public release or operational use.

### 4.6 Agentic Permissions and Automated Action

Key concern: AI systems that can take actions create operational risk beyond ordinary advisory tools.

Assessment questions:

- Can the AI system send messages, modify records, create tickets, initiate purchases, update cases, trigger workflows, or execute code?
- Can it act without human approval?
- Are actions reversible?
- Is there a kill switch?
- Can agency staff audit what the AI did and why?

Minimum control direction:

- Require approval for write actions.
- Start with read-only deployment where possible.
- Use transaction limits and bounded permissions.
- Log every action.
- Define rollback, suspension, and incident response procedures.

### 4.7 Official Records and External Communications

Key concern: AI outputs that become official records, public communications, notices, alerts, procurement communications, evidentiary material, or operational directives can create legal, records, public trust, and mission risk even when the AI system does not make a final decision.

Assessment questions:

- Could the AI output become part of an official record?
- Could the output be sent to residents, applicants, vendors, partner agencies, or the public?
- Could the output affect evidentiary material, procurement integrity, grant review, benefits, enforcement, or emergency response?
- Can the agency trace the output back to source material?
- Who approves the output before it is used externally or entered into an official system?

Minimum control direction:

- Treat AI outputs as drafts until approved.
- Require source traceability for sensitive, legal, records, cyber, public safety, and operational outputs.
- Require human approval before external communication.
- Require legal, records, or program review when outputs become official records.
- Prohibit unsupported factual additions in evidentiary or rights-impacting contexts.

## 5. Deployment Risk Tiering Model

### Tier 1: Advisory Productivity Use

Examples:

- Drafting internal non-sensitive text.
- Summarizing public information.
- Brainstorming training materials.
- Formatting non-sensitive documents.

Required posture:

- Approved use policy.
- Basic user training.
- No sensitive data.
- No system integrations.
- Human review before external release.

### Tier 2: Internal Workflow Support

Examples:

- Summarizing internal non-sensitive records.
- Helping staff search approved knowledge bases.
- Drafting internal operating procedures.
- Creating first drafts from controlled agency material.

Required posture:

- Data boundary definition.
- Approved user group.
- Logging and retention review.
- Human review.
- No autonomous action.

### Tier 3: Sensitive Data or Operational Integration

Examples:

- Processing protected citizen data.
- Connecting to case management, records, finance, procurement, HR, or emergency management systems.
- Retrieval over non-public agency repositories.
- AI-assisted cyber triage using internal telemetry.
- AI outputs that require source traceability before operational use.

Required posture:

- Formal risk assessment.
- CISO and privacy review.
- Least-privilege integration design.
- Vendor data handling review.
- Prompt injection and data leakage testing.
- Audit logging.

### Tier 4: High-Impact or Agentic Action

Examples:

- AI systems that recommend or initiate actions affecting rights, benefits, enforcement, safety, emergency response, or public access to services.
- AI agents that can write records, send communications, trigger workflows, execute code, or change operational state.
- AI connected to privileged identity or administrative tooling.
- AI outputs that may become official records, external communications, evidentiary material, or operational directives in consequential contexts.

Required posture:

- Executive authorization.
- Legal, privacy, civil liberties, and security review.
- Human-in-the-loop approval for consequential actions.
- Red-team testing.
- Continuous monitoring.
- Kill switch and rollback plan.
- Incident response playbook.

### Tier 5: Prohibited or Exceptional Use

Examples:

- Autonomous denial of benefits, liberty-impacting actions, enforcement actions, emergency dispatch decisions, or safety-critical decisions without accountable human review.
- Unapproved upload of protected data into public or unmanaged AI systems.
- AI use that bypasses procurement, records, privacy, or security requirements.
- AI agents with broad unsupervised access to identity, administrative, investigative, or operational systems.

Required posture:

- Do not deploy by default.
- Require documented exception, senior authorization, legal review, and independent risk review.

## 6. Decision Questions For Leaders

Before approving an AI deployment, leaders should be able to answer:

1. What specific task will the AI system perform?
2. What data will it process?
3. What systems will it connect to?
4. What permissions will it have?
5. What decisions or actions could it influence?
6. What could go wrong if it is manipulated or inaccurate?
7. Who reviews outputs before they affect people, operations, or records?
8. What logs, monitoring, and rollback options exist?
9. What vendor or third-party dependencies are involved?
10. Could the output become an official record, public communication, adjudicative input, or operational directive?
11. Who is accountable for approval, operation, and incident response?

## 7. Minimum Governance Model

For resource-constrained agencies, the governance process should be lightweight but enforceable:

- Intake: Program owner submits an AI use-case worksheet.
- Triage: CISO or designated security lead assigns risk tier.
- Review: Privacy, legal, procurement, and operational leaders review when triggered by tier.
- Approval: Named authority approves deployment based on tier.
- Monitoring: System owner tracks logs, incidents, drift, and user feedback.
- Reassessment: Risk tier is revisited when data, integrations, permissions, vendor terms, or use case changes.

## 8. Practical Adoption Rule

Start with low-risk, high-value productivity uses that do not process sensitive data or connect to operational systems. Expand only after the agency has a tested intake process, approved data boundaries, vendor review language, logging expectations, and a clear escalation path for higher-risk deployments.
