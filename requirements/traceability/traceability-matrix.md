# GOSPL End-to-End Traceability Matrix & Synchronization Summary

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 10 – Iterate and Synchronize the Artifacts (`traceability/traceability-matrix.md`)  
**Specification Style:** Volere Requirements Specification Template — Bidirectional Artifact Traceability  
**Date & Version:** 11.12.2026 — v0.2

---

## 1. Traceability Architecture & Identifier Scheme

To guarantee that every requirement in GOSPL is justified by an originating stakeholder need or external source—and that every system goal is operationalized by concrete use cases, functional requirements, and verifiable quality criteria—all artifacts share a uniform identifier scheme:

* **Origins:** Stakeholders `S01`–`S10` & Distinct Concerns `S01-C01`–`S10-C02` ([`../stakeholders/stakeholder-table.md`](../stakeholders/stakeholder-table.md)) · Non-Stakeholder Sources `RS-01`–`RS-05`, `STD-01`–`STD-03`, `PRJ-01` ([`../sources/requirements-sources.md`](../sources/requirements-sources.md))
* **Models:** Domain Concepts ([`../models/domain-model/domain-model.md`](../models/domain-model/domain-model.md)) · Functional Goals `G0`–`G7`, Sub-Goals `G1.1`–`G1.2`, Tasks `T1.1a`–`T7.16`, Resource `R3.1`, and Quality Goals `QG1`–`QG15` ([`../models/goal-model/goal-model.md`](../models/goal-model/goal-model.md))
* **Scenarios:** UML Use Case Model ([`../models/use-case-model/use-case-diagram.md`](../models/use-case-model/use-case-diagram.md)) & Detailed Textual Use Cases `UC-01`–`UC-03` ([`../use-cases/`](../use-cases/)) + Extended Decomposition Catalog `UC-04`–`UC-55`
* **Requirements:** Functional Requirements `FR-001`–`FR-030` ([`../requirements/functional.md`](../requirements/functional.md)) · Non-Functional Requirements `NFR-01`–`NFR-46` ([`../requirements/non-functional.md`](../requirements/non-functional.md))

---

## 2. Master Goal-to-Use-Case-to-Requirements Traceability Matrix (`G0` – `G7`)

