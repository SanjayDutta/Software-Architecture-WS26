# GOSPL – Shareholder Governance Platform: Consolidated Requirements Specification

**Course:** Software Architecture Lab (WS 2026/27) — SA Project Sheet 2  
**Team:** Team Singapore (Sanjay Dutta, Maximilian Munz, Prateek Puranik, Naga-Bhuvana Karri, Yadnee Pawar, Atharva Vivek Dabeer)  
**Specification Template:** Volere Requirements Specification Template (with ISO/IEC 25010 Quality Model)  
**Version & Date:** v0.2 — 11.12.2026  

---

## 1. Project Purpose & Drivers (Volere §1)

### 1.1 Problem, Architectural Idea & Expected Benefits
Traditional Annual General Meeting (AGM) voting processes restrict shareholder participation due to early voting cutoffs, lack of real-time power-of-attorney delegation, complex multi-class voting weights, and strict veto rules. **GOSPL** addresses these drivers through four core capabilities:

| Problem Driver | Platform Capability (Idea) | Expected Benefit | Primary Goals |
|---|---|---|---|
| Early voting deadlines prevent investors from revising decisions when new information emerges. | **Live Ballot Broker:** Accept and update versioned voting instructions up to authoritative deadlines with confirmations. | **Flexible Voting:** Shareholders cast and revise choices freely within permitted windows. | `G1`, `G1.1`, `QG1` |
| Lack of real-time power-of-attorney prevents dynamic delegation to representatives before or during AGMs. | **Identity & Delegation Gateway:** Authenticate actors and enable live scoped proxy assignment, switching, and revocation. | **Real-Time Proxy Delegation:** Immediate delegation or withdrawal of voting authority. | `G2`, `G5`, `QG1`, `QG8` |
| Multi-class shares and external ownership records complicate accurate voting-power allocation. | **Dynamic Rules & Weighting Engine:** Compute exact integer voting weights from validated record-date snapshots and enforce rules. | **Accurate Voting Power:** Exact, understandable allocation of shareholder influence. | `G3`, `G6`, `G7`, `QG5` |
| Unauthorized veto usage or unverifiable counting can distort or invalidate resolution outcomes. | **Security & Auditability:** Enforce veto eligibility/windows in tallying and log all events in an immutable, hash-chained audit trail. | **Enforced Veto Rights & Verifiable Results:** Compliant, reproducible, auditable outcomes. | `G4`, `QG4`–`QG7` |

### 1.2 System Boundary (Volere §§7–8)

| In Scope (`GOSPL Platform`) | Out of Scope (External Environment) |
|---|---|
| Actor authentication, operation-specific authorization, and personal data protection (`G5`). | Shareholders' internal investment and governance decision-making processes. |
| Intake and validation of external registry records, immutable record-date snapshots, and integer vote weighting (`G3`). | Operating the authoritative statutory share register or custody ledger itself (`S08`). |
| Proposal intake/versioning (`G6`), recording human-established voting conditions, session control, and exception tracking (`G7`). | Automated legal interpretation, legal advice, or software self-certification of results (`S06`, `S07`). |
| Advance and live single/bulk/split voting (`G1`), real-time scoped proxy delegation/notifications (`G2`), deterministic tallying with veto rules, independent scrutineer verification support, and tamper-evident audit logging (`G4`). | Physical AGM venue logistics, audio/video livestreaming infrastructure, and statutory post-meeting filings. |

---

## 2. Stakeholders & Conflicts (Volere §2 — Task 2)

### 2.1 Stakeholder Register (`S01`–`S10`)

| ID | Stakeholder | Category | Role & Description | Distinct Concerns Introduced | Importance | Influence |
|---|---|---|---|---|---|---|
| **S01** | Individual Shareholders | Primary | Natural persons owning shares who exercise voting rights before and during the AGM. | `S01-C01` Accessible Participation · `S01-C02` Voting Rights · `S01-C04` Voting Flexibility · `S01-C05` Voting Transparency · `S01-C06` Privacy & Security | High | Low individually (High collectively) |
| **S02** | Institutional Shareholders | Primary | Legal entities (funds, banks, pension funds) managing large/multi-account holdings and binding instructions. | `S02-C01` Representation & Delegation · `S02-C02` Voting Instruction Management · `S02-C03` Accountability & Traceability · `S02-C04` Operational Efficiency | High | High |
| **S03** | Proxy Representatives | Primary | Natural or legal persons authorized via proxy to exercise voting rights on behalf of one or more shareholders. | `S03-C01` Authorization Awareness · `S03-C02` Delegated Voting · `S03-C03` Authorization Updates | High | Medium |
| **S04** | Board of Directors | Corporate Governance | Corporate governing body submitting proposals and supporting documents and reviewing voting outcomes. | `S04-C01` Proposal Management · `S04-C02` Proposal Integrity | High | High |
| **S05** | AGM Administrators | Corporate Governance | Operational team configuring AGM schedules, established voting conditions, sessions, exceptions, and result publication. | `S05-C01` AGM Management · `S05-C02` Voting Preparation · `S05-C03` Eligibility & Authorization Management · `S05-C04` Voting Process Control · `S05-C05` Operational Exception Management · `S05-C06` Voting Result Management | High | High |
| **S06** | Legal Counsel & Compliance Officers | Corporate Governance | Legal/compliance specialists reviewing proposal compliance, established voting rules, and procedural compliance evidence. | `S06-C01` Proposal Compliance · `S06-C02` Voting Rule Compliance · `S06-C03` Procedural Compliance Assessment | High | High |
| **S07** | Voting Scrutineers | Corporate Governance | Designated independent verifiers inspecting voting/proxy records, recounting tallies, and recording verification findings. | `S07-C01` Voting Integrity & Accuracy | High | Medium |
| **S08** | Share Registry & Custody Providers | External | External authoritative custodians/registries supplying record-date ownership and representation data (`R3.1`). | `S08-C01` Shareholder Information Exchange | High | Medium |
| **S09** | Product Owners | Project | Team role owning product vision (*Ease, Accuracy, Validity*), scope prioritization, and economic sustainability. | `S09-C01` Product Value & Scope · `S09-C02` Product Quality & Sustainability | High | High |
| **S10** | Developers | Project | Engineering team designing, implementing, testing, and maintaining GOSPL under technical and budget constraints. | `S10-C01` Requirements Clarity & Feasibility · `S10-C02` Software Quality & Technical Sustainability | High | High |

### 2.2 Stakeholder Matrix Graph (Influence vs. Importance on 1–5 Scale)

Stakeholders are plotted on a 2D coordinate graph across **Influence (X-axis, 1–5)** and **Importance (Y-axis, 1–5)** with quadrant threshold `3.0`:

| Quadrant | Stakeholders (`(Influence, Importance)`) | Engagement Strategy |
|---|---|---|
| **Manage Closely** (`Inf ≥ 3, Imp ≥ 3` — High Power Drivers) | **S05** AGM Admins `(4.6, 5.0)` · **S06** Legal & Compliance `(4.8, 4.7)` · **S09** Product Owners `(5.0, 4.5)` · **S02** Institutional Shareholders `(4.1, 4.9)` · **S04** Board of Directors `(4.5, 4.4)` · **S10** Developers `(4.4, 4.1)` | Engage continuously in scope, compliance, and architecture decisions. |
| **Consult & Align** (`Inf ≈ 3, Imp ≥ 3` — Key Boundary Roles) | **S07** Voting Scrutineers `(3.2, 4.7)` · **S03** Proxy Representatives `(3.0, 4.2)` · **S08** Share Registry & Custody `(3.2, 3.9)` | Align verification exports, proxy workflows, and registry exchange contracts. |
| **Keep Informed & Empower** (`Inf < 3, Imp ≥ 3`) | **S01** Individual Shareholders `(2.0 indiv. / ~3.8 collective, 5.0)` | Empower through zero-training usability, transparency, and ballot privacy. |

![GOSPL Stakeholder Prioritization Matrix](./stakeholders/stakeholder-matrix.svg)

*(Exported matrix PDF: [`stakeholders/stakeholder-matrix.pdf`](./stakeholders/stakeholder-matrix.pdf).)*

### 2.3 Key Stakeholder Conflicts & Architectural Resolutions

| Conflict | Stakeholders in Tension | Resolution in Specification |
|---|---|---|
| **Voting Flexibility vs. Timely Finalization** | `S01`–`S03` vs. `S05` | Revisions and proxy revocations apply immediately up to the authoritative server-clock `Deadline` (`NFR-03`, `NFR-07`); prior valid proxy votes remain effective unless revised (`UC-02 R3`). |
| **Simplicity vs. Institutional Tooling** | `S01` vs. `S02` | Bulk and split voting (`T1.1b`, `FR-019`–`FR-021`) are isolated from the streamlined individual ballot view (`NFR-28`). |
| **Auditability & Verification vs. Privacy** | `S06`, `S07` vs. `S01`–`S03` | `AuditEntry` records use pseudonymous `Party` IDs so personal data can be erased without breaking hash-chain integrity (`NFR-19`, `NFR-23`); evidence access is role-scoped and logged (`NFR-18`, `NFR-21`). |
| **Operational Visibility vs. Ballot Secrecy** | `S05` vs. `S01`–`S03` | Administrative dashboards and exception records (`T7.3`, `T7.10`) expose aggregate status/impact only—never individual vote choices or uncertified provisional tallies (`NFR-18`, `NFR-45`). |
| **Timely Publication vs. Thorough Verification** | `S05` vs. `S07` | Preliminary tallies are separated from certified outcomes (`NFR-08`); unresolved mandatory scrutineer discrepancies block certification and publication (`T4.8`–`T4.11`). |
| **Proposal Confidentiality vs. Voter Information** | `S04` vs. `S01`, `S02` | Pre-publication drafts/reviews are restricted to authorized governance roles (`NFR-42`); once published, proposal text and attachments are frozen (`T6.4`, `NFR-41`). |
| **Delivery Speed/Cost vs. Technical Sustainability** | `S09` vs. `S10` | Maintainability targets (`Should`) can be scheduled across sprints, but `Must` requirements for security, correctness, and reliability are never traded away (`NFR-40`, §8.1). |

---

## 3. Other Requirements Sources (Volere §3 — Task 3)

| Source ID | Source / Standard | Type | Description | Relevance & Key Implications for GOSPL |
|---|---|---|---|---|
| **RS-01** | **National Company Law & Corporate Articles of Association** | Statutory / Governance | Applicable corporate statutes and issuer by-laws defining share-class weights, majorities, deadlines, proxy rules, and veto rights. | Drives configurable voting condition sets (`G7`, `T7.4/7.13/7.14`, `NFR-33`), integer vote weighting (`NFR-01`), and veto checks (`T4.1/4.2`). |
| **RS-02** | **EU Shareholder Rights Directive** (2007/36/EC as amended by (EU) 2017/828 — SRD II) | Regulation | EU legislative framework governing shareholder participation, record-date eligibility, electronic voting, and proxy representation in listed companies. | Mandates equal shareholder treatment, record-date voting entitlement (`RS-02.1`), immediate electronic receipt confirmation, post-AGM counting confirmation (`RS-02.2`), and electronic proxy appointment/revocation (`RS-02.3`). |
| **RS-03** | **Commission Implementing Regulation (EU) 2018/1212** | Regulation | Operational and technical implementing rules under SRD II for shareholder identification, intermediary transmission, and standardized confirmations. | Standardizes shareholder identification/entitlement reconciliation across custody intermediaries (`RS-03.1`), standardized voting receipt fields, and counting confirmation availability within 15 days (`RS-03.3`). |
| **RS-04** | **General Data Protection Regulation — GDPR** ((EU) 2016/679) | Regulation | EU data-protection law governing lawful processing, minimization, security, retention, and data-subject rights for personal data. | Requires data minimization & privacy-by-default (`RS-04.1`), RBAC & encryption in transit/at rest (`RS-04.2`), and configurable retention/erasure without corrupting legally required audit records (`RS-04.3`, `NFR-23`). |
| **STD-01** | **ISO/IEC 25010** (2023 / 2011) | Quality Standard | International software product quality model defining product quality characteristics and sub-characteristics. | Basis for systematic selection, ranking, and justification of all 46 non-functional requirements (§8.1). |
| **STD-02** | **WCAG 2.2 Level AA & OWASP ASVS L2** | Technical Standards | Web accessibility guidelines (W3C) and web application security verification standard (OWASP). | Anchors measurable accessibility acceptance criteria (`NFR-29`) and security hardening/verification baselines (`NFR-15`–`NFR-22`). |
| **RS-05** | **Existing CSDs, Custody Intermediaries & AGM Platforms** | Existing Systems | External share-register/custody feeds (`R3.1`) and established electronic AGM / scrutineering practices. | Defines external register boundary (`S08`), record-date snapshot intake (`T3.1/3.5`, `NFR-14/25`), and independent recount exports (`NFR-02/21`). |
| **STD-03** | **Volere Template & IEEE Std. 830-1998** | RE Standards | Industry requirements engineering frameworks defining atomic requirement shells and verifiable fit criteria. | Governs uniform structure, unique IDs, and fit criteria across all specification deliverables. |
| **PRJ-01** | **GOSPL PIBA & SA Lab Course Constraints** | Project Docs | Team PIBA vision and lab constraints (Schmid et al. AI review, OpenRouter privacy ban, USD 20 cap, 3-sprint scope). | Anchors `G0`–`G4` baseline and mandated constraints `C-01`–`C-04` (`NFR-24`, `NFR-40`, `ai-usage-statement.md`). |

*(Detailed regulatory breakdowns: [`sources/requirements-sources.md`](./sources/requirements-sources.md).)*

---

## 4. Domain Model & Glossary (Volere §5 — Task 4)

### 4.1 Conceptual UML Class Diagram

![Conceptual UML Class Diagram of Domain Model](./models/domain-model/domain-model.png)

*(Exported diagram PDF: [`models/domain-model/domain-model.pdf`](./models/domain-model/domain-model.pdf); detailed 8-package UML class specifications: [`models/domain-model/domain-model.md`](./models/domain-model/domain-model.md).)*

### 4.2 Domain Glossary (`50` Conceptual Domain Classes across Packages A–H)

