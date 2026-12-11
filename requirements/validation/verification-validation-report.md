# GOSPL Verification and Validation Report (Volere Section 18)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 9 – Verify and Validate the Requirements (`validation/verification-validation-report.md`)  
**Specification Style:** Volere Requirements Specification Template (Section 18: Open Issues, Verification & Validation)  
**Date & Version:** 11.12.2026 — v0.2 (Synchronized with Consolidated Specification v0.2)

---

## 1. Purpose & V&V Scope

This report documents the **Verification** (*"Are we specifying the requirements right?"* — completeness, consistency, unambiguous phrasing, and verifiability) and **Validation** (*"Are we specifying the right requirements?"* — alignment with stakeholder needs, PIBA drivers, and authoritative legal/domain sources) performed across all GOSPL Requirements Engineering deliverables (Tasks 2–8 and Task 11).

Because several artifacts were drafted or structured with LLM assistance (see [`../ai-usage/ai-usage-statement.md`](../ai-usage/ai-usage-statement.md)), special emphasis was placed on checking AI-assisted outputs for hallucinated legal claims, ungrounded numerical thresholds, terminology drift, and cross-artifact ID mismatches.

---

## 2. Performed Verification & Validation Checks

| Check Category | Evaluation Criteria | Method Applied | Scope Checked |
|---|---|---|---|
| **V1 — Verifiability & Atomicity** | Every requirement uses clear `"The system shall..."` phrasing, specifies one atomic obligation, and includes a concrete **Volere Fit Criterion** (plus operating context and verification approach for NFRs). | Manual snow-card inspection + automated field-completeness audit. | `FR-001`–`FR-030` (`functional.md`), `NFR-01`–`NFR-46` (`non-functional.md`), `G0`–`G7` & `T1.1a`–`T7.16` (`goal-model.md`). |
| **V2 — Terminology & Domain Consistency** | Consistent capitalization and semantics of all 25 core domain concepts (`Ballot`, `VoteInstruction`, `VotingEntitlement`, `Proxy`, `Deadline`, `AuditEntry`, `AuditTrail`, `ResolutionOutcome`, etc.). | Cross-checking requirement descriptions and use-case steps against [`../models/domain-model/domain-model.md`](../models/domain-model/domain-model.md). | Domain Model ↔ Use Cases `UC-01`–`UC-03` ↔ FRs ↔ NFRs. |
| **V3 — Cross-Artifact Structural Consistency** | Every referenced Stakeholder (`S01`–`S10`), Concern (`Sxx-Cyy`), Goal (`G0`–`G7`), Task (`Tx.y`), Quality Goal (`QG1`–`QG15`), and Use Case (`UC-xx`) resolves without broken links or contradictory rules. | Scripted ID extraction + bidirectional traceability check ([`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md)). | All deliverables in `requirements/`. |
| **V4 — AI Output & Legal Fact Verification** | Zero hallucinated statutory citations, invented legal guarantees, or silent treatment of synthetic LLM numbers as empirical facts. | Direct article-by-article verification against official EUR-Lex directives/regulations and ISO/W3C/OWASP standards; isolation of team estimates into `WA-01`–`WA-12` and `A1`–`A19`. | `sources/requirements-sources.md`, `functional.md`, `non-functional.md`. |
| **V5 — Conflict & Boundary Integrity** | System boundary excludes statutory share-register ownership, internal investor deliberations, and automated legal certification; competing stakeholder concerns have explicit resolution rules. | Boundary & trade-off walkthrough against `stakeholder-table.md` §§4–5 and `non-functional.md` §7. | `S01`–`S10` conflicts (`SC-01`–`SC-10`), `G1`–`G7`, `NFR-01`–`NFR-46`. |

---

## 3. Consulted Authoritative Sources & Stakeholder Validation Context

### 3.1 Reliable Non-AI Sources Consulted

| Source ID | Authoritative Source Consulted | What Was Verified Against It | Validation Outcome |
|---|---|---|---|
| **RS-02** | **Directive 2007/36/EC & Directive (EU) 2017/828 (SRD II)** (EUR-Lex official text, Art. 3c, 4, 7, 8, 10, 11, 12) | Record-date voting eligibility, electronic vote receipt confirmation, post-meeting counting confirmation, proxy appointment/revocation, and multi-principal proxy representation. | **Validated:** Directly confirms `FR-003/004`, `FR-009`, `FR-010`–`FR-017`, `FR-026`, `FR-030`, `UC-01`–`UC-03`. |
| **RS-03** | **Commission Implementing Regulation (EU) 2018/1212** (EUR-Lex official text, Art. 2–10) | Intermediary shareholder identification/reconciliation, machine-readable exchange security, immediate receipt issuance, and the 15-day post-AGM counting confirmation deadline. | **Validated:** Confirms `T3.1`–`T3.6`, `FR-009`, `FR-026`, `NFR-05`, `NFR-08`, `NFR-25`. |
| **RS-04** | **Regulation (EU) 2016/679 (GDPR)** (EUR-Lex official text, Art. 5, 6, 12–18, 25, 32) | Data minimization, privacy by default, RBAC/encryption security, storage limitation, and right-to-erasure interaction with legally retained audit trails. | **Validated:** Confirms `G5` (`T5.1`–`T5.3`), `NFR-15`–`NFR-19`, `NFR-23`, `NFR-24`, `NFR-35`. |
| **STD-01** | **ISO/IEC 25010** (2023 & 2011 Product Quality Model) | Completeness of quality characteristic evaluation (*Security, Functional Suitability, Reliability, Interaction Capability, Performance Efficiency, Maintainability, Compatibility, Flexibility, Safety*). | **Validated:** All 9 characteristics systematically assessed in `non-functional.md` §2. |
| **STD-02** | **W3C WCAG 2.2 Level AA & OWASP ASVS Level 2** | Measurable accessibility criteria (contrast ≥ 4.5:1, keyboard/screen-reader operability) and application security verification controls (TLS ≥ 1.2, step-up auth, session limits, CVSS < 7.0). | **Validated:** Anchors verifiable criteria in `NFR-15`–`NFR-22` and `NFR-29`. |
| **PRJ-01** | **Team PIBA & SA Lab Sheet 1 / Sheet 2 Rules** | Alignment with the 4 core PIBA problems/benefits/ideas, 3-sprint lab scope, USD 20 OpenRouter cap, and strict ban on sending personal data to OpenRouter. | **Validated:** 100% of PIBA problems/benefits map to `G1`–`G4`; constraints codified in `C-01`–`C-04`, `NFR-24`, `NFR-40`. |

### 3.2 Stakeholder Consultation & Limitations
As noted in **Sheet 2, Task 1**, there is no simulated external customer in this lab term—the project team owns the product vision and requirements. Direct interviews with external corporate boards (`S04`), central securities depositories (`S08`), or statutory voting scrutineers (`S07`) were not available within Sprint 1. Consequently:
* **Internal Role-Based Walkthroughs:** Team members assigned to Requirements Analysis, Domain Modeling, and Technical Development reviewed the artifacts from the competing perspectives of `S01`–`S10` (particularly `S09` Product Owner vs. `S10` Developer feasibility and `S01` lay voter usability vs. `S06`/`S07` compliance/scrutiny).
* **Strict Assumption Quarantine:** Every stakeholder priority rating, Influence × Importance score, satisfaction score, corporate governance workflow detail, and workload volume that relies on internal modeling rather than statutory law is explicitly marked **`Assumed – pending validation`** (see Section 5).

---

## 4. Identified Issues, Findings & Resolution Log

During cross-artifact V&V inspection, ten concrete issues were identified and either resolved immediately in Round 2 / consolidation or logged transparently for Sprint 2 synchronization:

| Issue ID | Category | Artifact(s) Affected | Finding Description | Status & Disposition |
|---|---|---|---|---|
| **VV-01** | Conflict / Legal Correctness | `domain-model.md`, `non-functional.md` (`NFR-19`, `NFR-23`) | **GDPR Erasure vs. Immutable Hash-Chained Audit Trail:** Storing raw personal names/emails inside hash-chained `AuditEntry` records would break cryptographic chain verification when executing GDPR right-to-erasure after retention expiry. | **Resolved:** `NFR-23d` mandates pseudonymous `Party` identifiers inside `AuditEntry` records while storing erasable personal identity records separately. |
| **VV-02** | Security Consistency | `functional.md`, `goal-model.md`, `non-functional.md` | **Stale Cached Permissions After Live Proxy Revocation:** Early drafts checked authentication at login without re-evaluating delegated authority at submission acceptance time. | **Resolved:** Separated authentication (`FR-001`, `T5.1`) from operation-specific acceptance-time re-evaluation (`FR-002`, `FR-013`, `T5.2`, `NFR-43`) with ≤ 1 s revocation propagation (`NFR-07`). |
| **VV-03** | Reliability / Integrity | `use-case-specification-1/2.md`, `FR-023`, `NFR-13` | **Risk of Unaudited Vote or Proxy Mutation on Partial Failure:** A crash between ballot persistence and audit persistence could create an effective vote without audit evidence. | **Resolved:** Added explicit rollback exception flows (`UC-01 7a`, `UC-02 10a`), `FR-023`, `NFR-13`, and crash-atomic recovery (`NFR-46`). |
| **VV-04** | Accuracy / AI Hallucination Prevention | `External_Requirements/RS-03`, `sources/requirements-sources.md` | **Draft Copy-Paste & Missing Subsection in Early `RS-03` File:** In the working `External_Requirements/RS-03` draft, `RS-03.1` carried proxy implications duplicated from `RS-02.3` and `RS-03.2` was listed in traceability without a body table; `RS-01` was unnumbered. | **Resolved in Submission Package:** Consolidated `sources/requirements-sources.md` restores accurate `RS-03.1` identification/entitlement implications, adds `RS-03.2` transmission/security rules, and defines `RS-01` (company-law & articles rules), while preserving original working drafts on branch history. |
| **VV-05** | Scope Generality | `goal-model.md`, `non-functional.md`, `stakeholder-table.md` | **Hard-Coded Reference-Company Coupling in Early Drafts:** Early stakeholder notes coupled rules and language requirements to a single Nordic company example. | **Resolved:** Generalized specification to a company-neutral platform where share classes, majorities, deadlines, veto rules (`NFR-33`), and additional issuer languages (`NFR-32`) are configurable per company. |
| **VV-06** | Completeness (Iterative Delta) | `goal-model.md` (`G1`–`G7`) vs. `functional.md` (`FR-001`–`FR-030`) | **Partial FR Shell Coverage Beyond `S01`–`S03`:** While the Round 2 Goal Model (`G0`–`G7`, `55` tasks) and NFRs (`NFR-01`–`NFR-46`) cover all 10 stakeholders, `functional.md` v0.1 currently specifies the 30 selected Volere FR shells for primary voters/proxies (`S01`–`S03`) and defers dedicated FR shells for `T3.5/3.6` registry intake, `T4.1/4.10` veto/scrutineer flows, `G6` proposals, and `G7` AGM admin. | **Open / Tracked for Sprint 2:** Behaviors are already bounded by `goal-model.md` task fit criteria, `UC-01 3b` (veto), and `NFR-01`–`NFR-46` (e.g., `NFR-21`, `NFR-25`, `NFR-33`, `NFR-41`–`NFR-45`); remaining FR shells will be expanded before Sprint 2 architecture freeze. |
| **VV-07** | Cross-Artifact ID Numbering | `use-case-diagram.md` (`UC-01`–`UC-03`) vs. `goal-model.md` / `functional.md` (`UC-04`–`UC-55`) | **Detailed vs. Catalog Use Case Numbering (`A16`):** Task 6 requires 3 detailed textual use-case specifications (`UC-01`–`UC-03`), whereas `goal-model.md` and `functional.md` also reference extended catalog IDs (`UC-04`–`UC-55`) from the team's canonical task decomposition. | **Documented & Mapped:** `UC-01`, `UC-02`, and `UC-03` serve as the three authoritative detailed specs (covering authentication, entitlement calculation, veto extension, proxy switch, and results viewing as included/extended flows), and `traceability-matrix.md` maps both `UC-01`–`UC-03` and catalog IDs. |
| **VV-08** | Conceptual Model Sync | `domain-model.md` vs. `goal-model.md` | **Round 2 Governance Entities (`DM-*`):** Round 2 Goal Model tasks (`G6`, `G7`, `T2.6`, `T3.6`, `T4.8`–`T4.11`) reference operational record types (e.g., `ProposalVersion`, `VotingConfiguration`, `OperationalException`, `VerificationFinding`) not yet drawn as separate classes in the high-level 25-class conceptual diagram. | **Open / Scheduled for Sprint 2:** The 25-class Domain Model accurately captures the core voting, proxy, entitlement, veto, and audit domain; administrative/review record classes will be refined in Sprint 2 component data design. |
| **VV-09** | Domain Policy Openness | `goal-model.md`, `functional.md`, `non-functional.md` | **Post-Amendment Vote Treatment & Exception Delay Governance (`OD-008`, `OD-012`, `OD-013`):** Whether an authorized amendment after voting starts invalidates prior ballots (`OD-008`) and who can extend/suspend a disrupted session (`OD-012`/`OD-013`) depend on issuer by-laws. | **Explicitly Bounded:** `NFR-41` forbids silent in-place edits of published proposals and binds every vote to its exact `ProposalVersion` ID; policy hooks remain configurable (`NFR-33`). |
| **VV-10** | Optional Feature Scope | `stakeholder-table.md` (`S01-C03`), `NFR-39`, `NFR-40` | **Candidate AI Resolution Assistant (`OD-001`):** Risk of scope creep, hallucinated voting advice, or exhausting the USD 20 OpenRouter budget. | **Resolved via Quarantine:** Kept `S01-C03` in the Volere Waiting Room (`Could`), isolated under `NFR-39` (strict document citation, zero voting/legal advice) and `NFR-40` (USD 20 hard cap, 100% core independence). |

---

## 5. Validated Information vs. Remaining Assumptions

### 5.1 Explicitly Validated Elements
1. **Core Statutory Shareholder & Proxy Rights (`RS-02`, `RS-03`):** Record-date entitlement basis, equal treatment, immediate electronic vote receipt confirmation, post-AGM counting confirmation within 15 days, electronic proxy appointment/revocation, and separate per-principal proxy voting.
2. **Data Protection & Course AI Constraints (`RS-04`, `PRJ-01`):** Lawful purpose-limited PII processing, encryption in transit/at rest, right-to-erasure compatibility, USD 20 OpenRouter budget cap (`C-02`), and absolute prohibition on sending personal data to external AI endpoints (`C-01`).
3. **Quality & Verification Baselines (`STD-01`–`STD-03`):** ISO/IEC 25010 quality taxonomy, WCAG 2.2 Level AA accessibility criteria, OWASP ASVS Level 2 security baseline, and Volere fit-criteria verifiability structure.

### 5.2 Remaining Working Assumptions (`A1` – `A19`)

| ID | Working Assumption / Unvalidated Parameter | Affected Artifacts | Planned Validation / Mitigation Approach |
|---|---|---|---|
| **A1** | Design workload volumes `WA-01`–`WA-08` & `WA-12` (50k shareholders, 30 resolutions, 50 req/s peak, 5k sessions) are team engineering estimates. | `NFR-02`, `05`–`10`, `19`, `25`, `37`, `41`, `44`, `45` | Compare against published AGM participation statistics of listed European issuers and confirm target scale with lab supervisor. |
| **A2** | 10-year audit retention (`WA-09`), exact national company-law rules (`RS-01`), and statutory accessibility scope. | `NFR-19`, `NFR-23`, `NFR-29` | Keep retention periods and voting rules configurable (`NFR-23b`, `NFR-33`). |
| **A3** | Availability (99.9%), RPO (0), and RTO (≤ 30 min) targets are engineering proposals. | `NFR-11`, `NFR-12` | Evaluate architectural cost and single-point-of-failure trade-offs in Sprint 2. |
| **A4** | Step-up authentication required for proxy grant, revocation, and veto filing (extending `UC-02` step 7). | `NFR-15` | Confirm security-vs-usability balance during Sprint 2 design review. |
| **A5** | External share-registry file/message schema (`S08` / `R3.1`) is not fixed to a vendor protocol. | `NFR-14`, `NFR-25`, `T3.5` | Define a clean versioned JSON/CSV import schema with checksum validation for Sprint 3 mocked registry. |
| **A6** | English primary UI plus externalized i18n strings for additional configured issuer languages. | `NFR-32` | Confirm required prototype locales with the course team. |
| **A7** | Usability targets (SUS ≥ 75, ≤ 5 min task completion) will be tested with substitute lay participants rather than actual listed-company shareholders. | `NFR-27`, `NFR-29`, `NFR-31`, `NFR-44` | Document participant demographics as an explicit validity threat during Sprint 3 evaluation. |
| **A8** | Reduced-scale prototype verification (10% of `WA-05` peak load, 72 h soak test) plus architectural scaling analysis suffices for Sprint 3 lab evaluation. | `NFR-05`, `NFR-09`, `NFR-11`, `NFR-37` | Confirm prototype acceptance criteria with the lab supervisor. |
| **A9** | MoSCoW priorities (`Must`/`Should`/`Could`) are Requirements Engineer proposals pending full-team Product Owner sign-off. | All `FR-*` and `NFR-*` | Ratify priorities at Sprint 2 kickoff before architecture freeze. |
| **A10** | Bulk/split voting (`T1.1b`, `FR-019`–`021`, `NFR-10`) and the AI resolution assistant (`S01-C03`, `NFR-39/40`) are optional/conditional capabilities. | `G1.1`, `FR-019`–`021`, `NFR-10`, `NFR-39`, `NFR-40` | Implement core single/proxy/veto voting MVP first (PIBA Sprint 3 minimum deliverable). |
| **A11** | Round 2 Quality Goals (`QG8`–`QG15`) and extended `QG5`/`QG7` scopes originate from the team's architectural consolidation review. | `goal-model.md`, `non-functional.md` §2.4 & §6.1 | Maintain synchronized mappings across `goal-model.md` and `non-functional.md`. |
| **A12** | Proposal intake (`G6`), full AGM administration (`G7`), and operational exception workflows are candidate governance capabilities; post-amendment vote handling (`OD-008`) remains open. | `G6`, `G7`, `NFR-41`, `NFR-42`, `NFR-44`, `NFR-45` | Scope Sprint 3 prototype around core PIBA components while preserving version-binding hooks. |
| **A13** | Former representative post-revocation historical visibility is restricted to their active validity period (`UC-03 6a`; `OD-007`). | `UC-03`, `FR-028`, `NFR-43` | Preserve strict validity-window filtering unless legal rules require narrower access. |
| **A14** | Deadline boundary inclusivity, emergency session suspension (`OD-012`), and exception-induced tally delay limits (`OD-013`) remain open policy parameters. | `NFR-03`, `NFR-08`, `NFR-12`, `NFR-45`, `NFR-46` | Represent cutoff semantics explicitly in Sprint 2 API/state-machine contracts. |
| **A15** | Quantitative efficiency and resilience thresholds in `NFR-44`–`NFR-46` operationalize qualitative softgoals `QG9` and `QG10` (`OD-016`). | `NFR-09`, `10`, `12`, `28`, `44`–`46` | Calibrate during Sprint 2/3 prototype benchmarking. |
| **A16** | Detailed textual use cases cover `UC-01`–`UC-03`, while Goal Model / FR shells also reference granular catalog IDs `UC-04`–`UC-55`. | `use-case-specification-*.md`, `goal-model.md`, `functional.md` | Cross-mapped explicitly in `traceability/traceability-matrix.md`. |
| **A17** | No corporate branding or visual look-and-feel mandate (Volere §10) is established beyond responsive usability and WCAG 2.2 AA contrast. | `non-functional.md` §4.1 | Keep UI clean, neutral, and accessible. |
| **A18** | Volere Customer Satisfaction / Dissatisfaction scores (1–5) and 1–5 stakeholder Influence × Importance coordinates are team estimates, not surveyed stakeholder metrics. | `stakeholder-table.md`, `stakeholder-matrix.pdf`, `non-functional.md` §5 | Treat scores as relative prioritization aids rather than empirical measurements. |
| **A19** | Expected commercial product longevity (Volere §12h) is open; only the provisional 10-year audit retention assumption (`WA-09`) is specified. | `NFR-19`, `NFR-23` | Parameterize archive/retention duration in storage design. |
