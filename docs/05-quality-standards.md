# Quality Standards: Gates and Checklists

> **In brief.** Quality is built in. Gates G0 to G9, definitions of ready and done, templates and checklists keep every artefact reviewable.

> **About this chapter.** The gates (G0 to G9), definitions of ready and done and checklists are this template's own quality layer. They sit on top of the Business Architecture Guild's BIZBOK® Guide ([Chapter 9](09-business-architecture-guild.md)), BABOK v3 and TOGAF. Map your organisation's own guild standard onto them if it differs.

## 5.1 Characteristics of a good requirement
| Characteristic | Test |
|---|---|
| Atomic | One requirement, one idea |
| Complete | Everything needed to build and test is stated |
| Consistent | No conflict with another requirement or rule |
| Concise | No filler; as short as it can be and still be clear |
| Feasible | Can be delivered within constraints |
| Unambiguous | Only one reasonable reading |
| Testable | Acceptance criteria can pass or fail |
| Prioritised | MoSCoW set |
| Understandable | The reader can follow it without the author |
| Traceable | Linked to objective, component, data and test |

Use "shall" for mandatory statements. Avoid "and/or", "etc.", "fast", "user-friendly", "as appropriate", and any unmeasured adjective. Name no product unless it is an approved constraint.

## 5.2 Requirement templates
**Functional requirement**
> *ID.* The system shall *[action]* *[object]* *[condition or constraint]*. **Acceptance:** Given *[context]*, when *[event]*, then *[measurable result]*. **Priority:** Must / Should / Could. **Source:** *[who/what]*. **Trace:** OBJ-n, component, entity.

**User story**
> As a *[role]*, I want *[capability]* so that *[value]*. **Acceptance:** Given / When / Then. **Notes:** rules, data, NFRs.

**Non-functional requirement**
> The *[system or function]* shall *[quality attribute]* of *[measure and target]* under *[conditions]*, measured by *[method]*.

**Business rule**
> *ID.* *[Condition]* → *[outcome]*. **Type:** definition / constraint / derivation / inference. **Owner:** role. **Source:** policy or regulation.

## 5.3 Definition of ready and definition of done
| Stage | Definition of ready (to start work) | Definition of done (to hand over) |
|---|---|---|
| Requirement | ID, one statement, owner, rationale, priority, acceptance criteria drafted | Peer reviewed, stakeholder validated, baselined, traced |
| Model or diagram | Scope and purpose stated; sources named | Reviewed; notation consistent; linked to requirements |
| Data design | Entities and owners named | Dictionary complete; DQ rules and classification set; steward sign-off |
| HLDD | Requirements baselined; principles agreed | Components, interfaces, security, resilience covered; ARB approved |
| Release | Tests defined and traced | Tests passed; defects triaged; training done; go/no-go signed |

## 5.4 Quality gates
Each gate has an entry condition, the checks from the checklist, and a named approver. A gate is passed, passed with conditions, or failed.

{{csv:crosswalk|cols=Quality gate,Stage,Primary artefacts,TOGAF 10 ADM,BABOK v3 knowledge area}}

## 5.5 Review checklist
{{csv:ba_checklist}}

## 5.6 Peer review process
1. Author opens a pull request with the change and links the requirement IDs.
2. A BA peer and (for design) an architect review against the checklist, commenting in the pull request.
3. Author resolves comments; reviewers approve.
4. Approver merges; the status moves to Approved.
5. The site rebuilds; the change is visible online within minutes.

## 5.7 Quality metrics
| Metric | Target |
|---|---|
| Requirements passing the checklist at first review | ≥ [80]% |
| Requirements changed after baseline | ≤ [10]% |
| Requirements with full trace | 100% |
| Review turnaround | ≤ [3] working days |
| Defects traced to requirement errors | Falling release on release |
| Open placeholders at G3 | 0 or listed as open items |

## 5.8 Competency and community
The guild maintains templates, runs peer reviews, shares lessons, and keeps a development path (foundation, practitioner, lead) aligned to the IIBA competency model.