| Concept | Definition |
|---|---|
| **`Company`** | The issuer that convenes shareholder meetings and issues share classes. |
| **`BoardOfDirectors`** | The governing body of the company; calls the AGM and puts proposals/resolutions forward. |
| **`ShareClass`** | A category of shares (e.g., Class A, Class B, preferred) with its own positive integer votes per share and associated rights. |
| **`ShareRegistry`** | External authoritative record of share ownership by class; source of truth (`R3.1`) for the record-date snapshot. |
| **`Holding`** | Ownership record for a quantity of shares of one `ShareClass` held by a shareholder as of a given record date. |
| **`RecordDateSnapshot`** | Immutable, versioned set of `Holding`s captured at the AGM record date from validated external exchange evidence. |
| **`ShareholderInformationExchange`** | Inbound shareholding or representation payload received from an external registry or custodian with validation disposition. |
| **`ShareholderInformationReconciliation`** | Recorded discrepancy, clarification, or post-snapshot correction case with impact assessment and authorized disposition. |
| **`Party`** | A verified natural person or legal entity participating in the system (abstract). |
| **`Shareholder`** | A `Party` owning shares and holding voting rights (abstract: `IndividualShareholder` or `InstitutionalShareholder`). |
| **`IndividualShareholder`** | A natural person who owns shares (`S01`). |
| **`InstitutionalShareholder`** | A legal entity (e.g., fund, bank, pension fund) that owns shares (`S02`). |
| **`Representative`** | A verified `Party` authorized to act on a shareholder's behalf under a `Proxy` or `OrganizationalAuthorization` (`S03`). |
| **`LegalCounsel`** | Legal/compliance role advising the company and assessing proposals, voting rules, and procedures for compliance (`S06`). |
| **`AnnualGeneralMeeting`** | The AGM entity with scheduled date, record date, lifecycle status, agenda, and `Deadline`s. |
| **`AGMAdministrators`** | Operational staff configuring meeting schedules, voting parameters, publications, and session transitions (`S05`). |
| **`Proposal`** | Lifecycle container for a submitted proposal prior to or resulting in a published `Resolution`, tracking current version and status. |
| **`ProposalVersion`** | Immutable snapshot of a `Proposal`'s exact text and fixed supporting-document set. |
| **`SupportingDocument`** | Supporting material attached to one or more `ProposalVersion`s of the same `Proposal`. |
| **`ProposalComplianceReview`** | Human legal/compliance assessment bound to one exact `ProposalVersion`. |
| **`ProposalReviewFeedback`** | Scoped review feedback, clarification, or amendment request tracked against a proposal review finding through disposition. |
| **`Resolution`** | A published agenda item put to a shareholder vote, bound to an exact `ProposalVersion`, required majority, and veto applicability. |
| **`Deadline`** | Authoritative cut-off timestamp for voting submissions, proxy modifications, or veto filings. |
| **`VotingConditionSet`** | Immutable, versioned record of human-established statutory and articles-of-association voting conditions. |
| **`VotingConfiguration`** | Operational resolution voting parameters derived from and bound to an established `VotingConditionSet`. |
| **`VotingConfigurationReview`** | Human compliance assessment of an exact `VotingConfiguration` version against an exact `VotingConditionSet` version. |
| **`VotingPublication`** | Authorized publication binding exact resolution content, supporting documents, configuration version, and audience scope. |
| **`VotingSession`** | Scheduled, open, or closed advance or live voting period governing acceptance for a meeting or resolution. |
| **`VotingEntitlement`** | Exact integer votes a shareholder may cast at a meeting, derived from record-date `Holding`s and `ShareClass` weights. |
| **`Proxy`** | Revocable delegation of a shareholder's voting rights to a `Representative` for a meeting, with explicit scope and validity period. |
| **`ProxyVersion`** | Immutable version capturing a `Proxy`'s scope, validity window, effective ordering, and allocated voting rights. |
| **`OrganizationalAuthorization`** | Institutional shareholder's internal authorization granting a `Representative` permitted governance operations. |
| **`AssignedVotingInstruction`** | Binding, externally determined voting decision assigned by an institution to an exact `Representative` and `VotingAllocation`. |
| **`VotingAllocation`** | Portion of a shareholder's voting rights allocated to a representative, assigned instruction, or split-vote line. |
| **`AuthorizationNotification`** | Auditable notice informing an affected recipient of a grant, modification, expiry, or revocation of authority or instructions. |
| **`Ballot`** | A shareholder's collection of voting instructions for one `AnnualGeneralMeeting`. |
| **`VoteInstruction`** | A versioned choice (`For`, `Against`, or `Abstain`) on one `Resolution`, cast directly or via an active `Proxy`. |
| **`VoteScrutineer`** | Independent designated individuals verifying vote/proxy validity, recounting tallies, and recording verification findings (`S07`). |
| **`VetoRight`** | A special right carried by an eligible `ShareClass` permitting blocking of designated vetoable resolutions. |
| **`Veto`** | The formal exercise of a `VetoRight` against one `Resolution` within its permitted window. |
| **`ResolutionOutcome`** | Deterministic weighted tally (`For`/`Against`/`Abstain`), veto effect, and final certified status (`Passed`, `Rejected`, `Blocked by veto`). |
| **`VoteCountingRecord`** | Per-instruction counting evidence recording how an accepted `VoteInstruction` version was counted or excluded in a tally version. |
| **`ResultVerificationRecord`** | Formal verification and competent-authority establishment record for one exact `ResolutionOutcome` version (non-self-certified). |
| **`VerificationFinding`** | Scrutineer verification conclusion or counting discrepancy registered against an exact preliminary tally version. |
| **`ResultPublication`** | Authorized release record making a formally established `ResolutionOutcome` available to its permitted audience. |
| **`ProceduralComplianceAssessment`** | Read-only human compliance assessment of AGM procedures based on scoped historical audit and governance evidence. |
| **`ComplianceIssue`** | Recorded procedural compliance deviation tracked independently of operational exceptions through verified disposition. |
| **`OperationalException`** | Operational disruption or data inconsistency tracked during an AGM without granting rule-override authority. |
| **`AuditEntry`** | Single immutable, hash-chained record capturing a governance state change or security-relevant rejected attempt. |
| **`AuditTrail`** | Complete, ordered, tamper-evident sequence of `AuditEntry` records for a meeting used for compliance and verification. |

---

## 5. Goal Model (Volere §1b — Task 5)

### 5.1 iStar 2.0 Goal Model Diagram (piStar)

![GOSPL Goal Model](./models/goal-model/goal-model.png)

### 5.2 Functional Goal Hierarchy (`G0`–`G7`)
Root Goal **`G0`: Enable Flexible, Accurate & Compliant AGM Voting** is `AND`-refined into seven primary functional branches (`10` Goals, `56` Tasks, `1` Resource `R3.1`):

| Goal ID | Goal Name | Refinement | Operationalizing Child Sub-Goals / Tasks | Sources |
|---|---|---|---|---|
| **G1** | Support Flexible Shareholder Voting | `AND` (`G0`) | `G1.1`, `T1.2` (Confirm Recorded Votes), `G1.2`, `T1.6` (Institutional Activity Overview) | PIBA B1; `S01`, `S02` |
| **G1.1** | Cast & Revise Votes Within Permitted Periods | `OR` (`G1`) | `T1.1a` (Submit/Revise Single Ballot) **OR** `T1.1b` (Execute Bulk & Split Voting) | `S01-C01/C04`, `S02-C02/C04` |
| **G1.2** | Ensure Faithful Institutional Instruction Execution | `AND` (`G1`) | `T1.3` (Record & Assign Instructions), `T1.4` (Validate Instruction Compliance), `T1.5` (Verify Instruction Execution) | `S02-C02`, `S02-C04`, `S03-C02` |
| **G2** | Enable Real-Time Proxy Delegation | `AND` (`G0`) | `T2.1` (Assign Scoped PoA), `T2.2` (Validate Authority), `T2.3` (Revoke & Notify), `T2.4` (Manage Scope/Validity), `T2.5` (Present Received Authorizations), `T2.6` (Communicate Changes), `T2.7` (Notify Company of Proxy Appointments/Revocations) | PIBA B2; `S01-C04`, `S02-C01`, `S03-C01`–`C03`, `RS-02.3` |
| **G3** | Ensure Accurate & Understandable Entitlement | `AND` (`G0`) | `T3.1` (Load Snapshot), `T3.2` (Verify Eligibility), `T3.3` (Compute Weighted Votes), `T3.4` (Present Entitlement), `T3.5` (Validate Registry Input), `T3.6` (Reconcile Discrepancies) + Resource **`R3.1`** (`Share Registry Records` → `T3.1`, `T3.5`) | PIBA B3; `S01-C02`, `S05-C03`, `S08-C01` |
| **G4** | Ensure Compliant Tallying & Transparent Results | `AND` (`G0`) | `T4.1` (Validate Veto), `T4.2` (Apply Veto & Rules in Tally), `T4.3` (Log Immutable Audit Trail), `T4.4` (Provide Evidence), `T4.5` (Confirm Counted Votes), `T4.6` (Provide Certified Outcomes), `T4.7` (Voting History), `T4.8` (Coordinate Formal Establishment), `T4.9` (Publish Outcomes), `T4.10` (Scrutineer Independent Verification), `T4.11` (Manage Verification Findings) | PIBA B4; `S01-C05`, `S02-C03`, `S05-C06`, `S06-C02/C03`, `S07-C01` |
| **G5** | Ensure Secure Access & Personal Data Protection | `AND` (`G0`) | `T5.1` (Authenticate Actors), `T5.2` (Enforce Access Permissions), `T5.3` (Enforce Personal Data Protection Rules) | `S01-C06`, `S08-C01`, `RS-04` |
| **G6** | Manage Submitted Proposals for Consideration | `AND` (`G0`) | `T6.1` (Submit Proposals/Docs), `T6.2` (Present Submission Status), `T6.3` (Manage Proposal Versions), `T6.4` (Preserve Published Content), `T6.5` (Assess Proposal Compliance), `T6.6` (Coordinate Review Feedback) | `S04-C01`, `S04-C02`, `S06-C01` |
| **G7** | Enable Controlled & Efficient AGM Administration | `AND` (`G0`) | `T7.1`–`T7.3` (Schedules, Preparation, Admin Overview), `T7.4`–`T7.5` (Configure Conditions, Publish Materials), `T7.6`–`T7.7` (Review Eligibility & Proxies), `T7.8`–`T7.9` (Open/Close Sessions), `T7.10`–`T7.12` (Exception Intake, Escalation, Resolution), `T7.13`–`T7.16` (Record Established Rules, Config Review, Procedural Compliance, Compliance Issue Tracking) | `S05-C01`–`C05`, `S06-C02`, `S06-C03` |

### 5.3 Quality Goals (`QG1`–`QG15`) & Core Contribution Trade-Offs

| ID | Quality Goal | ISO/IEC 25010 Mapping | Positive Contributions (`make` / `help`) | Trade-Off Tensions (`hurt`) |
|---|---|---|---|---|
| **QG1** | Voting Flexibility | Interaction Capability / Performance | `make`: `G1.1`, `T2.1` · `help`: `T2.3`, `T2.4` | `hurt`: `T7.9` (hard session cutoff) |
| **QG2** | Simplicity & Usability | Interaction Capability | `help`: `T1.1a`, `T3.4`, `T2.5`, `T2.6` | `hurt`: `T1.1b` (complex bulk/split controls) |
| **QG3** | Timely Result Finalization | Performance Efficiency | `help`: `T4.2`, `T7.9` | `hurt`: `T2.3` (late revocations), `T4.10`/`T7.12` (thorough checks) |
| **QG4** | Legal & Procedural Compliance | Security / Correctness / Constraints | `help`: `T2.2`, `T3.2`, `T6.5`, `T7.13`–`T7.16` | — |
| **QG5** | Voting Accuracy & Integrity | Functional Suitability (Correctness) | `make`: `T3.3`, `T4.2` · `help`: `T1.4`, `T3.5`, `T4.1`, `T4.4`, `T4.10`, `T6.4` | — |
| **QG6** | Auditability & Transparency | Security (Accountability) | `make`: `T4.3` · `help`: `T1.2`, `T2.6`, `T4.4`–`T4.7` | — |
| **QG7** | Confidentiality & Privacy | Security (Confidentiality) | `make`: `T5.3` · `help`: `T5.2` | `hurt`: `T4.3`, `T4.4`, `T1.6`, `T7.3`, `T7.10` (logging/overviews vs. privacy) |
| **QG8** | Security & Resistance | Security (Authenticity / Resistance) | `make`: `T5.1`, `T5.2` · `help`: `T2.2`, `T3.5` | — |
| **QG9** | Operational Efficiency | Performance / Interaction Capability | `help`: `T1.1b`, `T1.3`, `T1.6`, `T2.5`, `T7.2`, `T7.3` | — |
| **QG10** | Operational Resilience & Recoverability | Reliability | `help`: `T3.1`, `T7.10`–`T7.12` | — |
| **QG11** | Timely Shareholder Information | Performance / Interoperability | `help`: `T3.5`, `T3.6` | — |
| **QG12** | Maintainability & Adaptability | Maintainability | System/lifecycle quality (`S09-C02`, `S10-C02`) → `NFR-33`–`NFR-36`, `NFR-38` | — |
| **QG13** | Economic Sustainability | Project Budget / Resource Constraint | Project lifecycle constraint (`S09-C02`) → `NFR-09`, `NFR-37`, `NFR-40` | — |
| **QG14** | Software Testability | Maintainability (Testability) | System/lifecycle quality (`S10-C02`) → `NFR-24`, `NFR-34`, `NFR-36` | — |
| **QG15** | Runtime Performance Efficiency | Performance Efficiency | Runtime throughput/latency (`S10-C02`) → `NFR-05`–`NFR-10`, `NFR-37`, `NFR-44` | — |

---

## 6. Use Case Model (Volere §§7–8 — Task 6)

### 6.0 System-Wide UML Use Case Overview

![GOSPL System-Wide UML Use Case Overview](./models/use-case-model/use-case-overview.svg)

### 6.1 UC-01: Cast or Revise Vote

![UC-01: Cast or Revise Vote](./models/use-case-model/use-case-1-voting.png)

* **Actors:** Primary: `Shareholder` (individual or institutional) · Secondary: `Representative` (under active `Proxy`)
* **Includes / Extends:** *Includes:* `Authenticate`, `Calculate voting power` · *Extended by:* `Exercise veto` (after choices selected)
* **Preconditions:** Meeting is open and voting `Deadline` has not passed; record-date entitlement snapshot exists; resolutions are on the agenda; no active `Proxy` covers resolutions voted on directly by the shareholder.
* **Postconditions:** *Success:* New `VoteInstruction` version stored in `Ballot` (superseding but retaining prior version); `AuditEntry` appended atomically; confirmation with version reference displayed. *Failure:* `Ballot` unchanged; rejected attempt logged.
* **Main Success Scenario:**
  1. Actor opens ballot; system executes *Authenticate*.
  2. System executes *Calculate voting power* and displays agenda, `VotingEntitlement`, and current ballot status.
  3. Actor selects `For`, `Against`, or `Abstain` on one or more resolutions.
  4. Actor submits ballot.
  5. System validates open `Deadline`, valid entitlement, and absence of proxy conflict.
  6. System creates a new `VoteInstruction` version per changed resolution and updates `Ballot`.
  7. System appends an immutable `AuditEntry`.
  8. System displays submission confirmation with version reference.
