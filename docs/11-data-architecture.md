# Data Architecture and Management (TOGAF Phase C and DAMA-DMBOK2)

> **In brief.** Data is treated as an asset. This chapter gives the entity model, dictionary and the eleven DAMA-DMBOK2 knowledge areas applied to the solution.

Data is treated as an enterprise asset (principle P-D1). This chapter covers the TOGAF data architecture and then applies all eleven DMBOK2 knowledge areas.

## 11.1 Conceptual data model
{{img:datamodel.png|Figure 6.1 – Conceptual data model: the Case is the spine}}

## 11.2 Logical model (key entities)
{{img:erd.png|Figure 6.2 – Logical model with cardinalities}}

## 11.3 Entity catalogue
Each entity has an owner, a steward, a system of record, a classification and a retention class.

{{csv:data_entities}}

## 11.4 Data dictionary
{{csv:data_dictionary}}

## 11.5 Data flow
{{img:pipeline.png|Figure 6.3 – Data flow: capture, validate, integrate, store, consume}}

Master data stays in its system of record (P-D2): assets and geometry in the asset or map system; invoices and payments in the finance system; identities in the directory. The platform keeps references and the case-level snapshot it needs.

## 11.6 DMBOK2 knowledge areas applied
{{csv:dmbok_areas}}

### 11.6.1 Data governance
- **Data governance council**: chaired by the business owner; members are data owners, stewards, enterprise architect, security and privacy. Meets monthly in the build phase, quarterly in run.
- **Decision rights**: owners approve definitions, classification, retention and access; stewards maintain quality; architecture approves models and interfaces.
- **Policies**: data ownership, data quality, classification and handling, retention, privacy, data sharing with the regulator.
- **Metrics**: % of entities with owner and steward; % of attributes with a definition; data-quality score; open data issues.

### 11.6.2 Data architecture and modelling
Conceptual, logical and physical models are kept in the repository. Naming: singular nouns for entities, PascalCase in logical model, snake_case in physical. Every change updates the dictionary in the same pull request.

### 11.6.3 Data storage and operations
Operational data in a relational store with replication; history and analytics in a warehouse or lake; documents in a repository with retention classes. Backups, recovery targets (RTO [4] h, RPO [1] h), capacity planning and database change control are operational duties of the run team.

### 11.6.4 Data security and privacy
Classify every entity and attribute (Public, Internal, Confidential, Restricted). Personal data is minimised, flagged in the dictionary and protected at field level. Access follows role and need; every read of restricted data and every change is logged. Hosting follows the data-residency rule chosen in the technology standards.

| Class | Examples | Controls |
|---|---|---|
| Internal | Reference codes, process definitions | Authenticated staff |
| Confidential | Case details, claim values, party identifiers | Role-based access, encryption in transit and at rest, audit |
| Restricted | Personal identifiers, regulator correspondence | Field-level protection, need-to-know, enhanced audit |

### 11.6.5 Data integration and interoperability
All exchange goes through the integration layer (P-A2). Patterns: request/response APIs for transactions, event messaging for status changes, scheduled batch only where no API exists. Each interface has an owner, direction, frequency, classification and error handling (see Chapter 12).

### 11.6.6 Document and content management
Evidence (photos, videos, documents, forms) is stored once in the document repository, linked to the case, with retention class, legal hold and document-level audit. Photo metadata (time, GPS) is preserved and checked.

### 11.6.7 Reference and master data
Reference lists (case type, violation type, asset type, status, area codes, cost rate tables, checklist items) are owned, versioned and effective-dated. Party (violator or contractor) is mastered with duplicate detection; asset and location come from the asset or map system.

### 11.6.8 Data warehousing and business intelligence
A governed reporting model supports the KPI catalogue. Dashboards read the governed model, not the operational tables. Each KPI has one definition, one owner, one calculation.

### 11.6.9 Metadata management
The glossary and dictionary are the business metadata. Technical metadata (tables, interfaces, jobs) is captured from the build. **Lineage** is recorded for every KPI: source system → interface → store → calculation → dashboard.

### 11.6.10 Data quality
Quality is checked at entry (P-D3), in integration, and in reporting. The six dimensions used are completeness, validity, uniqueness, timeliness, consistency and accuracy.

{{csv:dq_rules}}

Quality is reported monthly as a score per dimension and per entity, with trend and top issues. Failing rules create a data-quality issue assigned to the steward with a due date.

### 11.6.11 Data lifecycle and retention
| Stage | Rule |
|---|---|
| Create | Validated at entry; owner assigned |
| Use | Role-based access; audit |
| Retain | Retention class per entity; regulator period of [10] years unless law says otherwise |
| Archive | Closed cases moved to lower-cost storage, still searchable |
| Dispose | Defensible deletion after retention and legal-hold check, logged |

## 11.7 Data migration approach
1. Profile the legacy data and score its quality.
2. Cleanse and standardise at source where possible.
3. Map to the target dictionary; log every transformation.
4. Load in trial runs; reconcile counts and values; steward sign-off.
5. Migrate open cases; keep closed history read-only in the legacy store, or archive it (decision per unit).
6. Run a data-quality report after each load.

## 11.8 Data maturity
Target maturity scores (1 ad hoc to 5 optimised) are in the DMBOK areas table. The baseline score is taken at the start of wave 1 and reviewed at each gate.
