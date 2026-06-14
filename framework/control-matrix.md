# Minimum Control Matrix

Version: 0.2
Date: 2026-06-14

## How To Use This Matrix

Apply the controls for the assigned tier and all lower tiers. A Tier 3 deployment, for example, should satisfy Tier 1, Tier 2, and Tier 3 controls.

## Control Matrix

| Control Area | Tier 1: Advisory | Tier 2: Internal Support | Tier 3: Sensitive or Integrated | Tier 4: High-Impact or Agentic | Tier 5: Prohibited or Exceptional |
| --- | --- | --- | --- | --- | --- |
| Use policy | Approved acceptable-use guidance | Office-specific usage rules | Formal deployment policy | Executive policy and exception process | Not allowed without exception |
| Data boundary | Public or non-sensitive only | Approved internal data only | Sensitive data classification and handling | Rights, safety, and mission impact review | Protected data use prohibited unless exception |
| Identity | Normal user access | Approved user group | Least-privilege service identity | Segregated privileged access and approval | No broad unsupervised identity access |
| Integrations | None | Controlled read-only sources preferred | Approved APIs/connectors and logs | Write/action connectors require executive approval | Broad unsupervised integrations prohibited |
| Human review | User reviews output | Required for internal use | Required before operational use | Required before consequential action | Mandatory exception-specific review |
| Source traceability | Not required unless cited externally | Recommended for internal knowledge use | Required for sensitive, legal, records, cyber, or operational use | Required for consequential decisions and official records | Required for exception package |
| Output validation | User-level review | Program-level review for shared work product | Validation against source records before operational use | Independent or supervisory validation before consequential use | Independent validation required before exception use |
| Official records | Avoid official-record reliance | Mark outputs as drafts until approved | Records/public disclosure review when outputs enter records | Legal/records review required for evidentiary, public safety, benefits, enforcement, grants, or procurement records | Not allowed unless exception defines records handling |
| External communications | Human sends after review | Human sends after program review | Approved templates and human release authority | Human approval required before resident, vendor, partner, public, or emergency communications | Autonomous external communication prohibited by default |
| Prompt injection | User training | Basic testing for untrusted inputs | Indirect prompt injection testing | Red-team testing before launch | Deployment paused unless mitigated |
| Data leakage | No sensitive inputs | Logging and retention review | Vendor data-use and log protection | Continuous monitoring and incident playbook | Unmanaged leakage risk prohibits use |
| Vendor assurance | Standard terms | Data handling confirmation | Security, privacy, incident, deletion terms | Enhanced audit and notification requirements | Senior procurement/legal exception |
| Monitoring | User feedback | Basic usage monitoring | Audit logs and issue tracking | Continuous monitoring, alerting, and review | Exception-specific monitoring plan |
| Rollback/kill switch | Not required beyond disabling access | Disable user access | Disable integration and revoke credentials | Kill switch, rollback, and incident response | Required before any exception |
| Approval | Office manager or policy owner | Program owner and security acknowledgement | CISO plus privacy/procurement as needed | Executive, legal, privacy, CISO, program owner | Senior exception authority |

## Minimum Viable Controls By Tier

### Tier 1

- Published acceptable-use guidance.
- User training on sensitive data restrictions.
- Human review before external release.
- No sensitive data and no system integrations.

### Tier 2

- Approved user group.
- Data boundary definition.
- Logging and retention review.
- Human review for work product.
- No autonomous action.

### Tier 3

- Formal risk assessment.
- CISO review.
- Privacy and procurement review when triggered.
- Least-privilege integration.
- Vendor data handling commitments.
- Audit logging.
- Prompt injection and data leakage testing.
- Source traceability for sensitive, legal, records, cyber, or operational outputs.
- Output validation against source material before operational use.

### Tier 4

- Executive authorization.
- Human approval for consequential actions.
- Red-team review.
- Continuous monitoring.
- Kill switch and rollback plan.
- Incident response playbook.
- Legal, privacy, civil liberties, and records review where applicable.
- Supervisory or independent validation before use in official records, external communications, or consequential decisions.
- Explicit approval for write-capable integrations and external communications.

### Tier 5

- Default decision is no deployment.
- Exception requires senior authorization.
- Exception must document mission need, legal basis, control compensations, monitoring, review period, and exit plan.

## Control Design Notes

The matrix intentionally prioritizes enforceable controls over broad aspirations. Public-sector agencies should be able to answer who approved the deployment, what data is allowed, what systems are connected, what permissions exist, what logs are available, and how the deployment can be stopped.

## Stress-Test Adjustments

The v1 scenario stress test showed that agencies need clear controls for deployments that begin as drafting or summarization but later affect official records, external communications, operational directives, or consequential decisions. This version adds explicit controls for source traceability, output validation, records handling, and external communications.