* **Alternative & Exception Flows:** `1a` Auth fails → deny access · `2a` Zero/missing entitlement → reject, explain, log · `2b` Calculation unavailable → block and offer retry · `3a (Revision)` Existing ballot loaded, modified, and superseded at Step 6 · `3b (Veto)` Vetoable resolution + `VetoRight` → offer *Exercise veto* checked against veto deadline/scope · `4a` Cancel → no change · `5a` `Deadline` passed → reject, set read-only, log · `5b` Active proxy conflict → block direct vote and link to `UC-02` · `5c` Session expired → re-authenticate while preserving unsaved choices · `7a` Audit write fails → roll back Step 6 (no unaudited vote).

### 6.2 UC-02: Delegate or Revoke Proxy

![UC-02: Delegate or Revoke Proxy](./models/use-case-model/use-case-2-proxy.png)

* **Actors:** Primary: `Shareholder` · Secondary: `Representative`
* **Includes / Extends:** *Includes:* `Authenticate`, `Validate eligibility`, `Accept or decline proxy` · *Extended by:* `Switch active proxy` (after eligibility validated)
* **Preconditions:** Shareholder holds `VotingEntitlement` for the meeting; meeting/share-class rules permit proxies; selected `Representative` is a known verified `Party`.
* **Postconditions:** *Success (Delegate):* Scoped `Proxy` is `Active` for validity period; representative notified; grant & acceptance `AuditEntry`s appended. *Success (Revoke):* `Proxy` set to `Revoked` immediately; representative blocked from future submissions and notified; `AuditEntry` appended. *Failure:* No proxy state change; shareholder retains voting rights.
* **Main Success Scenario (Delegate):**
  1. Shareholder opens proxy management; system executes *Authenticate* and lists current proxies.
  2. Shareholder selects "Delegate voting rights".
  3. System checks that proxies are permitted and proxy `Deadline` is open.
  4. Shareholder selects a `Representative`.
  5. Shareholder defines resolution scope (all, selected, or instruction-bound) and validity period.
  6. System executes *Validate eligibility* (verified representative, compliant scope, no conflicting active proxy).
  7. Shareholder confirms with step-up authentication.
  8. System records `Proxy` as `Pending` and notifies the `Representative`.
  9. `Representative` authenticates and executes *Accept or decline proxy* (accepts → status becomes `Active`).
  10. System appends `AuditEntry` records and confirms activation to the shareholder.
* **Alternative & Revocation Flows:** `1a` Auth fails → deny · `3a` Proxy deadline passed → reject · `3b` Rules disallow proxies → reject · `4a` Representative unknown → reject · `6a` Eligibility fails → reject with reason · `6b (Switch)` Active proxy exists → offer *Switch active proxy*; old proxy revoked atomically when new proxy becomes `Active` (zero gap) · `7a` Step-up auth fails → abort · `9a` Declined/expired → shareholder keeps rights (or old proxy stays `Active` on switch) · `9b` Representative auth fails → remains `Pending` until expiry · `R1 (Revoke)` Shareholder selects `Active` proxy and confirms revocation → immediately `Revoked`, notified, and audited (no acceptance needed) · `R2` Concurrent submit vs. revoke → ordered by server timestamp; post-revocation instruction rejected · `R3` Prior valid votes cast before revocation remain effective until revised · `10a` Audit write fails → roll back proxy change.

### 6.3 UC-03: View and Validate Voting Results

![UC-03: View and Validate Voting Results](./models/use-case-model/use-case-3-results.png)

* **Actors:** Primary: `Shareholder` · Other: `Representative`, `BoardOfDirectors`, `AGMAdministrators`
* **Includes:** `Authenticate`
* **Preconditions:** Actor is a verified `Party` entitled to view the meeting (entitled shareholder, current/past proxy representative, board member, or AGM administrator); meeting exists.
* **Postconditions:** *Success:* Role-permitted results and counting evidence displayed; no domain state modified. *Failure:* No results disclosed; clear reason shown.
* **Main Success Scenario:**
  1. Actor opens results area; system executes *Authenticate*.
  2. System lists meetings the actor is authorized to view.
  3. Actor selects a meeting.
  4. System verifies meeting status is `Results certified` and checks role permissions.
  5. System displays per resolution: title, type, required majority, weighted `For`/`Against`/`Abstain` totals, veto indicator, final outcome (`Passed`, `Rejected`, `Blocked by veto`), certification timestamp, and certifying `VoteScrutineer`s.
  6. For a `Shareholder`, system displays their own ballot version history, weight, and proxy used; for a `Representative`, displays represented shareholders' records within authorized proxy scope/validity.
  7. Actor optionally inspects resolution detail (e.g., veto summary).
* **Alternative & Exception Flows:** `1a` Auth fails → deny · `2a` Entitled to no meetings → empty list with explanation · `4a (Not yet certified)` Meeting open, closed awaiting verification, or under review → display lifecycle status only (zero provisional numbers shown) · `4b` Unauthorized role → deny and log · `5a (Veto)` Resolution `Blocked by veto` → show veto summary while hiding filing shareholder identity from all roles except `AGMAdministrators` · `6a` Revoked proxy → representative sees data strictly from their validity period · `7a` Retrieval error → display error and retry option.

---

## 7. Functional Requirements (Volere §9 — Task 7)

The functional requirements define the expected behaviour, capabilities and business rules of the GOSPL Shareholder Governance Platform. They were systematically derived from the identified stakeholder concerns, requirements sources, goal model, domain model and use cases.

A total of **184 functional requirements** have been identified and consolidated, covering the major functional areas of the platform, including shareholder authentication, voting entitlement, vote casting and revision, proxy delegation, proposal management, AGM administration, veto handling, vote tallying, result publication and auditability.

The requirements are documented using the **Volere requirements shell**, providing a consistent structure for requirement identification, description, rationale, prioritization, fit criteria and traceability. Each requirement is assigned a unique identifier to support verification, change management and synchronization across the requirements engineering artifacts.

The requirements have undergone iterative consolidation and verification to identify redundancies, inconsistencies, dependencies and coverage gaps. Remaining assumptions and unresolved policy decisions are documented separately.

The complete functional requirements catalogue (13-field Volere shells across capability groups `FC-01`–`FC-21`) is maintained in [`requirements/functional.md`](./requirements/functional.md). The corresponding traceability relationships and verification results are documented in [`traceability/traceability-matrix.md`](./traceability/traceability-matrix.md) and [`validation/verification-validation-report.md`](./validation/verification-validation-report.md), respectively.

### 7.1 Consolidated Functional Requirements Register (`FR-001`–`FR-184`)

