# Public-Sector Scenario Pack

Version: 0.1
Date: 2026-06-14

## Scenario 1: Internal Policy Drafting Assistant

Description:

An agency wants to let staff use an AI assistant to draft internal policy memos using public information and non-sensitive internal templates.

Likely tier:

- Tier 1 or Tier 2, depending on whether internal non-sensitive documents are used.

Primary concerns:

- Staff may paste sensitive data.
- Generated text may be inaccurate or unsupported.
- Outputs may be mistaken for approved agency policy.

Minimum controls:

- Acceptable-use guidance.
- Sensitive data prohibition.
- Human review.
- Label outputs as drafts until approved.

## Scenario 2: Public Records Request Summarization

Description:

A records office wants to use AI to summarize large sets of potentially responsive documents.

Likely tier:

- Tier 3.

Primary concerns:

- Sensitive or exempt information may be exposed.
- AI may miss legally relevant material.
- Logs and prompts may become records.
- Vendor storage and retention may create disclosure risk.

Minimum controls:

- Legal and records review.
- Data handling restrictions.
- Human review of all release decisions.
- Protected logs and retention controls.
- Vendor data-use restrictions.

## Scenario 3: Emergency Operations Briefing Support

Description:

An emergency management office wants AI to summarize weather alerts, incident reports, road closures, shelter status, and resource needs during an active event.

Likely tier:

- Tier 3 if advisory only.
- Tier 4 if connected to operational systems or action workflows.

Primary concerns:

- Wrong or stale output could affect safety.
- Integrated data sources may include sensitive operational details.
- AI-generated recommendations could be over-trusted under time pressure.

Minimum controls:

- Clear advisory-only label unless explicitly approved otherwise.
- Source citation or source traceability.
- Human approval for operational decisions.
- Monitoring during activation.
- Fallback process if the AI system fails.

## Scenario 4: Public Safety Report Drafting

Description:

A public safety agency wants AI to draft incident reports from officer notes, body-worn camera transcripts, dispatch data, and records management system entries.

Likely tier:

- Tier 3 or Tier 4.

Primary concerns:

- Evidence integrity.
- Civil liberties and due process.
- Sensitive criminal justice data.
- Hallucinated facts.
- Auditability and public records obligations.

Minimum controls:

- Strict human authorship and review.
- Source traceability.
- Audit logs.
- Policy prohibiting unsupported factual additions.
- Legal and records review.
- Controls against vendor training on agency data.

## Scenario 5: Benefits Casework Assistant

Description:

A human services agency wants AI to summarize case files and recommend next steps for benefits eligibility staff.

Likely tier:

- Tier 4 if recommendations influence benefits decisions.

Primary concerns:

- Rights-impacting outcomes.
- Protected personal data.
- Bias or incomplete case interpretation.
- Overreliance by staff.

Minimum controls:

- Human decision authority.
- Legal, privacy, and civil rights review.
- Bias and accuracy testing.
- Clear explanation of source records used.
- Appeal and correction process.
- Monitoring for disparate impact.

## Scenario 6: Cyber Triage Copilot

Description:

A small agency wants AI to summarize alerts, correlate endpoint logs, draft incident tickets, and recommend containment steps.

Likely tier:

- Tier 3 if advisory and read-only.
- Tier 4 if it can isolate hosts, disable accounts, change firewall rules, or execute scripts.

Primary concerns:

- Privileged access abuse.
- Incorrect containment actions.
- Exposure of security telemetry.
- Prompt injection through logs, tickets, or external threat intel.

Minimum controls:

- Read-only default.
- Human approval for containment.
- Least-privilege service identity.
- Audit logs.
- Prompt injection testing using untrusted indicators and ticket text.
- Kill switch for action connectors.

## Scenario 7: Grant Review Support

Description:

An agency wants AI to summarize grant applications and flag potential compliance issues.

Likely tier:

- Tier 2 or Tier 3 for summarization.
- Tier 4 if outputs materially influence awards without robust human review.

Primary concerns:

- Fairness and transparency.
- Confidential applicant information.
- Records and protest risk.
- Undisclosed scoring influence.

Minimum controls:

- Human scoring authority.
- Disclosure and records review.
- Prohibit autonomous ranking unless formally approved.
- Validate summaries against source material.
- Monitor consistency across applicants.

## Scenario 8: AI Agent for Procurement Workflow

Description:

An agency wants an AI agent to draft solicitations, email vendors, compare bids, update procurement records, and route approvals.

Likely tier:

- Tier 4, with some actions potentially Tier 5 unless tightly controlled.

Primary concerns:

- Unauthorized communications.
- Procurement integrity.
- Vendor manipulation through submitted content.
- Data leakage.
- Excessive agency through workflow permissions.

Minimum controls:

- Human approval before external communications.
- Read-only bid analysis unless separately approved.
- Segregated procurement role permissions.
- Prompt injection testing against vendor-submitted documents.
- Full audit trail.
- Legal and procurement review.
