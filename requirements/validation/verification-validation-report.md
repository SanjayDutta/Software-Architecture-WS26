# GOSPL — Verification and Validation Report

**Date:** 11 December 2026

---

## 1. Scope and Objectives

This report documents the verification and validation activities performed on the functional and non-functional requirements and supporting models of the GOSPL Shareholder Governance Platform. The objective is to assess the completeness, consistency, correctness, verifiability and traceability of the requirements in relation to stakeholder concerns, system goals, quality goals, domain concepts, use cases, quality standards and regulatory sources.

Verification assesses whether the requirements are specified correctly and consistently with the available sources and models. Validation assesses whether the requirements reflect actual stakeholder needs and applicable domain and regulatory obligations.

The report covers the **184 functional requirements** (`FR-001`–`FR-184`) in the [functional requirements specification](../requirements/functional.md), the **46 non-functional requirements** (`NFR-01`–`NFR-46`) in the [non-functional requirements specification](../requirements/non-functional.md), and their synchronization across the stakeholder, goal, domain, and use-case models.

## 2. Consulted Sources

| Source ID | Source consulted | Purpose of consultation | What was verified against it |
|---|---|---|---|
| S01–S10 | [Stakeholder analysis (S01–S10)](../stakeholders/stakeholder-table.md) | Assess stakeholder needs, concerns, responsibilities and functional scope. | Identified concerns, responsibilities, functional scope and competing needs. |
| — | [Goal model](../models/goal-model/goal-model.md) | Assess alignment with system goals, operational tasks, quality goals and goal refinements. | Goal, task and quality-goal (`QG1`–`QG15`) references and refinements. |
| — | [Domain model](../models/domain-model/domain-model.md) | Assess consistency with domain concepts, relationships and business rules. | Domain terminology, 50 `DM-*` concepts, relationships and business rules. |
| — | [Use case model](../models/use-case-model/use-case-diagram.md), [extended catalog](../models/use-case-model/extended-use-case-catalog.md) and textual specifications | Assess coverage of main scenarios, alternative flows and exceptional behaviour. | Main scenarios, alternative flows and exceptional behaviour (`UC-01`–`UC-61`). |
| — | [Requirements sources](../sources/requirements-sources.md) | Identify relevant regulatory and domain obligations. | Regulatory and domain obligations used in derivation. |
| RS-02 | [Directive 2007/36/EC](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32007L0036), as amended by [Directive (EU) 2017/828](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32017L0828) | Assess shareholder participation, voting and representation obligations. | Record-date eligibility, electronic vote receipt and counting confirmations, proxy appointment, revocation and multi-principal representation (Articles 3c, 4, 7, 8, 10–12). |
| RS-03 | [Commission Implementing Regulation (EU) 2018/1212](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32018R1212) | Assess shareholder identification, information exchange and voting confirmation obligations. | Shareholder identification, entitlement reconciliation, information transmission and voting confirmation requirements (Articles 2–10). |
| RS-04 | [General Data Protection Regulation (EU) 2016/679](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679) | Assess personal data processing, retention and data subject rights. | Data minimization, lawful processing, storage limitation, data subject rights and processing security (Articles 5, 6, 12–18, 25 and 32). |
| — | [Functional requirements specification](../requirements/functional.md) | Assess requirement quality, dependencies and fit criteria. | Requirement descriptions, template fields, dependencies and fit criteria (`FR-001`–`FR-184`). |
| — | [Non-functional requirements specification](../requirements/non-functional.md) | Assess ISO/IEC 25010 quality coverage, measurable criteria, operating contexts and verification approaches. | All 46 Volere NFR snow cards (`NFR-01`–`NFR-46`), workload assumptions (`WA-01`–`WA-12`) and trade-off resolutions. |
| STD-01 / STD-02 | ISO/IEC 25010 (2023/2011), W3C WCAG 2.2 Level AA, OWASP ASVS Level 2 | Verify completeness of quality attribute taxonomy and technical security/accessibility baselines. | Quality characteristic ranking, accessibility acceptance criteria (`NFR-29`) and security controls (`NFR-15`–`NFR-24`). |
| — | [Traceability matrix](../traceability/traceability-matrix.md) | Assess relationships between requirements and their sources. | Source references, relationship integrity and reference coverage. |
| PRJ-01 | Team PIBA and SA Lab project sheets | Assess alignment with the project objectives and constraints. | Project problem statements, intended benefits, functional scope and course constraints relevant to requirements engineering. |

