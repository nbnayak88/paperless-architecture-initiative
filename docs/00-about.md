# About this Document and the Initiative

## Executive summary
**The answer.** Organisations lose assets, money and trust when work near protected infrastructure is unmanaged and records live on paper. This document defines one governed, online case platform and the architecture to deliver it, and it is built as a **reusable template** for any country, sector or solution.

| Question | Answer in this document |
|---|---|
| What is needed? | One platform from field report to closed case, with an audit trail (Chapters 6, 8 and 10) |
| Why now? | Fragmented records, slow response and weak evidence (Chapter 14) |
| How is it built? | Twelve architecture streams on TOGAF, BIZBOK, BABOK and DAMA-DMBOK (Chapters 1, 2, 9, 11 to 13, 17 and 18) |
| How does it succeed? | The 9P4V spine: vision, value, victory, venture (Chapter 3) |
| How is it delivered and governed? | Work packages, gates, KPIs and change control (Chapters 5, 15 and 16) |
| How do I reuse it? | Four steps (Chapter 18) |

## Purpose
This is a **framework-aligned business requirements and high-level architecture reference** for an *Infrastructure Encroachment Management Platform*. An encroachment is any unauthorised or unsafe activity near, on or over protected infrastructure: excavation near buried cables or pipelines, construction inside a safety corridor, or structures under power lines. The same lifecycle applies to electricity, gas, water, telecom, rail and road networks, in any country.

It is deliberately **client-neutral**. It contains no organisation, regulator, person, system, vendor or commercial detail. Every local value is a `[bracketed placeholder]` or a configurable parameter.

## Who should read what
| Reader | Start with |
|---|---|
| Business sponsor, department head | 1 Architecture Vision, 5 Strategy Analysis |
| Business analyst | 3 BA Approach, 4 Requirements, 11 Quality Standards |
| Enterprise / solution architect | 2 Business, 7 Application, 8 Technology, 10 Governance |
| Data architect, data steward | 6 Data Architecture and Management |
| Transformation lead, educator, case author | 18 The 9P4V Framework, 14 Architecture Streams |
| Business architect | 17 Business Architecture Guild, 2 Business |
| Delivery manager, vendor | 9 Migration Planning, 4 Requirements, registers in the Workbook |

## How the chapters follow the ADM cycle
The chapters run in the order of the TOGAF ADM: foundations first, then Preliminary, Phase A, Requirements Management, Phase B, Phase C (data, then application), Phase D, Phases E and F, and Phases G and H. Each chapter opens with a strip that names its ADM phase, its lead and supporting architecture streams, its 9P4V stage and its standards.
{{csv:chapter_map|cols=Chapter,Title,Part,ADM phase,Primary streams,Supporting streams,9P4V stage}}

## Frameworks this document follows
| Framework | How it is used here |
|---|---|
| **TOGAF® (ADM)** | Chapter structure follows the Architecture Development Method: Preliminary, A Vision, B Business, C Information Systems (data and application), D Technology, E and F Opportunities and Migration, G Governance, H Change, with Requirements Management at the centre. Building blocks (ABB/SBB), principles, gap analysis, architecture contract and compliance review are included. |
| **BABOK® Guide v3 (IIBA)** | Six knowledge areas, the Business Analysis Core Concept Model, requirement classification (business, stakeholder, solution, transition), traceability, prioritisation and elicitation techniques. |
| **DAMA-DMBOK2** | All eleven data management knowledge areas applied: governance, architecture, modelling, storage and operations, security, integration, document and content, reference and master data, data warehousing and BI, metadata, data quality. |
| **Business Architecture Guild (BIZBOK® Guide)** | The BA Guild body of knowledge: nine blueprints (strategy, capability, organisation, value, information, initiative, product, stakeholder, policy), practice guide, BA and IT alignment, industry reference models. Full coverage in [Chapter 9](09-business-architecture-guild.md). |
| **9P4V Framework (SuccessLabs Academy)** | The transformation spine: Vision, Value, Victory, Venture, delivered through nine pillars (Policy, Portfolio, Program, Platform, Product, Process, People, Practice, Project). Doctoral work of Dr. Niladri Bihari Nayak (Nayak, 2025). Applied across all chapters ([Chapter 3](03-9p4v-framework.html)). |
| **BA practice quality gates** | Requirement quality criteria, definition of ready and done, review gates G0 to G9, templates and checklists (our practice layer, [Chapter 5](05-quality-standards.md)). |

> **Note on "BA Guild".** "BA Guild" here means the Business Architecture Guild and its BIZBOK® Guide. The gates G0 to G9 and the checklists are this template's own quality practice, layered on BIZBOK, BABOK and TOGAF.

The full crosswalk of topics to framework sections is in the appendix: [Framework crosswalk](19-appendices.html).

## How this is published
Everything here is stored as plain text (Markdown, CSV) in a repository and rendered online: the **Document**, the **Deck** and the **Workbook** are views of the same source. Nothing needs to be uploaded or downloaded. See Chapter 4, the Paperless Architecture Initiative.

## Document control
| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | 23 Nov 2026 | SuccessLabs Academy, Enterprise Architecture | First generic release (Word) |
| 2.0 | 23 Nov 2026 | SuccessLabs Academy, Enterprise Architecture | Expanded to TOGAF, BABOK and DAMA-DMBOK; moved online |
| 3.0 | 23 Nov 2026 | SuccessLabs Academy, Enterprise Architecture | Reusable template; 12 architecture streams; TOGAF introduction coverage; BIZBOK |
| 4.0 | 23 Nov 2026 | SuccessLabs Academy, Enterprise Architecture | 9P4V Framework chapter; executive summaries; quality polish |

## Trademark note
TOGAF is a registered trademark of The Open Group. BABOK is a registered trademark of IIBA. DAMA-DMBOK is a publication of DAMA International. This document applies the public concepts of these frameworks in its own words and does not reproduce their text.