| ID | Cap. | Requirement Name & Normative Statement | Goals / Tasks | Use Cases | Originator |
|---|---|---|---|---|---|
| **FR-001** | `FC-01` | **Authenticate actors:** The system shall establish an authenticated actor context only after successful identity verification. | `G5, T5.1` | `UC-04` | `S01-C06` |
| **FR-002** | `FC-01` | **Authorize protected operations:** The system shall deny a protected resource operation unless the authenticated actor has applicable operation-specific permission. | `G5, T5.2` | `UC-15` | `S01-C06; S02-C01; S03-C02` |
| **FR-003** | `FC-08` | **Display voting power:** The system shall display confirmed voting power and its share-class calculation basis to an authorized shareholder for a selected accessible AGM independently of whether voting is open. | `G3, T3.3, T3.4` | `UC-14, UC-01` | `S01-C02` |
| **FR-004** | `FC-08` | **Display resolution eligibility:** The system shall display resolution-specific eligibility and applicable restrictions separately from current authority to cast a vote. | `G3, T3.2, T3.4` | `UC-14, UC-01` | `S01-C02` |
| **FR-005** | `FC-13` | **Submit vote:** The system shall accept a new voting instruction for an authorized actor only when all applicable acceptance conditions and mandatory audit obligations succeed. | `G1.1, T1.1a` | `UC-01` | `S01-C01, S01-C04, S03-C02` |
| **FR-006** | `FC-12` | **Enforce effective voting period:** The system shall reject voting submissions and revisions unless the applicable session and established voting conditions permit acceptance at the effective acceptance time. | `G1.1, T1.1a, T1.1b; G7, T7.9` | `UC-01, UC-18, UC-17, UC-37` | `S01-C04, S05-C04` |
| **FR-007** | `FC-13` | **Revise accepted vote:** The system shall supersede the corresponding effective vote version only through a permitted successfully accepted revision. | `G1.1, T1.1a` | `UC-01` | `S01-C04, S02-C03` |
| **FR-008** | `FC-13` | **Preserve vote on rejection:** The system shall preserve previously effective votes when an affected submission or revision fails acceptance. | `G1.1, T1.1a` | `UC-01` | `S01-C04` |
| **FR-009** | `FC-13` | **Confirm recorded vote:** The system shall provide a recording confirmation for each successfully accepted vote version only after mandatory recording and audit succeed. | `G1, T1.2` | `UC-01` | `S01-C05` |
| **FR-010** | `FC-09` | **Appoint representative:** The system shall allow an authorized shareholder or organizational delegation manager to propose a scoped representative grant. | `G2, T2.1` | `UC-02` | `S01-C04; S02-C01` |
| **FR-011** | `FC-09` | **Activate accepted proxy:** The system shall activate a pending proxy only after authorized representative acceptance and successful current delegation validation. | `G2, T2.1, T2.2` | `UC-02, UC-07, UC-06` | `S02-C01; S03-C02` |
| **FR-012** | `FC-09` | **Revoke proxy:** The system shall allow authorized revocation of effective proxy authority under applicable revocation conditions. | `G2, T2.3` | `UC-02` | `S01-C04; S02-C01` |
| **FR-013** | `FC-09` | **Validate effective delegated authority:** The system shall reject delegated voting actions unless effective authority covers the exact principal, resolution and underlying allocation at acceptance. | `G2, T2.2` | `UC-01, UC-06, UC-18` | `S02-C01; S03-C02` |
| **FR-014** | `FC-09` | **Expand delegation:** The system shall keep proposed additional delegated authority pending until renewed representative acceptance and successful revalidation. | `G2, T2.4` | `UC-16, UC-07` | `S02-C01` |
| **FR-015** | `FC-09` | **Restrict delegation:** The system shall apply a permitted pure restriction at its applicable effective time without renewed representative acceptance. | `G2, T2.4` | `UC-16` | `S02-C01` |
| **FR-016** | `FC-10` | **Record assigned instructions:** The system shall allow an authorized institutional instruction manager to record, assign and revise externally determined voting decisions for exact representative and allocation contexts. | `G1.2, T1.3` | `UC-17` | `S02-C02` |
| **FR-017** | `FC-10` | **Enforce binding instructions:** The system shall reject delegated voting submissions and revisions that do not comply with the applicable effective instruction and exact voting context at acceptance. | `G1.2, T1.4` | `UC-19, UC-01, UC-18, UC-17` | `S02-C02; S03-C02; S04-C02` |
| **FR-018** | `FC-10` | **Display instruction execution status:** The system shall display authorized institutional instruction execution status derived from exact assigned versions and accepted voting evidence. | `G1.2, T1.5` | `UC-20` | `S02-C02; S02-C04; S02-C03` |
| **FR-019** | `FC-14` | **Submit bulk votes:** The system shall allow authorized actors to prepare and submit multiple resolution-specific voting operations together under the confirmed hybrid acceptance policy. | `G1.1, T1.1b` | `UC-18` | `S02-C04, S03-C02` |
| **FR-020** | `FC-14` | **Submit split votes:** The system shall allow authorized actors to distribute eligible underlying voting allocations among permitted choices within one resolution only where established rules permit. | `G1.1, T1.1b` | `UC-18` | `S02-C02, S02-C04` |
| **FR-021** | `FC-14` | **Preserve dependent-group atomicity:** The system shall commit logically dependent voting operations only as a complete group with mandatory audit evidence, while permitting independently valid operations to commit separately. | `G1.1, T1.1b` | `UC-18` | `S02-C04` |
| **FR-022** | `FC-16` | **Record governance evidence:** The system shall append governance audit evidence immutable against unauthorized alteration during applicable retention identifying the affected governance principal and context, initiating and executing actors or automated operation, applicable artifact versions, authority evidence, event time and applicable effective ordering, and actual outcome. | `G4, T4.3` | `UC-21` | `S02-C03` |
| **FR-023** | `FC-16` | **Prevent unaudited mutation:** The system shall prevent successful commitment of an affected governance mutation when its mandatory audit evidence cannot be recorded. | `G4, T4.3` | `UC-21` | `S02-C03` |
| **FR-024** | `FC-16` | **View institutional voting history:** The system shall allow an authorized institutional actor to inspect ordered voting activity history including exercised rights, actors, timestamps, authority and outcomes. | `G4, T4.7` | `UC-22` | `S02-C03` |
| **FR-025** | `FC-20` | **View certified outcomes:** The system shall present authorized formally established and released resolution outcomes for the exact published content and outcome version. | `G4, T4.6` | `UC-03` | `S01-C05, S05-C06` |
| **FR-026** | `FC-20` | **View individual counting evidence:** The system shall present authorized individual counting evidence from actual tally processing for the exact released outcome and accepted instruction versions. | `G4, T4.5` | `UC-03` | `S01-C05, S01-C06, S02-C03` |
| **FR-027** | `FC-16` | **View institutional activity overview:** The system shall provide an authorized read-only overview of institutional resolutions, representatives, allocations, assigned instructions and execution status. | `G1, T1.6` | `UC-23` | `S02-C04` |
| **FR-028** | `FC-09` | **Inspect received authorizations:** The system shall allow representatives to inspect received authorizations separately by represented shareholder within permitted disclosure scope. | `G2, T2.5` | `UC-24` | `S03-C01` |
| **FR-029** | `FC-10` | **Inspect applicable instructions:** The system shall display applicable voting instructions separately from received authority within each authorized represented shareholder context. | `G2, T2.5; G1.2, T1.4` | `UC-24` | `S03-C02` |
| **FR-030** | `FC-13` | **Separate represented shareholder contexts:** The system shall keep personal and represented shareholder voting operations separate and bind each representative operation to its explicit principal and allocation. | `G1.1, T1.1a, T1.1b` | `UC-01, UC-18` | `S03-C02` |
| **FR-031** | `FC-01` | **Additional identity verification:** The system shall require successful additional identity verification before permitting an operation for which established authentication rules require it. | `G5, T5.1` | `UC-04` | `S01-C06` |
| **FR-032** | `FC-01` | **Renew expired authentication:** The system shall require renewed successful authentication before granting protected access using an expired authentication context. | `G5, T5.1` | `UC-04` | `S01-C06` |
| **FR-033** | `FC-01` | **Revalidate authorization:** The system shall re-evaluate applicable authorization when relevant authority changes and at acceptance of a protected state-changing operation. | `G5, T5.2` | `UC-15` | `S01-C06; S02-C01; S03-C02` |
| **FR-034** | `FC-01` | **Minimize personal data processing:** The system shall limit personal data collected, processed and disclosed for an operation to the information necessary under its established applicable data-minimization rules. | `G5, T5.3` | `None assigned — T5.3 task-derived` | `S01-C06; S08-C01` |
| **FR-035** | `FC-01` | **Restrict personal data processing purposes:** The system shall restrict personal data processing to purposes permitted by established applicable processing rules. | `G5, T5.3` | `None assigned — T5.3 task-derived` | `S01-C06` |
| **FR-036** | `FC-16` | **Record security-relevant rejected attempts:** The system shall record security-relevant rejected access attempts with their actual rejection outcome while minimizing sensitive information in the recorded evidence. | `G5, T5.2; G4, T4.3` | `UC-15, UC-21` | `S01-C06; S02-C03` |
| **FR-037** | `FC-16` | **Export authorized voting history:** The system shall allow an institutional actor with applicable export-specific permission to export the permitted voting activity history derived from the same underlying evidence as the displayed history. | `G4, T4.7` | `UC-22` | `S02-C03` |
| **FR-038** | `FC-02` | **Create AGM record:** The system shall allow an authorized administrator to establish an AGM record for the applicable company with a unique meeting identity, meeting date, time, timezone and permitted scheduling information, including the externally established record date where available. | `G7, T7.1` | `UC-28; UC-10 (general scope)` | `S05-C01` |
| **FR-039** | `FC-02` | **Maintain AGM record and schedule:** The system shall allow an authorized administrator to update an existing AGM record and its permitted schedule subject to current meeting state and established scheduling constraints. | `G7, T7.1` | `UC-28; UC-10 (general scope)` | `S05-C01` |
| **FR-040** | `FC-02` | **Present AGM preparation information:** The system shall present authorized administrators with AGM-specific preparation information and outstanding applicable preparation prerequisites derived from available authoritative records. | `G7, T7.2` | `UC-29` | `S05-C01` |
| **FR-041** | `FC-02` | **Organize draft AGM agenda:** The system shall allow an authorized administrator to arrange permitted draft agenda ordering of existing eligible items for an AGM while preserving substantive content and exact item versions. | `G7, T7.2` | `UC-29; UC-10 (general scope)` | `S05-C01` |
| **FR-042** | `FC-02` | **Present AGM administration overview:** The system shall provide an authorized administrator with a read-only AGM administration overview derived from authoritative meeting and governance records within the applicable company and meeting scope. | `G7, T7.3` | `UC-30` | `S05-C01` |
| **FR-043** | `FC-03` | **Submit prepared proposal:** The system shall allow an authorized entitled proposer to submit externally prepared proposal content and its supporting document set for an identified AGM under applicable submission rules. | `G6, T6.1` | `UC-25` | `S04-C01; S04-C02` |
| **FR-044** | `FC-03` | **View proposal submission status:** The system shall present authorized proposers with the permitted current submission information for their selected AGM and proposer context. | `G6, T6.2` | `UC-26` | `S04-C01` |
| **FR-045** | `FC-03` | **Amend accepted unpublished proposal:** The system shall allow an authorized entitled proposer to amend an accepted unpublished proposal by accepting a new immutable version under applicable amendment rules. | `G6, T6.3` | `UC-27` | `S04-C02` |
| **FR-046** | `FC-03` | **Preserve accepted proposal versions:** The system shall preserve each accepted proposal version as an immutable snapshot of exact content and fixed supporting document references. | `G6, T6.1, T6.3` | `UC-25, UC-27` | `S04-C02` |
| **FR-047** | `FC-03` | **View authorized proposal version history:** The system shall allow an actor with applicable proposal-history permission to inspect permitted accepted proposal versions and their historical evidence. | `G6, T6.2, T6.3` | `UC-26` | `S04-C02` |
| **FR-048** | `FC-03` | **Preserve exact published resolution content:** The system shall preserve the immutable content identity of each published resolution and prevent silent substitution of its content or supporting document set throughout voting and result processing. | `G6, T6.4` | `UC-01, UC-18, UC-17, UC-19, UC-03, UC-25, UC-27; UC-32 (publication)` | `S04-C02` |
| **FR-049** | `FC-04` | **Retrieve proposal assessment evidence:** The system shall present an authorized reviewer with the exact selected proposal version, its fixed supporting documents and permitted historical assessment evidence. | `G6, T6.5` | `UC-44` | `S06-C01` |
| **FR-050** | `FC-04` | **Record version-specific compliance assessment:** The system shall allow an authorized human reviewer to record a scoped compliance assessment of an exact accepted proposal version and its fixed supporting documents. | `G6, T6.5` | `UC-44` | `S06-C01` |
| **FR-051** | `FC-04` | **Preserve historical compliance assessments:** The system shall preserve each accepted compliance assessment as an immutable identifiable record associated with exactly one proposal version. | `G6, T6.5` | `UC-44` | `S06-C01` |
| **FR-052** | `FC-04` | **Record and communicate proposal review feedback:** The system shall allow an authorized actor to record and communicate scoped review feedback or clarification/amendment requests to permitted recipients. | `G6, T6.6` | `UC-45` | `S06-C01` |
| **FR-053** | `FC-04` | **Record authorized feedback responses and disposition:** The system shall allow actors with applicable response or disposition permission to record responses and justified dispositions against the originating proposal review feedback. | `G6, T6.6` | `UC-45` | `S06-C01` |
| **FR-054** | `FC-04` | **Coordinate proposal amendment and reassessment:** The system shall associate an applicable review feedback request with the resulting authorized proposal amendment and support reassessment of the exact new version where required. | `G6, T6.6` | `UC-45, UC-27, UC-44` | `S06-C01` |
| **FR-055** | `FC-04` | **Enforce applicable proposal review prerequisites:** The system shall prevent publication of proposal-derived voting materials unless applicable mandatory proposal review prerequisites are established and satisfied for the exact selected content version. | `G6, T6.5, T6.6` | `UC-32` | `S06-C01` |
| **FR-056** | `FC-05` | **Record established voting conditions:** The system shall allow an authorized rule recorder to record human-established voting conditions for the applicable company, AGM and optional resolution scope. | `G7, T7.13` | `UC-46` | `S06-C02` |
| **FR-057** | `FC-05` | **Validate condition applicability and consistency:** The system shall prevent establishment of voting conditions whose required source, authority, scope, applicability or consistency cannot be established. | `G7, T7.13` | `UC-46` | `S06-C02` |
| **FR-058** | `FC-05` | **Preserve accepted condition versions:** The system shall preserve each accepted voting condition set as an immutable identifiable version with its source and establishment evidence. | `G7, T7.13` | `UC-46` | `S06-C02` |
| **FR-059** | `FC-05` | **Configure resolution-specific voting conditions:** The system shall allow an authorized administrator to accept a resolution-specific voting configuration consistent with exact applicable established condition versions and content identity. | `G7, T7.4` | `UC-31` | `S05-C02; S06-C02` |
| **FR-060** | `FC-05` | **Preserve accepted configuration versions:** The system shall preserve accepted voting configurations as immutable versions bound to their exact resolution content and established condition versions. | `G7, T7.4` | `UC-31` | `S05-C02; S06-C02` |
| **FR-061** | `FC-05` | **Compare configuration against established conditions:** The system shall present authorized reviewers with exact configuration and condition versions and discrepancies detectable from their structured values and applicability. | `G7, T7.14` | `UC-47` | `S06-C02` |
| **FR-062** | `FC-05` | **Record version-specific configuration review:** The system shall allow an authorized human reviewer to record an immutable scoped assessment of an exact configuration version against its applicable established condition versions. | `G7, T7.14` | `UC-47` | `S06-C02` |
| **FR-063** | `FC-05` | **Enforce mandatory configuration review prerequisites:** The system shall prevent publication unless applicable mandatory configuration review prerequisites are satisfied for the exact selected configuration and condition versions. | `G7, T7.14, T7.5` | `UC-32, UC-47` | `S06-C02; S05-C02` |
| **FR-064** | `FC-05` | **Control operational use of established rule versions:** The system shall enforce applicable established rule-version references at relevant operational acceptance or calculation and prevent silent substitution of rule versions. | `G7, T7.4, T7.13, T7.14` | `UC-31, UC-46, UC-47, UC-32, UC-36; downstream operations` | `S06-C02; S05-C02` |
| **FR-065** | `FC-06` | **Validate publication prerequisites:** The system shall prevent publication of voting materials unless the exact prepared package satisfies established publication authority, timing, audience and completeness requirements. | `G7, T7.5` | `UC-32` | `S05-C02; S06-C01; S06-C02` |
| **FR-066** | `FC-06` | **Preview and confirm publication package:** The system shall present the exact proposed publication package and scope to the authorized publisher for confirmation before acceptance. | `G7, T7.5` | `UC-32` | `S05-C02; S04-C02` |
| **FR-067** | `FC-06` | **Publish complete authorized voting materials:** The system shall make the complete confirmed voting material package available to its authorized audience only upon successful acceptance with mandatory publication and audit evidence. | `G7, T7.5` | `UC-32` | `S05-C02` |
| **FR-068** | `FC-06` | **Preserve immutable publication evidence:** The system shall preserve each accepted publication as an immutable binding of exact resolution content, document set, configuration version, audience scope, publication time and authorization evidence. | `G7, T7.5` | `UC-32` | `S05-C02; S04-C02` |
| **FR-069** | `FC-06` | **Restrict voting material availability to authorized audience:** The system shall restrict availability of published voting materials to the intended audience under established applicable access and disclosure rules. | `G7, T7.5` | `UC-32` | `S05-C02; S01-C06` |
| **FR-070** | `FC-07` | **Receive authorized shareholder information:** The system shall allow an authorized administrator to obtain shareholder information through an established exchange procedure and identify its source and scope. | `G3, T3.5` | `UC-52` | `S08-C01` |
| **FR-071** | `FC-07` | **Validate received shareholder information:** The system shall validate received shareholder information against established source authority, integrity, completeness, applicability and freshness conditions before authoritative use. | `G3, T3.5` | `UC-52` | `S08-C01` |
| **FR-072** | `FC-07` | **Detect duplicate and conflicting exchanges:** The system shall identify duplicate exchanges and conflicting shareholder information and prevent duplicate effective processing or unsupported reconciliation. | `G3, T3.5` | `UC-52` | `S08-C01` |
| **FR-073** | `FC-07` | **Accept and preserve validated exchange evidence:** The system shall allow authorized acceptance of validated shareholder information and preserve its exact accepted evidence version with mandatory audit evidence. | `G3, T3.5` | `UC-52` | `S08-C01` |
| **FR-074** | `FC-07` | **Investigate shareholder information discrepancies:** The system shall allow authorized reconciliation actors to compare original and correction evidence and record findings, affected artifacts and authoritative clarification. | `G3, T3.6` | `UC-53` | `S08-C01` |
| **FR-075** | `FC-07` | **Record authorized reconciliation dispositions:** The system shall allow authorized acceptance of a reconciliation disposition as immutable evidence independent of effective-rights activation. | `G3, T3.6` | `UC-53` | `S08-C01` |
| **FR-076** | `FC-07` | **Control downstream use of shareholder information:** The system shall restrict downstream use of shareholder information and corrections to accepted applicable evidence and separately authorized governance procedures. | `G3, T3.5, T3.6` | `UC-52, UC-53, UC-33, UC-34, UC-35` | `S08-C01` |
| **FR-077** | `FC-08` | **Establish authoritative record-date snapshot:** The system shall allow an authorized administrator to establish a record-date snapshot from accepted applicable authoritative shareholder information. | `G3, G7, T3.1, T7.6` | `UC-33` | `S05-C03; S08-C01` |
| **FR-078** | `FC-08` | **Preserve immutable snapshot evidence:** The system shall preserve each accepted record-date snapshot as an immutable identifiable version referencing its authoritative source and exact holding facts. | `G3, T3.1` | `UC-33` | `S05-C03; S08-C01` |
| **FR-079** | `FC-08` | **Determine shareholder eligibility:** The system shall determine shareholder eligibility using accepted applicable record-date evidence and established eligibility conditions. | `G3, T3.2; G7, T7.6` | `UC-34, UC-14` | `S01-C02; S05-C03` |
| **FR-080** | `FC-08` | **Calculate share-class weighted voting power:** The system shall calculate voting power from accepted applicable record-date holdings and established share-class weighting conditions, retaining the calculation basis. | `G3, T3.3; G7, T7.6` | `UC-05, UC-34, UC-14` | `S01-C02; S05-C03` |
| **FR-081** | `FC-08` | **Establish effective voting entitlement:** The system shall allow an authorized administrator to establish a permitted entitlement baseline from confirmed eligibility and voting-power results. | `G3, T3.2, T3.3; G7, T7.6` | `UC-34` | `S05-C03` |
| **FR-082** | `FC-08` | **Preserve historical entitlement evidence:** The system shall preserve identifiable historical entitlement baselines and their exact snapshot and rule basis when effective entitlements change. | `G3, T3.2, T3.3; G7, T7.6` | `UC-34` | `S05-C03; S08-C01` |
| **FR-083** | `FC-08` | **Review representative authorizations and conflicts:** The system shall allow authorized administrators to review effective and historical representative authorizations and potential authority conflicts without modifying governance state. | `G7, T7.7; G2, T2.2` | `UC-35` | `S05-C03` |
| **FR-084** | `FC-09` | **Inspect existing outgoing delegations:** The system shall present existing delegations to authorized shareholder delegation managers within the relevant principal and AGM scope. | `G2, T2.1, T2.4` | `UC-02, UC-16` | `S01-C04; S02-C01` |
| **FR-085** | `FC-09` | **Validate proposed delegation eligibility:** The system shall validate proposed delegation or modification against established eligibility, allocation, scope, validity and conflict conditions. | `G2, T2.2` | `UC-06, UC-02, UC-16` | `S02-C01; S03-C02` |
| **FR-086** | `FC-09` | **Handle declined and expired delegations:** The system shall record permitted decline and expiry outcomes without granting pending authority or reversing independently effective authority changes. | `G2, T2.1, T2.4` | `UC-02, UC-07, UC-16` | `S02-C01; S03-C01` |
| **FR-087** | `FC-09` | **Atomically replace conflicting delegation:** The system shall replace an actual conflicting effective delegation only through an authorized atomic effective transition. | `G2, T2.1, T2.2, T2.3` | `UC-02, UC-09` | `S01-C04; S02-C01` |
| **FR-088** | `FC-09` | **Preserve immutable delegation versions:** The system shall preserve immutable identifiable delegation authority versions and attributable lifecycle transitions. | `G2, T2.1, T2.3, T2.4` | `UC-02, UC-16` | `S02-C01; S02-C03` |
| **FR-089** | `FC-09` | **Resolve concurrent authority changes and voting:** The system shall establish unambiguous effective ordering between delegation transitions and voting acceptance. | `G2, T2.2, T2.3, T2.4` | `UC-02, UC-16, UC-01, UC-18` | `S01-C04; S02-C01` |
| **FR-090** | `FC-10` | **Validate proposed instruction assignments:** The system shall validate proposed assignments against established authority, entitlement, allocation, content and procedural conditions. | `G1.2, T1.3` | `UC-17` | `S02-C02; S04-C02` |
| **FR-091** | `FC-10` | **Manage bulk instruction assignments:** The system shall support confirmed bulk instruction assignments with hybrid acceptance of independent items and atomic dependent groups. | `G1.2, T1.3` | `UC-17` | `S02-C02; S02-C04` |
| **FR-092** | `FC-10` | **Preserve immutable assigned instruction versions:** The system shall preserve identifiable immutable accepted assigned instruction versions and their exact authority and content basis. | `G1.2, T1.3` | `UC-17` | `S02-C02; S02-C03; S04-C02` |
| **FR-093** | `FC-10` | **Automatically initiate permitted vote revisions:** The system shall automatically initiate the applicable revision of a corresponding previously accepted vote when an institutional assigned instruction is revised, without manual representative resubmission. | `G1.2, T1.3, T1.4` | `UC-17, UC-19` | `S02-C02` |
| **FR-094** | `FC-10` | **Handle failed automatic revisions:** The system shall report automatic revision outcomes, preserving previously accepted votes on confirmed rejection and resolving uncertain acceptance before asserting effective state. | `G1.2, T1.3, T1.5` | `UC-17` | `S02-C02` |
| **FR-095** | `FC-10` | **Preserve automatic revision attribution:** The system shall record attributable evidence of automatic revision operations and their relationship to original and revised assigned and accepted vote versions. | `G1.2, T1.3, T1.5` | `UC-17, UC-20` | `S02-C02; S02-C03` |
| **FR-096** | `FC-11` | **Identify notifiable authority and instruction changes:** The system shall identify each relevant accepted authority or instruction transition and its affected representative recipients. | `G2, T2.6, T2.1, T2.3, T2.4; G1.2, T1.3` | `UC-54, UC-02, UC-16, UC-17` | `S03-C03` |
| **FR-097** | `FC-11` | **Record mandatory notification obligations:** The system shall record a durable recipient-specific notification obligation atomically with each applicable system-controlled accepted transition and mandatory audit evidence. | `G2, T2.6` | `UC-54, UC-02, UC-16, UC-17, UC-21` | `S03-C03` |
| **FR-098** | `FC-11` | **Preserve immutable and unique notification evidence:** The system shall preserve immutable notification event content and traceable communication status, uniquely identified by source event and recipient. | `G2, T2.6` | `UC-54` | `S03-C03` |
| **FR-099** | `FC-11` | **Make recorded notifications available:** The system shall make recorded notification obligations available in the authenticated recipient notification view under applicable disclosure rules. | `G2, T2.6` | `UC-54, UC-55` | `S03-C03` |
| **FR-100** | `FC-11` | **Handle notification failures and reconciliation:** The system shall preserve effective governance state and reconcile missing or failed notification evidence according to applicable policy. | `G2, T2.6` | `UC-54, UC-38, UC-39, UC-40` | `S03-C03` |
| **FR-101** | `FC-11` | **View authorization and instruction notifications:** The system shall allow authenticated representatives to retrieve recipient-specific authorization and instruction notices within permitted disclosure scope. | `G2, T2.6` | `UC-55` | `S03-C03` |
| **FR-102** | `FC-11` | **Distinguish historical notices from current authority:** The system shall identify stale or superseded notices and allow authorized navigation to current authority and instruction details independently of notification history. | `G2, T2.6, T2.5` | `UC-55, UC-24` | `S03-C03` |
| **FR-103** | `FC-12` | **Validate voting session opening readiness:** The system shall validate the exact session opening prerequisites against current established governance evidence. | `G7, T7.8` | `UC-36` | `S05-C04, S06-C02` |
| **FR-104** | `FC-12` | **Open authorized voting session:** The system shall allow an authorized administrator to open a scheduled session only after confirmation and current readiness validation. | `G7, T7.8` | `UC-36` | `S05-C04` |
| **FR-105** | `FC-12` | **Close authorized voting session:** The system shall allow an authorized administrator to close an open or expired session awaiting recorded closure under established closure conditions. | `G7, T7.9` | `UC-37` | `S05-C04` |
| **FR-106** | `FC-12` | **Establish effective session and vote ordering:** The system shall establish unambiguous effective ordering of session transitions, applicable deadlines and voting acceptance. | `G7, T7.8, T7.9` | `UC-36, UC-37, UC-01, UC-18, UC-17` | `S05-C04` |
| **FR-107** | `FC-12` | **Preserve session basis of accepted votes:** The system shall preserve exact accepting session and historical rule basis for each newly accepted vote version. | `G7, T7.8, T7.9` | `UC-01, UC-18, UC-17, UC-36, UC-37` | `S05-C04` |
| **FR-108** | `FC-12` | **Expose session closure discrepancies for reconciliation:** The system shall identify discrepancies between recorded session lifecycle and effective voting availability and make them available for authorized reconciliation. | `G7, T7.9` | `UC-37, UC-30, UC-38, UC-39, UC-40` | `S05-C04, S05-C05` |
| **FR-109** | `FC-12` | **Present voting session monitoring information:** The system shall present authorized read-only session monitoring information derived from authoritative governance records. | `G7, T7.3, T7.8, T7.9` | `UC-30` | `S05-C04` |
| **FR-110** | `FC-13` | **Present current ballot and permitted choices:** The system shall present authorized current ballot choices and applicable permitted voting choices for the selected voting context. | `G1.1, T1.1a` | `UC-01` | `S01-C01, S01-C02, S01-C04` |
| **FR-111** | `FC-13` | **Confirm or cancel prepared voting submission:** The system shall allow an authorized actor to confirm or cancel a prepared voting submission before acceptance. | `G1.1, T1.1a` | `UC-01` | `S01-C04, S03-C02` |
| **FR-112** | `FC-13` | **Prevent conflicting direct and delegated voting:** The system shall reject direct voting for underlying rights subject to conflicting effective delegated authority. | `G1.1, T1.1a` | `UC-01` | `S01-C04, S03-C02` |
| **FR-113** | `FC-13` | **Preserve unsaved voting choices during reauthentication:** The system shall preserve unsaved voting choices during required reauthentication only within the same authorized actor and voting context. | `G1.1, T1.1a` | `UC-01` | `S01-C06, S01-C04` |
| **FR-114** | `FC-13` | **Resolve uncertain voting submission outcomes:** The system shall allow an authorized actor to determine the outcome of an uncertain voting submission without duplicate acceptance of the same operation. | `G1.1, T1.1a` | `UC-01` | `S01-C05, S02-C03` |
| **FR-115** | `FC-14` | **Preview bulk voting dependency groups:** The system shall determine and present intended voting items, dependency groups and hybrid acceptance policy before confirmation. | `G1.1, T1.1b` | `UC-18` | `S02-C04, S03-C02` |
| **FR-116** | `FC-14` | **Prevent duplicate or excessive allocation exercise:** The system shall validate underlying voting rights across all affected items and groups at acceptance, including existing effective votes and applicable allocation restrictions. | `G1.1, T1.1b` | `UC-18` | `S02-C02, S02-C04, S03-C02` |
| **FR-117** | `FC-14` | **Report item and group voting outcomes:** The system shall provide explicit item-specific and group-specific outcomes and reasons for bulk voting execution. | `G1.1, T1.1b; G1, T1.2` | `UC-18` | `S02-C04, S02-C03` |
| **FR-118** | `FC-14` | **Retry intended failed voting groups:** The system shall allow authorized actors to retry only intended failed or uncommitted voting operations or complete dependent groups after fresh validation. | `G1.1, T1.1b` | `UC-18` | `S02-C04, S02-C03` |
| **FR-119** | `FC-15` | **Present applicable veto availability:** The system shall present authorized veto availability for the selected resolution and shareholder context, distinguishing confirmed eligibility, ineligibility and unresolved evidence. | `G4, T4.1` | `UC-01, UC-08` | `S06-C02, S05-C02` |
| **FR-120** | `FC-15` | **Validate veto exercise conditions:** The system shall validate the applicable veto right, resolution, actor authority, scope and independent veto window at effective acceptance. | `G4, T4.1` | `UC-08, UC-01` | `S06-C02, S05-C04` |
| **FR-121** | `FC-15` | **Accept authorized veto exercise:** The system shall record an authorized confirmed veto exercise only when all applicable acceptance conditions and mandatory audit obligations succeed. | `G4, T4.1` | `UC-08` | `S06-C02, S02-C03` |
| **FR-122** | `FC-15` | **Preserve historical veto evidence:** The system shall preserve exact accepted veto evidence and its historical right, authority, content, rule and effective-time basis. | `G4, T4.1, T4.3` | `UC-08, UC-41` | `S02-C03, S07-C01` |
| **FR-123** | `FC-15` | **Establish applicable veto input for tallying:** The system shall establish the applicable accepted veto evidence and established veto-effect rules for the exact resolution tally basis. | `G4, T4.2` | `UC-41` | `S06-C02, S05-C06, S07-C01` |
| **FR-124** | `FC-18` | **Establish exact tally input basis:** The system shall establish the exact authorized resolution tally input basis only after all applicable voting activities have concluded and applicable rules and evidence are established. | `G4, T4.2` | `UC-41` | `S05-C06, S06-C02, S08-C01` |
| **FR-125** | `FC-18` | **Select effective voting instructions and allocations:** The system shall select effective accepted instruction versions for the exact tally basis without duplicate exercise of underlying rights. | `G4, T4.2` | `UC-41` | `S05-C06, S07-C01` |
| **FR-126** | `FC-18` | **Calculate weighted voting results:** The system shall calculate resolution-specific voting totals using established applicable weighting rules and selected effective allocations. | `G4, T4.2` | `UC-41` | `S05-C06, S06-C02, S07-C01` |
| **FR-127** | `FC-18` | **Apply established majority and veto rules:** The system shall determine the proposed resolution result using the established majority and veto-effect rules for the exact tally basis. | `G4, T4.2` | `UC-41` | `S05-C06, S06-C02` |
| **FR-128** | `FC-18` | **Generate actual vote counting records:** The system shall generate actual counting evidence linking each applicable counted or explicitly excluded instruction version to the exact preliminary outcome version. | `G4, T4.2, T4.4` | `UC-41` | `S05-C06, S07-C01, S01-C05` |
| **FR-129** | `FC-18` | **Reconcile and accept complete preliminary tally:** The system shall accept a complete identifiable preliminary outcome version only after reconciliation of totals, counting evidence and material findings and successful mandatory audit recording. | `G4, T4.2` | `UC-41` | `S05-C06, S07-C01, S02-C03` |
| **FR-130** | `FC-18` | **Perform authorized recount:** The system shall allow an authorized recount to create a distinct preliminary outcome version under applicable established conditions while preserving earlier outcome versions. | `G4, T4.2` | `UC-41` | `S05-C06, S07-C01` |
| **FR-131** | `FC-18` | **Assemble version-specific verification evidence:** The system shall assemble specifically authorized verification evidence for the selected exact preliminary outcome version. | `G4, T4.4, T4.8` | `UC-42` | `S05-C06, S07-C01` |
| **FR-132** | `FC-18` | **Coordinate verification requests and findings:** The system shall record version-specific verification requests, make permitted evidence available to authorized recipients and record received finding evidence or references to authoritative findings with their provenance and coordination status. | `G4, T4.8` | `UC-42` | `S05-C06, S07-C01, S02-C03` |
| **FR-133** | `FC-18` | **Record formal result establishment:** The system shall record formal establishment of the exact preliminary outcome version only on validated competent-authority evidence and satisfaction of applicable verification and procedural prerequisites. | `G4, T4.8` | `UC-42` | `S05-C06, S06-C02, S07-C01` |
| **FR-134** | `FC-19` | **Authorize mandate-scoped verification:** The system shall restrict verification operations to actors with a verified applicable mandate and operation-specific permission. | `G4, T4.10, T4.11` | `UC-11, UC-12, UC-51` | `S07-C01, S01-C06` |
| **FR-135** | `FC-19` | **Retrieve exact verification evidence:** The system shall retrieve authorized exact-version voting and counting evidence with provenance and limitations. | `G4, T4.4, T4.10` | `UC-11, UC-12` | `S07-C01, S08-C01` |
| **FR-136** | `FC-19` | **Reconcile voting records and audit evidence:** The system shall support scoped reconciliation of voting records and audit evidence against the exact tally basis. | `G4, T4.4, T4.10` | `UC-12, UC-11` | `S07-C01, S02-C03` |
| **FR-137** | `FC-19` | **Support independent tally examination:** The system shall support independent examination of effective instructions, weights, exclusions, split allocations, totals, majority and veto effects against applicable underlying and available independent evidence. | `G4, T4.10` | `UC-11` | `S07-C01, S06-C02` |
| **FR-138** | `FC-19` | **Export authorized verification evidence:** The system shall allow separately authorized export of scoped verification evidence for independent examination. | `G4, T4.4, T4.10` | `UC-11, UC-12` | `S07-C01, S01-C06` |
| **FR-139** | `FC-19` | **Record independent verification assessment:** The system shall accept an immutable scoped independent verification assessment with mandatory audit evidence. | `G4, T4.10` | `UC-11` | `S07-C01, S02-C03` |
| **FR-140** | `FC-19` | **View authorized outcome and evidence status:** The system shall present only authorized outcome versions and evidence status without invoking independent verification. | `G4, T4.4` | `UC-13` | `S07-C01, S05-C06, S01-C06` |
| **FR-141** | `FC-19` | **Register verification findings:** The system shall accept confirmed authorized registration of scoped verification findings against exact assessments and tally versions. | `G4, T4.11` | `UC-51` | `S07-C01, S02-C03` |
| **FR-142** | `FC-19` | **Verify finding responses and disposition:** The system shall record independent examination and authorized disposition of verification findings using exact-version response evidence. | `G4, T4.11` | `UC-51` | `S07-C01, S05-C06` |
| **FR-143** | `FC-19` | **Preserve version-specific verification applicability:** The system shall preserve historical assessments and findings and prevent their unsupported reuse as verification of another tally version. | `G4, T4.10, T4.11, T4.8` | `UC-11, UC-51, UC-42` | `S07-C01, S05-C06` |
| **FR-144** | `FC-20` | **Validate outcome release prerequisites:** The system shall validate exact-version formal establishment, applicable mandatory verification and procedural prerequisites, separate release authority and permitted audience before accepting outcome publication. | `G4, T4.9` | `UC-43` | `S05-C06, S06-C03, S07-C01` |
| **FR-145** | `FC-20` | **Preview and confirm outcome release:** The system shall present the exact permitted outcome, documentation and audience for authorized confirmation before publication. | `G4, T4.9` | `UC-43` | `S05-C06` |
| **FR-146** | `FC-20` | **Publish authorized voting outcomes:** The system shall accept a complete authorized outcome release and mandatory audit evidence as one effective operation. | `G4, T4.9` | `UC-43` | `S05-C06, S02-C03` |
| **FR-147** | `FC-20` | **Preserve version-specific result publication evidence:** The system shall preserve exact historical release evidence and prevent silent replacement of an effective released outcome. | `G4, T4.9` | `UC-43` | `S05-C06, S02-C03` |
| **FR-148** | `FC-20` | **Enforce result and counting evidence disclosure scope:** The system shall restrict aggregate results, individual counting evidence and historical representative access and nominated-third-party confirmation access to their separately authorized audience, principal and scope. | `G4, T4.5, T4.6, T4.9` | `UC-03, UC-43` | `S01-C06, S01-C05, S02-C03, S05-C06` |
| **FR-149** | `FC-20` | **Present confidential veto summary:** The system shall present the applicable veto indicator and authorized summary for the exact released outcome without disclosing filing identity to ordinary viewers. | `G4, T4.6` | `UC-03` | `S01-C05, S01-C06` |
| **FR-150** | `FC-17` | **Surface material operational findings:** The system shall present permitted material operational findings for authorized exception registration. | `G7, T7.10` | `UC-38` | `S05-C05` |
| **FR-151** | `FC-17` | **Prepare and validate scoped exception registration:** The system shall allow authorized preparation of an exception registration scoped to exactly one AGM and affected historical artifacts. | `G7, T7.10` | `UC-38` | `S05-C05, S01-C06` |
| **FR-152** | `FC-17` | **Accept audited operational exception registration:** The system shall accept confirmed operational exception registration together with mandatory audit evidence. | `G7, T7.10` | `UC-38` | `S05-C05, S02-C03` |
| **FR-153** | `FC-17` | **Retrieve scoped case and historical evidence:** The system shall retrieve authorized operational case evidence and exact affected historical artifact versions. | `G7, T7.11, T7.12` | `UC-39, UC-40` | `S05-C05, S01-C06` |
| **FR-154** | `FC-17` | **Record operational investigation findings:** The system shall record authorized investigation findings with evidence, uncertainty and mandatory audit evidence. | `G7, T7.11` | `UC-39` | `S05-C05, S02-C03` |
| **FR-155** | `FC-17` | **Coordinate authorized exception escalation:** The system shall record confirmed escalation requests to authorized responsible recipients with minimum necessary evidence. | `G7, T7.11` | `UC-39` | `S05-C05, S01-C06` |
| **FR-156** | `FC-17` | **Coordinate separately authorized corrective operations:** The system shall coordinate required corrective actions only through existing independently authorized domain-specific operations. | `G7, T7.12` | `UC-40` | `S05-C05, S05-C06, S08-C01` |
| **FR-157** | `FC-17` | **Verify operational exception disposition:** The system shall support authorized human verification of proposed operational disposition against applicable procedures and exact corrective-action evidence. | `G7, T7.12` | `UC-40` | `S05-C05, S07-C01, S06-C03` |
| **FR-158** | `FC-17` | **Record audited exception lifecycle transitions:** The system shall preserve authorized exception lifecycle transitions and disposition evidence with mandatory audit recording. | `G7, T7.10, T7.11, T7.12` | `UC-38, UC-39, UC-40` | `S05-C05, S02-C03` |
| **FR-159** | `FC-17` | **Preserve independent issue and governance dispositions:** The system shall maintain authorized related issue references without transferring closure or governance authority across records. | `G7, T7.10, T7.11, T7.12` | `UC-38, UC-39, UC-40` | `S05-C05, S05-C06, S06-C03, S07-C01, S08-C01` |
| **FR-160** | `FC-17` | **Present authorized operational exception overview:** The system shall present a read-only derived overview of permitted operational exception status. | `G7, T7.3` | `UC-30` | `S05-C05, S01-C06` |
| **FR-161** | `FC-21` | **Retrieve scoped procedural evidence:** The system shall retrieve permitted actual activity evidence and exact applicable historical procedure versions. | `G7, G4, T4.4, T7.15, T7.16` | `UC-48, UC-49` | `S06-C03` |
| **FR-162** | `FC-21` | **Present procedural compliance overview:** The system shall present a read-only scoped procedural compliance overview with evidence limitations and outstanding actions. | `G7, T7.15, T7.16` | `UC-48` | `S06-C03` |
| **FR-163** | `FC-21` | **Export authorized procedural evidence:** The system shall export procedural evidence reports only under separate scoped export authorization. | `G7, G4, T4.4, T7.15` | `UC-48` | `S06-C03` |
| **FR-164** | `FC-21` | **Prepare scoped human procedural assessment:** The system shall support an authorized human reviewer in preparing a procedural assessment against established historical procedures. | `G7, T7.15` | `UC-49` | `S06-C03` |
| **FR-165** | `FC-21` | **Accept audited procedural assessment:** The system shall accept confirmed procedural assessment and mandatory audit evidence atomically. | `G7, T7.15` | `UC-49` | `S06-C03` |
| **FR-166** | `FC-21` | **Preserve historical procedural assessments:** The system shall preserve version-specific procedural assessments protected against unauthorized alteration during applicable retention and distinguish historical conclusions from current applicability. | `G7, T7.15` | `UC-49` | `S06-C03` |
| **FR-167** | `FC-21` | **Register scoped compliance issues:** The system shall allow authorized registration of suspected or identified procedural deviations independently of operational exceptions or prior assessments. | `G7, T7.16` | `UC-50` | `S06-C03` |
| **FR-168** | `FC-21` | **Coordinate compliance issue actions and escalation:** The system shall record authorized responsible recipients, requested actions, escalation and responses for compliance issues. | `G7, T7.16` | `UC-50` | `S06-C03` |
| **FR-169** | `FC-21` | **Track independently authorized compliance corrections:** The system shall track corrective actions through existing independently authorized governance operations. | `G7, T7.16` | `UC-50` | `S06-C03` |
| **FR-170** | `FC-21` | **Verify compliance issue disposition:** The system shall support authorized reviewer verification of compliance issue disposition against exact resolution evidence. | `G7, T7.16` | `UC-50` | `S06-C03` |
| **FR-171** | `FC-21` | **Accept audited compliance issue transitions:** The system shall accept confirmed authorized compliance issue transitions and mandatory audit evidence while preserving historical dispositions. | `G7, T7.16` | `UC-50` | `S06-C03` |
| **FR-172** | `FC-21` | **Enforce applicable procedural prerequisites:** The system shall enforce established mandatory procedural prerequisites for affected formal establishment and release using exact applicable evidence. | `G7, G4, T7.16, T4.8, T4.9` | `UC-50, UC-42, UC-43` | `S06-C03` |
| **FR-173** | `FC-19` | **Communicate registered verification findings:** The system shall communicate registered verification findings to authorized recipients according to the applicable procedure and preserve the actual communication outcome. | `G4, T4.11` | `UC-51` | `S07-C01, S02-C03` |
| **FR-174** | `FC-01` | **Enforce established personal data retention rules:** The system shall determine and enforce the retention disposition of personal data according to established applicable retention policies and authorized exceptions. | `G5, T5.3` | `UC-56` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-175** | `FC-01` | **Execute authorized personal data disposal:** The system shall execute the applicable authorized deletion or anonymization of personal data only when its retention disposition permits that action. | `G5, T5.3` | `UC-57` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-176** | `FC-01` | **Provide personal data processing information:** The system shall make established applicable personal data processing information available to affected individuals. | `G5, T5.3` | `UC-58` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-177** | `FC-01` | **Support authorized personal data access requests:** The system shall provide the applicable personal data within the authorized scope of an approved data subject access request. | `G5, T5.3` | `UC-59` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-178** | `FC-01` | **Support authorized personal data correction requests:** The system shall apply approved personal data corrections through the applicable authorized correction procedure. | `G5, T5.3` | `UC-59` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-179** | `FC-01` | **Enforce authorized processing restrictions:** The system shall enforce established applicable processing restrictions on personal data subject to an approved restriction decision. | `G5, T5.3` | `UC-59` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-180** | `FC-01` | **Support authorized personal data erasure requests:** The system shall evaluate approved erasure instructions against applicable retention dispositions and route eligible data to authorized disposal. | `G5, T5.3` | `UC-59` | `RS-04.3; S01-C06 (supporting privacy concern)` |
| **FR-181** | `FC-11` | **Notify the company of proxy appointments and revocations:** The system shall notify the applicable company of proxy appointments and revocations through the established authorized notification procedure, preserving the actual event status and traceable notification outcome. | `G2, T2.7` | `UC-60` | `RS-02.3; related S02-C01 and S03-C03 context, not independent evidence of a company notification obligation.` |
| **FR-182** | `FC-07` | **Request shareholder identification and holding confirmation:** The system shall support authorized requests for shareholder identification or confirmation of eligible holdings through an established exchange procedure and correlate corresponding responses with the originating requests. | `G3, T3.5` | `UC-52` | `RS-03.1; S08-C01 supporting concern` |
| **FR-183** | `FC-07` | **Validate participation notices against confirmed holdings:** The system shall validate applicable participation notices against the corresponding confirmed shareholding position before accepting them as authoritative participation evidence. | `G3, T3.5, T3.6` | `UC-52, UC-53` | `RS-03.1; S08-C01 supporting concern` |
| **FR-184** | `FC-20` | **Manage counting confirmation requests:** The system shall support authorized requests for voting recording and counting confirmation, preserve their applicable scope and track their fulfilment against the established response deadline. | `G4, T4.5` | `UC-61` | `RS-03.3, RS-02.2; S01-C05 supporting concern` |

