# Red-Team Review

Date: 2026-06-14
Scope: AI Deployment Risk and Public-Sector Adoption Framework publication package

## Bottom Line

The framework is directionally strong. Its most important strength is that it treats AI deployment risk as system risk rather than model risk. The tiering model correctly escalates risk when AI touches sensitive data, operational systems, privileged identity, official records, external communications, consequential decisions, or autonomous action.

No publication-blocking issues were identified. The recommendations below are focused on strengthening operational usefulness for public-sector CISOs, procurement teams, and agency executives.

## Priority Findings

### 1. Procurement Risk Needs Its Own Review Artifact

Risk:

Many public-sector AI deployments will enter through SaaS upgrades, managed services, middleware, analytics platforms, case-management vendors, productivity suites, and security tools rather than as explicit "AI projects." Without procurement-specific questions, agencies may approve AI capabilities through normal software acquisition paths without understanding data use, subcontractors, model providers, telemetry, update practices, or opt-out rights.

Recommendation:

Add a vendor and procurement review addendum with mandatory questions for AI-enabled products and services.

Status:

Addressed through `13_Vendor_Procurement_Review_Addendum.md` and publication addendum deliverables.

### 2. One-Page Decision Tree Must Remain Strictly One Page

Risk:

The decision tree is intended as an intake tool. If it spills to two pages, users may miss the escalation rule or Tier 5 triggers.

Recommendation:

Maintain the decision tree as a single landscape page. If content grows, move explanations into the framework or addendum rather than expanding the field reference.

Status:

Corrected. The refreshed decision-tree PDF is now one page.

### 3. Prompt Injection Controls Should Emphasize Indirect Inputs

Risk:

Public-sector users may understand prompt injection as a chat prompt problem but miss indirect prompt injection through documents, web pages, emails, tickets, logs, grant applications, vendor submissions, public comments, and retrieved records.

Recommendation:

When briefing the framework, emphasize that untrusted content can manipulate AI behavior even when the user did not type malicious instructions.

Status:

Covered in the framework and should be reinforced in training or implementation notes.

### 4. Agentic Permissions Require Explicit "Read-Only First" Defaults

Risk:

AI agents connected to email, ticketing, identity, endpoint security, procurement, public records, or case systems can create outsized harm if they inherit write permissions too early.

Recommendation:

Require read-only deployment by default for Tier 3 pilots and separate approval for write, send, approve, trigger, execute, or delete actions.

Status:

Covered in the control checklist and should be reinforced in procurement language.

### 5. Official Records and External Communications Are Correctly Elevated

Risk:

AI-generated text can become consequential even when it is "only drafting" if it enters official records, resident communications, vendor messages, alerts, public notices, investigative material, or adjudicative files.

Recommendation:

Keep official-record and external-communication triggers in Tier 4 unless the use case is demonstrably low-impact and tightly bounded.

Status:

Covered and should remain a core differentiator of the framework.

## Additional Watch Items

- Require reassessment when a vendor silently adds AI features to an existing platform.
- Treat AI-generated summaries as suspect until source traceability is available.
- Clarify that human review must be meaningful, not merely a click-through approval.
- Ensure logs and prompts are treated as potentially sensitive records.
- Include a suspension path for AI tools that produce unsafe, biased, unsupported, or operationally unreliable outputs.

## Red-Team Result

The publication package is suitable for v1 use after adding the procurement addendum and keeping the decision tree to one page.
