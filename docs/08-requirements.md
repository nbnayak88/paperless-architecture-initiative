# Requirements Specification (BABOK and TOGAF Requirements Management)

> **In brief.** The requirement register is the contract between business and delivery. Each requirement is typed, prioritised, testable and traced to an objective.

Requirements are held as data: one register, filtered here by type. The same register is browsable, sortable and searchable in the **Workbook**.

## 8.1 How to read the register
| Column | Meaning |
|---|---|
| ID | Stable identifier; never reused |
| BABOK class | Business, Stakeholder, Functional or Non-functional or Transition |
| MoSCoW | Must, Should, Could |
| Acceptance criteria | Measurable test of "done" |
| Realised by | Capability or component that delivers it |
| TOGAF ADM phase | Phase where the requirement is realised |
| DMBOK area | Data management area it touches, where relevant |
| Status | Draft, In review, Approved, Retired |

Values in [square brackets] are placeholders to set locally.

## 8.2 Business requirements
What the organisation must achieve. These trace to the objectives in Chapter 6.

{{csv:requirements|filter=BABOK class:Business|cols=ID,Requirement,MoSCoW,Acceptance criteria,Realised by}}

## 8.3 Stakeholder requirements
Written as user stories ("As a ..., I want ..., so that ...") so the need and its reason are both visible.

{{csv:requirements|filter=BABOK class:Stakeholder|cols=ID,Requirement,MoSCoW,Acceptance criteria}}

## 8.4 Solution requirements: functional
{{csv:requirements|filter=BABOK class:Functional|cols=ID,Requirement,MoSCoW,Acceptance criteria,Realised by,DMBOK area}}

## 8.5 Solution requirements: non-functional
{{csv:requirements|filter=BABOK class:Non-functional|cols=ID,Requirement,MoSCoW,Acceptance criteria,Realised by,DMBOK area}}

## 8.6 Transition requirements
{{csv:requirements|filter=BABOK class:Transition|cols=ID,Requirement,MoSCoW,Acceptance criteria,Realised by}}

## 8.7 Process catalogue
{{csv:processes}}

## 8.8 Use-case view (summary)
| Use case | Actor | Trigger | Main flow | Outcome |
|---|---|---|---|---|
| Register encroachment | Field officer / case creator | Activity detected | Capture location, photos, parties; save draft; submit | Case created with owner and queue |
| Review and approve | Reviewer, approver | Case submitted | Check completeness; return or approve | Approved case |
| Assess cost | Case owner, finance | Case approved | Apply rate tables; generate forms | Cost assessment approved |
| Issue claim | Finance | Violation approved | Send claim to finance system; store reference | Invoice raised |
| Collect | Collections | Invoice issued | Track payment; escalate on expiry | Settled or escalated |
| Submit to regulator | Final approver | Readiness passed | Assemble package; submit; store reference | Acknowledged submission |
| Track decision and appeal | Regulatory affairs, legal | Decision received | Apply outcome; notify legal on appeal | Case closed |
| Monitor | Executive | Any time | Open dashboard; drill down | Decisions on facts |

## 8.9 Reporting and notification requirements
KPIs and their definitions are in the KPI catalogue (Chapter 16). Notifications are configured per event and role; channels are in-app, email and SMS.

| Event | Recipient | Trigger |
|---|---|---|
| New case created | Encroachment team | Case created |
| Case assigned | Assigned user | Assignment |
| Mandatory data missing | Case creator | Validation failure |
| Approval required or completed | Approver or case owner | Approval requested or decided |
| Ready for billing | Finance | Case approved for financial processing |
| Invoice issued | Collections, finance | Invoice posted |
| Payment overdue | Collections, regulatory affairs | Collection period expired |
| Payment received | Finance, collections, owner | Payment posted |
| Ready for regulator submission | Authorised submitter | Readiness checklist passed |
| Regulator decision received | Case owner and stakeholders | Status updated |
| Appeal raised | Legal | Appeal initiated |
| Case closed | Stakeholders | Financial and operational closure |

## 8.10 Assumptions, constraints and dependencies
**Assumptions** (with fall-back): enterprise systems expose usable interfaces (fall back to file-based interim interface); sponsorship across units (escalate to executive sponsor); processes can be aligned (wave-based rollout); history is available (go live with new cases, keep history read-only); security and hosting are ready (phase go-live); field devices exist (web capture from office).

**Constraints:** data-residency and cybersecurity rules; regulator submission standards; retention period; budget and resourcing.

**Dependencies:** regulator interface and certification; finance system interface; asset and map data availability; cross-unit process standardisation; security clearance; business inputs for sizing (users, retention, subject-matter experts).

## 8.11 Verification and validation
*Verification* asks "are the requirements well-formed?" (peer review against the checklist in Chapter 5). *Validation* asks "do they meet the real need?" (stakeholder sign-off, prototype walkthrough). Both are recorded; a requirement is **Approved** only after both.

## 8.12 Requirements management (TOGAF)
TOGAF keeps requirements management at the centre of the ADM: every phase can raise, change or retire a requirement. Changes go through the change log in Chapter 16, with impact assessed on scope, data, cost, risk and traceability before approval.