| Goal / Sub-Goal | Operationalizing Tasks (& Resource) | Originating Concerns & Sources | Detailed Use Cases (`UC-01`–`03`) | Extended Catalog Use Cases | Linked Functional Requirements (`FR`) | Linked Non-Functional Requirements (`NFR`) |
|---|---|---|---|---|---|---|
| **G0** Root Platform Goal | `AND(G1..G7)` | PIBA; `S09-C01`, `S01`–`S10` | `UC-01`, `UC-02`, `UC-03` | `UC-01`–`UC-55` | `FR-001`–`FR-030` | `NFR-01`–`NFR-46` |
| **G1** Flexible Shareholder Voting | `T1.2` (Confirm Recorded Votes), `T1.6` (Institutional Activity Overview) | PIBA B1; `S01-C05`, `S02-C04`, `RS-02.2`, `RS-03.3` | `UC-01` (steps 7–8) | `UC-23` | `FR-009`, `FR-027` | `NFR-04`, `NFR-05`, `NFR-18`, `NFR-30`, `NFR-44` |
| **G1.1** Cast & Revise Votes Within Window | `OR(T1.1a` Single Ballot, `T1.1b` Bulk & Split Voting`)` | PIBA B1; `S01-C01`, `S01-C04`, `S02-C02`, `S02-C04`, `S03-C02` | `UC-01` (main 1–8, `3a`, `5a`) | `UC-18` | `FR-005`–`FR-008`, `FR-019`–`FR-021`, `FR-030` | `NFR-03`–`NFR-06`, `NFR-09`–`NFR-11`, `NFR-26`–`NFR-32`, `NFR-46` |
| **G1.2** Faithful Institutional Instruction Execution | `T1.3` (Record/Assign), `T1.4` (Validate Compliance), `T1.5` (Verify Execution) | `S02-C02`, `S02-C04`, `S03-C02`, `RS-02.3` | `UC-01` (proxy context), `UC-02` (step 5) | `UC-17`, `UC-19`, `UC-20`, `UC-54` | `FR-016`, `FR-017`, `FR-018` | `NFR-07`, `NFR-20`, `NFR-43`, `NFR-44` |
| **G2** Real-Time Proxy Delegation | `T2.1` (Assign PoA), `T2.2` (Validate Authority), `T2.3` (Revoke & Notify), `T2.4` (Scope/Validity), `T2.5` (Present Authorizations), `T2.6` (Communicate Changes) | PIBA B2; `S01-C04`, `S02-C01`, `S03-C01`–`C03`, `S05-C03`, `RS-02.3` | `UC-02` (main 1–10, `6b`, `R1`–`R3`), `UC-01` (`5b`), `UC-03` (`6a`) | `UC-06`, `UC-07`, `UC-14`, `UC-16`, `UC-24`, `UC-35`, `UC-54`, `UC-55` | `FR-010`–`FR-015`, `FR-028`, `FR-029` | `NFR-03`, `NFR-07`, `NFR-09`, `NFR-13`, `NFR-15`, `NFR-20`, `NFR-28`, `NFR-30`, `NFR-43`, `NFR-44`, `NFR-46` |
| **G3** Accurate & Understandable Voting Entitlement | `T3.1` (Load Snapshot), `T3.2` (Verify Eligibility), `T3.3` (Compute Weights), `T3.4` (Present Entitlement), `T3.5` (Validate Registry Input), `T3.6` (Reconcile Discrepancies) + **`R3.1`** (`Share Registry Records`) | PIBA B3; `S01-C02`, `S05-C03`, `S06-C02`, `S08-C01`, `RS-01`, `RS-02.1`, `RS-03.1`, `RS-03.2` | `UC-01` (step 2, `2a`, `2b`) | `UC-05`, `UC-14`, `UC-33`, `UC-34`, `UC-52`, `UC-53` | `FR-003`, `FR-004` *(+ Sprint 2 intake FRs for `T3.5`/`T3.6`)* | `NFR-01`, `NFR-06`, `NFR-14`, `NFR-17`, `NFR-25`, `NFR-31` |
| **G4** Compliant Tallying, Veto & Transparent Results | `T4.1` (Validate Veto), `T4.2` (Apply Veto/Rules in Tally), `T4.3` (Immutable Audit Trail), `T4.4` (Verification Evidence), `T4.5` (Confirm Counted Votes), `T4.6` (Certified Outcomes), `T4.7` (Activity History), `T4.8` (Coordinate Establishment), `T4.9` (Publish Outcomes), `T4.10` (Scrutineer Verification), `T4.11` (Verification Findings) | PIBA B4 & Idea 4; `S01-C05`, `S02-C03`, `S05-C06`, `S06-C02/C03`, `S07-C01`, `RS-01`, `RS-02.2`, `RS-03.3` | `UC-01` (`3b` veto, step 7, `7a`), `UC-02` (step 10, `10a`), `UC-03` (main 1–7, `4a`, `5a`) | `UC-11`–`UC-13`, `UC-21`, `UC-22`, `UC-41`–`UC-43`, `UC-48`, `UC-51` | `FR-022`–`FR-026` *(+ Sprint 2 veto & scrutineer FRs for `T4.1`, `T4.8`–`4.11`)* | `NFR-02`, `NFR-03`, `NFR-08`, `NFR-12`, `NFR-13`, `NFR-18`–`NFR-21`, `NFR-41` |
| **G5** Secure Access & Personal Data Protection | `T5.1` (Authenticate Actors), `T5.2` (Enforce Access Permissions), `T5.3` (Personal Data Protection Rules) | `S01-C06`, `S08-C01`, `S10-C02`, `RS-04.1`–`04.3`, `C-01` | `UC-01` (step 1, `1a`, `5c`), `UC-02` (steps 1, 7, 9), `UC-03` (steps 1, 4, `4b`, `6a`) | `UC-04`, `UC-15` | `FR-001`, `FR-002` | `NFR-15`–`NFR-18`, `NFR-22`–`NFR-24`, `NFR-35`, `NFR-42`, `NFR-43` |
| **G6** Proposal Submission & Content Integrity | `T6.1`–`T6.6` (Submit, Status, Version Mgmt, Freeze Published Content, Compliance Assessment & Feedback) | `S04-C01`, `S04-C02`, `S06-C01` | `UC-01` & `UC-03` (consume frozen published `Resolution`) | `UC-25`–`UC-27`, `UC-44`, `UC-45` | *(Bounded by `T6.1`–`T6.6` fit criteria; FR shells queued for Sprint 2)* | `NFR-41`, `NFR-42`, `NFR-44` |
| **G7** Controlled & Efficient AGM Administration | `T7.1`–`T7.16` (Schedules, Prep, Admin Overview, Rule Config, Publication, Eligibility/Proxy Review, Session Open/Close, Exceptions, Rule Recording & Procedural Compliance) | `S05-C01`–`C05`, `S06-C02`, `S06-C03`, `RS-01` | `UC-01` (preconditions), `UC-03` (`4a` lifecycle states) | `UC-28`–`UC-40`, `UC-46`–`UC-50` | *(Bounded by `T7.1`–`T7.16` fit criteria; FR shells queued for Sprint 2)* | `NFR-03`, `NFR-08`, `NFR-12`, `NFR-33`, `NFR-35`, `NFR-44`–`NFR-46` |