---

## 8. Non-Functional Requirements (Volere §§4, 6, 10–17 — Task 8)

### 8.1 ISO/IEC 25010 Quality Characteristic Selection & Trade-Off Priority Rule
Characteristics are ranked by project criticality. **Priority Rule:** Where qualities conflict, higher-ranked characteristics prevail; `Must` requirements for **Security, Functional Correctness, and Reliability** are never weakened for delivery speed, convenience, or optional features.

| Rank | ISO/IEC 25010 Characteristic | Relevance | Project Justification | Linked NFRs |
|---|---|---|---|---|
| **1** | **Security** (Confidentiality, Integrity, Non-repudiation, Accountability, Authenticity, Resistance) | **Critical** | Platform trust and legal validity depend on ballot secrecy, strict RBAC, authority re-evaluation, and tamper-evident audit trails (`QG6`–`QG8`). | `NFR-15`–`NFR-24`, `NFR-42`, `NFR-43` |
| **2** | **Functional Suitability** (Functional Correctness) | **Critical** | Misallocating voting weights, tallies, deadlines, or proposal versions misrepresents shareholder rights and can invalidate resolutions (`QG5`). | `NFR-01`–`NFR-04`, `NFR-41` |
| **3** | **Reliability** (Availability, Fault Tolerance, Recoverability) | **Critical** | Hard AGM deadlines mean outages disenfranchise voters; crashes must preserve RPO = 0 and atomic vote+audit state (`QG10`). | `NFR-11`–`NFR-14`, `NFR-45`, `NFR-46` |
| **4** | **Interaction Capability** *(Usability)* | **High** | Lay individual shareholders need zero-training voting and WCAG AA accessibility without clutter from institutional tools (`QG2`). | `NFR-27`–`NFR-32` |
| **5** | **Performance Efficiency** (Time Behaviour, Capacity) | **High** | Submissions spike right before `Deadline`s; revocations must take effect in ≤ 1 s and tallies finalize promptly (`QG1`, `QG3`, `QG9`, `QG15`). | `NFR-05`–`NFR-10`, `NFR-44` |
| **6** | **Maintainability** (Modularity, Modifiability, Testability, Analysability) | **High** | Governance rules vary across issuers and statutes (must be configurable without code edits) and require automated testability (`QG12`, `QG14`). | `NFR-33`–`NFR-36` |
| **7** | **Compatibility** (Interoperability) | **Medium** | Requires validated structured imports from external share registries (`R3.1`) and mainstream desktop/mobile browser support (`QG11`). | `NFR-25`, `NFR-26` |
| **8** | **Flexibility** *(Portability: Scalability, Installability)* | **Medium** | Must scale horizontally for larger shareholder bases and deploy/roll back repeatably (`QG12`, `QG13`, `QG15`). | `NFR-37`, `NFR-38` |
| **—** | **Safety** | **Not relevant** | No physical hazard to life, health, or property; failure harms are governance correctness and reliability concerns. | — |