Intermediate review records, coverage matrices, dependency analyses and automated consistency checks supported the verification process. Their relevant findings are consolidated in this report.

Regulatory interpretations have not been independently confirmed by competent legal counsel. No consultation with real stakeholder representatives is documented in this work package.

## 3. Verification Methodology

Functional requirements were derived from stakeholder concerns, goals and tasks, use case scenarios, domain rules and regulatory sources. Shared functional obligations were reused across scenarios to avoid unnecessary duplication. Requirements were specified using an adapted thirteen-field Volere template, including stable identifiers and fit criteria.

The verification process comprised the following activities:

| ID | Check category | Evaluation criteria | Method applied | Scope checked |
|---|---|---|---|---|
| V1 | Structural completeness | Unique identifiers, complete Volere templates and normative statements. | Structural inspection and automated field-completeness checks. | FR-001–FR-184. |
| V2 | Necessity, atomicity and redundancy | Justified, individually specified obligations without unnecessary duplication. | Targeted semantic assessment and comparison of requirement descriptions. | Targeted review within the 184-FR specification. |
| V3 | Verifiability | Populated fit criteria and sufficiently concrete verification conditions. | Fit criterion inspection and structural checks. | FR-001–FR-184 for field presence; targeted semantic review of fit criteria. |
| V4 | Terminology and domain consistency | Consistent terminology, domain concepts, business rules and exceptional behaviour. | Cross-artifact comparison of requirements, domain concepts and use case steps. | Domain model, available use case specifications and relevant FRs. |
| V5 | Cross-artifact structural consistency | Valid identifiers and consistent documented references. | Automated identifier and relationship checks, supported by traceability analysis. | Stakeholders S01–S10, concerns, goals, tasks, use cases and FR references within the reviewed inventory. |
| V6 | Dependency integrity | Valid endpoints and absence of self-references and circular dependencies. | Automated dependency graph analysis. | 865 documented dependency pairs. |
| V7 | AI output and legal fact verification | Source-backed regulatory interpretations and identification of unsupported claims or assumptions. | Targeted comparison with regulatory sources and review of AI-assisted proposals. | Requirements sources and relevant FRs; not an exhaustive legal audit. |
| V8 | Conflict and boundary integrity | Consistent functional scope and treatment of competing stakeholder concerns. | Targeted stakeholder concern, boundary and consistency review. | S01–S10, relevant goals and FRs. |
| V9 | Coverage and traceability | Explicit references to relevant requirements sources. | Coverage matrices and traceability analysis. | Reviewed stakeholder concerns, goals, tasks, use cases, domain concepts and regulatory groups. |
| V10 | Consolidation and synchronization | Consistency between the consolidated specification and its traceability representation. | Source comparison and automated structural checks. | All 184 consolidated FR templates and the reviewed traceability representation. |

## 4. Verification Results

### 4.1 Requirement Quality Assessment

| ID | Criterion | Assessment | Findings and limitations |
|---|---|---|---|
| RC-01 | Necessity | Provisional | Targeted derivation and coverage review performed; stakeholder confirmation remains outstanding. |
| RC-02 | Atomicity | Provisional | Compound obligations were identified and separated, including FR-141 and FR-173. No exhaustive independent atomicity assessment was performed. |
| RC-03 | Unambiguity | Conditional | Policy, authority, deadline and procedure assumptions remain unresolved. |
| RC-04 | Consistency | Structural pass; semantic review incomplete | Dependency checks and controlled revisions support structural consistency. Retention, activation and release issues remain. |
| RC-05 | Verifiability | Structural pass; semantic review incomplete | All requirements contain fit criteria. Acceptance tests of GOSPL have not been executed. |
| RC-06 | Feasibility | Not validated | External exchanges, identity verification, data disposal and timing constraints require feasibility evidence. |
| RC-07 | Traceability | Structural pass within the reviewed scope | Source-backed relationships and dependencies are documented. Semantic coverage remains incomplete. |
| RC-08 | Nonredundancy | Partial pass | No identical requirement descriptions were identified. Semantic overlap review was targeted rather than exhaustive. |
| RC-09 | Scope | Provisional | Functional, process and quality concern classifications and scope exclusions were preserved. |
| RC-10 | Implementation independence | Provisional | Requirements primarily specify behaviour; no exhaustive technology-prescription audit was performed. |

