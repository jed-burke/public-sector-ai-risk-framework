# AI Deployment Assessment Worksheet

Version: 0.2
Date: 2026-06-14

## 1. Use-Case Intake

| Field | Response |
| --- | --- |
| Proposed AI use case |  |
| Sponsoring office |  |
| Business owner |  |
| Technical owner |  |
| Intended users |  |
| Public-facing, internal, or restricted use |  |
| Proposed vendor or platform |  |
| Desired launch date |  |

## 2. Mission Purpose

| Question | Response |
| --- | --- |
| What problem does this solve? |  |
| What decision, workflow, or service will it support? |  |
| What happens if the AI system is unavailable? |  |
| What happens if the AI output is wrong? |  |

## 3. Data Exposure

Mark all that apply.

| Data Type | Yes/No | Notes |
| --- | --- | --- |
| Public information only |  |  |
| Internal non-sensitive information |  |  |
| Personally identifiable information |  |  |
| Protected health, benefits, education, or justice data |  |  |
| Public safety or emergency operations data |  |  |
| Investigative, intelligence, or law enforcement-sensitive data |  |  |
| Cybersecurity telemetry or incident data |  |  |
| Credentials, secrets, tokens, or privileged system information |  |  |

## 4. System Access and Integrations

| Question | Yes/No | Notes |
| --- | --- | --- |
| Does the AI system connect to agency repositories? |  |  |
| Does it connect to email, chat, or collaboration platforms? |  |  |
| Does it connect to case, records, dispatch, finance, HR, or procurement systems? |  |  |
| Does it connect to identity or access management systems? |  |  |
| Does it use plugins, connectors, middleware, APIs, or retrieval pipelines? |  |  |
| Can it send data to external services? |  |  |
| Can it write, modify, delete, send, approve, or trigger actions? |  |  |

## 5. Human Oversight

| Question | Yes/No | Notes |
| --- | --- | --- |
| Are outputs reviewed before use? |  |  |
| Is review required before public release? |  |  |
| Is review required before operational action? |  |  |
| Can users override or reject AI output? |  |  |
| Is there a named accountable official? |  |  |

## 6. Decision, Records, and Communication Impact

| Question | Yes/No | Notes |
| --- | --- | --- |
| Could the AI output become part of an official record? |  |  |
| Could the AI output be used in public communications, notices, alerts, or advisories? |  |  |
| Could the AI output influence benefits, eligibility, enforcement, public safety, emergency response, grants, procurement, or access to services? |  |  |
| Could the AI output affect evidentiary material, investigative records, audit findings, or legal positions? |  |  |
| Can the AI system communicate externally with residents, applicants, vendors, partner agencies, or the public? |  |  |
| Is source traceability required to validate the output? |  |  |

## 7. Vendor and Supply Chain

| Question | Yes/No | Notes |
| --- | --- | --- |
| Has the vendor disclosed data handling practices? |  |  |
| Is agency data used for training or product improvement? |  |  |
| Are subcontractors or third-party model providers involved? |  |  |
| Are model, application, and hosting boundaries documented? |  |  |
| Are incident notification requirements included? |  |  |
| Are data deletion and exit terms included? |  |  |

## 8. Initial Risk Tier

Select the highest applicable tier.

| Trigger | Tier |
| --- | --- |
| No sensitive data, no integrations, advisory use only | Tier 1 |
| Internal non-sensitive workflow support with controlled data | Tier 2 |
| Sensitive data, non-public repositories, operational integration, vendor-hosted agency data, or source traceability required | Tier 3 |
| Rights, safety, enforcement, emergency operations, privileged access, external communication, official records, or agentic action | Tier 4 |
| Autonomous consequential action, unmanaged sensitive data upload, or broad unsupervised permissions | Tier 5 |

Initial tier:

Rationale:

## 9. Required Review

| Review Area | Required? | Reviewer | Completion Date |
| --- | --- | --- | --- |
| CISO/security |  |  |  |
| Privacy |  |  |  |
| Legal/civil liberties |  |  |  |
| Procurement/vendor |  |  |  |
| Records/public disclosure |  |  |  |
| Program executive |  |  |  |

## 10. Required Control Decisions

| Control Decision | Required? | Notes |
| --- | --- | --- |
| Approved data categories documented |  |  |
| Prohibited data categories documented |  |  |
| Source traceability required |  |  |
| Output validation required |  |  |
| Human approval required before official record use |  |  |
| Human approval required before external communication |  |  |
| Human approval required before operational or consequential action |  |  |
| Read-only deployment required |  |  |
| Write/action permissions approved |  |  |
| Kill switch or disablement process documented |  |  |
| Reassessment date or trigger documented |  |  |

## 11. Approval Decision

| Decision | Notes |
| --- | --- |
| Approved |  |
| Approved with conditions |  |
| Returned for mitigation |  |
| Paused |  |
| Prohibited or exception required |  |

Approval authority:

Date:

Required reassessment triggers:

- Data category changes.
- New integration or connector.
- Expanded user group.
- Added write/action capability.
- Added external communication capability.
- Output begins to influence official records, adjudication, public communications, or operational directives.
- Vendor term change.
- Security incident or material failure.
- Use case expands into rights, safety, enforcement, emergency, or operational decision support.