### 8.2 Mandated Constraints, Operating Contexts & Workload Assumptions (Volere §§4, 6)

* **Mandated Constraints:** `C-01` Zero personal/voting data sent to OpenRouter or external AI (`NFR-24`) · `C-02` External AI budget ≤ USD 20 (`NFR-40`) · `C-03` Technology/architecture deferred to Sprint 2 · `C-04` Prototype verification scaled appropriately for Sprint 3 (`A8`).
* **Operating Contexts:** `OC-A` Normal advance/live voting · `OC-B` Deadline peak (last 10 min before `Deadline`) · `OC-C` Live AGM session · `OC-D` Closing, scrutineer verification & results · `OC-E` Pre-AGM preparation, proposal/rule setup & snapshot import · `OC-F` Component/network/registry failure conditions · `OC-G` Development, CI testing & deployment.
* **Design Workload Assumptions (Team Estimates — `A1`):**
  * `WA-01`: 50,000 eligible shareholders (≥ 100,000 holdings) · `WA-02`: ≤ 30 resolutions/AGM · `WA-03`: ≤ 5 `ShareClass`es (integer weights) · `WA-04`: ≤ 40% participation (~20,000 ballots)
  * `WA-05` *(Peak)*: **50 submissions/s & 5,000 concurrent sessions** · `WA-06`: ≤ 14-day advance window, ≤ 6 h live AGM · `WA-07`: Bulk batch ≤ 200 ballots × 30 resolutions (6,000 instructions) · `WA-08`: ≤ 10% proxy usage, ≤ 5 proxy changes/s
  * `WA-09`: 10-year audit retention (provisional) · `WA-10`: Slow-4G client profile (1.6 Mbit/s, 150 ms RTT), desktop & mobile · `WA-11`: EU/EEA hosting · `WA-12`: ≤ 20 admins, ≤ 30 proposals × 5 versions, ≤ 50 principals/proxy, ≤ 200 exceptions/AGM.

### 8.3 Non-Functional Requirements Register (`NFR-01`–`NFR-46`)
*(Totals: **46 NFRs** — 26 `Must`, 18 `Should`, 2 `Could`. Full 16-field Volere snow cards are maintained in `requirements/non-functional.md`.)*