### 4.2 Coverage and Traceability

Coverage was assessed through explicit references between functional requirements and their sources. The following results refer to the consolidated source inventory used during verification.

| Source category | Directly referenced | Total in reviewed scope | Reference coverage |
|---|---:|---:|---:|
| Functional stakeholder concerns | 25 | 25 | 100% |
| Goals | 9 | 10 | 90% |
| Tasks | 56 | 56 | 100% |
| Use cases | 61 | 61 | 100% |
| Domain concepts | 44 | 50 | 88% |
| Regulatory groups | 8 | 8 | 100% |

The following qualifications apply:

- Of the 30 original stakeholder concerns, 25 were classified as functional, four as process or quality concerns, and one (S01-C03) was excluded from the functional scope. The 100% functional concern coverage therefore does not represent coverage of all stakeholder concerns.
- The root goal G0 is covered indirectly through its refinements.
- Six actor or generalized domain concepts have no direct functional requirement reference. No artificial requirements were introduced solely to increase coverage.
- UC-05, UC-07, UC-08, UC-09 and UC-10 lack detailed source flows. Individual scenario flow and domain invariant coverage remains incomplete.
- References to RS-02.1 in FR-077 and FR-079 provide supporting evidence rather than proof of regulatory satisfaction.

### 4.3 Specification and Model Synchronization

