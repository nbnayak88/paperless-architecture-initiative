# Business Analysis Approach (Requirements Management)

> **In brief.** Business analysis follows BABOK v3: a planned approach, a stakeholder-led elicitation plan, typed requirements and full traceability from need to test.

This chapter sets out *how* the analysis is done, so that the requirements in Chapter 8 can be trusted. It follows the six BABOK knowledge areas and the Business Analysis Core Concept Model.

## 7.1 Core Concept Model applied
The Core Concept Model (BACCM) describes every business analysis effort with six linked ideas. Each is answered once for this initiative.

| Concept | Meaning | Answer for this initiative |
|---|---|---|
| **Change** | The transformation being made | Move encroachment handling from scattered tools and paper to one governed platform |
| **Need** | The problem or opportunity | No single view; slow handling; weak cost recovery; late regulatory submissions; thin audit trail |
| **Solution** | How the need is satisfied | Case and workflow platform, integrated with existing enterprise systems, with governed data |
| **Stakeholder** | Groups with a stake | Field, review, approval, finance, collections, legal, regulatory affairs, executives, IT, security |
| **Value** | Worth delivered | Faster cycles, recovered cost, on-time compliance, fewer errors, audit confidence |
| **Context** | Circumstances that shape the change | Linear infrastructure, regulator rules, data-residency law, multi-unit organisation, existing platforms |

## 7.2 Knowledge areas in this initiative
| BABOK knowledge area | What happens here | Where to find it |
|---|---|---|
| Business Analysis Planning and Monitoring | Approach, stakeholder engagement plan, governance, information management, performance review | This chapter; Chapter 16; RACI in the Workbook |
| Elicitation and Collaboration | Interviews, workshops, document analysis, observation, prototyping, confirmation of results | 3.4 below; glossary |
| Requirements Life Cycle Management | Trace, maintain, prioritise, assess change, approve | Chapter 8; traceability in the Workbook; Chapter 16 |
| Strategy Analysis | Current state, future state, risk, change strategy | Chapters 6, 10 and 14 |
| Requirements Analysis and Design Definition | Specify, model, verify, validate, requirements architecture, design options | Chapters 8 and 11 to 13 |
| Solution Evaluation | Measure performance, assess limits, recommend actions | KPIs (Chapter 16); benefit review gate |

## 7.3 Planning the analysis work
**Approach.** A hybrid approach: a plan-driven baseline for scope, data and security (the regulator and the finance system need stable contracts), with iterative delivery of the case, workflow and mobile features in short cycles.

**Stakeholder engagement.** Each stakeholder group has a concern, a power and interest rating, and an engagement approach (see the stakeholder register in Chapter 6 and the Workbook).

**Governance.** Requirements are approved by the business owner; architecture is approved at the architecture review board; data definitions are approved by the data governance council. Decisions are recorded as ADRs.

**Information management.** Every artefact is stored as text in the repository, has a unique ID, a version, a status (Draft, In review, Approved, Retired) and an owner. No file is emailed.

**Performance of the BA work.** Measured by the quality checklist pass rate (Chapter 5), review cycle time, requirements volatility after baseline, and defects traced to requirements.

## 7.4 Elicitation plan
| Technique (BABOK) | Used for | Output |
|---|---|---|
| Interviews | Individual roles: field officer, approver, finance, legal | Needs, pain points, rules |
| Workshops | Cross-unit process standardisation; data definitions; prioritisation | Agreed process; glossary; MoSCoW |
| Document analysis | Regulator forms, existing registers, policies, system manuals | Checklist items; data fields; constraints |
| Observation | Field capture and review desk | Actual steps, workarounds |
| Process modelling | As-is and to-be value stream and process maps | Process catalogue |
| Data modelling and analysis | Case, party, asset, evidence, claim, submission | Entity catalogue and dictionary |
| Prototyping and wireframes | Mobile capture, case screen, dashboards | Validated screens |
| Business rules analysis | SLAs, routing, cost rules, escalation | Rules catalogue |
| Stakeholder analysis, RACI | Who decides, who is consulted | Stakeholder map, RACI |
| Risk analysis | Delivery and operational risk | Risk register |
| Prioritisation (MoSCoW) | Release content | Must, Should, Could |
| Interface analysis | Systems the platform talks to | Interface catalogue |
| Root cause analysis | Why cases are late or incomplete | Problem drivers |
| SWOT, PESTLE | Strategy and country adaptation | Context notes |

Elicitation results are **confirmed** with the people who gave them before they enter the baseline.

## 7.5 Requirement types and attributes
BABOK separates four kinds of requirement so each can be managed properly.

| Type | Question it answers | Example ID |
|---|---|---|
| Business | Why is the change needed and what must the organisation achieve? | BR-001 |
| Stakeholder | What does a role need to do its job? (written as user stories) | SR-001 |
| Solution: functional | What must the system do? | FR-001 |
| Solution: non-functional | How well, how safe, how available? | NFR-001 |
| Transition | What is needed to move from now to then (training, migration, hypercare)? | TR-001 |

Every requirement carries these attributes: ID, type, statement, rationale, source, owner, priority (MoSCoW), status, version, acceptance criteria, realised-by component, linked TOGAF phase, linked DMBOK area, and trace links to objective, data entity and test.

## 7.6 Traceability model
```
Objective  →  Business req  →  Stakeholder req  →  Solution req  →  Component  →  Data entity  →  Test case
   OBJ-n         BR-n              SR-n              FR / NFR          C-nn          Entity          TC-n
```
Backward traces show why a requirement exists. Forward traces show where it is built and tested. A requirement with no trace in either direction is a defect.

## 7.7 Prioritisation
MoSCoW is used: **Must** (the release fails without it), **Should** (important, with a workaround), **Could** (desirable). *Won't (this time)* items are listed with a reason. Prioritisation is agreed in a workshop with the business owner, weighing value, risk, regulatory deadline and dependency.

## 7.8 Underlying competencies and perspectives
The team needs analytical thinking, communication, interaction, business knowledge, and tool skill. BABOK describes five perspectives; four apply here: **Agile** (iterative delivery of the case and mobile features), **Business Intelligence** (KPI and data quality), **Information Technology** (integration, security) and **Business Architecture** (capability, value stream).

## 7.9 Where this meets the other frameworks
See the crosswalk table in Appendix A: each stage links a TOGAF phase, a BABOK knowledge area, a DMBOK2 area, the artefacts produced, and a quality gate.
