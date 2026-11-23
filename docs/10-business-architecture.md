# Business Architecture (TOGAF Phase B)

> **In brief.** The business is described as capabilities, one end-to-end value stream, services and rules. Read this chapter to see what the organisation must be able to do, independent of any system.

## 10.1 Motivation model
Drivers lead to goals, goals to objectives, objectives to measurable outcomes.

| Driver | Goal | Objective | Outcome measure |
|---|---|---|---|
| Asset safety and service continuity | Prevent and deter third-party damage | OBJ-1, OBJ-6 | Repeat-violation rate; incidents per 100 km |
| Cost leakage | Recover restoration and lost-benefit costs | OBJ-4 | Collection rate; outstanding balance |
| Regulatory accountability | Submit complete cases on time | OBJ-5 | First-time acceptance rate |
| Operational inefficiency | Remove re-keying and hand-offs | OBJ-2, OBJ-3 | Cycle time; error rate |
| Transparency and audit | Prove who did what and when | OBJ-7 | Audit findings |

## 10.2 Business capability map
Capabilities describe *what* the organisation does, independent of who or which system does it. Maturity is scored 1 (ad hoc) to 5 (optimised).

{{csv:capabilities|cols=L1 domain,L2 capability,Description,Target maturity (1-5)}}

## 10.3 Value stream
The value stream *Resolve an encroachment* has eight stages. Each stage has an entry criterion, a value item and an exit criterion.

{{img:flow.png|Figure 2.1 – Case lifecycle (to-be value stream)}}

| Stage | Entry criterion | Value created | Exit criterion |
|---|---|---|---|
| 1 Detect and register | Activity observed or reported | Evidence and location captured | Mandatory fields complete |
| 2 Validate and route | Case registered | Right owner and queue | Owner accepts |
| 3 Assess cost | Case validated | Restoration and lost-benefit cost | Cost approved |
| 4 Review and approve | Assessment ready | Authorised decision | Approval recorded |
| 5 Issue claim | Violation approved | Invoice raised | Invoice reference stored |
| 6 Collect | Invoice issued | Cash recovered | Settled or period expired |
| 7 Regulatory submission | Case complete and, if required, claim unpaid | Complete package submitted | Reference acknowledged |
| 8 Decision and closure | Decision received | Outcome applied | Case closed |

## 10.4 Business services
| Service | Consumer | Provider |
|---|---|---|
| Report an encroachment | Field staff, public, other units | Case platform |
| Assess and approve | Approvers | Case platform |
| Issue and collect claims | Finance, Collections | Platform plus finance system |
| Regulatory submission and tracking | Regulatory Affairs | Platform plus regulator channel |
| Management insight | Executives | Platform BI |

## 10.5 Roles and responsibilities
{{csv:stakeholders|cols=Stakeholder,Role in change}}

## 10.6 Business rules catalogue
Rules are separated from requirements so they can be changed by configuration. Each has an ID, an owner and a source.

{{csv:business_rules|cols=ID,Rule,Type,Source,Enforced by}}

## 10.7 Current and future state
| Dimension | Current state (typical) | Future state |
|---|---|---|
| Systems | Several disconnected tools | One platform, one data model |
| Data entry | Manual, repeated | Validated once, mobile and offline |
| Integration | Point to point or none | Central integration layer |
| Reporting | Different figures per unit | One KPI set, live dashboards |
| Approvals | Paper and e-mail | Role-based workflow with SLA escalation |
| Audit | Reconstructed after the fact | Immutable audit trail |

## 10.8 Organisation impact
New or changed roles: *Case Creator* (field), *Data Reviewer*, *Final Approver*, *Platform Administrator*, *Data Steward for encroachment data*. Details are in Chapter 16 (Change Management).