The consolidated specification was integrated into the [Traceability Explorer](https://github.com/SanjayDutta/GOSPL-Traceability-Explorer) used to support requirements engineering. All 184 complete requirement templates matched the consolidated source, and the original requirement identifiers and provenance were preserved. The functional requirement inventory increased from 172 to 184, and the direct FR-related traceability relationship count increased from 992 to 1,044.

Automated resource and graph validation checks completed without reported errors. Thirteen integration-related test failures were reconciled without introducing new failure identities.

The checks support the reviewed structural integration only. They do not constitute acceptance testing of GOSPL or establish that all editable diagrams are synchronized with the consolidated models.

### 4.4 Non-Functional Requirements Verification (`NFR-01` – `NFR-46`)

All 46 non-functional requirements in [`../requirements/non-functional.md`](../requirements/non-functional.md) (`26 Must`, `18 Should`, `2 Could`) were verified against Task 8 and Volere quality criteria:
- **ISO/IEC 25010 Completeness:** All nine product quality characteristics were systematically evaluated (`Security`, `Functional Suitability`, and `Reliability` ranked *Critical*; `Interaction Capability`, `Performance Efficiency`, and `Maintainability` ranked *High*; `Compatibility` and `Flexibility` ranked *Medium*; `Safety` justified as *Not relevant*), with an explicit conflict priority rule (§2.3).
- **Measurability, Context & Verification Approach:** 100% of `NFR-01`–`NFR-46` specify a quantitative or pass/fail **Fit Criterion**, explicit **Operating Context(s)** (`OC-A`–`OC-G`), a concrete **Verification Method** (*Test, Inspection, Analysis, Demonstration*), and bidirectional mappings to `QG1`–`QG15` and `S01`–`S10`.
- **Conflict & Privacy Verification:** Verified resolution of competing quality drivers—most notably pseudonymous `Party` IDs inside hash-chained `AuditEntry` records to reconcile GDPR erasure (`RS-04.3`, `NFR-23d`) with tamper-evident auditability (`NFR-19`), acceptance-time authority re-evaluation (`NFR-43`), atomic vote-plus-audit persistence (`NFR-13`, `NFR-46`), and strict prohibition of personal data transmission to OpenRouter (`NFR-24`, `C-01`).

## 5. Identified Issues and Resolutions

The verification process identified inconsistencies, compound requirements and missing functional obligations. The following table summarizes significant revisions and their remaining qualifications.

| Identified issue | Corrective action | Remaining qualification |
|---|---|---|
| Circular dependency between FR-013 and FR-089 | Reconciled dependency direction and separated consistency evidence. | Dependencies must not automatically be interpreted as execution order. |
| FR-141 combined registration and communication obligations | Separated communication into FR-173. | Communication failure must not undo registration. |
| Missing authorization notification coverage | Restored T2.6, UC-54, UC-55 and DM-AuthorizationNotification. | Notification procedure and recipient policy require validation. |
| Insufficient privacy retention and data subject rights coverage | Added FR-174–FR-180 and UC-56–UC-59. | Authority, retention and disposal policies remain unresolved. |
| Missing company notification obligation | Added FR-181, T2.7 and UC-60. | Applicable recipients and procedures require confirmation. |
| Missing identification and holding confirmation obligations | Added FR-182 and FR-183, with UC-52 alternative flows and UC-53 references. | External formats and applicability require confirmation. |
| Missing counting confirmation request obligation | Added FR-184 and UC-61. | Deadline and release interactions require validation. |
| Incorrect proxy-related implications associated with RS-03.1 | Corrected the derived system implications while preserving the original regulatory source. | Legal interpretation remains provisional. |
| Candidate traceability relationships treated as approved mappings | Distinguished retained and added mappings from supporting evidence and separately documented dependencies. | Approved structural mappings do not establish validated semantic satisfaction. |

All original 172 functional requirement identifiers were retained, and twelve requirements were added during consolidation. The resulting specification contains 184 functional requirements. These revisions improve documented coverage and consistency but do not resolve all outstanding validation obligations.

## 6. Validation Results and Remaining Assumptions

### 6.1 Validation Status

The functional requirements were assessed against the available stakeholder descriptions, system models and regulatory inventory. This provides preliminary evidence of alignment with the documented problem and intended system behaviour.

No real stakeholder consultation is evidenced in this work package. Regulatory interpretations have not been independently confirmed, implementation feasibility has not been established, and acceptance tests of the proposed governance platform have not been executed. Consequently, the requirements cannot be described as fully validated.

### 6.2 Outstanding Validation Obligations

| Topic | Remaining assumption or required validation |
|---|---|
| Stakeholder needs | Confirm goals, scenarios, priorities and scope decisions with relevant stakeholder representatives. |
| Regulatory applicability | Confirm jurisdiction, applicability, proportionality, equal treatment and derived obligations with legal or compliance representatives. |
| Privacy and data retention | Confirm processing authority, retention triggers, periods and exceptions, lawful disposal, backups and treatment of the audit chain. |
| Voting instructions | Confirm automatic activation, effective event ordering and rollback semantics. |
| Notifications and information exchange | Confirm recipients, authority, formats, direction of exchanges, intermediaries and applicable procedures. |
| Counting confirmation | Validate the proposed 15-day later-of fit criterion in FR-184, the already-available exception, third-party scope and potential release/deadline conflicts. |
| Exceptional correction | Confirm post-release correction procedures and independent acceptance boundaries. |
| Scenario and domain coverage | Complete detailed scenario flow and domain invariant assessment, including use cases without detailed source flows. |
| Model synchronization | Check editable diagrams against the consolidated model representation. |
| Feasibility and acceptance testing | Evaluate implementation and external system constraints and execute GOSPL acceptance tests when an implementation is available. |
| Workload & SLA assumptions (`A1`–`A19`) | Quantitative NFR workload estimates (`WA-01`–`WA-12`: e.g., 50k shareholders, 30 resolutions, 50 submissions/s peak, 10-year retention `WA-09`), availability/RTO targets (`99.9%`, `RPO = 0`, `RTO ≤ 30 min`), substitute usability participants (`SUS ≥ 75`), 10% prototype load-test scaling, and team-estimated MoSCoW / satisfaction scores (`A1`–`A19` in `non-functional.md` §8) remain engineering assumptions requiring supervisor, legal, and benchmark validation. |

These items represent open validation obligations rather than established facts. Where validation reveals incorrect assumptions or conflicts, affected requirements, models and traceability relationships must be revised consistently through controlled changes.