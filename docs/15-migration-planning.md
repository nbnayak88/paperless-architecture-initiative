# Opportunities, Solutions and Migration Planning (TOGAF Phases E and F)

> **In brief.** How the target is reached: work packages, transition architectures, roadmap, testing, cutover, training and benefit tracking.

## 15.1 Approach
Gaps from Chapter 14 are grouped into **work packages**. Work packages are sequenced into **transition architectures** so that each wave delivers usable value and the organisation is never in a half-built state.

## 15.2 Work packages
{{csv:work_packages}}

## 15.3 Transition architectures
| Transition | Contents | Value delivered |
|---|---|---|
| TA0 Baseline | Governance, requirements, data model, DQ baseline | Agreed scope and definitions |
| TA1 Core | Case, workflow, rules, mobile, evidence, core integrations; pilot units live | One record and workflow in lead units |
| TA2 Regulatory | Claims, collections, regulator gateway, dashboards | Cost recovery and electronic submission |
| TA3 Target | All units live; legacy retired; run and improve | Full benefit |

## 15.3.1 Roadmap
| Wave | Typical duration | Entry gate | Exit gate |
|---|---|---|---|
| Discover and prepare | [4 to 6] weeks | G0 Mobilise | G1 Vision approved |
| Design | [6 to 8] weeks | G2 | G3 Requirements baseline; G4, G5 design gates |
| Build wave 1 | [12 to 16] weeks | G5 HLDD approved | G6 security approved |
| Test and deploy wave 1 | [6 to 8] weeks | G6 | G8 Release readiness |
| Wave 2 | [10 to 14] weeks | Regulator interface specification agreed | G8 |
| Wave 3 | [8 to 12] weeks | Wave 2 benefit review | G9 Benefit review |

Durations are placeholders; size them from the confirmed scope and team.

## 15.4 Implementation approach
| Phase | Key outputs |
|---|---|
| Discover and prepare | Scope, charter, stakeholder map, data owners, hosting and security decisions |
| Design | Fit-gap, detailed process, data model, interface specifications, rules catalogue |
| Build | Configuration and development, integrations, reports, test scripts, migration tooling |
| Test and deploy | System integration, UAT, security and performance tests, training, cutover, hypercare |
| Run and improve | Support model, release cadence, KPI review, new case types |

Phase names may be mapped to the organisation's delivery method (for example SAP Activate, SAFe, waterfall).

## 15.5 Testing approach
| Test | Purpose | Owner |
|---|---|---|
| Unit and component | Build quality | Delivery |
| System integration | Interfaces end to end | Delivery, integration |
| User acceptance | Business fit against acceptance criteria | Business |
| Security | Controls, penetration | Security |
| Performance and failover | NFR targets, RTO and RPO | Infrastructure |
| Data migration | Reconciliation | Data steward |
| Regulatory | Submission format and acknowledgement | Regulatory affairs |

Every test case traces to a requirement ID; coverage is reported at the release gate.

## 15.6 Cutover and hypercare
Cutover plan with task list, owners, go/no-go criteria, rollback point and communications. Parallel run for finance interfaces. Hypercare for [4 to 6] weeks after each wave with a daily triage and a named support team.

## 15.7 Training and adoption
| Audience | Training | Adoption measure |
|---|---|---|
| Field officers | Mobile capture and evidence standards | % cases created in the field on mobile |
| Reviewers and approvers | Review and approval | Average approval turnaround |
| Finance and collections | Claim, invoice and payment handling | Days from approval to invoice |
| Executives | Dashboards | Weekly active viewers |
| Administrators | Rules and reference data | Configuration changes without incident |

## 15.8 Cost and benefit tracking
Costs: licences, infrastructure, implementation, support, change. Benefits: the categories in Chapter 14. Track both per wave; review at gate G9.

## 15.9 Delivery roles
| Team | Responsibility |
|---|---|
| Business owner | Requirements, priorities, acceptance, benefits |
| Demand and portfolio management | Funding, governance, benefit tracking |
| Enterprise architecture | Standards, design authority, ADRs |
| Implementation team | Build, integration, test, deployment |
| Security and compliance | Reviews, tests, sign-off |
| Change and training | Communications, training, adoption |
