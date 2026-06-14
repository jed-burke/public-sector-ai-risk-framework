# AI Deployment Risk and Public-Sector Adoption Framework

Version: 1.0 executive paper draft
Date: 2026-06-14

## Executive Summary

Public-sector organizations are adopting AI to improve productivity, analysis, service delivery, cybersecurity, emergency operations, and public engagement. For resource-constrained agencies, the pressure to adopt AI is arriving faster than the staffing, procurement, legal, privacy, and cybersecurity capacity needed to govern it.

This framework gives agency leaders a practical way to assess AI deployment risk before an AI tool is connected to sensitive data, identity systems, operational workflows, or public-facing decisions. It is designed for CISOs, homeland security officials, public safety leaders, CIOs, privacy officers, legal counsel, procurement officials, and executives who need a common decision model.

The core premise is simple: AI deployment risk is not only about the model. It is about the system around the model. A general-purpose AI assistant used to draft non-sensitive text is a different risk category from an AI tool connected to case records, emergency operations platforms, procurement workflows, cybersecurity telemetry, email, identity systems, or automated actions.

The framework therefore classifies AI uses by what the system can access, influence, and do.

## Why This Matters

Many public-sector agencies face a mismatch between AI adoption pressure and operational readiness. Staff may already be experimenting with public tools. Vendors may be adding AI features into platforms agencies already use. Program offices may see AI as a way to compensate for workforce shortages. Emergency and public safety teams may see immediate value in summarization, triage, and decision support.

Those benefits are real. So are the risks.

An AI deployment can expose sensitive public data, produce misleading outputs, embed vendor dependencies, expand attack surfaces, or allow a system to act with permissions that were never intended for autonomous or semi-autonomous use. These risks are especially acute when agencies rely on third-party platforms, middleware, plugins, unmanaged software-as-a-service tools, or legacy identity architectures.

Responsible adoption requires a lightweight but enforceable way to separate safe productivity uses from higher-risk deployments.

## Core Principle

AI deployment risk is system risk.

Risk increases when an AI system:

- Processes sensitive, protected, or operational data.
- Connects to non-public repositories or agency systems.
- Uses plugins, connectors, middleware, retrieval pipelines, or APIs.
- Operates with privileged identity, broad service accounts, or inherited user permissions.
- Influences rights, benefits, enforcement, public safety, emergency operations, or access to services.
- Sends, modifies, approves, triggers, or executes actions.
- Depends on opaque vendors, subcontractors, hosted models, or update channels.

The same AI model may be low risk in one deployment and high risk in another. Leaders should therefore assess the deployment context, not just the model name or vendor.

## Public-Sector Constraint Lens

This framework is designed for agencies that may not have mature AI governance teams. It assumes:

- Limited cybersecurity, privacy, legal, procurement, and records staff.
- Legacy systems and uneven data classification.
- Fragmented identity and access management.
- Heavy reliance on SaaS vendors, managed service providers, and integration platforms.
- Public records, privacy, civil liberties, evidentiary, and procurement obligations.
- Emergency operations or public safety contexts where speed can increase overreliance on AI output.
- Uneven AI literacy across departments.

The goal is not to create a burdensome approval process for every low-risk use. The goal is to give leaders clear triggers for when a use case needs additional scrutiny.

## Risk Tier Model

### Tier 1: Advisory Productivity Use

AI supports individual productivity using public or non-sensitive information. It has no access to sensitive data and no integrations with agency systems.

Examples:

- Drafting non-sensitive internal text.
- Summarizing public information.
- Brainstorming training materials.
- Formatting or editing non-sensitive documents.

Approval posture:

- Permit with acceptable-use guidance, basic training, and human review before external release.

### Tier 2: Internal Workflow Support

AI supports internal work using approved non-sensitive agency information. It may help staff search, summarize, draft, or organize material, but it does not make decisions or take actions.

Examples:

- Summarizing internal non-sensitive policy material.
- Searching an approved internal knowledge base.
- Drafting procedures from controlled internal templates.

Approval posture:

- Permit with defined data boundaries, approved user groups, logging and retention review, and human review.

### Tier 3: Sensitive Data or Operational Integration

AI processes sensitive data, connects to non-public repositories, or integrates with agency systems. It remains advisory or bounded, but its access creates meaningful cybersecurity, privacy, legal, records, or operational risk.

Examples:

- Summarizing public records request materials.
- AI-assisted cyber triage using internal telemetry.
- Retrieval over case files, HR records, procurement data, finance systems, or emergency management data.

Approval posture:

- Require formal risk assessment, CISO review, privacy and procurement review when triggered, least-privilege integration, vendor data handling review, prompt injection testing, data leakage testing, and audit logging.

### Tier 4: High-Impact or Agentic Action

AI influences consequential decisions or can take actions. This includes rights-impacting, safety-impacting, enforcement, emergency operations, privileged access, or write-capable deployments.

Examples:

- AI-assisted benefits eligibility recommendations.
- Public safety report drafting tied to evidentiary records.
- Emergency operations decision support.
- Cyber tools that can disable accounts, isolate hosts, or execute containment actions.
- Procurement agents that communicate with vendors or update official records.

Approval posture:

- Require executive authorization, CISO/legal/privacy/civil liberties review as applicable, human approval for consequential actions, red-team testing, continuous monitoring, kill switch, rollback process, and incident response plan.

### Tier 5: Prohibited or Exceptional Use

AI acts autonomously in consequential contexts, uses unmanaged sensitive data, bypasses required review, or operates with broad unsupervised permissions.

Examples:

- Autonomous denial of benefits or liberty-impacting action.
- Autonomous emergency dispatch or safety-critical decision without accountable human review.
- Uploading protected public data into unmanaged public AI tools.
- AI agents with broad unsupervised access to identity, administrative, investigative, or operational systems.

Approval posture:

- Do not deploy by default. Any exception requires senior authorization, legal basis, compensating controls, independent review, monitoring, time limit, and exit plan.

## Priority Risk Domains

### Identity and Access Management

AI systems should not inherit broad user privileges, administrator roles, or service accounts without review. Agencies should separate AI service identities from human users, apply least privilege, require multi-factor authentication for administrative access, prohibit shared credentials, and log AI-mediated access.

### Middleware and Third-Party Integrations

The integration layer can create more risk than the AI model. Agencies should inventory connectors, plugins, APIs, retrieval pipelines, and workflow tools; distinguish read-only access from write-capable access; monitor integration logs; and disable unused connectors.

### AI Supply Chain and Vendor Exposure

Agencies need visibility into model providers, hosting environments, plugins, subcontractors, training or product-improvement practices, update channels, incident notification terms, and data deletion commitments. Procurement should align vendor review requirements with the deployment tier.

### Prompt Injection and Untrusted Content

AI systems that process documents, emails, websites, forms, tickets, logs, or vendor-submitted content can be manipulated by hidden or adversarial instructions. Agencies should treat retrieved and user-provided content as untrusted, limit tool access after processing untrusted inputs, require human approval for sensitive actions, and test indirect prompt injection before deployment.

### Data Leakage

Sensitive data can leak through prompts, outputs, logs, conversation history, retrieval indexes, shared workspaces, vendor telemetry, or third-party integrations. Agencies should define approved data categories, restrict vendor training on agency data, protect logs as sensitive records, apply retention limits, and review outputs before release or operational use.

### Agentic Permissions

AI systems that can send, write, modify, approve, trigger, execute, or delete require stricter controls than advisory systems. Agencies should prefer read-only deployment first, require human approval for write actions, use bounded permissions, log every action, define rollback procedures, and maintain a kill switch.

## Minimum Governance Workflow

1. Intake: The program owner submits an AI use-case worksheet.
2. Triage: Security or a designated AI risk lead assigns the initial tier.
3. Review: Privacy, legal, procurement, records, civil liberties, and operational leaders review when triggered by tier or impact.
4. Mitigation: The system owner documents required controls and unresolved risks.
5. Approval: A named authority approves, approves with conditions, pauses, or prohibits deployment.
6. Monitoring: The owner tracks usage, logs, incidents, drift, user feedback, vendor changes, and control failures.
7. Reassessment: The tier is revisited when data, integrations, permissions, vendor terms, user groups, or operational purpose changes.

## Executive Decision Questions

Before approving deployment, leaders should be able to answer:

1. What specific task will the AI system perform?
2. What data will it process?
3. What systems will it connect to?
4. What identity, role, service account, or permissions will it use?
5. What decisions, records, workflows, or actions could it influence?
6. What could go wrong if the system is manipulated, inaccurate, unavailable, or over-trusted?
7. Who reviews outputs before they affect people, operations, records, or public communications?
8. What logs, monitoring, rollback, and incident response options exist?
9. What vendor, model, hosting, subcontractor, or integration dependencies are involved?
10. Who is accountable for approval, operation, oversight, and suspension?

## Recommended Adoption Path

Agencies should begin with low-risk, high-value use cases that do not process sensitive data or connect to operational systems. They should then mature toward higher-risk deployments only after establishing:

- Acceptable-use policy.
- Data boundary rules.
- AI use-case intake.
- Vendor and procurement review language.
- Logging and retention expectations.
- Least-privilege integration patterns.
- Human review standards.
- Incident response and suspension procedures.
- Executive approval paths for high-impact and agentic deployments.

## Bottom Line

AI can help public-sector organizations move faster, analyze more information, and support stretched teams. But unmanaged AI deployment can also create cybersecurity, privacy, legal, civil liberties, procurement, records, and operational risk.

The practical answer is not to block all AI use. It is to classify use cases by deployment risk, apply minimum controls by tier, and require stronger approval when AI touches sensitive data, operational systems, consequential decisions, privileged access, or autonomous action.
