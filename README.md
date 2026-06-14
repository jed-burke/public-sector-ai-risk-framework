# Public-Sector AI Deployment Risk Framework

Practical framework for assessing AI deployment risk in resource-constrained public-sector organizations.

This project translates AI security, governance, procurement, and operational risk patterns into executive-ready guidance for CISOs, homeland security officials, public safety leaders, procurement officials, privacy/legal teams, and agency executives evaluating responsible AI adoption.

## Purpose

AI deployment risk is not only about the model. It is about the system around the model:

- What data the AI system can access.
- What systems it connects to.
- What identity or permissions it uses.
- Whether outputs affect official records, public communications, or consequential decisions.
- Whether the system can write, send, approve, trigger, execute, or otherwise act.
- Whether vendor, model, middleware, and supply-chain boundaries are visible and governable.

The framework helps public-sector organizations classify AI use cases, apply minimum controls, and decide when a deployment should proceed, pause, or require senior exception review.

## Deliverables

Publication-ready files are available in [`docs/`](docs/):

- Executive paper
- One-page AI deployment decision tree
- CISO control checklist
- Vendor and procurement review addendum

Markdown source files are available in [`framework/`](framework/):

- Framework draft
- Assessment worksheet
- Control matrix
- Public-sector scenario pack
- Red-team review
- Citation/source mapping
- Vendor and procurement addendum

## Risk Tier Model

| Tier | Deployment Type | Approval Posture |
| --- | --- | --- |
| Tier 1 | Advisory productivity use | Permit with acceptable-use guidance, basic training, and human review. |
| Tier 2 | Internal workflow support | Permit with approved data boundaries, approved users, logging review, and human review. |
| Tier 3 | Sensitive data or operational integration | Require formal assessment, CISO review, least privilege, vendor review, testing, and audit logging. |
| Tier 4 | High-impact or agentic action | Require executive authorization, human approval, red-team testing, monitoring, kill switch, and incident response. |
| Tier 5 | Prohibited or exceptional use | Do not deploy by default; require senior exception review and documented compensating controls. |

## Priority Risk Areas

- Identity and access management
- Middleware and third-party integrations
- AI supply-chain and vendor exposure
- Prompt injection and untrusted content
- Data leakage through prompts, logs, retrieval, and outputs
- Agentic permissions and automated action
- Official records and external communications
- Procurement and vendor contract risk

## Source Anchors

This framework is informed by:

- NIST AI Risk Management Framework
- OMB M-24-10, *Advancing Governance, Innovation, and Risk Management for Agency Use of Artificial Intelligence*
- NIST Cybersecurity Framework 2.0
- OWASP Top 10 for Large Language Model Applications
- CISA AI and Secure-by-Design guidance

See [`framework/citations.md`](framework/citations.md) for source mapping.

## Suggested Resume Bullet

Developed a public-sector AI deployment risk framework translating AI security, governance, and procurement risks into executive-ready guidance, including tiered risk classification, CISO control checklist, decision tree, red-team review, and vendor procurement addendum.

## Disclaimer

This project is provided as general risk-management guidance. It is not legal advice, procurement advice, or a substitute for review by agency counsel, privacy officials, procurement officials, security officials, or other responsible authorities.

## License

Licensed under the Creative Commons Attribution 4.0 International License. See [`LICENSE.md`](LICENSE.md).
