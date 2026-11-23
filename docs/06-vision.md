# Architecture Vision (TOGAF Preliminary and Phase A)

> **In brief.** The platform exists to give every unit one governed, auditable view of encroachment cases. This chapter sets the vision, objectives, scope, principles and value proposition that every later chapter traces back to.

## 6.1 Business context
Owners of linear infrastructure lose money, safety and regulatory standing when third parties damage or build over their assets. Handling each incident well means collecting evidence in the field, assessing the cost, recovering it from the violator, and, where the law requires, referring the case to a regulator. Today these steps usually live in separate systems, spreadsheets and paper files.

## 6.2 Problem statement
There is no unified way to register, manage and track encroachment cases. Work moves through disconnected systems and manual channels, producing fragmented data, limited visibility, slow handling, late or incomplete regulatory submissions, weak cost recovery and thin audit trails.

## 6.3 Architecture vision statement
> **One governed, auditable case platform, from field photo to closed case, that every business unit uses, that talks to the systems the organisation already owns, and that can be adapted to any country by configuration rather than redesign.**

## 6.4 Business objectives
| ID | Objective | Measured by |
|---|---|---|
| OBJ-1 | **Unified platform**: one platform and one data model across business units and subsidiaries | % of cases handled on the platform |
| OBJ-2 | **Operational efficiency**: cut manual effort and cycle time | Average days from registration to closure |
| OBJ-3 | **Data quality**: enforce mandatory data and evidence at each stage gate | Data-quality compliance rate |
| OBJ-4 | **Financial recovery**: raise claims on time and chase unpaid claims | Collection rate; days from approval to invoice |
| OBJ-5 | **Regulatory compliance**: validate readiness before submission, track decisions | % of submissions accepted first time |
| OBJ-6 | **Visibility and control**: real-time tracking and KPIs | Dashboard availability; SLA achievement rate |
| OBJ-7 | **Governance**: role-based access, delegated approvals, immutable audit trail | Audit findings closed on time |

## 6.5 Scope
| In scope | Out of scope |
|---|---|
| Case registration and evidence capture (desk and field) | Physical remediation works |
| Classification, routing and ownership | Issuing excavation permits (integration only) |
| Cost and lost-benefit assessment | Detailed UI design and low-level design |
| Approvals and workflow | Vendor selection and commercial terms |
| Financial claims, invoicing hand-off and collections | Replacing the finance ledger |
| Regulator submission, decision tracking and appeals | Detailed data-migration scripts |
| Dashboards, KPIs, notifications, audit trail | |

## 6.6 Stakeholders and concerns
The full register is in the Workbook (*Stakeholders*). In summary:

{{csv:stakeholders|cols=Stakeholder,Concern (TOGAF),Power,Interest,Engagement approach}}

## 6.7 Architecture principles
These principles follow the TOGAF principle format (name, statement, rationale, implications) and apply to every later chapter.

{{csv:principles|cols=ID,Domain,Name,Statement,Rationale}}

## 6.8 Value proposition
- **For the business**: faster recovery of costs, fewer missed regulatory deadlines, one version of the truth.
- **For field staff**: capture once on a phone, even offline, and never re-key.
- **For finance and legal**: claims, payments and appeals linked to the case with a full audit trail.
- **For executives**: live KPIs instead of month-end spreadsheets.
- **For architecture**: reuse of existing integration, identity, GIS and BI assets; a small custom core.

## 6.9 Constraints
- Data residency and sensitivity may require on-premise, private or in-country hosting.
- Regulator submission format and channel are set by the regulator, not by the organisation.
- The finance system stays the system of record for invoices and payments.
- Existing enterprise security standards apply without exception.

## 6.10 Architecture work statement and readiness
| Item | Status for a new adopter |
|---|---|
| Sponsor and business owner named | `[to confirm]` |
| Architecture governance (ARB) in place | `[to confirm]` |
| Data owners identified for each source system | `[to confirm]` |
| Regulator interface requirements known | `[to confirm]` |
| Budget envelope and delivery partner | `[to confirm]` |

## 6.11 High-level risks at vision stage
Low adoption in the field; regulator interface not ready; inconsistent processes between business units; poor-quality source data; security clearance delays. Mitigations are in the risk register (Chapter 15).
