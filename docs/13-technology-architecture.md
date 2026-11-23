# Technology Architecture (TOGAF Phase D)

> **In brief.** The technology view: standards, deployment, resilience, security and the roadmap that keep the platform available, secure and affordable.

## 13.1 Technology principles
Secure and sovereign by design (P-T1), open standards (P-T2), paperless by default (P-T3). Choose products only after requirements and constraints are agreed.

## 13.2 Technology standards
{{csv:tech_standards}}

## 13.3 Platform decomposition
| Platform | Purpose | Examples (options only) |
|---|---|---|
| Web and mobile | Role-based portal; offline mobile capture | Enterprise portal or SPA framework; PWA or native app |
| Workflow and rules | Case, approvals, SLAs, rules | BPM or workflow suite; rules engine; custom services |
| Integration | API management, messaging, file transfer, ETL | API gateway; ESB or iPaaS; managed file transfer; ETL tool |
| Data | Operational DB; warehouse or lake; geospatial store | RDBMS; warehouse or lake; GIS server |
| Content | Evidence and document repository | Enterprise DMS or object store with retention |
| Analytics | Dashboards and reports | BI tool embedded in the portal |
| Security | Identity, keys, audit, monitoring | Directory and SSO; KMS or HSM; SIEM |

## 13.4 Deployment view
| Environment | Use |
|---|---|
| Development | Build and unit test |
| Test / SIT | Integration test with stubs and real interfaces |
| UAT | Business acceptance |
| Pre-production | Performance, security and failover tests; production-like |
| Production | Live; clustered; DR site |

Infrastructure is defined as code. Builds and deployments run through a pipeline with automated tests and security scans.

**Hosting options.** On-premise, private cloud, or in-country public cloud region, chosen by data-residency and sensitivity rules. Restricted data stays in-country.

## 13.5 Resilience and recovery
- Application tier clustered across zones; stateless where possible.
- Database replicated; point-in-time recovery.
- Active/passive disaster-recovery site meeting RTO [4] hours and RPO [1] hour.
- Backups encrypted, tested by regular restore drills.
- Graceful degradation: mobile captures offline and syncs later; the regulator gateway queues submissions.

## 13.6 Security architecture
| Domain | Design |
|---|---|
| Identity | Enterprise SSO; multi-factor for privileged and external users; joiner-mover-leaver automation |
| Access | Role-based plus attribute-based; separation of duties (creator cannot approve own case); periodic access review |
| Data protection | Encryption in transit and at rest; key rotation; field-level protection for personal data |
| Audit | Immutable, time-stamped log of every state change, approval, access to restricted data; forwarded to security monitoring |
| Network | Zoned network; API gateway as the only entry; regulator gateway in a controlled zone |
| Application security | Secure coding standard; static and dynamic testing; dependency scanning; penetration test before go-live |
| Mobile | Device registration; encrypted local store; remote wipe; certificate pinning |
| Compliance | Mapped to national and organisational cybersecurity requirements [local]; evidence kept per control |

## 13.7 Non-functional design targets
Placeholders to confirm in sizing: availability [99.5]%; screens in [3] s and dashboards in [10] s; [X] named and [Y] concurrent users; retention [10] years; RTO [4] h; RPO [1] h; accessibility WCAG 2.1 AA; languages [local] and English.

## 13.8 Operations
Central monitoring and alerting; capacity reporting; incident, problem and change processes; release calendar; runbooks; support model (levels 1 to 3) with SLAs; configuration management database entries for every component.

## 13.9 Technology roadmap
Standards are reviewed yearly. Product choices are time-boxed in the ADR register with a review date. End-of-support dates are tracked so upgrades are planned, not forced.