---

## 3. Functional Requirements Bidirectional Traceability (`FR-001` – `FR-030`)

| FR ID | Requirement Name | Goal / Task | Detailed UC (`UC-01`–`03`) | Catalog UC | Stakeholder & Legal Origin | Domain Concepts | Supporting NFRs |
|---|---|---|---|---|---|---|---|
| **FR-001** | Authenticate actors | `G5`, `T5.1` | `UC-01` (1, `1a`), `UC-02` (1, 9), `UC-03` (1) | `UC-04` | `S01-C06`, `RS-04.2` | `Party` | `NFR-15`, `NFR-22` |
| **FR-002** | Authorize protected operations | `G5`, `T5.2` | `UC-01`–`UC-03` | `UC-15` | `S01-C06`, `S02-C01`, `S03-C02`, `RS-04.2` | `Party`, `Proxy`, `Ballot` | `NFR-16`, `NFR-18`, `NFR-42`, `NFR-43` |
| **FR-003** | Display voting power | `G3`, `T3.3`, `T3.4` | `UC-01` (2, `2a`, `2b`) | `UC-14`, `UC-05` | `S01-C02`, `RS-02.1`, `RS-03.1` | `VotingEntitlement`, `Holding`, `ShareClass` | `NFR-01`, `NFR-06`, `NFR-14` |
| **FR-004** | Display resolution eligibility | `G3`, `T3.4` | `UC-01` (2, `5b`) | `UC-14` | `S01-C02`, `RS-02.1` | `VotingEntitlement`, `Resolution`, `Proxy` | `NFR-06`, `NFR-28`, `NFR-31` |
| **FR-005** | Submit vote | `G1.1`, `T1.1a` | `UC-01` (2–6) | — | `S01-C01`, `S01-C04`, `S03-C02` | `Ballot`, `VoteInstruction`, `Resolution` | `NFR-04`, `NFR-05`, `NFR-11`, `NFR-26`, `NFR-27`, `NFR-30` |
| **FR-006** | Enforce voting period | `G1.1`, `T1.1a` | `UC-01` (5, `5a`) | — | `S01-C04`, `RS-01`, `RS-03.2` | `Deadline`, `Ballot` | `NFR-03`, `NFR-31` |
| **FR-007** | Revise accepted vote | `G1.1`, `T1.1a` | `UC-01` (6, `3a`) | — | `S01-C04`, `S02-C03` | `Ballot`, `VoteInstruction` | `NFR-04`, `NFR-05`, `NFR-28` |
| **FR-008** | Preserve vote on rejection | `G1.1`, `T1.1a` | `UC-01` (5, `5a`, `7a`) | — | `S01-C04` | `Ballot`, `VoteInstruction` | `NFR-03`, `NFR-13`, `NFR-43`, `NFR-46` |
| **FR-009** | Confirm recorded vote | `G1`, `T1.2` | `UC-01` (7–8, `7a`) | — | `S01-C05`, `RS-02.2`, `RS-03.3` | `VoteInstruction`, `AuditEntry` | `NFR-04`, `NFR-05`, `NFR-13`, `NFR-30` |
| **FR-010** | Appoint representative | `G2`, `T2.1` | `UC-02` (3–8) | — | `S01-C04`, `S02-C01`, `RS-02.3` | `Proxy`, `Shareholder`, `Representative` | `NFR-15`, `NFR-30` |
| **FR-011** | Activate accepted proxy | `G2`, `T2.1`, `T2.2` | `UC-02` (8–10, `9a`, `9b`) | `UC-06`, `UC-07` | `S02-C01`, `S03-C02`, `RS-02.3` | `Proxy`, `Representative` | `NFR-07`, `NFR-13`, `NFR-43` |
| **FR-012** | Revoke proxy | `G2`, `T2.3` | `UC-02` (`R1`–`R3`) | — | `S01-C04`, `S02-C01`, `RS-02.3` | `Proxy`, `VoteInstruction` | `NFR-03`, `NFR-07`, `NFR-15`, `NFR-43` |
| **FR-013** | Validate effective delegated authority | `G2`, `T2.2` | `UC-01` (5), `UC-02` (`R2`) | `UC-06`, `UC-18` | `S03-C02`, `S02-C01` | `Proxy`, `VotingEntitlement` | `NFR-03`, `NFR-07`, `NFR-43` |
| **FR-014** | Expand delegation | `G2`, `T2.4` | `UC-02` (scope update) | `UC-16` | `S02-C01` | `Proxy` | `NFR-43` |
| **FR-015** | Restrict delegation | `G2`, `T2.4` | `UC-02` (scope update) | `UC-16` | `S02-C01` | `Proxy` | `NFR-07`, `NFR-43` |
| **FR-016** | Record assigned instructions | `G1.2`, `T1.3` | `UC-02` (5, instruction-bound) | `UC-17` | `S02-C02`, `RS-02.3` | `InstitutionalShareholder`, `VoteInstruction` | `NFR-20`, `NFR-44` |
| **FR-017** | Enforce binding instructions | `G1.2`, `T1.4` | `UC-01` (5, proxy check) | `UC-19`, `UC-18` | `S02-C02`, `S03-C02`, `RS-02.3` | `Proxy`, `VoteInstruction` | `NFR-31`, `NFR-43` |
| **FR-018** | Display instruction execution status | `G1.2`, `T1.5` | — | `UC-20` | `S02-C02`, `S02-C04` | `VoteInstruction`, `Ballot` | `NFR-18`, `NFR-44` |
| **FR-019** | Submit bulk votes | `G1.1`, `T1.1b` | `UC-01` (institutional variant) | `UC-18` | `S02-C04` | `Ballot`, `VoteInstruction` | `NFR-10`, `NFR-28`, `NFR-44` |
| **FR-020** | Submit split votes | `G1.1`, `T1.1b` | `UC-01` (institutional variant) | `UC-18` | `S02-C02`, `S02-C04` | `Ballot`, `VoteInstruction`, `VotingEntitlement` | `NFR-01`, `NFR-10`, `NFR-28` |
| **FR-021** | Preserve dependent-group atomicity | `G1.1`, `T1.1b` | — | `UC-18` | `S02-C04` | `Ballot`, `VoteInstruction` | `NFR-10`, `NFR-46` |
| **FR-022** | Record governance evidence | `G4`, `T4.3` | `UC-01` (7), `UC-02` (10) | `UC-21` | `S02-C03`, `S01-C05` | `AuditEntry`, `AuditTrail` | `NFR-19`, `NFR-20`, `NFR-23` |
| **FR-023** | Prevent unaudited mutation | `G4`, `T4.3` | `UC-01` (`7a`), `UC-02` (`10a`) | `UC-21` | `S02-C03`, `S01-C05` | `AuditEntry`, `Ballot`, `Proxy` | `NFR-12`, `NFR-13`, `NFR-46` |
| **FR-024** | View institutional voting history | `G4`, `T4.7` | `UC-03` (6, institutional) | `UC-22` | `S02-C03` | `AuditTrail`, `Ballot` | `NFR-16`, `NFR-18`, `NFR-20` |
| **FR-025** | View certified outcomes | `G4`, `T4.6` | `UC-03` (4–5, `4a`, `5a`) | — | `S01-C05`, `RS-02.2` | `ResolutionOutcome`, `VoteScrutineer` | `NFR-02`, `NFR-08`, `NFR-18`, `NFR-41` |
| **FR-026** | View individual counting evidence | `G4`, `T4.5` | `UC-03` (6) | — | `S01-C05`, `RS-02.2`, `RS-03.3` | `ResolutionOutcome`, `VoteInstruction` | `NFR-02`, `NFR-08`, `NFR-18`, `NFR-41` |
| **FR-027** | View institutional activity overview | `G1`, `T1.6` | — | `UC-23` | `S02-C04` | `InstitutionalShareholder`, `Proxy`, `Ballot` | `NFR-16`, `NFR-18`, `NFR-44` |
| **FR-028** | Inspect received authorizations | `G2`, `T2.5` | `UC-02` (1), `UC-03` (`6a`) | `UC-24` | `S03-C01` | `Proxy`, `Representative`, `Shareholder` | `NFR-16`, `NFR-28`, `NFR-43`, `NFR-44` |
| **FR-029** | Inspect applicable instructions | `G2`, `T2.5` | — | `UC-24` | `S03-C02` | `Proxy`, `VoteInstruction` | `NFR-16`, `NFR-28`, `NFR-44` |
| **FR-030** | Separate represented shareholder contexts | `G1.1`, `T1.1a`, `T1.1b` | `UC-01` (proxy submission) | `UC-18` | `S03-C02`, `RS-02.3` | `Representative`, `Shareholder`, `Ballot` | `NFR-16`, `NFR-20`, `NFR-28` |

