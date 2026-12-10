# GOSPL Non-Functional Requirements 

**Project:** GOSPL – Governance Shareholder Platform (Reference Company: Kesko Oyj)
**Course:** Software Architecture Lab, WS 2026/27 – Sheet 2, Task 8
**Document status:** Draft v0.3 (2026-12-10) – aligned with quality goals QG1–QG10 of the Master Architectural Change Document (v0.1, interim consolidation, not team-approved or legally validated); all stakeholder-derived content is *assumed – pending validation* (see Section 8)
**Specification style:** Volere Requirements Specification Template (Atlantic Systems Guild): non-functional requirements in the template's sections 10 – 17, each written as a requirements shell with a *fit criterion*. IEEE Std 830-1998 is not used.
**Quality model:** ISO/IEC 25010 (product quality model, 2023 edition; 2011 names given where they differ)

**Derived from:**
[PIBA](../../PIBA/PIBATemplate.tex) ·
[Goal model (baseline QG1–QG7)](../../goal-model/goal-model.md) ·
`MASTER-ARCHITECTURAL-CHANGES.xlsx` (Master Architectural Change Document v0.1: sheets *05 Quality Goals*, *06 Quality Contributions*, *12 NFR Impact*, *14 Open Decisions*; quality goals QG1–QG10) ·
[Stakeholder register and concerns S01–S10](../../Stakeholders/GOSPL_Stakeholder_Register.md) ·
[Domain model and glossary](../../models/domain-model/domain-model.md) ·
[Use cases UC-01 – UC-03](../../models/use-case-model/use-case-model.md)

---

## 1. Introduction

### 1.1 Purpose and scope

This document specifies the non-functional requirements (NFRs) of GOSPL. It defines **how well** the system must perform its functions, not what the functions are. The functional requirements are in `functional.md`. The NFRs apply to the whole platform: Identity & Delegation Gateway, Dynamic Rules & Weighting Engine, Live Ballot Broker, and Security & Auditability (PIBA, *Idea*).

Out of scope, consistent with the stakeholder analysis: legal interpretation or certification by the software, the authoritative share register itself, shareholders' internal decision making, and venue logistics. Requirements are written for a production-like system. The Sprint 3 prototype verifies them at reduced scale where full scale is not feasible (this is stated in the *Verification* field where relevant).

### 1.2 Use of the Volere template

The Volere template groups requirements into project drivers, constraints, functional requirements, non-functional requirements and project issues. This document uses the following parts:

| Volere section | Use in this document |
|---|---|
| 4 Mandated Constraints | Constraints that affect the NFRs (Section 3.1); one constraint is written as requirement NFR-40 (Section 4.9) |
| 6 Relevant Facts and Assumptions | Workload and environment assumptions WA-01 – WA-12 (Section 3.3) |
| 10 Look and Feel | Section 4.1 (no requirement established) |
| 11 Usability and Humanity | Section 4.2 |
| 12 Performance | Section 4.3 |
| 13 Operational and Environmental | Section 4.4 |
| 14 Maintainability and Support | Section 4.5 |
| 15 Security | Section 4.6 |
| 16 Cultural and Political | Section 4.7 |
| 17 Legal | Section 4.8 |
| 18 Open Issues | Section 8 (assumptions A1 – A19 and open issues) |

All other Volere sections (project drivers, scope of the work and of the product, functional and data requirements, remaining project issues) belong to the consolidated requirements specification (Task 11) and to other artifacts.

### 1.3 Requirements shell

Each requirement is written as one Volere requirements shell. The shell fields are used as follows. The two fields marked *extension* are not part of the Volere shell; they were added because Sheet 2, Task 8 demands an operating context and a verification approach for every non-functional requirement.

| Shell field | Meaning and use here |
|---|---|
| **Requirement #** | Unique identifier `NFR-nn`, never reused. NFR-41 onward were added in v0.2; existing IDs were not renumbered so that references stay stable. |
| **Requirement Type** | Volere section of the requirement (e.g. *12a Speed and Latency*) and, in brackets, the ISO/IEC 25010 characteristic. |
| **Event/use case #'s** | Use cases or steps that need the requirement (use cases UC-01 – UC-03 of `use-case-model.md`). |
| **Description** | One-sentence statement of the intention of the requirement, using "shall". |
| **Rationale** | Justification of the requirement. |
| **Originator** | Stakeholder group that raised the need (stakeholder IDs S01 – S10 of the stakeholder register). |
| **Fit Criterion** | Measurable acceptance criterion. A requirement is accepted only if its fit criterion is met. |
| **Operating context** *(extension)* | Phase, workload and environment under which the criterion applies (Section 3.2, Section 3.3). |
| **Verification** *(extension)* | How the criterion is checked: *Test* (automated, load, security, usability), *Inspection* (review, checklist), *Analysis* (calculation, architectural argument), *Demonstration* (walkthrough on the running system). |
| **Customer Satisfaction** | Degree of stakeholder happiness if the requirement is implemented successfully, scale 1 (uninterested) to 5 (extremely pleased). |
| **Customer Dissatisfaction** | Degree of stakeholder unhappiness if the requirement is not part of the final product, scale 1 (hardly matters) to 5 (extremely displeased). |
| **Priority** | MoSCoW rating of the value of the requirement (Section 1.4). |
| **Conflicts** | Other requirements or stakeholder concerns that cannot be fully satisfied together with this one (see Section 7). |
| **Supporting Materials** | Pointers to the artifacts from which the requirement is derived: stakeholder concerns `Sxx-Cyy`, quality goals `QG1`–`QG10` (master-document change requests `CR-QG-nnn`), goal-model elements `Gx`/`Tx.y`, use-case steps, PIBA items. |
| **History** | Creation and change of the requirement. |

### 1.4 Conventions

| Item | Convention |
|---|---|
| **Terminology** | Domain terms in `code font` follow the [glossary](../../models/domain-model/domain-model.md) (e.g. `Ballot`, `VoteInstruction`, `VotingEntitlement`, `Proxy`, `AuditEntry`, `AuditTrail`, `Deadline`). |
| **Priority** | MoSCoW: **Must** (needed for a valid system), **Should** (important, can be deferred with justification), **Could** (desirable, conditional). Priorities are proposals of the Requirement Engineer. |
| **Satisfaction ratings** | The Customer Satisfaction and Dissatisfaction values are team estimates derived from the stakeholder concerns, not measured values (see A18). |
| **Context and workload** | Operating context IDs `OC-A…OC-G` and workload assumptions `WA-01…WA-12` are defined in Section 3. |
| **Percentiles** | `p95`/`p99` = 95th/99th percentile of the measured sample. |

## 2. Selection of quality characteristics (ISO/IEC 25010)

ISO/IEC 25010 defines eight product quality characteristics in the 2011 edition (a ninth, *Safety*, was added in 2023, when *Usability* became *Interaction capability* and *Portability* became *Flexibility*). We examined every characteristic and sub-characteristic against the PIBA, the goal model quality goals, the stakeholder concerns and the use cases. The team rates relevance as **Critical**, **High**, **Medium** or **Not relevant**. Since v0.2 the quality goals QG1–QG10 of the master document are an additional input (Section 2.4).

### 2.1 Relevance assessment

| Rank | Characteristic | Relevant sub-characteristics | Relevance | Justification | NFRs |
|---|---|---|---|---|---|
| 1 | **Security** | Confidentiality, integrity, non-repudiation, accountability, authenticity, resistance | **Critical** | The product handles voting choices and shareholder identity, and its value rests on trust. The PIBA names "Security & Auditability" as a core component and an *immutable audit trail* as a legal requirement. QG6 (Auditability), QG7 (Confidentiality) and QG8 (Security & Resistance to Unauthorized Actions) come from S01-C06, S02-C03, S06-C03, S07-C01, S08-C01. The conflicts *Auditability vs. Privacy* and *Operational Visibility vs. Confidentiality* must be resolved by measurable rules. | NFR-15 – NFR-24, NFR-42, NFR-43 |
| 2 | **Functional suitability** | Functional correctness (completeness is covered by the functional requirements) | **Critical** | PIBA Benefits 3 and 4 and the product vision "Accuracy and Validity" (S09) require exact voting-power allocation and tallies. An error here misrepresents shareholders' influence and can invalidate a resolution (QG5, S07-C01). QG5 now also covers the exact published proposal content and its link to votes and results (CR-QG-001). | NFR-01 – NFR-04, NFR-41 |
| 3 | **Reliability** | Availability, fault tolerance, recoverability, faultlessness | **Critical** | Voting is bound to hard `Deadline`s; a failure during a voting window can deprive eligible shareholders of their rights (S10-C02, S01-C01). Votes must survive failures (S10 *Failure Handling & Recovery*). A vote must never be accepted without an audit entry (UC-01 7a, UC-02 10a). QG10 (Operational Resilience & Recoverability) adds that disruptions must be withstood and records kept consistent on recovery. | NFR-11 – NFR-14, NFR-45, NFR-46 |
| 4 | **Interaction capability** (2011: Usability) | Learnability, operability, user error protection, inclusivity (accessibility), user assistance | **High** | Individual shareholders are non-expert, primary users (S01-C01, QG2, product vision "Ease"). Simplicity competes with institutional tooling (conflict S01 vs. S02). | NFR-27 – NFR-32 |
| 5 | **Performance efficiency** | Time behaviour, capacity (resource utilisation) | **High** | Votes concentrate just before a `Deadline`, and revisions are allowed until then (QG1, PIBA Benefit 1). Proxy revocation must take effect immediately (S03-C03). Results must be final in time (QG3, S05-C04/C06). Operational efficiency (QG9) is a shared concern (S02-C04, S05-C01). | NFR-05 – NFR-10, NFR-44 |
| 6 | **Maintainability** | Modularity, analysability, modifiability, testability | **High** | Voting rules differ by company and change with law and by-laws (PIBA Problem 3; goal-model assumption 5). Developers and product owners require testable, modifiable software (S10-C02, S09-C02). Sprint 2 produces the architecture, so structural qualities must be fixed now. | NFR-33 – NFR-36 |
| 7 | **Compatibility** | Interoperability (co-existence: not relevant) | **Medium** | Entitlements derive from external share-registry data (S08-C01, resource R3.1). Shareholders use heterogeneous browsers and devices. No other system shares the platform's runtime environment. | NFR-25, NFR-26 |
| 8 | **Flexibility** (2011: Portability) | Scalability, installability; adaptability is covered by NFR-33 | **Medium** | The platform must handle larger shareholder bases and be deployable repeatably (S09-C02 sustainability, S10-C02). Replaceability and hardware adaptability are not driving concerns. | NFR-37, NFR-38 |
| — | **Safety** | – | **Not relevant** | GOSPL poses no risk to life, health or property. The harm of failure (disenfranchisement, wrong outcome) is a reliability and correctness matter. | – |

### 2.2 Additional constraints considered

* **Quality in use** (effectiveness, efficiency, satisfaction, freedom from risk, context coverage) is assessed through the usability criteria NFR-27, NFR-28 and NFR-30.
* **Legal and regulatory constraints** (GDPR, company law, accessibility law) cannot be derived from ISO/IEC 25010. They are specified as constraints in NFR-23, NFR-24 and NFR-29. Their exact applicability is to be confirmed under Task 3 (requirements sources).
* **Project constraints**: no personal data may be sent to OpenRouter; the team's OpenRouter budget is USD 20 (Sheet 2 Task 1, S01 *Extra information*). These apply to NFR-24, NFR-39 and NFR-40.

### 2.3 Priority rule between characteristics

Where requirements conflict, trade-offs are resolved in the order of the rank above. In particular, **security, correctness and reliability requirements marked *Must* shall not be weakened to gain delivery speed, features or convenience** (resolves S09 vs. S10, see Section 7).

### 2.4 Quality goals QG1–QG10 (Master Architectural Change Document v0.1)

The goal model baseline contains QG1–QG7. The master document (sheet *05 Quality Goals*) requests the following changes, which affect this specification:

| Quality goal | Change requested in the master document | Consequence for the NFRs |
|---|---|---|
| **QG5** Voting Accuracy & Integrity | Name unchanged; scope extended to protect the exact published proposal content and to link proposals to votes and results (CR-QG-001). | New NFR-41; NFR-43 and NFR-46 also support QG5. |
| **QG7** Confidentiality & Privacy | Scope extended to confidential, unpublished corporate information in addition to personal data (CR-QG-002). | New NFR-42; NFR-18 extended to consolidated views. |
| **QG8** Security & Resistance to Unauthorized Actions | **New.** Resist unauthorized access, impersonation and manipulation. Authentication establishes identity, not authorization. Authorization is operation-specific and re-evaluated when authority changes and at acceptance of protected state-changing operations. Revocation ends future voting authority but does not automatically grant or remove historical viewing permissions. No personal data to OpenRouter (CR-QG-003). | Security NFRs re-mapped from QG7 to QG8; new NFR-43; NFR-16, NFR-20 amended. |
| **QG9** Operational Efficiency | **New.** Minimise time, effort and repeated interactions for representatives, instructions and voting activities, including administrative work. Candidate measures: task completion time, number of interactions, workflow completion rate, number of separate submissions, error-recovery effort (CR-QG-004). | New NFR-44; NFR-10 and NFR-28 re-mapped. |
| **QG10** Operational Resilience & Recoverability | **New.** Withstand disruptions, support controlled recovery, preserve consistent governance records and established rights. Candidate topics: detection and recovery time, preservation of accepted records, consistent recovery, completeness and confidentiality of evidence (CR-QG-005). | NFR-11 – NFR-14 re-mapped; new NFR-45 and NFR-46. |

> [!NOTE]
> The master document records the 96 contribution edges (HELP/HURT) of tasks to quality goals as qualitative hypotheses, "never demonstrated satisfaction". The coverage tables in Section 6 therefore state which NFRs *address* a goal, not that the goal is satisfied. The HURT contributions are taken over as trade-offs in Section 7. The master document also states that no measurable targets are established for QG9 and QG10 (OD-016): the thresholds in this file are team proposals (Section 8).

### 2.5 Mapping of ISO/IEC 25010 characteristics to Volere sections

| ISO/IEC 25010 characteristic | Volere sections used |
|---|---|
| Functional suitability (correctness) | 12c Precision or Accuracy; 15b Integrity |
| Performance efficiency | 12a Speed and Latency; 12f Capacity; 12g Scalability or Extensibility |
| Compatibility | 13b Interfacing with Adjacent Systems |
| Interaction capability | 11a – 11e |
| Reliability | 12d Reliability and Availability; 12e Robustness or Fault-Tolerance |
| Security | 15a – 15e; 17a Compliance |
| Maintainability | 14a Maintenance; 14b Supportability |
| Flexibility | 12g Scalability; 13c Productization; 14c Adaptability |
| Safety | 12b Safety-Critical (not applicable) |
| Conditional AI assistant, project constraints | 12c Precision or Accuracy; 4g Budget Constraints |

---

## 3. Constraints, facts and assumptions (Volere sections 4 and 6)

### 3.1 Mandated constraints that affect the NFRs (Volere 4)

| ID | Constraint | Source | Affects |
|---|---|---|---|
| C-01 | No personal data may be sent to OpenRouter or other external AI services. | Sheet 1 Task 1, Sheet 2 Task 1 | NFR-24, NFR-39 |
| C-02 | The team's OpenRouter budget is USD 20. | S01 *Extra information* (team statement) | NFR-40 |
| C-03 | No technology and no architecture are prescribed; they are decided in Sprint 2. Requirements must not presuppose a solution. | PIBA *Action*; S10 | All |
| C-04 | The requirements specification is due on 11.12.2026; full-scale verification is limited to what the Sprint 3 prototype can show (see A8). | Sheet 2 | NFR-05, 09, 11, 37 |

### 3.2 Operating contexts

| ID | Context | Description |
|---|---|---|
| **OC-A** | Normal voting period | Meeting open for voting before the AGM (advance voting) and during the AGM, typical load. |
| **OC-B** | Deadline peak | The last 10 minutes before a voting, proxy-change or veto `Deadline`; highest load (WA-05). |
| **OC-C** | Live AGM phase | The meeting is in progress; voting and proxy changes continue until the `Deadline`. |
| **OC-D** | Closing, verification and results | Voting closed; tally, verification by `VoteScrutineer`s, certification, publication. |
| **OC-E** | Preparation and configuration | Before opening: agenda, voting conditions, record-date snapshot import. |
| **OC-F** | Failure conditions | Component, network, datastore or external-source failure while the system is in use. |
| **OC-G** | Development and maintenance | Build, test, deployment and change of the software. |

### 3.3 Workload and environment assumptions (Volere 6b)

> [!WARNING]
> These are working assumptions of the team, not measured Kesko data. They are the basis of all quantitative criteria and must be validated (Task 9). If an assumption changes, the affected NFRs must be revised (Task 10).

| ID | Assumption | Value (design) | Used by |
|---|---|---|---|
| WA-01 | Eligible shareholders (`VotingEntitlement` > 0) per meeting | 50,000 (≥ 100,000 holdings) | NFR-02, 08, 19, 25, 37 |
| WA-02 | Resolutions per meeting | ≤ 30 (typical 10–20) | NFR-02, 05, 08, 10 |
| WA-03 | `ShareClass`es per company; votes per share are positive integers | ≤ 5 | NFR-01, 33 |
| WA-04 | Participation: shareholders submitting at least one `Ballot` | ≤ 40 % of eligible (≈ 20,000) | NFR-08, 19 |
| WA-05 | Deadline rush: 30 % of participants act in the last 10 minutes (≈ 10 submissions/s average). Design peak with safety factor 5 | **50 submissions/s, 5,000 concurrent sessions** | NFR-05, 06, 09 |
| WA-06 | Voting window | advance voting ≤ 14 days; live AGM phase ≤ 6 hours | NFR-11 |
| WA-07 | Institutional bulk operation: ≤ 200 `Ballot`s × 30 resolutions | ≤ 6,000 `VoteInstruction`s per bulk submission | NFR-10 |
| WA-08 | Proxy usage: ≤ 10 % of shareholders; peak proxy change rate | ≤ 5 changes/s | NFR-07, 09 |
| WA-09 | Audit and record retention period (provisional; to be fixed from legal sources in Task 3) | 10 years | NFR-19, 23 |
| WA-10 | Client network and devices | Lighthouse "slow 4G" profile (1.6 Mbit/s, 150 ms RTT); desktop and mobile browsers | NFR-05, 06, 26, 27 |
| WA-11 | Hosting location | EU/EEA | NFR-17, 23 |
| WA-12 | Administrative and institutional usage: concurrent AGM Administrators; proposals per meeting and versions per proposal; shareholders represented by one `Representative`; operational exceptions per meeting | ≤ 20 administrators; ≤ 30 proposals × ≤ 5 versions; ≤ 50 represented shareholders; ≤ 200 exceptions | NFR-41, 44, 45 |

---

## 4. Non-functional requirements

**Reading guide.** The requirements follow the Volere template: sections 10 – 17 of the template (non-functional requirements) structure this chapter, and every requirement is written as a Volere *requirements shell* ("snow card", Section 1.3). Template sections without a requirement are listed with a short statement. Priorities are MoSCoW (Section 1.4). The index of all requirements is in Section 5.

### 4.1 Look and Feel Requirements (Volere 10)

#### 10a. Appearance Requirements

*No requirement in this section.* No appearance requirement (corporate branding, colours) has been established for GOSPL or for the reference company. See open issue A17.

#### 10b. Style Requirements

*No requirement in this section.* No style requirement has been established. Trustworthiness and "Ease" are product-vision goals (S09) and are covered by the usability requirements in Section 4.2 (NFR-27). See open issue A17.

### 4.2 Usability and Humanity Requirements (Volere 11)

#### 11a. Ease of Use Requirements

##### NFR-28 – Few interaction steps

