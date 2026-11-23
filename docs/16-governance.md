# Implementation Governance and Change Management (TOGAF Phases G and H)

> **In brief.** Control after the decision: governance, RACI, architecture contract, compliance checks, KPIs and managed change.

## 16.1 Governance structure
| Body | Purpose | Cadence | Decides |
|---|---|---|---|
| Steering group | Direction, funding, benefits | Monthly | Scope, budget, gate approvals |
| Architecture review board (ARB) | Design authority and compliance | Fortnightly in build | HLDD, ADRs, deviations |
| Data governance council | Data ownership and quality | Monthly then quarterly | Definitions, classification, retention |
| Change advisory board | Production change control | Weekly in run | Releases, emergency changes |
| BA guild or practice | Standards and peer review for requirements | Fortnightly | Templates, quality criteria |

## 16.2 Roles and responsibilities (RACI)
R responsible, A accountable, C consulted, I informed.

{{csv:raci}}

## 16.3 Architecture contract
Before build, the delivery team and architecture sign a contract that fixes: scope; deliverables and acceptance criteria; the architecture they must comply with; the deviation process; the review dates; and the measures of success. Deviations need an approved ADR.

## 16.4 Compliance review checklist
Run at each gate and before go-live.

| Area | Question |
|---|---|
| Requirements | Does every built feature trace to an approved requirement? |
| Principles | Is any principle breached? If so, is there an approved deviation? |
| Data | Are owners, steward, classification and retention set for every entity? |
| Integration | Do all exchanges go through the integration layer, with owner and error handling? |
| Security | Are NFR security controls tested and signed off? |
| Configuration | Are rules, SLAs and cost tables under change control? |
| Operations | Are monitoring, backup, DR and runbooks in place and tested? |
| Documentation | Are artefacts current in the repository? |

## 16.5 Architecture decision register
Decisions are recorded once, with context, options and rationale, and are never deleted: they are superseded.

{{csv:adr}}

## 16.6 KPI catalogue
{{csv:kpis}}

## 16.7 Change management (TOGAF Phase H)
**Triggers for change:** new regulator rule, new case type, new business unit, product end-of-support, KPI breach, audit finding, technology shift.

**Process:** raise a change request in the repository → impact assessed (scope, data, cost, risk, traceability) → ARB or council decision → update requirements, models, ADRs and tests in one pull request → release.

| Change size | Authority |
|---|---|
| Configuration (rule, rate, checklist) | Process owner, tested |
| Minor (new report, field) | Business owner and architect |
| Major (new interface, new case type, new platform) | ARB, steering group |
| Emergency | Change advisory board, reviewed after |

## 16.8 Requirements change log
| Field | Content |
|---|---|
| Change ID | CR-nnn |
| Requirement(s) affected | IDs |
| Reason and source | Regulator, audit, user, risk |
| Impact | Scope, data entities, interfaces, cost, schedule, risk |
| Decision | Approved, rejected, deferred |
| Decided by and date | Role, date |

## 16.9 Continuous improvement
Quarterly review of KPIs against targets, data-quality trend, user feedback, change volume. Findings become backlog items, ADR updates or training changes.
