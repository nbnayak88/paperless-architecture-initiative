# Strategy Analysis (BABOK) and Opportunities (TOGAF Phase E)

> **In brief.** The case for change: current state, target state, gaps, root causes, options, risks and the business case, with success measures to prove it later.

## 14.1 Current state (baseline)
Typical baseline for an infrastructure owner without a unified platform:

- Several disconnected systems and spreadsheets hold parts of each case.
- Data is re-keyed; photos and documents are held on phones, shared drives and email.
- Approvals are on paper or email; there is no complete audit trail.
- Reports differ by unit; KPIs are defined locally.
- Claims and collections are tracked outside the case record.
- Regulatory packages are assembled by hand and often sent incomplete.

## 14.2 Future state (target)
One platform and one data model; validated capture on mobile; role-based workflow with SLA escalation; claims and collections in the case record; electronic regulatory submission with a readiness check; a single KPI set; an immutable audit trail.

## 14.3 Gap analysis
{{csv:gap_analysis}}

## 14.4 Root causes
| Symptom | Root cause | Addressed by |
|---|---|---|
| Cases submitted incomplete | No enforced checklist | Readiness validator (FR-005) |
| Slow cycle time | Manual routing and approvals | Routing rules, workflow, SLA escalation |
| Unrecovered cost | Claims raised late, no follow-up | Claims and collections service, escalation |
| Conflicting figures | Different definitions per unit | One KPI catalogue, one data model |
| Disputed history | No audit trail | Immutable audit trail |

## 14.5 Solution options
| Option | Description | Strengths | Weaknesses | Verdict |
|---|---|---|---|---|
| A. Extend existing CRM or case tool | Add encroachment as a case type | Reuses licences; familiar | Rigid stages; poor regulator exchange; hard to configure rules | Fallback if a fit-gap shows it works |
| B. Buy a packaged product | Specialist encroachment or asset-protection product | Fast; vendor roadmap | Local regulator and tax fit uncertain; lock-in | Evaluate in RFP |
| C. Configure on a workflow platform | Workflow and rules platform plus integration layer, with a thin custom core | Fits process; configurable; reuses enterprise platforms | Needs design discipline | **Recommended reference option** |
| D. Build fully custom | Custom application | Full control | Highest cost and run risk | Avoid unless no platform fits |

The decision is recorded as ADR-01 and re-confirmed by a fit-gap against the organisation's actual platforms.

## 14.6 Change strategy
Wave-based: **Wave 1** core case, workflow, mobile, evidence in lead units; **Wave 2** claims, collections, regulatory gateway, dashboards; **Wave 3** remaining units and retirement of legacy. Each wave has an entry gate, an exit gate and a benefit measure. See Chapter 15.

## 14.7 Risk assessment
Risks are scored Likelihood (1 to 5) × Impact (1 to 5). Scores of 15 or more need an executive-level mitigation.

{{csv:risks}}

## 14.8 Business case framework
Quantify with local baselines. Do not copy figures between organisations.

| Category | Measure | Formula |
|---|---|---|
| Cost saving | Effort saved | Hours saved per case × cases per year × loaded hourly rate |
| Cost avoidance | Avoided licences, avoided penalties | Sum of avoided items |
| Revenue recovery | Extra claim value collected | Collected value after − before; days-sales-outstanding reduction |
| Efficiency | Cycle time | Average days registration to closure, before and after |
| Quality | Error and rework rate | Errors ÷ records; incomplete submissions ÷ submissions |
| Compliance | Timeliness | On-time submissions ÷ total; audit findings closed |
| Return | NPV, IRR, benefit-cost ratio, payback | Standard discounted cash-flow over [5] years |

## 14.9 Success measures
The KPI catalogue (Chapter 16) gives definition, owner and target for each measure. Targets are set after a baseline is taken in the first wave.
