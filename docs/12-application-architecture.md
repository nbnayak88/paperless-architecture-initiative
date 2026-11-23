# Application Architecture (TOGAF Phase C)

> **In brief.** The application view: how components, interfaces and key design decisions deliver the requirements, built by configuration before code.

## 12.1 System context
{{img:context.png|Figure 7.1 – System context: who and what interacts with the platform}}

## 12.2 Layered reference architecture
{{img:arch.png|Figure 7.2 – Generic layered reference architecture}}

The layers are: users and channels; presentation; application and workflow services; integration; data and content. Security, audit, monitoring, backup and hosting cut across all layers.

## 12.3 Component catalogue
In TOGAF terms each component is an **architecture building block (ABB)**: it says *what* is needed. The next column shows example **solution building blocks (SBB)**: options for *how*. These are examples only; no product is mandated.

{{csv:components}}

## 12.4 Interface catalogue
{{csv:interfaces}}

**Patterns.** Request/response APIs for transactions. Event messaging for status changes. Batch only where a source cannot offer an API. Every interface has a retry queue, an error log, an owner and a test endpoint.

## 12.5 Application/function matrix (summary)
| Business function | Case mgmt | Workflow | Cost engine | Claims | Submission | Reporting |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Register case | ● | ○ | | | | |
| Route and assign | ○ | ● | | | | |
| Assess cost | ○ | ○ | ● | | | |
| Approve | ○ | ● | | | | |
| Issue and collect claim | ○ | ○ | | ● | | |
| Submit to regulator | ○ | ○ | | | ● | |
| Track decision and appeal | ○ | ○ | | | ● | |
| Monitor KPIs | | | | | | ● |

● primary owner of the function, ○ supports it.

## 12.6 Key design decisions
Summarised here; the full records with options and rationale are in the ADR register (Chapter 16).

{{csv:adr|cols=ID,Decision,Status}}


## 12.7 Security by component
| Component | Main controls |
|---|---|
| Portal and mobile | SSO, multi-factor, session limits, device registration, encrypted offline cache, remote wipe |
| Workflow and case services | Role and attribute-based access, separation of duties, input validation |
| Integration layer | Mutual TLS, token-based API access, rate limiting, message signing, payload logging without sensitive data |
| Data stores | Encryption at rest, key management, least-privilege accounts, audit |
| Document repository | Document-level access and audit, retention, legal hold, malware scan on upload |
| Regulator gateway | Dedicated secure channel, certificate management, non-repudiation, acknowledgement tracking |

## 12.8 Configuration, not code
The following are configuration tables under change control, not code: routing rules, SLA timers, escalation matrix, cost and rate tables, checklist items per case type, notification templates, reference lists, role definitions. A configuration change has an owner, a test, an approval and a rollback.

## 12.9 Build, buy or configure
Apply principle P-A3 in order: existing enterprise platform; packaged product; configure on a workflow platform; custom build for the thin core only. Each choice is justified in an ADR with a fit-gap score against the requirements.