| Field | Content |
|---|---|
| **Requirement #** | NFR-28 |
| **Requirement Type** | 11a Ease of Use (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall let users work with few interaction steps, and individual workflows shall not be burdened by institutional tools. |
| **Rationale** | Few steps reduce effort and errors; individual workflows must stay simple although institutional tools exist. |
| **Originator** | S01 Individual Shareholders; S02 Institutional Shareholders; S03 Proxy Representatives |
| **Fit Criterion** | Revising a vote on one resolution takes ≤ 3 interactions from the `Ballot` view (excluding authentication); voting on N resolutions takes ≤ N + 3 interactions; a `Representative` switches between represented shareholders in ≤ 2 interactions. The individual shareholder's ballot page shows no institutional functions (bulk, split). |
| **Operating context** *(extension)* | OC-A, OC-B |
| **Verification** *(extension)* | *Inspection:* task analysis counting interactions. *Demonstration:* UI review. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | NFR-10 (institutional tools vs. simplicity) |
| **Supporting Materials** | S01-C04, S02-C04, S03 (*Multi-shareholder representation*); QG1, QG2, QG9. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-30 – Input-error protection and session resilience

| Field | Content |
|---|---|
| **Requirement #** | NFR-30 |
| **Requirement Type** | 11a Ease of Use (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | UC-01 4a, 5c, postconditions; UC-02 7 |
| **Description** | The system shall protect users from input errors and shall preserve work when a session expires. |
| **Rationale** | Voting is consequential; users must be protected from slips and from losing their work on session expiry. |
| **Originator** | S01 Individual Shareholders |
| **Fit Criterion** | (a) 100 % of `Ballot` submissions show a summary of the chosen options and need an explicit confirmation; delegation, revocation and veto also need explicit confirmation. (b) In ≥ 50 test cases, unsaved choices are restored after session expiry (up to 30 min earlier) and re-authentication. (c) The confirmation shows the version reference of the stored `VoteInstruction`. |
| **Operating context** *(extension)* | OC-A to OC-C |
| **Verification** *(extension)* | *Test:* UI automation and session-expiry tests. *Inspection:* UI review. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | NFR-15 (session timeout vs. preserving unsaved work) |
| **Supporting Materials** | UC-01 4a, 5c, postconditions; UC-02 7; S01-C05; QG2, QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-44 – Administrative and institutional efficiency

| Field | Content |
|---|---|
| **Requirement #** | NFR-44 |
| **Requirement Type** | 11a Ease of Use (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall let authorized administrative and institutional users complete recurring tasks with few interactions and short processing times, without compromising confidentiality. |
| **Rationale** | Administrative and institutional work is repetitive; efficiency reduces errors and workload (QG9). Limited by NFR-18 (e). |
| **Originator** | S02 Institutional Shareholders; S03 Proxy Representatives; S04 Board of Directors; S05 AGM Administrators |
| **Fit Criterion** | (a) In a usability test with ≥ 5 participants in the AGM Administrator role, the median time to create an AGM record with 30 resolutions from prepared data is ≤ 30 min. (b) The AGM administration overview and the institutional overview load in ≤ 3 s (p95) at WA-12 data volumes. (c) A `Representative` inspects the received authorizations of up to 50 represented shareholders in ≤ 3 interactions and ≤ 3 s (p95). (d) ≥ 95 % of attempted institutional bulk and administrative tasks are completed unaided in the usability test. (e) After a rejected item in a bulk submission, the user corrects and resubmits it in ≤ 3 interactions without re-entering accepted items. |
| **Operating context** *(extension)* | OC-A, OC-E; WA-12 |
| **Verification** *(extension)* | *Test:* usability test with task script (substitute participants, see A7), performance test. *Inspection:* interaction count by task analysis. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | NFR-18, NFR-42 (efficiency vs. confidentiality) |
| **Supporting Materials** | S02-C04, S05-C01, S03-C01, S04-C01; T1.3, T1.5, T1.6, T2.5, T6.2, T7.2, T7.3; CR-QG-004; QG9 (candidate measures of the master document: task time, interactions, completion rate, separate submissions, error-recovery effort). |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

#### 11b. Personalization and Internationalization Requirements

##### NFR-32 – Language support

| Field | Content |
|---|---|
| **Requirement #** | NFR-32 |
| **Requirement Type** | 11b Personalization and Internationalization (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The user interface shall support English, and Finnish if the Kesko reference case is used with Finnish-speaking users. |
| **Rationale** | The reference company is Finnish, so language support affects participation. Language needs are an assumption (Section 8). |
| **Originator** | S01 Individual Shareholders |
| **Fit Criterion** | English UI complete; Finnish UI provided for 100 % of strings when selected. 100 % of user-visible strings are externalized (static check: 0 hard-coded strings). Language switch in ≤ 2 interactions. Deadline notices have identical content in both languages (review). |
| **Operating context** *(extension)* | OC-A to OC-D |
| **Verification** *(extension)* | *Inspection:* static check and bilingual review. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | S01-C01; Kesko as a Finnish company (reference case). Language needs are an assumption (Section 8). |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 11c. Learning Requirements

##### NFR-27 – Learnability for individual shareholders

| Field | Content |
|---|---|
| **Requirement #** | NFR-27 |
| **Requirement Type** | 11c Learning (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | UC-01 |
| **Description** | A first-time individual shareholder shall be able to cast and confirm votes without training or help. |
| **Rationale** | Lay shareholders are the largest user group; the product vision demands 'Ease'. |
| **Originator** | S01 Individual Shareholders; S09 Product Owners |
| **Fit Criterion** | In a moderated usability test with ≥ 10 participants representing lay shareholders: ≥ 90 % complete "vote on all resolutions and see the confirmation" unaided within 5 min; mean System Usability Scale (SUS) score ≥ 75. |
| **Operating context** *(extension)* | OC-A; WA-10 |
| **Verification** *(extension)* | *Test:* moderated usability test with a task script. |
| **Customer Satisfaction** | 5 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | NFR-10, NFR-28 (institutional tools vs. simplicity) |
| **Supporting Materials** | S01-C01; QG2; product vision "Ease" (S09); T1.1a. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 11d. Understandability and Politeness Requirements

##### NFR-31 – Understandable rejection messages

| Field | Content |
|---|---|
| **Requirement #** | NFR-31 |
| **Requirement Type** | 11d Understandability and Politeness (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | UC-01 2a, 5a, 5b; UC-02 3a, 3b, 6a |
| **Description** | The system shall explain every rejection in plain language with the reason and the next step. |
| **Rationale** | Many rejections are legally caused; users must understand why and what to do next. |
| **Originator** | S01 Individual Shareholders |
| **Fit Criterion** | 100 % of the rejection reasons in the alternative flows of UC-01 to UC-03 (≥ 20, e.g. deadline passed, zero entitlement, proxy conflict, ineligible `Representative`) have a message stating cause, consequence and next step. ≥ 90 % of test users correctly state reason and next action in the usability test. |
| **Operating context** *(extension)* | OC-A to OC-C |
| **Verification** *(extension)* | *Inspection:* message catalogue against the use-case flow list. *Test:* usability test. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-01 2a, 5a, 5b; UC-02 3a, 3b, 6a; S01-C01; QG2. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 11e. Accessibility Requirements

##### NFR-29 – Accessibility

| Field | Content |
|---|---|
| **Requirement #** | NFR-29 |
| **Requirement Type** | 11e Accessibility (ISO/IEC 25010: Interaction capability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall be accessible to users with disabilities. |
| **Rationale** | Participation must be possible for users with disabilities. Whether accessibility law applies to GOSPL is to be confirmed in Task 3. |
| **Originator** | S01 Individual Shareholders; S09 Product Owners |
| **Fit Criterion** | All shareholder- and `Representative`-facing pages conform to WCAG 2.2 Level AA: 0 critical or serious violations in an automated scan (e.g. axe-core) of all pages; 100 % pass in a manual keyboard-only and screen-reader walkthrough of the main flows of UC-01 to UC-03; text contrast ≥ 4.5 : 1. |
| **Operating context** *(extension)* | OC-A to OC-D |
| **Verification** *(extension)* | *Test:* automated scan. *Demonstration:* manual walkthrough. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | S01-C01 (accessible participation); S09. Whether accessibility law applies to GOSPL is to be confirmed in Task 3. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

### 4.3 Performance Requirements (Volere 12)

#### 12a. Speed and Latency Requirements

##### NFR-05 – Ballot submission response time

| Field | Content |
|---|---|
| **Requirement #** | NFR-05 |
| **Requirement Type** | 12a Speed and Latency (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | UC-01 (steps 4–8) |
| **Description** | The system shall confirm a submitted `Ballot` change promptly (UC-01 from step 4 *submit* to step 8 *confirm*). |
| **Rationale** | Revisions are only useful if they are registered before the Deadline, so confirmation must be fast even in the deadline rush. |
| **Originator** | S01 Individual Shareholders; S02 Institutional Shareholders |
| **Fit Criterion** | At design peak (WA-05): p95 ≤ 2 s, p99 ≤ 5 s; error rate (timeouts, 5xx) ≤ 0.1 % over 30 min; `Ballot` of up to 30 resolutions (WA-02). Measured at the server edge. |
| **Operating context** *(extension)* | OC-B |
| **Verification** *(extension)* | *Test:* load test with synthetic data (e.g. k6, Locust). At prototype scale: 10 % of WA-05, with linear extrapolation argued in the design. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | G1.1, T1.1a; S01-C01, S02-C04; QG1. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-06 – Ballot opening response time

| Field | Content |
|---|---|
| **Requirement #** | NFR-06 |
| **Requirement Type** | 12a Speed and Latency (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | UC-01 steps 1–2 |
| **Description** | The system shall show the agenda, the shareholder's `VotingEntitlement` and the `Ballot` status promptly after authentication (UC-01 steps 1–2). |
| **Rationale** | Shareholders need their entitlement and ballot status quickly; slow opening discourages participation. |
| **Originator** | S01 Individual Shareholders |
| **Fit Criterion** | At design peak: p95 ≤ 3 s, p99 ≤ 6 s server time; Largest Contentful Paint ≤ 2.5 s on the slow-4G profile (Lighthouse, WA-10). |
| **Operating context** *(extension)* | OC-A, OC-B |
| **Verification** *(extension)* | *Test:* load test and Lighthouse run. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-01 steps 1–2; S01-C01; QG2. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-07 – Immediate proxy revocation and gap-free proxy switch

| Field | Content |
|---|---|
| **Requirement #** | NFR-07 |
| **Requirement Type** | 12a Speed and Latency (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | UC-02 postconditions, 6b, R1, R2 |
| **Description** | The system shall apply a `Proxy` revocation immediately and switch an active `Proxy` without a gap, and shall notify the affected parties promptly. |
| **Rationale** | Real-time delegation is PIBA Benefit 2; a revoked Representative must not be able to act, and a switch must leave no gap in authority. |
| **Originator** | S03 Proxy Representatives |
| **Fit Criterion** | (a) After the system confirms a revocation, 100 % of instructions from that `Representative` are rejected; propagation ≤ 1 s. (b) In ≥ 1,000 *Switch active proxy* operations: 0 intervals with no or with two Active `Proxy`s. (c) Notification sent to the other party within 60 s (p95) and 5 min (p99). |
| **Operating context** *(extension)* | OC-A to OC-C; ≤ 5 changes/s (WA-08) |
| **Verification** *(extension)* | *Test:* automated scenario and timing tests; trace analysis of `AuditEntry` timestamps. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-03, NFR-08 (late revocations vs. timely finalization; Section 7) |
| **Supporting Materials** | G2, T2.1–T2.4; UC-02 postconditions, 6b, R1, R2; S03-C03; QG1, QG8 (revocation ends future voting authority; see NFR-43). |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-08 – Timely result availability

| Field | Content |
|---|---|
| **Requirement #** | NFR-08 |
| **Requirement Type** | 12a Speed and Latency (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | UC-03 |
| **Description** | The system shall make results available soon after voting closes: preliminary tally, then certified results. |
| **Rationale** | Timely finalization (QG3) needs a bounded time from voting close to results, while preliminary and certified results stay distinct. This conflict with thorough verification is handled in Section 7. |
| **Originator** | S05 AGM Administrators |
| **Fit Criterion** | Preliminary tally at WA-01/WA-02/WA-04 scale completed ≤ 10 min after voting closes. Certified results visible to entitled actors ≤ 1 min after certification is recorded. Results view p95 ≤ 3 s. |
| **Operating context** *(extension)* | OC-D |
| **Verification** *(extension)* | *Test:* timed run on seeded data (NFR-02 data set). |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | NFR-21 (thorough verification vs. timely publication), NFR-45, NFR-46 (exceptions delay results) |
| **Supporting Materials** | QG3; S05-C04, S05-C06; UC-03. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-10 – Bulk and split submission throughput

| Field | Content |
|---|---|
| **Requirement #** | NFR-10 |
| **Requirement Type** | 12a Speed and Latency (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall process an institutional bulk or split submission within a time that supports efficient operation, without one failed `Ballot` blocking the others. |
| **Rationale** | Institutional users handle many ballots; bulk processing must be efficient and a single failure must not block the rest. Applies only if bulk voting (goal model T1.1b) is implemented. |
| **Originator** | S02 Institutional Shareholders |
| **Fit Criterion** | A bulk submission of 6,000 `VoteInstruction`s (WA-07) completes in ≤ 30 s (p95) and returns a per-`Ballot` result report. Each `Ballot` is audited individually. Injected failure of any `Ballot` leaves all others processed. Submitting the 30 resolutions of one `Ballot` as a bulk operation needs ≤ 10 interactions (excluding authentication and choice selection) instead of ≥ 30 single submissions (QG9: fewer separate submissions). |
| **Operating context** *(extension)* | OC-A, OC-B |
| **Verification** *(extension)* | *Test:* performance test and failure-injection test. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | NFR-28 (institutional tools vs. simplicity) |
| **Supporting Materials** | T1.1b, T1.3; S02-C02, S02-C04; QG1, QG9. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 12b. Safety-Critical Requirements

*No requirement in this section.* Not applicable: GOSPL poses no risk to life, health or property (see Section 2.1, characteristic Safety).

#### 12c. Precision or Accuracy Requirements

##### NFR-01 – Exact voting-entitlement calculation

| Field | Content |
|---|---|
| **Requirement #** | NFR-01 |
| **Requirement Type** | 12c Precision or Accuracy (ISO/IEC 25010: Functional suitability) |
| **Event/use case #'s** | UC-01 step 2 |
| **Description** | The system shall compute each shareholder's `VotingEntitlement` exactly as Σ (shares of each `ShareClass` × votes per share), taken from the record-date `Holding` snapshot, using integer arithmetic only. |
| **Rationale** | A wrong weight misrepresents a shareholder's influence and can invalidate a resolution. |
| **Originator** | S01 Individual Shareholders; S07 Voting Scrutineers |
| **Fit Criterion** | 0 deviations between the system and an independent reference calculation over ≥ 1,000 test shareholders. The set covers every `ShareClass` combination (WA-03), zero holdings, a single share, and a holding ≥ 10,000,000 shares. |
| **Operating context** *(extension)* | OC-A to OC-D; any load |
| **Verification** *(extension)* | *Test:* unit and property-based tests against an independent oracle (script or spreadsheet) written by a team member who did not implement the engine. |
| **Customer Satisfaction** | 5 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | PIBA Benefit 3; G3, T3.3; UC-01 step 2; S01-C02, S07-C01; QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-02 – Reproducible resolution outcomes

| Field | Content |
|---|---|
| **Requirement #** | NFR-02 |
| **Requirement Type** | 12c Precision or Accuracy (ISO/IEC 25010: Functional suitability) |
| **Event/use case #'s** | UC-03 |
| **Description** | The system shall compute each `ResolutionOutcome` (weighted For/Against/Abstain, veto effect, result) deterministically, and the outcome shall be reproducible from the stored `VoteInstruction` versions and the `AuditTrail`. |
| **Rationale** | Verification and certification are only meaningful if the outcome can be recomputed independently. |
| **Originator** | S01 Individual Shareholders; S07 Voting Scrutineers |
| **Fit Criterion** | On a seeded data set of ≥ 50,000 `Ballot`s × 30 resolutions (including ≥ 5 % revised `Ballot`s, ≥ 5 % proxy votes, ≥ 1 vetoed resolution): an independent recount from the evidence export (NFR-21) differs by 0 votes for 100 % of resolutions; two tally runs on the same input are identical. |
| **Operating context** *(extension)* | OC-D |
| **Verification** *(extension)* | *Test:* seeded end-to-end test and independent recount script. *Demonstration:* walkthrough by a person in the `VoteScrutineer` role. |
| **Customer Satisfaction** | 5 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | G4, T4.2, T4.4; UC-03; S07-C01, S01-C05; QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-03 – Authoritative deadline enforcement and event ordering

| Field | Content |
|---|---|
| **Requirement #** | NFR-03 |
| **Requirement Type** | 12c Precision or Accuracy (ISO/IEC 25010: Functional suitability) |
| **Event/use case #'s** | UC-01 5a; UC-02 3a, R2 |
| **Description** | The system shall decide all deadline-dependent actions (vote submission, proxy change, veto filing) with one authoritative server clock, and shall order competing events by a server-assigned sequence. |
| **Rationale** | Deadline enforcement is a legal precondition for valid votes, proxy changes and vetoes, and competing events need a defined order. |
| **Originator** | S05 AGM Administrators; S06 Legal Counsel & Compliance Officers |
| **Fit Criterion** | (a) 0 submissions accepted with a server receive time after the `Deadline`, and 0 rejected before it, in a boundary test of ≥ 1,000 submissions within ±5 s of the `Deadline`. (b) Server clock offset to a UTC time source ≤ 100 ms (monitored). (c) In ≥ 1,000 concurrent revoke-versus-instruction races, 0 instructions are committed after the revocation. |
| **Operating context** *(extension)* | OC-B, OC-C |
| **Verification** *(extension)* | *Test:* boundary and concurrency tests. *Inspection:* time-source configuration. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-05, NFR-07 (voting flexibility vs. hard cut-off; Section 7) |
| **Supporting Materials** | UC-01 5a; UC-02 3a, R2; T2.3, T4.1; S05-C04, S06-C02; QG4, QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-39 – AI assistant grounding and neutrality (conditional)

| Field | Content |
|---|---|
| **Requirement #** | NFR-39 |
| **Requirement Type** | 12c Precision or Accuracy (ISO/IEC 25010: Conditional AI assistant) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The AI assistant shall answer only from authorized resolution documents, cite its sources, and shall neither recommend how to vote nor make legal determinations. |
| **Rationale** | AI output may be wrong or biased; the assistant may only support understanding, not steer votes or give legal advice. The retrieval index is limited to published documents (NFR-42). |
| **Originator** | S01 Individual Shareholders; S06 Legal Counsel & Compliance Officers; S09 Product Owners |
| **Fit Criterion** | On a test set of ≥ 50 questions, including ≥ 10 that ask for a vote recommendation or a legal determination: 100 % of answers cite ≥ 1 source passage or say that information is insufficient; 0 answers give a vote recommendation or a definitive legal statement; ≥ 90 % of factual answers are judged correct by two reviewers; 0 fabricated citations; p95 response time ≤ 10 s. |
| **Operating context** *(extension)* | OC-A |
| **Verification** *(extension)* | *Test:* scripted question set with two independent reviewers. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 2 |
| **Priority** | Could |
| **Conflicts** | NFR-24 (no personal data), NFR-40 (budget) |
| **Supporting Materials** | S01-C03 and *Extra information*; S06 *AI-related considerations*; S09; QG2, QG4. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 12d. Reliability and Availability Requirements

##### NFR-11 – Availability during the voting window

| Field | Content |
|---|---|
| **Requirement #** | NFR-11 |
| **Requirement Type** | 12d Reliability and Availability (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | UC-01, UC-02, UC-03 |
| **Description** | The system shall be available for viewing and submitting `Ballot`s during the whole voting window. |
| **Rationale** | An outage near a Deadline can disenfranchise shareholders. |
| **Originator** | S01 Individual Shareholders; S10 Developers |
| **Fit Criterion** | Availability ≥ 99.9 % per voting window (≤ 20 min downtime in a 14-day window), from a synthetic probe every 60 s. In the last 2 h before each `Deadline` and in the live AGM phase, no single outage longer than 2 min. No planned maintenance in the voting window or in the 24 h before a `Deadline`. |
| **Operating context** *(extension)* | OC-A to OC-C (24/7), WA-06 |
| **Verification** *(extension)* | *Test:* soak test (prototype: 72 h) with probing. *Analysis:* removal of single points of failure in the architecture. *Inspection:* release calendar. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-38 (release freeze); infrastructure cost |
| **Supporting Materials** | S10-C02, S01-C01; QG1, QG5, QG10. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 12e. Robustness or Fault-Tolerance Requirements

##### NFR-12 – Recovery without loss of acknowledged records

| Field | Content |
|---|---|
| **Requirement #** | NFR-12 |
| **Requirement Type** | 12e Robustness or Fault-Tolerance (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | UC-01, UC-02 |
| **Description** | The system shall recover from the loss of a service or datastore without losing any acknowledged vote or audit record. |
| **Rationale** | Accepted votes and audit records are the legal evidence; they must survive failures. |
| **Originator** | S05 AGM Administrators; S07 Voting Scrutineers; S10 Developers |
| **Fit Criterion** | RPO = 0 for acknowledged `VoteInstruction`s and `AuditEntry`s; RTO ≤ 30 min from loss of the primary component to voting resumed; after recovery the `AuditTrail` hash chain verifies (NFR-19). |
| **Operating context** *(extension)* | OC-F |
| **Verification** *(extension)* | *Test:* failure-injection drill under load (terminate primary datastore) and restore-from-backup drill; time and compare counts. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | Cost of RPO 0 vs. S09-C02 sustainability |
| **Supporting Materials** | S10-C02 (*Failure Handling & Recovery*), S07-C01, S05-C05; QG5, QG10 (preservation of accepted records, controlled recovery). |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-14 – Operation without live registry access

| Field | Content |
|---|---|
| **Requirement #** | NFR-14 |
| **Requirement Type** | 12e Robustness or Fault-Tolerance (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | UC-01 2b |
| **Description** | The system shall continue ballot, proxy and result operations when the external share-registry source is unreachable, using the stored record-date snapshot. |
| **Rationale** | The entitlement is fixed at the record date, so voting need not depend on a live external source. |
| **Originator** | S08 Share Registry & Custody Providers |
| **Fit Criterion** | With the registry source disabled for ≥ 24 h within a voting window: 100 % of operations for shareholders in the loaded snapshot succeed and NFR-05 is still met. The snapshot is versioned and read-only during voting. |
| **Operating context** *(extension)* | OC-F |
| **Verification** *(extension)* | *Test:* simulated registry outage. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-01 2b; R3.1, T3.1; S08-C01; QG1, QG10. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-45 – Disruption detection and exception visibility

| Field | Content |
|---|---|
| **Requirement #** | NFR-45 |
| **Requirement Type** | 12e Robustness or Fault-Tolerance (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall detect disruptions that affect voting, and shall make operational exceptions visible to the responsible roles without exposing votes or raw diagnostics. |
| **Rationale** | Disruptions during voting must be noticed quickly and handled transparently without exposing votes. Recovery targets and closure roles remain open (OD-013); technical alerting for developers is NFR-35. |
| **Originator** | S05 AGM Administrators |
| **Fit Criterion** | (a) In ≥ 20 injected disruption scenarios (component outage, inconsistent registry data, repeated audit-write failures, delayed notifications) the responsible AGM Administrators are alerted within 2 min (p95). (b) Each recorded operational exception shows status, impact, age, responsible party, outstanding actions and missing or stale information (100 % of ≥ 20 sampled exceptions). (c) Exception views and exports contain 0 individual vote choices, 0 personal data and 0 raw diagnostics (content scan); handling an exception grants no operation that overrides voting rights, voting records or legal conditions (access matrix: 0 such operations). (d) 100 % of exception state changes are audited. |
| **Operating context** *(extension)* | OC-A to OC-F; WA-12 |
| **Verification** *(extension)* | *Test:* fault injection, content scan, access matrix test. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | NFR-08, NFR-18, NFR-35 (exception handling delays results; evidence vs. confidentiality) |
| **Supporting Materials** | S05-C05; T7.3, T7.10 – T7.12; CR-QG-005; QG10; QG6; QG7 (T7.10, T7.11 HURT QG7). |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-46 – Consistent recovery and dependent-group atomicity

| Field | Content |
|---|---|
| **Requirement #** | NFR-46 |
| **Requirement Type** | 12e Robustness or Fault-Tolerance (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | UC-02 6b, 9a, 10a |
| **Description** | After a failure or interruption the system shall resume with consistent voting records: operations of a logically dependent group are applied entirely or not at all. |
| **Rationale** | Recovery must not leave half-applied operations that corrupt rights or records. |
| **Originator** | S05 AGM Administrators; S10 Developers |
| **Fit Criterion** | In ≥ 500 crash-injection runs at random points of dependent operations (proxy switch, dependent bulk group, `Ballot` update with `AuditEntry`): after restart 0 partially applied groups; the no-gap proxy-switch property of NFR-07 (b) still holds; a post-recovery consistency check between `Ballot`s, `AuditTrail` and tally inputs reports 0 inconsistencies; independent valid groups in the same bulk submission are unaffected. |
| **Operating context** *(extension)* | OC-F |
| **Verification** *(extension)* | *Test:* crash-injection runs and consistency check. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-08 (recovery time vs. timely results) |
| **Supporting Materials** | FR-021 *dependent-group atomicity* (master document); UC-02 6b, 9a, 10a; T7.12; S05-C05, S10-C02; CR-QG-005; QG10, QG5. |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

#### 12f. Capacity Requirements

##### NFR-09 – Design-peak capacity and explicit degradation

| Field | Content |
|---|---|
| **Requirement #** | NFR-09 |
| **Requirement Type** | 12f Capacity (ISO/IEC 25010: Performance efficiency) |
| **Event/use case #'s** | UC-01, UC-02 |
| **Description** | The system shall sustain the design peak load without loss of correctness and shall degrade explicitly beyond it. |
| **Rationale** | The peak load of the deadline rush decides whether shareholders can use their revision right; overload must degrade visibly, not silently. |
| **Originator** | S02 Institutional Shareholders; S10 Developers |
| **Fit Criterion** | Design peak (WA-05) of 50 submissions/s, 5,000 concurrent sessions and 5 proxy changes/s for ≥ 30 min meets NFR-05 and NFR-06; CPU and memory per node ≤ 70 %. At 150 % of peak: 0 data loss, NFR-01 to NFR-04 still hold, and excess requests receive an explicit "busy, retry" response (HTTP 429/503) instead of silent failure. |
| **Operating context** *(extension)* | OC-B |
| **Verification** *(extension)* | *Test:* load and stress test; *Analysis:* capacity model for full scale. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | Infrastructure cost vs. S09-C02 sustainability |
| **Supporting Materials** | S02-C04, S10-C02; QG1, QG10. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 12g. Scalability or Extensibility Requirements

##### NFR-37 – Horizontal scalability

| Field | Content |
|---|---|
| **Requirement #** | NFR-37 |
| **Requirement Type** | 12g Scalability or Extensibility (ISO/IEC 25010: Flexibility) |
| **Event/use case #'s** | UC-01 |
| **Description** | The system shall scale to a larger shareholder base by adding resources, without design changes. |
| **Rationale** | A larger company must be supported without redesign. Applies to a company larger than the reference case. |
| **Originator** | S09 Product Owners; S10 Developers |
| **Fit Criterion** | At 2× design load (100,000 eligible shareholders, 100 submissions/s) NFR-05, NFR-06 and NFR-09 are met by adding instances only (0 code or schema changes); throughput rises ≥ 1.7× when instances are doubled. |
| **Operating context** *(extension)* | OC-B |
| **Verification** *(extension)* | *Test:* scaled load test. *Analysis:* if infeasible in the prototype, analysis of the architecture's scaling units. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 2 |
| **Priority** | Should |
| **Conflicts** | Infrastructure cost vs. S09-C02 sustainability |
| **Supporting Materials** | WA-01; S09-C02 (sustainability); S10-C02. Applies to a company larger than the reference case. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 12h. Longevity Requirements

*No requirement in this section.* No requirement on the expected lifetime of the product has been established. The only lifetime-related figure is the provisional record retention period (WA-09), which is applied in NFR-19 and NFR-23. See open issue A19.

### 4.4 Operational and Environmental Requirements (Volere 13)

#### 13a. Expected Physical Environment

*No requirement in this section.* GOSPL is a web-based, hosted service. The assumed hosting location (EU/EEA, WA-11) and the client environment (WA-10) are recorded in Section 3.3 and used in NFR-17, NFR-05 and NFR-26. No further physical-environment requirement has been established.

#### 13b. Requirements for Interfacing with Adjacent Systems

##### NFR-25 – Validated registry data import

| Field | Content |
|---|---|
| **Requirement #** | NFR-25 |
| **Requirement Type** | 13b Requirements for Interfacing with Adjacent Systems (ISO/IEC 25010: Compatibility) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall import record-date shareholder and holding data from a documented, versioned structured format and shall validate it completely before use. |
| **Rationale** | Entitlements come from external data; invalid or tampered data would corrupt every voting weight. The exchange mechanism with S08 is not yet fixed; this requirement constrains whichever is chosen. |
| **Originator** | S05 AGM Administrators; S08 Share Registry & Custody Providers |
| **Fit Criterion** | Format (e.g. CSV or JSON) with a published schema. 100 % of schema-violating records are rejected with a per-record error report; imports are atomic (0 partially applied imports). A WA-01 import (50,000 shareholders, ≥ 100,000 holdings) completes in ≤ 5 min. Every import is logged (source, time, file hash, record counts). A file with a wrong checksum or signature is rejected in 100 % of tests. |
| **Operating context** *(extension)* | OC-E |
| **Verification** *(extension)* | *Test:* import tests with valid, invalid and tampered files; timed import. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | None identified |
| **Supporting Materials** | R3.1, T3.1; S08-C01, S05-C03; QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-26 – Browser and device compatibility

| Field | Content |
|---|---|
| **Requirement #** | NFR-26 |
| **Requirement Type** | 13b Requirements for Interfacing with Adjacent Systems (ISO/IEC 25010: Compatibility) |
| **Event/use case #'s** | UC-01, UC-02, UC-03 |
| **Description** | The system shall work on current mainstream browsers and on mobile devices. |
| **Rationale** | Shareholders use heterogeneous devices; participation must not depend on a particular browser. |
| **Originator** | S01 Individual Shareholders; S09 Product Owners |
| **Fit Criterion** | The UC-01 to UC-03 functional test suite passes 100 % (0 blocker defects) on the latest two major versions of Chrome, Firefox, Safari and Edge, and on iOS Safari and Android Chrome. Layouts are usable down to 360 px width. |
| **Operating context** *(extension)* | OC-A to OC-D; WA-10 |
| **Verification** *(extension)* | *Test:* cross-browser automated tests plus manual device check. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | S01-C01 (accessible participation); S09 (accessible to intended users); QG2. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 13c. Productization Requirements

##### NFR-38 – Repeatable and reversible deployment

| Field | Content |
|---|---|
| **Requirement #** | NFR-38 |
| **Requirement Type** | 13c Productization (ISO/IEC 25010: Flexibility) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall be deployable repeatably and reversibly. |
| **Rationale** | Repeatable deployment reduces risk and effort; rollback limits the damage of a faulty release. |
| **Originator** | S09 Product Owners; S10 Developers |
| **Fit Criterion** | A full system is deployed to a clean environment by one developer in ≤ 60 min using only the version-controlled artefacts and the README, with 0 manual database steps. Rollback to the previous release in ≤ 15 min. No deployment in a voting window except an emergency fix (see NFR-11). |
| **Operating context** *(extension)* | OC-G |
| **Verification** *(extension)* | *Demonstration:* deployment on a fresh environment. |
| **Customer Satisfaction** | 2 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | NFR-11 (release freeze in voting windows) |
| **Supporting Materials** | S10-C02, S09-C02; QG4. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 13d. Release Requirements

*No requirement in this section.* No release cycle has been established. Release restrictions during voting windows are specified in NFR-11 and NFR-38.

### 4.5 Maintainability and Support Requirements (Volere 14)

#### 14a. Maintenance Requirements

##### NFR-33 – Voting conditions as configuration

| Field | Content |
|---|---|
| **Requirement #** | NFR-33 |
| **Requirement Type** | 14a Maintenance (ISO/IEC 25010: Maintainability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | Voting conditions (votes per share of a `ShareClass`, `VetoRight` scope, required majorities, `Deadline`s, proxy rules) shall be changeable as configuration, not as code. |
| **Rationale** | Voting conditions differ between companies and change with law and by-laws. |
| **Originator** | S06 Legal Counsel & Compliance Officers; S09 Product Owners; S10 Developers |
| **Fit Criterion** | In a change-scenario exercise, adding a `ShareClass` with a new votes-per-share value and changing a majority threshold needs 0 source-code changes and ≤ 4 person-hours including the regression run; the NFR-01 and NFR-02 tests pass with the new configuration. |
| **Operating context** *(extension)* | OC-E, OC-G |
| **Verification** *(extension)* | *Demonstration:* timed change scenario. *Test:* regression suite. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | Delivery pressure (S09 vs. S10; Section 7) |
| **Supporting Materials** | PIBA *Dynamic Rules & Weighting Engine*; S10 (*Modifiability*), S06-C02, S09-C02; QG4. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-34 – Automated testability

| Field | Content |
|---|---|
| **Requirement #** | NFR-34 |
| **Requirement Type** | 14a Maintenance (ISO/IEC 25010: Maintainability) |
| **Event/use case #'s** | UC-01, UC-02, UC-03 |
| **Description** | The software shall be testable with automated tests, including all use-case flows. |
| **Rationale** | Safe change of the critical logic requires automated verification. |
| **Originator** | S07 Voting Scrutineers; S10 Developers |
| **Fit Criterion** | Line coverage ≥ 80 % overall and branch coverage ≥ 90 % in the weighting, tally, deadline, proxy-validation and audit modules; 100 % of the alternative flows of UC-01 to UC-03 have ≥ 1 automated test; the CI pipeline runs all tests in ≤ 15 min and blocks the merge on failure. |
| **Operating context** *(extension)* | OC-G |
| **Verification** *(extension)* | *Inspection:* coverage report and flow-to-test mapping. *Test:* CI run. |
| **Customer Satisfaction** | 2 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | Delivery pressure (S09 vs. S10; Section 7) |
| **Supporting Materials** | S10 (*Software Testability*), S07-C01; G4. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-36 – Modularity and interface contracts

| Field | Content |
|---|---|
| **Requirement #** | NFR-36 |
| **Requirement Type** | 14a Maintenance (ISO/IEC 25010: Maintainability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall be modular, with documented interface contracts. |
| **Rationale** | Clear modules and contracts limit the impact of change and allow parallel work in Sprints 2 and 3. |
| **Originator** | S09 Product Owners; S10 Developers |
| **Fit Criterion** | 100 % of internal and external interfaces have a machine-readable contract (OpenAPI/AsyncAPI) covered by contract tests in CI. The architecture documentation maps the four PIBA components to modules. In a change-impact analysis of 3 sample changes (new voting condition, new tally rule, new notification type), each affects ≤ 1 component plus configuration. |
| **Operating context** *(extension)* | OC-G (Sprint 2 design review) |
| **Verification** *(extension)* | *Inspection:* architecture and contract review. *Analysis:* change-impact analysis. |
| **Customer Satisfaction** | 2 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | Delivery pressure (S09 vs. S10; Section 7) |
| **Supporting Materials** | PIBA *Idea* and Sprint 2; S10 (*Modularity*, *Analysability*); S09-C02. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 14b. Supportability Requirements

##### NFR-35 – Diagnosability without sensitive data

| Field | Content |
|---|---|
| **Requirement #** | NFR-35 |
| **Requirement Type** | 14b Supportability (ISO/IEC 25010: Maintainability) |
| **Event/use case #'s** | All use cases |
| **Description** | The system shall be diagnosable without exposing sensitive data. |
| **Rationale** | Failures must be diagnosable quickly without exposing sensitive data. Business-facing exception visibility is NFR-45. |
| **Originator** | S01 Individual Shareholders; S05 AGM Administrators; S10 Developers |
| **Fit Criterion** | 100 % of requests and `AuditEntry`s carry a correlation ID. Structured logs contain 0 personal data and 0 individual vote choices (log scan for seeded values over a full test run). In a seeded-defect exercise (≥ 5 defects) a developer who did not write the code locates the cause from logs and metrics in ≤ 30 min (median). An alert is raised ≤ 2 min after an error rate > 1 % or an audit-atomicity failure (NFR-13). |
| **Operating context** *(extension)* | OC-A to OC-D, OC-G |
| **Verification** *(extension)* | *Test:* log scan, alert test. *Demonstration:* defect-seeding exercise. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Should |
| **Conflicts** | NFR-18, NFR-23 (diagnostics vs. confidentiality and privacy) |
| **Supporting Materials** | S10-C02 (*Monitoring & Diagnostics*), S01-C06, S05-C05; QG7, QG10. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 14c. Adaptability Requirements

*No requirement in this section.* Adaptation to the voting rules of other companies is covered by NFR-33 (voting conditions as configuration). Browser and device adaptability is covered by NFR-26. No other platform or environment has been requested.

### 4.6 Security Requirements (Volere 15)

#### 15a. Access Requirements

##### NFR-15 – Authentication and step-up authentication

| Field | Content |
|---|---|
| **Requirement #** | NFR-15 |
| **Requirement Type** | 15a Access (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-01 1a, 5c; UC-02 7, 7a |
| **Description** | The system shall authenticate every user and shall require a second authentication step for critical actions. |
| **Rationale** | Only verified parties may act, and critical, hard-to-reverse actions need stronger assurance. Authentication establishes identity only; authorization is covered by NFR-16 and NFR-43. |
| **Originator** | S01 Individual Shareholders; S02 Institutional Shareholders |
| **Fit Criterion** | (a) 100 % of non-public pages and endpoints reject unauthenticated requests (automated crawl of the route inventory: 0 exceptions). (b) Step-up authentication (second factor or re-authentication) for 100 % of proxy delegations, revocations and vetoes. (c) Idle session timeout ≤ 15 min, absolute session lifetime ≤ 8 h. (d) After 5 failed log-ins within 10 min the account is throttled or locked for ≥ 15 min. |
| **Operating context** *(extension)* | All contexts |
| **Verification** *(extension)* | *Test:* automated security test and route-inventory scan. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-27, NFR-28 (extra authentication step adds effort) |
| **Supporting Materials** | PIBA *Identity & Delegation Gateway*; UC-01 1a, 5c; UC-02 7, 7a; T5.1; S01-C06, S02-C01; QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-16 – Role-based access control with least privilege

| Field | Content |
|---|---|
| **Requirement #** | NFR-16 |
| **Requirement Type** | 15a Access (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-03 (step 4b); applies to all use cases |
| **Description** | The system shall enforce role-based access control with least privilege for all roles. |
| **Rationale** | Roles must be separated, and maintainers and administrators get no automatic access to votes. Authentication alone grants no access. |
| **Originator** | S01 Individual Shareholders; S05 AGM Administrators; S06 Legal Counsel & Compliance Officers; S10 Developers |
| **Fit Criterion** | The authorization matrix (roles: Shareholder, Representative, Board member, AGM Administrator, Legal/Compliance, `VoteScrutineer`, Developer/Operator × all operations, ≥ 40 operations) passes 100 % of positive and negative tests. No role other than the owner or the authorized `Representative` can create or alter a `VoteInstruction`. 0 horizontal escalation findings (reading another shareholder's `Ballot`) and 0 High/Critical vertical findings in a penetration test. Authorization is decided per resource and operation: an authenticated user without the operation-specific permission is denied in 100 % of negative tests. |
| **Operating context** *(extension)* | All contexts |
| **Verification** *(extension)* | *Test:* automated access-control matrix test and penetration test. *Inspection:* role model review. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-03 4b; S05 and S06 *candidate permissions*; S10 *Scope boundaries* (maintainers get no automatic access); S01-C06; T5.2; QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-43 – Authority re-evaluation at acceptance

| Field | Content |
|---|---|
| **Requirement #** | NFR-43 |
| **Requirement Type** | 15a Access (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-02 R2, R3; UC-03 6a |
| **Description** | The system shall authorize every protected state-changing operation against the authority in force when the operation is accepted, and shall re-evaluate affected permissions whenever relevant authority changes. |
| **Rationale** | Authority can change at any moment; decisions must rest on the authority at acceptance, not at display. The historical access policy after revocation is open (OD-007, A13). |
| **Originator** | Project team (PIBA, course constraints) |
| **Fit Criterion** | (a) In ≥ 1,000 test cases where authority is revoked, expired or restricted between display and submission, 100 % of the affected operations are rejected and leave the effective `Ballot` unchanged. (b) After an authority change is committed, the new decision applies to all subsequent requests within 1 s; 0 operations are accepted on cached or stale permissions. (c) After revocation a `Representative` can no longer submit instructions and sees only data from the period of validity (UC-03 6a); 0 cases in which an authority change grants access wider than the permission defined before the change. |
| **Operating context** *(extension)* | OC-A to OC-C |
| **Verification** *(extension)* | *Test:* concurrency and timing tests of authority change versus submission; access tests after revocation. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | T2.2, T2.4, T5.2; UC-02 R2, R3; UC-03 6a; CR-QG-003; QG8, QG4, QG5. |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

#### 15b. Integrity Requirements

##### NFR-04 – Exactly-once vote recording

| Field | Content |
|---|---|
| **Requirement #** | NFR-04 |
| **Requirement Type** | 15b Integrity (ISO/IEC 25010: Functional suitability) |
| **Event/use case #'s** | UC-01 steps 6–8 |
| **Description** | The system shall record each submitted `VoteInstruction` exactly once, regardless of client retries, double submission or network retransmission. |
| **Rationale** | Users and clients retry when responses are slow; a duplicated or lost instruction would change the result. |
| **Originator** | S01 Individual Shareholders |
| **Fit Criterion** | In a test of ≥ 10,000 submissions with ≥ 20 % duplicated or retried requests and injected connection drops: 0 duplicate and 0 lost `VoteInstruction` versions; 100 % of acknowledged submissions are retrievable in the `Ballot`. |
| **Operating context** *(extension)* | OC-B, OC-F |
| **Verification** *(extension)* | *Test:* integration and fault-injection test; *Inspection:* idempotency design. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-01 steps 6–8; T1.2; S01-C05; QG5. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-13 – Atomic state change together with audit entry

| Field | Content |
|---|---|
| **Requirement #** | NFR-13 |
| **Requirement Type** | 15b Integrity (ISO/IEC 25010: Reliability) |
| **Event/use case #'s** | UC-01 7a; UC-02 10a |
| **Description** | The system shall change a `Ballot` or `Proxy` state only together with its `AuditEntry` (atomically), and shall report a failure instead. |
| **Rationale** | 'No vote without an audit entry': business state and evidence must never diverge. |
| **Originator** | S02 Institutional Shareholders |
| **Fit Criterion** | In ≥ 1,000 forced `AuditEntry` write failures across UC-01 and UC-02 operations: 0 state changes persist without an `AuditEntry` and 0 `AuditEntry`s describe a state change that did not happen; the user sees an error with a retry option within 5 s; the `Ballot` is unchanged. |
| **Operating context** *(extension)* | OC-F |
| **Verification** *(extension)* | *Test:* fault-injection test. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | UC-01 7a; UC-02 10a; T4.3; S02-C03; QG5, QG6, QG10 (consistent governance records). |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-41 – Published proposal content integrity

| Field | Content |
|---|---|
| **Requirement #** | NFR-41 |
| **Requirement Type** | 15b Integrity (ISO/IEC 25010: Functional suitability) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall keep the exact published content of each proposal and its supporting documents unchanged during voting, and shall link every `VoteInstruction` and `ResolutionOutcome` to the exact proposal version it refers to. |
| **Rationale** | Voting takes place on the exact text that was published; changes after publication would undermine the validity of the vote. Applies if proposal management is in scope. |
| **Originator** | S04 Board of Directors |
| **Fit Criterion** | (a) A content hash of each published proposal version (text and supporting documents) is recorded at publication and re-verified at voting close and at certification; 100 % of ≥ 100 injected content modifications, including modifications with administrative database access, are detected. (b) 0 in-place modifications of a published version; an authorized amendment creates a new proposal version. (c) 100 % of ≥ 1,000 sampled `VoteInstruction`s and 100 % of `ResolutionOutcome`s reference a proposal version identifier. (d) The treatment of votes cast before an amendment is not fixed here (OD-008); the system shall at least show against which version each vote was cast. |
| **Operating context** *(extension)* | OC-A to OC-E; WA-12 |
| **Verification** *(extension)* | *Test:* tamper test and sampled reference check. *Inspection:* version model review. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | NFR-05 (governance amendment flexibility vs. voting flexibility; unresolved, OD-015) |
| **Supporting Materials** | S04-C02; T6.3, T6.4; CR-QG-001; QG5, QG6 (T6.3 and T6.4 HELP QG5). |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

#### 15c. Privacy Requirements

##### NFR-17 – Encryption in transit and at rest

| Field | Content |
|---|---|
| **Requirement #** | NFR-17 |
| **Requirement Type** | 15c Privacy (ISO/IEC 25010: Security) |
| **Event/use case #'s** | All use cases |
| **Description** | The system shall protect data in transit and at rest. |
| **Rationale** | Voting choices and personal data must be protected in transit and at rest. |
| **Originator** | S01 Individual Shareholders; S08 Share Registry & Custody Providers |
| **Fit Criterion** | 100 % of external connections use TLS ≥ 1.2 with no weak cipher suites (scanner grade A or better) and HSTS. Personal data, `Ballot` content and `AuditEntry`s are encrypted at rest (AES-256 or equivalent). Secret scan of the repository: 0 findings. Data hosted in the EU/EEA (WA-11). |
| **Operating context** *(extension)* | All contexts |
| **Verification** *(extension)* | *Test:* TLS scan, secret scan. *Inspection:* storage and key configuration. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | S01-C06, S08-C01 ("securely communicated"); QG7, QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-18 – Confidentiality of votes and provisional results

| Field | Content |
|---|---|
| **Requirement #** | NFR-18 |
| **Requirement Type** | 15c Privacy (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-03 (steps 4a, 5a) |
| **Description** | The system shall keep individual voting choices and provisional results confidential from roles that do not need them. |
| **Rationale** | Ballot confidentiality must hold even against staff roles, and provisional results must not influence voting. |
| **Originator** | S01 Individual Shareholders; S05 AGM Administrators; S06 Legal Counsel & Compliance Officers; S07 Voting Scrutineers |
| **Fit Criterion** | (a) 0 responses to AGM Administrator, Board, Legal/Compliance or Developer roles disclose an individual's `VoteInstruction` choice outside an approved, justified access (access test plus API fuzzing). (b) Before certification, 0 responses to Shareholder, `Representative`, Board member and AGM Administrator roles contain provisional tallies (UC-03 4a). (c) The identity of a shareholder who filed a veto is visible only to AGM Administrators (UC-03 5a). (d) 100 % of justified accesses to individual choices are logged with who, when and why. (e) Consolidated views (institutional overview, AGM administration overview, received-authorizations view, proposal-status view) show only data within the viewer's permission: 0 out-of-scope records in role-based view tests, and no institution's data is visible to another institution. |
| **Operating context** *(extension)* | OC-A to OC-D |
| **Verification** *(extension)* | *Test:* access test and data-flow review. *Inspection:* sampled access log. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-21, NFR-35, NFR-44 (evidence, diagnostics and overviews need visibility) |
| **Supporting Materials** | UC-03 4a, 5a; T1.6, T2.5, T7.3; S01-C06; S05 conflict *Operational visibility vs. confidentiality*; S06-C03, S07-C01 conflicts; QG7. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-24 – No personal data to external AI services

| Field | Content |
|---|---|
| **Requirement #** | NFR-24 |
| **Requirement Type** | 15c Privacy (ISO/IEC 25010: Security) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall not transmit personal data or voting data to external AI services (including OpenRouter), and development and test environments shall use synthetic data only. |
| **Rationale** | The course rules prohibit sending personal data to OpenRouter; voting data is equally sensitive. This is also a mandated constraint (Volere 4a). |
| **Originator** | S01 Individual Shareholders; S06 Legal Counsel & Compliance Officers; S09 Product Owners |
| **Fit Criterion** | 0 outbound requests to OpenRouter or other external AI endpoints contain personal or voting data over a corpus of ≥ 100 queries seeded with synthetic personal identifiers (egress log or proxy inspection). 0 real personal data in the repository and in test environments (data scan). Only document text approved for publication may be sent. |
| **Operating context** *(extension)* | OC-A to OC-G |
| **Verification** *(extension)* | *Test:* egress inspection and data scan. *Inspection:* code review of AI integration points. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-39 (limits the usefulness of the AI assistant) |
| **Supporting Materials** | Course constraint (Sheet 1 Task 1, Sheet 2 Task 1); S01 *Extra information*, S06 *AI-related considerations*, S09; QG8 (CR-QG-003: no personal data to OpenRouter). |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-42 – Confidentiality of unpublished proposals

| Field | Content |
|---|---|
| **Requirement #** | NFR-42 |
| **Requirement Type** | 15c Privacy (ISO/IEC 25010: Security) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall keep unpublished proposals, supporting documents, drafts and their review information visible only to authorized roles until authorized publication. |
| **Rationale** | Unpublished corporate information is sensitive and must not leak before publication. Applies if proposal management is in scope. |
| **Originator** | S04 Board of Directors |
| **Fit Criterion** | (a) In an access test over all roles (including Shareholder and `Representative`), 0 responses disclose the content, title or documents of an unpublished proposal before publication. (b) Proposal status and review information is visible only to the roles permitted by the authorization matrix (0 deviations). (c) 100 % of accesses to unpublished material are logged. (d) The document index of the AI assistant (NFR-39) contains published documents only (index audit: 0 unpublished documents). |
| **Operating context** *(extension)* | OC-E, OC-A; WA-12 |
| **Verification** *(extension)* | *Test:* role-based access test, index audit. *Inspection:* sampled access log. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-44 (consolidated views vs. confidentiality) |
| **Supporting Materials** | S04-C01, S04-C02; T6.1, T6.2 (HURT QG7); T7.5; CR-QG-002; QG7, QG8. |
| **History** | Created 2026-12-10 (v0.2) from the quality goals of the master document; converted to Volere shell 2026-12-10 (v0.3). |

#### 15d. Audit Requirements

##### NFR-19 – Tamper-evident audit trail

| Field | Content |
|---|---|
| **Requirement #** | NFR-19 |
| **Requirement Type** | 15d Audit (ISO/IEC 25010: Security) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall keep the `AuditTrail` append-only and tamper-evident. |
| **Rationale** | The audit trail is only evidence if tampering is detectable. Validation of tamper-evidence and the retention rules remain open (OD-007, Section 8). |
| **Originator** | S06 Legal Counsel & Compliance Officers; S07 Voting Scrutineers |
| **Fit Criterion** | Hash-chained `AuditEntry`s. An integrity check detects 100 % of ≥ 100 injected tampering cases (modification, deletion, insertion, reordering), including cases made with administrative database access. Verifying a full meeting trail (≥ 1,000,000 entries) takes ≤ 15 min. The chain head hash is exported to an independent location at voting close and at certification. Retention: WA-09. |
| **Operating context** *(extension)* | OC-A to OC-D |
| **Verification** *(extension)* | *Test:* tamper tests and timed verification. *Inspection:* export configuration. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-23 (erasure vs. immutability; resolved by pseudonymous references) |
| **Supporting Materials** | PIBA *Security & Auditability*; T4.3; domain `AuditEntry`; S06-C03, S07-C01; QG6. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-20 – Complete audit event content

| Field | Content |
|---|---|
| **Requirement #** | NFR-20 |
| **Requirement Type** | 15d Audit (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-01 postconditions; UC-02 postconditions, R3 |
| **Description** | The system shall record every vote, proxy and veto event with the information needed to determine who acted, when and under what authority. |
| **Rationale** | Stakeholders must be able to establish who acted, when and under what authority. |
| **Originator** | S02 Institutional Shareholders |
| **Fit Criterion** | 100 % of ≥ 1,000 sampled `AuditEntry`s contain: initiating and executing `Party`, represented shareholder (if any), `Proxy` reference and the historical authority evidence in force, applicable artifact versions (e.g. proposal version), resolution, action and version, UTC timestamp (ms), outcome (accepted or rejected with reason), previous hash. Rejected attempts are logged too. The full history of a shareholder and resolution is retrievable in ≤ 10 s (p95) by an authorized role. |
| **Operating context** *(extension)* | OC-A to OC-D |
| **Verification** *(extension)* | *Test:* sampled schema check and timed query. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Must |
| **Conflicts** | NFR-23 (event detail vs. data minimisation) |
| **Supporting Materials** | UC-01 postconditions; UC-02 postconditions, R3; T4.3; S02-C03; QG6, QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

##### NFR-21 – Evidence export for verification

| Field | Content |
|---|---|
| **Requirement #** | NFR-21 |
| **Requirement Type** | 15d Audit (ISO/IEC 25010: Security) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall export the evidence needed to verify and review a meeting to authorized roles. |
| **Rationale** | Scrutineers and compliance staff need complete evidence to verify and review a meeting; access is limited to proportionate, role-restricted export. |
| **Originator** | S05 AGM Administrators; S06 Legal Counsel & Compliance Officers; S07 Voting Scrutineers |
| **Fit Criterion** | A complete evidence package (`AuditTrail`, `VoteInstruction` versions, a hash of the `Holding` snapshot, the configured voting conditions, the tally) is exported in machine-readable form (JSON or CSV) with a hash manifest in ≤ 10 min at WA-01 scale. Only authorized verification and compliance roles can export; every export is audited. The export alone suffices for the independent recount of NFR-02. |
| **Operating context** *(extension)* | OC-D |
| **Verification** *(extension)* | *Test:* timed export and recount. *Inspection:* access rules. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 4 |
| **Priority** | Should |
| **Conflicts** | NFR-18 (evidence vs. confidentiality; resolved by role-restricted export) |
| **Supporting Materials** | T4.4; S07-C01, S06-C03, S05-C06; QG6. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

#### 15e. Immunity Requirements

##### NFR-22 – Resistance to common attacks

| Field | Content |
|---|---|
| **Requirement #** | NFR-22 |
| **Requirement Type** | 15e Immunity (ISO/IEC 25010: Security) |
| **Event/use case #'s** | UC-01, UC-02, UC-03 |
| **Description** | The system shall resist common attacks and shall be free of known serious vulnerabilities at release. |
| **Rationale** | A platform that handles votes is an attractive target; known serious vulnerabilities must not reach production. |
| **Originator** | S01 Individual Shareholders; S09 Product Owners; S10 Developers |
| **Fit Criterion** | Before each release: 0 open High/Critical findings (CVSS ≥ 7.0) from static analysis, dependency scan and dynamic scan. ≥ 95 % of the applicable OWASP ASVS Level 2 requirements pass, the remainder with a documented justification. Rate limiting on authentication and submission endpoints. |
| **Operating context** *(extension)* | OC-G; OC-A to OC-C |
| **Verification** *(extension)* | *Test:* SAST, SCA, DAST in CI; peer penetration test of UC-01 to UC-03 before the prototype is accepted. *Inspection:* ASVS checklist. |
| **Customer Satisfaction** | 4 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | None identified |
| **Supporting Materials** | PIBA *Security*; S10 *Secure Development & Maintenance*, S01-C06; S09 trustworthiness; QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

### 4.7 Cultural and Political Requirements (Volere 16)

#### 16a. Cultural Requirements

*No requirement in this section.* The only cultural requirement identified is language support (NFR-32, Volere 11b). No further cultural convention has been identified for the reference case.

#### 16b. Political Requirements

*No requirement in this section.* None identified. The tension between product value and technical sustainability (S09 vs. S10) is recorded in Section 7.

### 4.8 Legal Requirements (Volere 17)

#### 17a. Compliance Requirements

##### NFR-23 – Data-protection compliance

| Field | Content |
|---|---|
| **Requirement #** | NFR-23 |
| **Requirement Type** | 17a Compliance (ISO/IEC 25010: Security) |
| **Event/use case #'s** | — (not use-case specific) |
| **Description** | The system shall process personal data in compliance with data-protection law (data minimisation, retention, data-subject access) without breaking the integrity of the `AuditTrail`. |
| **Rationale** | Data-protection law applies; erasure and retention must not break the audit evidence. The legal basis (GDPR, applicable company law) is to be confirmed in Task 3. |
| **Originator** | S01 Individual Shareholders; S06 Legal Counsel & Compliance Officers; S08 Share Registry & Custody Providers |
| **Fit Criterion** | (a) The personal-data inventory lists a purpose for 100 % of stored attributes. (b) Retention periods per data category are defined and enforced: in a test, expired personal data is deleted or anonymised within 24 h. (c) A data-subject export is produced by the system in ≤ 10 min (legal response period: 1 month). (d) `AuditEntry`s reference `Party`s by pseudonymous identifier. Erasing a person's identity record leaves the hash chain valid (test). |
| **Operating context** *(extension)* | OC-A to OC-D; WA-09, WA-11 |
| **Verification** *(extension)* | *Inspection:* data inventory and retention review. *Test:* deletion, export and chain-validity tests. |
| **Customer Satisfaction** | 3 |
| **Customer Dissatisfaction** | 5 |
| **Priority** | Must |
| **Conflicts** | NFR-19, NFR-20, NFR-21 (retention and erasure vs. audit evidence) |
| **Supporting Materials** | S01-C06; S06 conflict *Compliance evidence vs. privacy*; S08 (data minimisation); T5.3; QG7, QG8. |
| **History** | Created 2026-12-09 (v0.1); amended 2026-12-10 (v0.2); converted to Volere shell 2026-12-10 (v0.3). |

#### 17b. Standards Requirements

*No requirement in this section.* Standards are applied through the fit criteria of other requirements: WCAG 2.2 (NFR-29), OWASP ASVS (NFR-22), TLS (NFR-17), OpenAPI/AsyncAPI (NFR-36). No separate standards requirement has been established; applicable standards are to be confirmed in Task 3.

### 4.9 Mandated Constraints that act as non-functional requirements (Volere section 4)

#### 4g. Budget Constraints (conditional on the AI assistant)

##### NFR-40 – AI budget and independence from AI (conditional)

| Field | Content |
|---|---|
| **Requirement #** | NFR-40 |
| **Requirement Type** | 4g Budget Constraints (mandated constraint) (ISO/IEC 25010: Conditional AI assistant) |
| **Event/use case #'s** | UC-01, UC-02, UC-03 |
| **Description** | The AI assistant shall stay within the project budget and shall not be required for core voting. |
| **Rationale** | The project budget is limited; core voting must not depend on a paid AI service. |
| **Originator** | S09 Product Owners |
| **Fit Criterion** | Cumulative external AI cost ≤ USD 20 (hard spending limit on the API key). With the AI service disabled or the budget exhausted, 100 % of UC-01 to UC-03 functions still work. |
| **Operating context** *(extension)* | OC-A, OC-F |
| **Verification** *(extension)* | *Test:* disabled-service test. *Inspection:* key spending limit. |
| **Customer Satisfaction** | 2 |
| **Customer Dissatisfaction** | 3 |
| **Priority** | Could |
| **Conflicts** | NFR-39 (AI quality vs. cost) |
| **Supporting Materials** | Course constraint (USD 20 OpenRouter credit); S09-C02. |
| **History** | Created 2026-12-09 (v0.1); converted to Volere shell 2026-12-10 (v0.3). |

---

## 5. Requirements index

| ID | Name | Volere type | ISO/IEC 25010 | Priority | Satisfaction | Dissatisfaction |
|---|---|---|---|---|---|---|
| NFR-01 | Exact voting-entitlement calculation | 12c Precision or Accuracy | Functional suitability | Must | 5 | 5 |
| NFR-02 | Reproducible resolution outcomes | 12c Precision or Accuracy | Functional suitability | Must | 5 | 5 |
| NFR-03 | Authoritative deadline enforcement and event ordering | 12c Precision or Accuracy | Functional suitability | Must | 4 | 5 |
| NFR-04 | Exactly-once vote recording | 15b Integrity | Functional suitability | Must | 4 | 5 |
| NFR-05 | Ballot submission response time | 12a Speed and Latency | Performance efficiency | Must | 4 | 4 |
| NFR-06 | Ballot opening response time | 12a Speed and Latency | Performance efficiency | Should | 3 | 3 |
| NFR-07 | Immediate proxy revocation and gap-free proxy switch | 12a Speed and Latency | Performance efficiency | Must | 4 | 5 |
| NFR-08 | Timely result availability | 12a Speed and Latency | Performance efficiency | Should | 3 | 4 |
| NFR-09 | Design-peak capacity and explicit degradation | 12f Capacity | Performance efficiency | Must | 4 | 5 |
| NFR-10 | Bulk and split submission throughput | 12a Speed and Latency | Performance efficiency | Should | 3 | 3 |
| NFR-11 | Availability during the voting window | 12d Reliability and Availability | Reliability | Must | 4 | 5 |
| NFR-12 | Recovery without loss of acknowledged records | 12e Robustness or Fault-Tolerance | Reliability | Must | 4 | 5 |
| NFR-13 | Atomic state change together with audit entry | 15b Integrity | Reliability | Must | 4 | 5 |
| NFR-14 | Operation without live registry access | 12e Robustness or Fault-Tolerance | Reliability | Should | 3 | 3 |
| NFR-15 | Authentication and step-up authentication | 15a Access | Security | Must | 4 | 5 |
| NFR-16 | Role-based access control with least privilege | 15a Access | Security | Must | 4 | 5 |
| NFR-17 | Encryption in transit and at rest | 15c Privacy | Security | Must | 4 | 5 |
| NFR-18 | Confidentiality of votes and provisional results | 15c Privacy | Security | Must | 4 | 5 |
| NFR-19 | Tamper-evident audit trail | 15d Audit | Security | Must | 4 | 5 |
| NFR-20 | Complete audit event content | 15d Audit | Security | Must | 4 | 4 |
| NFR-21 | Evidence export for verification | 15d Audit | Security | Should | 3 | 4 |
| NFR-22 | Resistance to common attacks | 15e Immunity | Security | Must | 4 | 5 |
| NFR-23 | Data-protection compliance | 17a Compliance | Security | Must | 3 | 5 |
| NFR-24 | No personal data to external AI services | 15c Privacy | Security | Must | 3 | 5 |
| NFR-25 | Validated registry data import | 13b Requirements for Interfacing with Adjacent Systems | Compatibility | Should | 3 | 4 |
| NFR-26 | Browser and device compatibility | 13b Requirements for Interfacing with Adjacent Systems | Compatibility | Must | 4 | 4 |
| NFR-27 | Learnability for individual shareholders | 11c Learning | Interaction capability | Must | 5 | 4 |
| NFR-28 | Few interaction steps | 11a Ease of Use | Interaction capability | Should | 3 | 3 |
| NFR-29 | Accessibility | 11e Accessibility | Interaction capability | Should | 4 | 4 |
| NFR-30 | Input-error protection and session resilience | 11a Ease of Use | Interaction capability | Must | 4 | 4 |
| NFR-31 | Understandable rejection messages | 11d Understandability and Politeness | Interaction capability | Should | 3 | 3 |
| NFR-32 | Language support | 11b Personalization and Internationalization | Interaction capability | Should | 3 | 3 |
| NFR-33 | Voting conditions as configuration | 14a Maintenance | Maintainability | Must | 4 | 4 |
| NFR-34 | Automated testability | 14a Maintenance | Maintainability | Should | 2 | 3 |
| NFR-35 | Diagnosability without sensitive data | 14b Supportability | Maintainability | Should | 3 | 3 |
| NFR-36 | Modularity and interface contracts | 14a Maintenance | Maintainability | Should | 2 | 3 |
| NFR-37 | Horizontal scalability | 12g Scalability or Extensibility | Flexibility | Should | 3 | 2 |
| NFR-38 | Repeatable and reversible deployment | 13c Productization | Flexibility | Should | 2 | 3 |
| NFR-39 | AI assistant grounding and neutrality (conditional) | 12c Precision or Accuracy | Conditional AI assistant | Could | 3 | 2 |
| NFR-40 | AI budget and independence from AI (conditional) | 4g Budget Constraints | Conditional AI assistant | Could | 2 | 3 |
| NFR-41 | Published proposal content integrity | 15b Integrity | Functional suitability | Should | 4 | 4 |
| NFR-42 | Confidentiality of unpublished proposals | 15c Privacy | Security | Must | 4 | 5 |
| NFR-43 | Authority re-evaluation at acceptance | 15a Access | Security | Must | 4 | 5 |
| NFR-44 | Administrative and institutional efficiency | 11a Ease of Use | Performance efficiency | Should | 3 | 3 |
| NFR-45 | Disruption detection and exception visibility | 12e Robustness or Fault-Tolerance | Reliability | Should | 3 | 4 |
| NFR-46 | Consistent recovery and dependent-group atomicity | 12e Robustness or Fault-Tolerance | Reliability | Must | 4 | 5 |

**Totals:** 46 requirements – 26 Must, 18 Should, 2 Could.

---

## 6. Coverage of quality goals and stakeholder concerns

### 6.1 Quality goals QG1–QG10

NFRs listed *address* the goal; the master document treats these relationships as qualitative hypotheses, not as demonstrated satisfaction.

| Quality goal | Description | NFRs |
|---|---|---|
| QG1 | Voting Flexibility | NFR-05, 06, 07, 09, 10, 11, 14, 28 |
| QG2 | Simplicity & Usability | NFR-06, 26 – 32, 39 |
| QG3 | Timely Result Finalization | NFR-03, 07, 08 |
| QG4 | Legal & Procedural Compliance | NFR-03, 33, 38, 39, 43 |
| QG5 | Voting Accuracy & Integrity (incl. exact published proposal content, link to votes and results) | NFR-01 – 04, 11 – 13, 19, 25, 30, 41, 43, 46 |
| QG6 | Auditability & Transparency | NFR-13, 19, 20, 21, 41, 45 |
| QG7 | Confidentiality & Privacy (incl. unpublished corporate information) | NFR-15 – 18, 23, 24, 35, 42, 45 |
| QG8 | Security & Resistance to Unauthorized Actions | NFR-15, 16, 17, 20, 22, 24, 42, 43 (supported by NFR-07, 23) |
| QG9 | Operational Efficiency | NFR-10, 28, 44 |
| QG10 | Operational Resilience & Recoverability | NFR-09, 11 – 14, 35, 45, 46 |

### 6.2 Main stakeholder concerns

| Concern | NFRs |
|---|---|
| S01-C01 Accessible Participation | NFR-05, 06, 26 – 32 |
| S01-C02 Voting Rights | NFR-01 |
| S01-C04 Voting Flexibility | NFR-03, 05, 07, 28 |
| S01-C05 Voting Transparency | NFR-02, 04, 30 |
| S01-C06 Privacy & Security | NFR-15 – 18, 22 – 24, 35, 42, 43 |
| S02-C03 Accountability & Traceability | NFR-13, 19, 20 |
| S02-C04 Operational Efficiency | NFR-09, 10, 28, 44 |
| S03-C03 Authorization Updates | NFR-07 |
| S05-C04/C06 Process control, Result management | NFR-03, 08 |
| S06-C02/C03 Voting rule and procedural compliance | NFR-03, 21, 23, 33 |
| S07-C01 Voting Integrity & Accuracy | NFR-01, 02, 12, 19 – 21 |
| S08-C01 Shareholder Information Exchange | NFR-14, 17, 25 |
| S09-C02 Product Quality & Sustainability | NFR-33 – 38, 40 |
| S10-C02 Software Quality & Technical Sustainability | NFR-11, 12, 33 – 38 |
| S03-C01 Authorization Awareness | NFR-43, 44 |
| S04-C01/C02 Proposal Management, Proposal Integrity | NFR-41, 42 |
| S05-C01 AGM Management | NFR-44 |
| S05-C05 Operational Exception Management | NFR-12, 35, 45, 46 |

The full traceability between goals, use cases, functional and non-functional requirements is maintained in `traceability/traceability-matrix.md` (Task 10).

---

## 7. Conflicts and trade-offs between requirements

| Conflict (stakeholders) | NFRs in tension | Resolution |
|---|---|---|
| Auditability vs. privacy (S06, S07 vs. S01 – S03) | NFR-19, 20, 21 vs. NFR-18, 23 | `AuditEntry`s hold pseudonymous references; identity is stored separately and can be erased without breaking the hash chain; evidence export and access to choices are role-restricted, justified and logged. |
| Voting flexibility vs. timely finalization (S01 – S03 vs. S05) | NFR-05, 07 vs. NFR-03, 08 | Revisions and revocations are effective immediately but only until the hard server-side `Deadline`; instructions already cast under a revoked `Proxy` remain valid until revised (UC-02 R3). |
| Simplicity vs. advanced institutional tools (S01 vs. S02) | NFR-27, 28 vs. NFR-10 | Institutional tools are separate from the individual ballot flow (NFR-28). |
| Operational visibility vs. confidentiality (S05 vs. S01 – S03) | NFR-18 vs. S05 monitoring needs | Dashboards show operational status only, not individual choices or provisional tallies. |
| Timely publication vs. thorough verification (S05 vs. S07) | NFR-08 vs. NFR-21 | Preliminary results are distinguished from certified results; only certified results are published to non-verifying roles. |
| Business priorities vs. technical sustainability (S09 vs. S10) | NFR-33 – 38 (mostly *Should*) vs. delivery pressure | Maintainability requirements may be scheduled, but *Must* requirements for security, correctness and reliability are never traded away (Section 2.3). |
| Performance and availability vs. cost (S09-C02) | NFR-09, 11, 37 vs. NFR-40 | Capacity targets are tied to WA-05; AI features are optional (*Could*) and capped in cost. |
| Consolidated views vs. confidentiality (S02-C04, S05-C01 vs. S01 – S03; T1.6, T2.5, T7.3 HELP QG9 but HURT QG7) | NFR-44 vs. NFR-18 (e), NFR-42 | Overviews are permission-filtered and show no data outside the viewer's authority; efficiency targets apply only within these limits. |
| Exception evidence vs. confidentiality (S05-C05 vs. S01 – S03; T7.10, T7.11 HELP QG10 but HURT QG7) | NFR-45 vs. NFR-18, NFR-35 | Exception records contain status, impact and responsibility only; no vote choices, personal data or raw diagnostics. |
| Exception resolution vs. timely finalization (T7.12 HELP QG10, QG5 but HURT QG3) | NFR-45, 46 vs. NFR-08 | **Open.** The time budgets of NFR-08 apply to the normal path; delays caused by exceptions are recorded as exceptions. Acceptable delay and contingency authority are not fixed (OD-013). |
| Closing voting vs. flexibility (T7.9 HELP QG3, QG4, QG5 but HURT QG1) | NFR-03 vs. NFR-05, 07 | Resolved as in the flexibility row above: hard server-side `Deadline`. Deadline inclusivity, early closure and suspension are open (OD-012). |
| Governance amendment flexibility vs. voting flexibility (T6.4 and QG1; S04-C02) | NFR-41 vs. NFR-05 | **Unresolved by design.** The master document deliberately omits the edge T6.4 HURT QG1 (OD-015). NFR-41 forbids in-place changes of published proposals; the treatment of earlier votes after an authorized amendment is open (OD-008). |

---

## 8. Open issues, assumptions and revision triggers (Volere 6b, 18)

### 8.1 Assumptions and items to validate (input to Task 9)

| # | Assumption or open issue | Affects | Validation plan |
|---|---|---|---|
| A1 | Workload figures WA-01 – WA-08 are team estimates. | NFR-02, 05 – 10, 19, 25, 37 | Compare with Kesko AGM documents (participation, resolutions, number of shareholders); ask the course supervisor. |
| A2 | Retention period of 10 years (WA-09), GDPR obligations, and accessibility law applicability. | NFR-19, 23, 29 | Check the legal sources in Task 3 (company law, GDPR, accessibility legislation). |
| A3 | Availability and recovery targets (99.9 %, RPO 0, RTO 30 min) are proposals. | NFR-11, 12 | Review with the Software Architect for cost and feasibility (Sprint 2); confirm with representatives of S05 if possible. |
| A4 | Step-up authentication for delegation, revocation and veto (UC-02 7 requires step-up for delegation; revocation and veto are an extension). | NFR-15 | Confirm with the Product Owner role and Legal (S06). |
| A5 | The exchange mechanism and data format for registry data (S08) are not established. | NFR-14, 25 | Clarify in Task 3; adapt NFR-25 to the chosen format. |
| A6 | Language needs (English and Finnish). | NFR-32 | Check Kesko AGM documents; confirm with the course team. |
| A7 | Usability and accessibility targets (SUS ≥ 75, WCAG 2.2 AA) are proposals; usability test participants are not real Kesko shareholders. | NFR-27, 29, 31 | Test with available substitute participants and document the limitation. |
| A8 | Prototype verification at reduced scale (10 % load, 72 h soak) is acceptable for course purposes. | NFR-05, 09, 11, 37 | Confirm with the lab supervisor. |
| A9 | Priorities (MoSCoW) are proposals by the Requirement Engineer; the Product Owner role has not confirmed them. | All | Review meeting with the full team (Task 9/10). |
| A10 | Bulk/split voting (NFR-10) and the AI assistant (NFR-39, 40) are optional candidate capabilities. | NFR-10, 39, 40 | Drop or confirm when functional scope is final. |
| A11 | QG8 – QG10 and the extended scopes of QG5 and QG7 come from the Master Architectural Change Document v0.1, an interim consolidation without team approval or legal validation. | NFR-41 – 46 and all QG8 – QG10 mappings | Re-check Section 2.4 and Section 6.1 when the master document is approved or changed. |
| A12 | Proposal management (S04), AGM administration (S05) and exception management are candidate capabilities. Treatment of votes after a post-publication amendment is open (OD-008). | NFR-41, 42, 44, 45 | Confirm scope with the team; drop or adapt the NFRs if a capability is not implemented. |
| A13 | Historical access of a `Representative` after revocation is not fully defined (OD-007); only the validity-period restriction (UC-03 6a) is specified, no broader policy is inferred. | NFR-43 | Clarify with S06 and the Product Owner role. |
| A14 | Trusted time, deadline inclusivity, early closure and suspension (OD-012); recovery targets, severity levels and closure roles for exceptions (OD-013). | NFR-03, 12, 45, 46 | Fix in Task 3 / Task 9 and adapt the targets. |
| A15 | The master document establishes no measurable targets for QG9 and QG10 (OD-016). The targets of NFR-44 – 46 (and NFR-09, 10, 12, 28) are team proposals, not agreed or validated figures. | NFR-09, 10, 12, 28, 44 – 46 | Review with the Quality Goals owner and the team. |
| A16 | This file refers to the use cases UC-01 – UC-03 of `use-case-model.md`. The master document uses a different numbering (UC-01 – UC-43). | All `UC-nn` references | Map the numbering when the use-case model is consolidated (Task 10). |
| A17 | No look-and-feel requirement (Volere 10: branding, appearance, style) has been established. | Section 4.1 | Ask the Product Owner role whether Kesko branding or visual standards are mandatory; add requirements if so. |
| A18 | Customer Satisfaction and Dissatisfaction ratings and MoSCoW priorities are team estimates derived from stakeholder concerns; they have not been confirmed by stakeholder representatives. | All | Review with the team and, where possible, stakeholder representatives (Task 9). |
| A19 | The expected lifetime of the product (Volere 12h) is not established; only a provisional record retention period (WA-09) exists. | NFR-19, 23 | Clarify with the Product Owner role and in Task 3 (legal sources). |

### 8.2 Revise this document when (Sheet 2, Task 8)

* The functional scope changes (new or removed use cases, e.g. bulk voting, AI assistant, proposal management).
* A workload assumption (WA-01 – WA-12) changes.
* Stakeholder priorities or concerns change, or validation (Task 9) contradicts an assumption.
* A feasibility constraint appears in the architecture (Sprint 2) or the prototype (Sprint 3).
* Requirement sources from Task 3 introduce legal or standards constraints (e.g. retention, accessibility).
* The quality goals QG1–QG10 or their contribution relationships in the master document change, or are approved or rejected by the team.

### 8.3 Change history

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-12-09 | First draft of NFR-01 – NFR-40 derived from PIBA, goal model, stakeholder concerns, domain model and use cases UC-01 – UC-03. |
| 0.2 | 2026-12-10 | Aligned with quality goals QG1–QG10 of the Master Architectural Change Document v0.1: extended scope of QG5 and QG7, new QG8 – QG10; re-mapped NFR-07 – NFR-28 source references; amended NFR-10, 16, 18, 20; added NFR-41 – NFR-46 and WA-12; updated Sections 2.4, 5, 6 and 7 (A11 – A16). |
| 0.3 | 2026-12-10 | Restructured according to the Volere template instead of IEEE Std 830: requirements written as Volere shells (snow cards) and grouped by Volere sections 10 – 17; added Requirement Type, Originator, Customer Satisfaction/Dissatisfaction, Conflicts, Supporting Materials and History per requirement; removed the IEEE 830 mapping; added Section 2.5, Section 3.1, requirements index (Section 5); renumbered Sections 5 – 7 to 6 – 8; added A17 – A19. |