| ID | Volere / ISO Category | Requirement (`The system shall...`) | Measurable Fit Criterion | Context | Verification | QG / Source | Prio |
|---|---|---|---|---|---|---|---|
| **NFR-01** | 12c Accuracy (Correctness) | Compute `VotingEntitlement` as $\sum(\text{shares} \times \text{votes/share})$ from record-date snapshot using integer arithmetic only. | 0 deviations vs. independent reference oracle across ≥ 1,000 test shareholders (0 to ≥ $10^7$ shares, all `WA-03` classes). | `OC-A`–`OC-D` | Automated unit & property tests vs. independent oracle | `QG5`, `QG11`; `G3`/`T3.3`, `S01-C02` | Must |
| **NFR-02** | 12c Accuracy (Correctness) | Compute `ResolutionOutcome`s deterministically and reproducibly from stored `VoteInstruction` versions and `AuditTrail`. | 0 vote differences in independent recount over ≥ 50,000 ballots × 30 resolutions (incl. revisions, proxies, vetoes); repeated runs identical. | `OC-D` | Seeded E2E test, recount script & Scrutineer demo | `QG5`; `G4`/`T4.2`, `S07-C01` | Must |
| **NFR-03** | 12c Accuracy (Correctness) | Decide all `Deadline` cutoffs and concurrent races using one authoritative UTC-synced server clock and server sequence order. | 0 late accepts / 0 early rejects across ≥ 1,000 boundary requests (±5 s); UTC offset ≤ 100 ms; 0 post-revocation instructions committed in ≥ 1,000 races. | `OC-B`, `OC-C` | Boundary & concurrency tests; clock config inspection | `QG3`–`QG5`; `UC-01/02`, `S05-C04` | Must |
| **NFR-04** | 15b Integrity (Correctness) | Record each submitted `VoteInstruction` exactly once despite client retries, double-clicks, or network drops. | 0 duplicate and 0 lost versions across ≥ 10,000 requests with ≥ 20% retries and injected drops; 100% acknowledged votes retrievable. | `OC-B`, `OC-F` | Fault-injection integration test & idempotency review | `QG5`; `T1.2`, `S01-C05` | Must |
| **NFR-05** | 12a Latency (Performance) | Confirm submitted `Ballot` changes promptly (`UC-01` steps 4–8). | At `WA-05` peak: p95 ≤ 2 s, p99 ≤ 5 s; error rate ≤ 0.1% over 30 min (up to 30 resolutions). | `OC-B` | Load test (k6/Locust; prototype at 10% scale + model) | `QG1`, `QG15`; `T1.1a`, `S01-C01` | Must |
| **NFR-06** | 12a Latency (Performance) | Display agenda, `VotingEntitlement`, and `Ballot` status promptly after login (`UC-01` steps 1–2). | At `WA-05` peak: server p95 ≤ 3 s, p99 ≤ 6 s; Lighthouse LCP ≤ 2.5 s on slow-4G (`WA-10`). | `OC-A`, `OC-B` | Load test & Lighthouse audit | `QG1`, `QG2`, `QG15`; `S01-C01` | Should |
| **NFR-07** | 12a Latency (Performance) | Apply `Proxy` revocation immediately, switch active proxies with zero gap, and notify affected parties promptly. | 100% of proxy submissions rejected ≤ 1 s after revocation confirm; 0 gap/overlap in ≥ 1,000 switches; notice sent ≤ 60 s (p95) / ≤ 5 min (p99). | `OC-A`–`OC-C` (`WA-08`) | Automated timing/concurrency tests & audit trace check | `QG1`, `QG3`, `QG15`; `G2`, `S03-C03` | Must |
| **NFR-08** | 12a Latency (Performance) | Produce preliminary tallies and publish certified results promptly after voting closes. | Preliminary tally at `WA-01` scale ≤ 10 min after close; certified results visible ≤ 1 min after certification; view p95 ≤ 3 s. | `OC-D` | Timed tally benchmark on `NFR-02` dataset | `QG3`, `QG15`; `S05-C04/C06` | Should |
| **NFR-09** | 12f Capacity (Performance) | Sustain design-peak workload without correctness loss and degrade explicitly under overload. | Sustains `WA-05` for ≥ 30 min (CPU/RAM ≤ 70%); at 150% peak: 0 data loss, `NFR-01`–`04` hold, excess traffic gets explicit HTTP 429/503. | `OC-B` | Load & stress testing + capacity analysis | `QG1`, `QG10`, `QG13`, `QG15` | Must |
| **NFR-10** | 12a Throughput (Performance) | Process institutional bulk/split submissions efficiently without one failed ballot blocking independent ballots. | 6,000 instructions (`WA-07`) complete in ≤ 30 s (p95) with per-ballot report & audit; injected single-ballot failure leaves others committed. | `OC-A`, `OC-B` | Batch performance & fault-injection test | `QG1`, `QG9`, `QG15`; `T1.1b` | Should |
| **NFR-11** | 12d Availability (Reliability) | Remain available for viewing and submitting `Ballot`s throughout the active voting window. | Availability ≥ 99.9% per 14-day window (60 s probe); max single outage ≤ 2 min in final 2 h before `Deadline` / live AGM; 0 planned maintenance. | `OC-A`–`OC-C` (`WA-06`) | 72 h soak probe, SPOF architecture analysis, release rules | `QG1`, `QG5`, `QG10`; `S10-C02` | Must |
| **NFR-12** | 12e Fault Tolerance (Reliability) | Recover from service or datastore loss without losing any acknowledged vote or audit entry. | RPO = 0 for acknowledged `VoteInstruction`s & `AuditEntry`s; RTO ≤ 30 min; `AuditTrail` hash chain verifies post-recovery. | `OC-F` | Primary DB kill/restore drill under load | `QG5`, `QG10`; `S10-C02`, `S07-C01` | Must |
| **NFR-13** | 15b Integrity (Reliability) | Persist `Ballot` or `Proxy` mutations atomically with their `AuditEntry`, rolling back and reporting on failure. | Across ≥ 1,000 injected audit-write failures: 0 unaudited state changes, 0 orphan audit entries; user sees retryable error ≤ 5 s. | `OC-F` | Fault-injection atomicity test | `QG5`, `QG6`, `QG10`; `FR-023` | Must |
| **NFR-14** | 12e Fault Tolerance (Reliability) | Continue voting, proxy, and result operations during external share-registry outages using the stored record-date snapshot. | With external registry offline ≥ 24 h: 100% of operations for snapshot shareholders succeed while meeting `NFR-05`. | `OC-F` | Simulated registry outage test | `QG1`, `QG10`, `QG11`; `T3.1` | Should |
| **NFR-15** | 15a Access (Security) | Authenticate all users and enforce step-up authentication for critical governance actions. | 100% non-public routes reject unauthenticated calls; step-up required for 100% proxy grants/revocations/vetoes; idle timeout ≤ 15 min (max ≤ 8 h); lockout ≥ 15 min after 5 failures/10 min. | All contexts | Automated route security scan & auth test suite | `QG7`, `QG8`; `T5.1`, `S01-C06` | Must |
| **NFR-16** | 15a Access (Security) | Enforce least-privilege Role-Based Access Control (RBAC) across all roles and operations. | Role × operation matrix (≥ 40 ops) passes 100% positive/negative tests; 0 horizontal ballot leaks and 0 High/Critical vertical escalation findings. | All contexts | Automated RBAC matrix test & peer penetration test | `QG7`, `QG8`; `T5.2`, `FR-002` | Must |
| **NFR-17** | 15c Privacy (Security) | Encrypt all sensitive data in transit and at rest within EU/EEA hosting boundaries. | 100% external links TLS ≥ 1.2 (scanner grade A+, HSTS); AES-256 (or equivalent) at rest for PII/ballots/audit; 0 repo secrets; EU/EEA hosted (`WA-11`). | All contexts | TLS scan, git secret scan, storage config inspection | `QG7`, `QG8`, `QG11`; `RS-04.2` | Must |
| **NFR-18** | 15c Privacy (Security) | Keep individual vote choices and uncertified tallies confidential from unauthorized roles. | 0 disclosures of individual choices to Admin/Board/Legal/Dev without logged justification; 0 provisional tallies before certification (`UC-03 4a`); veto filer hidden except from Admins (`5a`). | `OC-A`–`OC-D` | Role access fuzzing, data-flow review, access log check | `QG5`, `QG7`; `UC-03`, `S01-C06` | Must |
| **NFR-19** | 15d Audit (Security) | Maintain an append-only, cryptographically hash-chained, tamper-evident `AuditTrail`. | Integrity verifier detects 100% of ≥ 100 injected DB tamperings (edit/delete/insert/reorder); verifies 1M entries ≤ 15 min; head hash exported externally at close & certification. | `OC-A`–`OC-D` | Tamper-injection suite & timed chain verification | `QG5`, `QG6`, `QG10`; `T4.3` | Must |
| **NFR-20** | 15d Audit (Security) | Record complete actor, principal, authority, version, timestamp, outcome, and hash context in every `AuditEntry`. | 100% of ≥ 1,000 sampled entries contain all mandatory fields (incl. rejected attempts); authorized per-shareholder query returns ≤ 10 s (p95). | `OC-A`–`OC-D` | Schema conformance test & timed query benchmark | `QG6`, `QG8`, `QG10`; `FR-022` | Must |
| **NFR-21** | 15d Audit (Security) | Export complete, hash-manifested verification evidence packages to authorized scrutineer and compliance roles. | JSON/CSV export (`AuditTrail`, instruction versions, snapshot hash, voting rules, tally) completes ≤ 10 min at `WA-01` scale; audited; suffices for `NFR-02` recount. | `OC-D` | Timed export & independent recount test | `QG6`; `T4.4`, `S07-C01`, `S06-C03` | Should |
| **NFR-22** | 15e Immunity (Security) | Resist common web/application attacks and ship with zero known High/Critical vulnerabilities. | 0 open CVSS ≥ 7.0 findings in SAST/SCA/DAST; ≥ 95% applicable OWASP ASVS L2 controls pass; rate limiting active on auth & voting endpoints. | `OC-G`, `OC-A`–`C` | CI SAST/SCA/DAST scans, ASVS checklist, pen-test | `QG8`; `S10-C02`, `S01-C06` | Must |
| **NFR-23** | 17a Legal (Security) | Comply with GDPR data minimization, retention, erasure, and subject-access rules without breaking `AuditTrail` hashes. | 100% stored PII attributes mapped to purpose; expired PII purged/anonymized ≤ 24 h; DSAR export ≤ 10 min; erasing identity record leaves pseudonymous `AuditTrail` hash chain valid. | `OC-A`–`OC-D` (`WA-09/11`) | PII inventory review, erasure + hash-chain validity test | `QG4`, `QG7`, `QG8`; `T5.3`, `RS-04` | Must |
| **NFR-24** | 15c Privacy (Security) | Transmit zero personal or voting data to external AI services (incl. OpenRouter) and use only synthetic data in dev/test. | 0 bytes of personal/voting data in ≥ 100 inspected outbound AI requests; 0 real PII in repository or test environments (`C-01`). | `OC-A`–`OC-G` | Egress proxy inspection, repo data scan, code review | `QG7`, `QG8`, `QG14`; Task 1 | Must |
| **NFR-25** | 13b Interfacing (Compatibility) | Import record-date shareholding records from a versioned, schema-validated format atomically. | 100% schema/checksum-invalid files or records rejected with error report (0 partial imports); `WA-01` import (100k holdings) ≤ 5 min and audited. | `OC-E` | Valid/malformed/tampered import tests & benchmark | `QG5`, `QG11`; `T3.1`, `T3.5`, `S08` | Should |
| **NFR-26** | 13b Interfacing (Compatibility) | Operate across current desktop and mobile browsers down to 360 px viewport width. | `UC-01`–`UC-03` E2E suite passes 100% (0 blockers) on latest 2 major versions of Chrome, Firefox, Safari, Edge + iOS Safari & Android Chrome. | `OC-A`–`OC-D` (`WA-10`) | Cross-browser automated E2E + responsive check | `QG2`, `QG12`; `S01-C01` | Must |
| **NFR-27** | 11c Learning (Usability) | Enable first-time individual shareholders to cast and confirm votes without training or external assistance. | In moderated usability test (≥ 10 lay participants): ≥ 90% cast & confirm unaided ≤ 5 min; mean SUS score ≥ 75. | `OC-A` (`WA-10`) | Moderated usability test with task script | `QG2`; `S01-C01`, `S09-C01` | Must |
| **NFR-28** | 11a Ease of Use (Usability) | Minimize interaction steps and isolate individual shareholder screens from institutional bulk/split controls. | Single vote revision ≤ 3 interactions; voting $N$ resolutions ≤ $N+3$ interactions; switching principal ≤ 2 interactions; 0 bulk/split UI elements on individual ballot. | `OC-A`, `OC-B` | Interaction-count task analysis & UI inspection | `QG1`, `QG2`, `QG9`; `S01` vs. `S02` | Should |
| **NFR-29** | 11e Accessibility (Usability) | Conform to WCAG 2.2 Level AA across all shareholder- and representative-facing views. | 0 critical/serious axe-core violations; 100% pass on manual keyboard-only and screen-reader walkthroughs of `UC-01`–`UC-03`; text contrast ≥ 4.5:1. | `OC-A`–`OC-D` | Automated axe-core scan + manual a11y walkthrough | `QG2`; `S01-C01`, `STD-02` | Should |
| **NFR-30** | 11a Error Protection (Usability) | Require explicit review/confirmation before critical actions and preserve unsaved ballot selections across session expiry. | 100% submissions/proxies/vetoes show review summary + confirm prompt; unsaved ballot choices restored after session expiry (≤ 30 min) across ≥ 50 test cases. | `OC-A`–`OC-C` | UI automation & session-expiry recovery tests | `QG2`, `QG5`; `UC-01 5c`, `S01-C05` | Must |
| **NFR-31** | 11d Understandability (Usability) | Explain every rejected action in plain language stating cause, consequence, and next step. | 100% of `UC-01`–`UC-03` rejection cases (≥ 20 flows) have structured plain-language messages; ≥ 90% usability participants state cause & next action accurately. | `OC-A`–`OC-C` | Message catalog inspection & usability comprehension | `QG2`; `S01-C01` | Should |
| **NFR-32** | 11b Internationalization (Usability) | Support English and any additional configured language required for the issuing company's shareholders. | 100% UI strings externalized (0 hard-coded strings); 100% coverage per enabled language; switch ≤ 2 interactions; identical deadline semantics across languages. | `OC-A`–`OC-D` | Static i18n check & multi-language string review | `QG2`; `S01-C01` (`A6`) | Should |
| **NFR-33** | 14a Modifiability (Maintainability) | Express company voting conditions (share-class weights, veto scope, majorities, deadlines, proxy rules) purely as configuration. | Adding a new `ShareClass` weight and majority rule requires 0 source-code changes and ≤ 4 person-hours incl. green `NFR-01`/`02` regression run. | `OC-E`, `OC-G` | Timed configuration-change demonstration + regression | `QG4`, `QG12`; `T7.4`, `S10-C02` | Must |
| **NFR-34** | 14a Testability (Maintainability) | Provide automated test suites covering core engines and 100% of modeled use-case flows in CI. | Overall line coverage ≥ 80%; branch coverage ≥ 90% in weighting/tally/deadline/proxy/audit modules; ≥ 1 test per `UC-01`–`03` alt flow; CI runtime ≤ 15 min. | `OC-G` | CI coverage report & flow-to-test traceability check | `QG12`, `QG14`; `S10-C02` | Should |
| **NFR-35** | 14b Supportability (Maintainability) | Support correlation-ID tracing, alerting, and fault diagnosis without leaking PII or ballot choices into logs. | 100% requests/audit entries carry correlation ID; 0 PII or vote choices in structured logs; median root-cause localization ≤ 30 min across ≥ 5 seeded defects; alert ≤ 2 min on >1% error or `NFR-13` fault. | `OC-A`–`D`, `OC-G` | Log content scan, alert test, defect-seeding exercise | `QG7`, `QG10`, `QG12`; `S10-C02` | Should |
| **NFR-36** | 14a Modularity (Maintainability) | Encapsulate platform modules behind machine-readable interface contracts (OpenAPI/AsyncAPI) verified in CI. | 100% internal/external interfaces contract-tested; architecture maps all 4 PIBA pillars; 3 sample rule/tally/notice changes each touch ≤ 1 module + config. | `OC-G` | Architecture & contract review + change-impact check | `QG12`, `QG14`; `S10-C02`, `S09-C02` | Should |
| **NFR-37** | 12g Scalability (Flexibility) | Scale horizontally to 2× design load by adding compute instances without code or schema changes. | At 100,000 shareholders & 100 submissions/s: `NFR-05/06/09` met via instance scaling alone (≥ 1.7× throughput on 2× instances). | `OC-B` | Scaled load test or architectural scaling analysis | `QG13`, `QG15`; `S09-C02`, `S10-C02` | Should |
| **NFR-38** | 13c Installability (Flexibility) | Support repeatable single-command environment deployment and fast rollback. | Clean deploy from version control + README ≤ 60 min by 1 developer (0 manual DB edits); rollback ≤ 15 min; 0 non-emergency deploys in voting window. | `OC-G` | Clean-environment deployment & rollback demonstration | `QG4`, `QG12`; `S10-C02` | Should |
| **NFR-39** | 12c Accuracy (Conditional AI) | *(If AI assistant implemented)* Ground all answers strictly in published resolution documents with citations and zero voting/legal advice. | Over ≥ 50 test prompts (incl. ≥ 10 advice/legal traps): 100% cite ≥ 1 passage or state insufficient info; 0 recommendations/legal rulings; 0 fabricated citations; ≥ 90% factual accuracy; p95 ≤ 10 s. | `OC-A` | Scripted evaluation set scored by 2 reviewers | `QG2`, `QG4`; (`A10`) | Could |
| **NFR-40** | 4g Budget (Conditional AI) | *(If AI assistant implemented)* Enforce hard USD 20 API cost cap and preserve 100% core voting functionality when AI is disabled. | Hard key spend cap ≤ USD 20 (`C-02`); with AI disabled/exhausted, 100% of `UC-01`–`UC-03` tests pass. | `OC-A`, `OC-F` | Disabled-AI E2E run & API key limit inspection | `QG13`; `S09-C02`, Task 1 | Could |
| **NFR-41** | 15b Integrity (Correctness) | Freeze exact published proposal text and attachments throughout voting and bind every `VoteInstruction` and `ResolutionOutcome` to a `ProposalVersion`. | Publication content hash verified at close & certification (detects 100% of ≥ 100 injected DB edits); 0 in-place edits; 100% sampled votes & outcomes carry `ProposalVersion` ID. | `OC-A`–`OC-E` (`WA-12`) | Tamper-detection test & version-reference audit | `QG5`, `QG6`; `G6`/`T6.4`, `S04-C02` | Should |
| **NFR-42** | 15c Privacy (Security) | Restrict unpublished proposals, drafts, supporting documents, and compliance reviews strictly to authorized roles prior to publication. | 0 disclosures to Shareholder/Representative roles before publication; 100% unpublished accesses logged; AI assistant index (`NFR-39`) contains 0 unpublished docs. | `OC-E`, `OC-A` (`WA-12`) | Role access matrix test, AI index audit, log check | `QG7`, `QG8`; `T6.1/6.2/7.5`, `S04` | Must |
| **NFR-43** | 15a Access (Security) | Re-evaluate operation-specific authority at acceptance time for every state-changing action and propagate authority changes within ≤ 1 s. | 100% of ≥ 1,000 stale-UI submissions after revocation/expiry/restriction are rejected; new authority state active ≤ 1 s (0 cached-grant bypasses); post-revocation view obeys `UC-03 6a`. | `OC-A`–`OC-C` | Concurrency authority-revocation vs. submit tests | `QG4`, `QG5`, `QG8`, `QG10`; `T5.2` | Must |
| **NFR-44** | 11a Efficiency (Performance) | Enable administrative and institutional users to complete recurring setup, overview, and error-recovery workflows rapidly within confidentiality boundaries. | Admin sets up 30-resolution AGM ≤ 30 min (median, ≥ 5 testers); admin/institutional overviews load ≤ 3 s (p95) at `WA-12`; proxy inspects 50 principals ≤ 3 steps & ≤ 3 s; failed batch item retried ≤ 3 steps without re-entry. | `OC-A`, `OC-E` (`WA-12`) | Task-script usability test, load test, step analysis | `QG9`, `QG15`; `S02-C04`, `S05-C01` | Should |
| **NFR-45** | 12e Fault Tolerance (Reliability) | Detect voting-impacting disruptions promptly and surface operational exceptions without exposing individual votes, PII, or raw diagnostics. | Admins alerted ≤ 2 min (p95) across ≥ 20 injected disruptions; 100% exceptions show status/impact/owner/age; 0 votes/PII/raw stack traces in exception views; 0 rule-override powers granted; 100% audited. | `OC-A`–`OC-F` (`WA-12`) | Fault injection, content leak scan, RBAC matrix check | `QG6`, `QG7`, `QG10`; `T7.10`–`7.12` | Should |
| **NFR-46** | 12e Fault Tolerance (Reliability) | Resume after crashes or interruptions with consistent records, applying dependent operation groups atomically (all-or-nothing). | Across ≥ 500 random crash-injection runs during proxy switches, dependent split groups (`FR-021`), and vote+audit writes: 0 partial commits, 0 proxy gaps, 0 post-recovery tally/audit mismatches. | `OC-F` | Crash-injection test suite & post-recovery consistency verifier | `QG5`, `QG10`; `FR-021`, `T7.12` | Must |