---

## 4. Quality Goals (`QG1` – `QG15`) to Non-Functional Requirements (`NFR-01` – `NFR-46`) Traceability

Every one of the **15 Quality Goals** is operationalized by measurable NFRs, and all **46 NFRs** (`NFR-01`–`NFR-46`) trace cleanly back to at least one Quality Goal and Stakeholder Concern:

| Quality Goal | ISO/IEC 25010 Characteristic | Originating Concerns & Sources | Operationalizing NFRs |
|---|---|---|---|
| **QG1** Voting Flexibility | Interaction Capability / Performance | PIBA B1 & B2; `S01-C04`, `S09-C01`, `RS-02.3` | `NFR-05`, `NFR-06`, `NFR-07`, `NFR-09`, `NFR-10`, `NFR-11`, `NFR-14`, `NFR-28` |
| **QG2** Simplicity & Usability | Interaction Capability (Usability) | `S01-C01`, `S03-C03`, `S09-C01`, `STD-02` | `NFR-06`, `NFR-26`–`NFR-32`, `NFR-39` |
| **QG3** Timely Result Finalization | Performance Efficiency (Time Behaviour) | `S05-C04`, `S05-C06`, `RS-03.3` | `NFR-03`, `NFR-07`, `NFR-08` |
| **QG4** Legal & Procedural Compliance | Security / Correctness / Constraints | `S06-C01`–`C03`, `S07-C01`, `S09-C01`, `RS-01`–`RS-04` | `NFR-03`, `NFR-23`, `NFR-33`, `NFR-38`, `NFR-39`, `NFR-43` |
| **QG5** Voting Accuracy & Integrity | Functional Suitability (Correctness) & Integrity | PIBA B3 & B4; `S01-C02/C05`, `S04-C02`, `S07-C01`, `S09-C01` | `NFR-01`–`NFR-04`, `NFR-11`–`NFR-13`, `NFR-18`, `NFR-19`, `NFR-25`, `NFR-30`, `NFR-41`, `NFR-43`, `NFR-46` |
| **QG6** Auditability & Transparency | Security (Accountability & Non-Repudiation) | PIBA Idea 4; `S01-C05`, `S02-C03`, `S06-C03`, `S07-C01`, `RS-02.2` | `NFR-13`, `NFR-19`, `NFR-20`, `NFR-21`, `NFR-41`, `NFR-45` |
| **QG7** Confidentiality & Privacy | Security (Confidentiality) | `S01-C06`, `S04-C01/C02`, `S08-C01`, `S10-C02`, `RS-04`, `C-01` | `NFR-15`–`NFR-18`, `NFR-23`, `NFR-24`, `NFR-35`, `NFR-42`, `NFR-45` |
| **QG8** Security & Resistance to Unauthorized Actions | Security (Authenticity & Resistance) | `S01-C06`, `S04-C02`, `S08-C01`, `S10-C02`, `STD-02` | `NFR-15`–`NFR-17`, `NFR-20`, `NFR-22`, `NFR-24`, `NFR-42`, `NFR-43` |
| **QG9** Operational Efficiency | Performance & Interaction Capability | `S02-C04`, `S03-C01`, `S05-C01`, `S09-C02` | `NFR-10`, `NFR-28`, `NFR-44` |
| **QG10** Operational Resilience & Recoverability | Reliability (Availability, Fault Tolerance, Recoverability) | `S05-C05`, `S09-C02`, `S10-C02` | `NFR-09`, `NFR-11`–`NFR-14`, `NFR-19`, `NFR-20`, `NFR-35`, `NFR-43`, `NFR-45`, `NFR-46` |
| **QG11** Timely & Up-to-Date Shareholder Information | Compatibility & Performance | `S08-C01`, `RS-03.1`, `RS-03.2` | `NFR-01`, `NFR-14`, `NFR-17`, `NFR-25` |
| **QG12** Maintainability & Adaptability | Maintainability (Modularity, Modifiability) | `S09-C02`, `S10-C02`, `RS-01` | `NFR-26`, `NFR-33`–`NFR-36`, `NFR-38` |
| **QG13** Economic Sustainability | Project Budget & Resource Constraint | `S09-C02`, `C-02` | `NFR-09`, `NFR-37`, `NFR-40` |
| **QG14** Software Testability | Maintainability (Testability) | `S10-C02`, `C-01` | `NFR-24`, `NFR-34`, `NFR-36` |
| **QG15** Runtime Performance Efficiency | Performance Efficiency (Time Behaviour, Capacity) | `S10-C02`, `S02-C04`, `S03-C03` | `NFR-05`–`NFR-10`, `NFR-37`, `NFR-44` |