---

## 9. Verification & Validation, Traceability, and AI Usage (Volere §18 & Tasks 1, 9, 10)

### 9.1 Verification & Validation Status  (Task 9)
* **Verification Checks Performed:**
  * *Verifiability & Atomicity:* Every FR (`FR-001`–`FR-184`) and NFR (`NFR-01`–`NFR-46`) uses unambiguous `"shall"` phrasing paired with an explicit Volere **Fit Criterion** (plus operating context and verification method for all NFRs).
  * *Regulatory Cross-Checking:* Electronic receipt confirmation (`FR-009`), post-meeting counting evidence (`FR-026`), proxy delegation/revocation (`FR-010`–`FR-015`, `FR-030`), and data minimization/pseudonymous audit erasure (`NFR-23`) were verified directly against EU Directive (EU) 2017/828 (`RS-02`), Implementing Regulation (EU) 2018/1212 (`RS-03`), and GDPR (`RS-04`).
  * *Domain Terminology Consistency:* Core terms (`Ballot`, `VoteInstruction`, `VotingEntitlement`, `Proxy`, `Deadline`, `AuditEntry`, `AuditTrail`, `ResolutionOutcome`) are aligned with the Task 4 glossary across Use Cases, FRs, and NFRs.


*(Full V&V report: [`validation/verification-validation-report.md`](./validation/verification-validation-report.md).)*

### 9.2 End-to-End Traceability Matrix & Iteration Summary (Task 10)

| Goal Branch | Child Sub-Goals / Tasks | Quality Goals Supported | Stakeholders & Sources | Modeled Use Cases | Functional Requirements | Non-Functional Requirements |
|---|---|---|---|---|---|---|
| **G1** Flexible Voting | `G1.1` (`T1.1a`, `T1.1b`), `T1.2`, `G1.2` (`T1.3`–`T1.5`), `T1.6` | `QG1`, `QG2`, `QG5`, `QG6`, `QG9`, `QG15` | `S01-C01/C04/C05`, `S02-C02/C04`, `S03-C02`, `RS-02.2`, `RS-03.3` | `UC-01` *(+ catalog `UC-17`–`20`, `UC-23`)* | `FR-005` - `FR-009`, `FR-016` - `FR-021`, `FR-027`, `FR-029` - `FR-030`, `FR-090` - `FR-096`, `FR-110` - `FR-118` | `NFR-03`–`NFR-06`, `NFR-09`–`NFR-11`, `NFR-26`–`NFR-32`, `NFR-44`, `NFR-46` |
| **G2** Real-Time Proxy Delegation | `T2.1`–`T2.7` | `QG1`, `QG2`, `QG4`, `QG6`, `QG8`, `QG9`, `QG15` | `S01-C04`, `S02-C01`, `S03-C01`–`C03`, `S05-C03`, `RS-02.3` | `UC-02` *(+ catalog `UC-06/07`, `UC-09`, `UC-16`, `UC-24`, `UC-54/55`, `UC-60`)* | `FR-010` - `FR-015`, `FR-028` - `FR-029`, `FR-083` - `FR-089`, `FR-096` - `FR-102`, `FR-181` | `NFR-03`, `NFR-07`, `NFR-13`, `NFR-15`, `NFR-20`, `NFR-28`, `NFR-43`, `NFR-44` |
| **G3** Voting Entitlement & Registry | `T3.1`–`T3.6`, Resource `R3.1` | `QG2`, `QG4`, `QG5`, `QG10`, `QG11` | `S01-C02`, `S05-C03`, `S06-C02`, `S08-C01`, `RS-02.1`, `RS-03.1` | `UC-01` (step 2) *(+ catalog `UC-05`, `UC-14`, `UC-33/34`, `UC-52/53`)* | `FR-003` - `FR-004`, `FR-070` - `FR-082`, `FR-182` - `FR-183` | `NFR-01`, `NFR-06`, `NFR-14`, `NFR-17`, `NFR-25` |
| **G4** Tallying, Veto & Results | `T4.1`–`T4.11` | `QG3`–`QG7`, `QG10` | `S01-C05`, `S02-C03`, `S05-C06`, `S06-C02/C03`, `S07-C01`, `RS-02.2`, `RS-03.3` | `UC-01` (`3b`), `UC-03` *(+ catalog `UC-08`, `UC-11`–`13`, `UC-21/22`, `UC-41`–`43`, `UC-51`, `UC-61`)* | `FR-022` - `FR-026`, `FR-036` - `FR-037`, `FR-119` - `FR-149`, `FR-161`, `FR-163`, `FR-172` - `FR-173`, `FR-184` | `NFR-02`, `NFR-03`, `NFR-08`, `NFR-12`, `NFR-13`, `NFR-18`–`NFR-21` |
| **G5** Security & Data Protection | `T5.1`–`T5.3` | `QG4`, `QG7`, `QG8`, `QG10`, `QG14` | `S01-C06`, `S08-C01`, `S10-C02`, `RS-04.1`–`04.3`, `C-01` | `UC-01`–`UC-03` (*Authenticate*) *(+ `UC-04`, `UC-15`, `UC-56`–`59`)* | `FR-001` - `FR-002`, `FR-031` - `FR-036`, `FR-174` - `FR-180` | `NFR-15`–`NFR-18`, `NFR-22`–`NFR-24`, `NFR-35`, `NFR-42`, `NFR-43` |
| **G6** Proposal Management | `T6.1`–`T6.6` | `QG4`–`QG9` | `S04-C01`, `S04-C02`, `S06-C01` | *Catalog `UC-25`–`27`, `UC-44/45`* | `FR-043` - `FR-055` | `NFR-41`, `NFR-42`, `NFR-44` |
| **G7** AGM Administration | `T7.1`–`T7.16` | `QG3`–`QG10`, `QG12` | `S05-C01`–`C05`, `S06-C02`, `S06-C03` | *Catalog `UC-10`, `UC-28`–`40`, `UC-46`–`50`* | `FR-006`, `FR-038` - `FR-042`, `FR-056` - `FR-069`, `FR-077`, `FR-079` - `FR-083`, `FR-103` - `FR-109`, `FR-150` - `FR-172` | `NFR-03`, `NFR-33`, `NFR-44`–`NFR-46` |
| **System / Lifecycle Qualities** | Cross-cutting (`S09`, `S10`) | `QG2`, `QG4`, `QG12`–`QG15` | `S09-C01/C02`, `S10-C01/C02`, `C-01`–`C-04` | Cross-cutting across `UC-01`–`UC-03` | Cross-cutting | `NFR-33`–`NFR-40` |

* **Summary of Key Iterative Revisions (Round 1 → Round 2):**
  1. *Goal & Quality Goal Expansion:* Expanded initial `G1`–`G4` / `QG1`–`QG7` baseline to `G1`–`G7` / `QG1`–`QG15` (`56` operationalizing tasks and `50` domain concepts across `8` packages) after analyzing corporate governance (`S04`–`S07`), external registry (`S08`), EU regulatory (`RS-02`–`RS-04`), and project sustainability (`S09`, `S10`) concerns.
  2. *Authority & Integrity Hardening:* Added explicit separation between authentication (`FR-001`, `T5.1`) and acceptance-time authority re-evaluation (`FR-002`, `FR-013`, `NFR-43`, `T5.2`), immutable published proposal binding (`FR-048`, `NFR-41`, `T6.4`), and crash-consistent dependent-group atomicity (`FR-021`, `NFR-46`).
  3. *Company-Neutral Generalization:* Generalized voting condition rules (`NFR-33`) and internationalization (`NFR-32`) so GOSPL applies cleanly to any listed issuer's statutory and articles-of-association rules via configuration.

*(Full artifact-level traceability table: [`traceability/traceability-matrix.md`](./traceability/traceability-matrix.md).)*

### 9.3 AI Usage Statement Summary (Task 1)
* **Governance & Privacy Rule Compliance:** In accordance with Sheet 1 Task 1, Sheet 2 Task 1, and `NFR-24` (`C-01`), **zero personal data or real stakeholder conversation data** was transmitted to OpenRouter or any external AI service. All examples and workload parameters use synthetic data.
* **Task-Level AI Usage & Verification Overview (per Schmid et al.):**
  * **AI-Assisted Drafting & Structuring (Tasks 2, 5, 7, 8, 11):** LLMs were used to structure Volere requirement shells, brainstorm candidate ISO/IEC 25010 fit criteria (`non-functional.md`), refine piStar layout/specifications (`goal-model.md`), and consolidate multi-artifact summaries.
  * **Human-Led Verification & Authoritative Grounding (Tasks 3, 4, 6, 9, 10):** Every AI-assisted requirement, threshold, and model element was manually reviewed by the team against primary EU legal texts (`RS-02`–`RS-04`), domain invariants (`domain-model.md`), and stakeholder conflict rules; unverified quantitative estimates are explicitly isolated as assumptions (`A1`–`A19`).

*(Detailed tool/model inventory and verification protocol: [`ai-usage/ai-usage-statement.md`](./ai-usage/ai-usage-statement.md).)*