---

## 5. Summary of Important Revisions & Resolved Inconsistencies

Requirements Engineering for GOSPL progressed iteratively across three synchronization rounds:

1. **Iteration 1 → Iteration 2 (Governance, Security & Lifecycle Expansion):**
   * *Trigger:* Detailed stakeholder analysis of Corporate Governance (`S04`–`S07`), External Registry (`S08`), and Project roles (`S09`, `S10`) revealed needs beyond basic voting and delegation (`G1`–`G4`, `QG1`–`QG7`).
   * *Synchronization Applied:* Expanded the Goal Model to `G0`–`G7` (`55` tasks, `166` contribution links) and Quality Goals to `QG1`–`QG15`, adding six new Volere NFR snow cards (`NFR-41`–`NFR-46`) for proposal content freezing, unpublished draft confidentiality, acceptance-time authority re-evaluation, administrative/institutional workflow efficiency, privacy-safe exception visibility, and crash-consistent dependent-group recovery.
2. **Resolution of Cross-Cutting Stakeholder & Regulatory Conflicts:**
   * *Audit Immutability vs. GDPR Right to Erasure:* Synchronized `RS-04.3`, `T4.3`, `T5.3`, `NFR-19`, and `NFR-23d` by specifying pseudonymous `Party` references inside hash-chained `AuditEntry` records while storing erasable PII separately.
   * *Authentication vs. Dynamic Proxy Authorization:* Synchronized `UC-02 R1/R2`, `FR-001`, `FR-002`, `FR-013`, `T5.1`, `T5.2`, `NFR-07`, and `NFR-43` so revocations propagate within ≤ 1 s and every protected mutation re-checks effective authority at acceptance time.
   * *Recorded Vote vs. Counted Vote Distinction (`RS-02.2`, `RS-03.3`):* Synchronized `UC-01` step 8, `UC-03` step 6, `T1.2`, `T4.5`, `FR-009`, and `FR-026` so immediate submission receipts confirm *recording* without prematurely claiming *certified counting*.
   * *Individual Simplicity vs. Institutional Power Tools:* Synchronized `T1.1a`/`T1.1b` (`hurt QG2`), `FR-019`–`FR-021`, `NFR-27`, and `NFR-28` by strictly isolating bulk/split controls from the individual shareholder ballot flow.
3. **Iteration 2 → Iteration 3 (Volere Consolidation, 2D Stakeholder Graph & Modular Models):**
   * *Trigger:* Early drafts had uneven formatting, a missing consolidated stakeholder table (`GOSPL_Stakeholder_Register.md` placeholder), a copy-paste defect in `RS-03.1`, and residual company-specific phrasing.
   * *Synchronization Applied:* Consolidated all 10 stakeholder profiles with a 2D **Influence × Importance quadrant graph** (`stakeholders/stakeholder-table.md` + `stakeholder-matrix.pdf`), unified `RS-01`–`RS-05` & `STD-01`–`STD-03` in `sources/requirements-sources.md`, separated `models/` into dedicated `domain-model/`, `goal-model/`, and `use-case-model/` folders, generalized company rules/locales into configuration (`NFR-32`, `NFR-33`), and verified 100% ID alignment across `requirements-specification.pdf` and all subfolder deliverables.
