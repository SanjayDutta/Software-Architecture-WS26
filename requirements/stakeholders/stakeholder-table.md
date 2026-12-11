# GOSPL Stakeholder Analysis & Prioritization (Volere Section 2)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 2 – Identify and Analyze Stakeholders (`stakeholders/stakeholder-table.md`)  
**Specification Style:** Volere Requirements Specification Template (Section 2: Stakeholders)  
**Companion Visual Artifact:** [`stakeholder-matrix.pdf`](./stakeholder-matrix.pdf) (Editable source: [`stakeholder-matrix.svg`](./stakeholder-matrix.svg))  
**Validation Status:** Working analysis — stakeholder profiles, concerns, conflicts, and prioritization ratings are team-modeled working assumptions pending external stakeholder consultation (see [`../validation/verification-validation-report.md`](../validation/verification-validation-report.md)).

---

## 1. Consolidated Stakeholder Register (`S01` – `S10`)

Stakeholders are classified into four Volere groups: **Primary Stakeholders** (direct voters and delegates), **Corporate Governance Stakeholders** (company bodies and oversight roles), **External Stakeholders** (adjacent data providers), and **Project Stakeholders** (product and engineering roles). Regulatory authorities and course instructors are excluded from active application roles; their rules and constraints are captured as non-stakeholder sources in [`../sources/requirements-sources.md`](../sources/requirements-sources.md).

| ID | Stakeholder | Category | Description & Role in GOSPL | Distinct Concerns Introduced | Inherited Common Concerns | Importance | Influence | Engagement Strategy |
|---|---|---|---|---|---|---|---|---|
| **S01** | **Individual Shareholders** | Primary | Natural persons owning company shares who exercise voting rights before and during an AGM, subject to applicable voting conditions. | `S01-C01`–`S01-C06` (6 core voter concerns) | — *(Originates common voter concerns)* | **High** (`5.0`) | **Low individually** (`2.0`; *~3.8 collectively*) | **Keep Informed & Empower:** Prioritize zero-training usability, clarity, and privacy. |
| **S02** | **Institutional Shareholders** | Primary | Organizations and investment institutions (funds, banks, pension funds) holding multi-account shares and executing externally approved decisions via authorized representatives. | `S02-C01`–`S02-C04` | `S01-C01`–`S01-C06` | **High** (`4.9`) | **High** (`4.1`, *provisional*) | **Manage Closely:** Support scoped delegation, binding instructions, bulk/split voting, and audit history. |
| **S03** | **Proxy Representatives** | Primary | Natural or legal persons appointed by individual or institutional shareholders to exercise voting rights within the scope and validity of a recorded proxy authorization. | `S03-C01`–`S03-C03` | `S01-C01`, `S01-C03`–`S01-C06`, `S02-C03`, `S02-C04` | **High** (`4.2`) | **Medium** (`3.0`) | **Consult & Inform:** Provide clear principal separation, live authority/instruction views, and update notices. |
| **S04** | **Board of Directors** | Corporate Governance | Corporate governing body formulating proposals and supporting documents for shareholder consideration and reviewing certified voting outcomes. | `S04-C01`, `S04-C02` | `S01-C03`, `S01-C05`, `S01-C06`, `S02-C03`, `S02-C04` | **High** (`4.4`) | **High** (`4.5`) | **Manage Closely:** Preserve unpublished confidentiality and immutable published proposal integrity. |
| **S05** | **AGM Administrators** | Corporate Governance | Operational staff/teams preparing AGM agendas, configuring established voting conditions, coordinating eligibility/sessions, handling operational exceptions, and publishing outcomes. | `S05-C01`–`S05-C06` | `S01-C01`–`S01-C06`, `S02-C03`, `S02-C04`, `S04-C01`, `S04-C02` | **High** (`5.0`) | **High** (`4.6`) | **Manage Closely:** Provide efficient lifecycle controls and operational dashboards without ballot-secrecy leaks or rule-override powers. |
| **S06** | **Legal Counsel & Compliance Officers** | Corporate Governance | Legal advisors and compliance specialists assessing proposal compliance, recording/reviewing established voting conditions, and evaluating procedural compliance evidence. | `S06-C01`–`S06-C03` | `S01-C02`–`S01-C06`, `S02-C03`, `S02-C04`, `S04-C02`, `S05-C02`, `S05-C05`, `S05-C06` | **High** (`4.7`) | **High** (`4.8`) | **Manage Closely:** Enforce version-bound human compliance review gates and proportionate compliance evidence access. |
| **S07** | **Voting Scrutineers** | Corporate Governance | Designated independent verifiers supervising vote counting, inspecting scoped voting/authority records, recomputing tallies, and recording verification discrepancies. | `S07-C01` | `S01-C05`, `S01-C06`, `S02-C03`, `S02-C04`, `S05-C06`, `S06-C03` | **High** (`4.7`) | **Medium** (`3.2`) | **Consult & Enable Independence:** Supply deterministic recount evidence packages and block self-certification. |
| **S08** | **Share Registry & Custody Providers** | External | External central securities depositories, share registries, and custodian/nominee banks supplying authoritative shareholding, eligibility, and representation data (`R3.1`). | `S08-C01` | `S01-C06`, `S02-C03`, `S02-C04` | **High** (`3.9`) | **Medium** (`3.2`) | **Consult on Interface Contracts:** Enforce schema-validated, authenticated, privacy-minimized data exchange. |
| **S09** | **Product Owners** | Project | Role defining product vision (*Ease, Accuracy, Validity*), managing scope and MoSCoW priorities, and balancing stakeholder value against budget/time constraints. | `S09-C01`, `S09-C02` | `S01-C01`, `S01-C05`, `S01-C06`, `S02-C04`, `S06-C02`, `S07-C01` | **High** (`4.5`) | **High** (`5.0`) | **Manage Closely:** Align all requirements with verifiable fit criteria and economic sustainability. |
| **S10** | **Developers** | Project | Engineering team designing, implementing, testing, diagnosing, and maintaining GOSPL under technical, reliability, security, and maintainability constraints. | `S10-C01`, `S10-C02` | `S01-C06`, `S02-C03`, `S06-C02`, `S07-C01`, `S08-C01`, `S09-C01`, `S09-C02` | **High** (`4.1`) | **High** (`4.4`) | **Manage Closely:** Enforce clear, testable specs, modular configuration, and privacy-safe diagnostics. |

---

## 2. Stakeholder Matrix Graph — Influence vs. Importance (1–5 Scale)

Each stakeholder is plotted on a two-dimensional coordinate plane from **1 (Very Low)** to **5 (Very High)** with quadrant threshold **3.0**:
* **X-Axis (Influence):** Power to shape, approve, constrain, or block project scope, governance rules, and technical decisions.
* **Y-Axis (Importance):** Criticality of satisfying the stakeholder's needs and expectations for GOSPL's legal validity, user adoption, and operational success.

![GOSPL Stakeholder Matrix Graph — Influence vs. Importance](./stakeholder-matrix.svg)

| Rank | ID | Stakeholder | Category | Influence (1–5) | Importance (1–5) | Priority Index ($\text{Inf} \times \text{Imp}$) | Quadrant & Strategy |
|---|---|---|---|---|---|---|---|
| 1 | **S05** | AGM Administrators | Corporate Governance | **4.6** (High) | **5.0** (Very High) | **23.0** | **Manage Closely** |
| 2 | **S06** | Legal Counsel & Compliance Officers | Corporate Governance | **4.8** (Very High) | **4.7** (Very High) | **22.6** | **Manage Closely** |
| 3 | **S09** | Product Owners | Project | **5.0** (Very High) | **4.5** (High) | **22.5** | **Manage Closely** |
| 4 | **S02** | Institutional Shareholders | Primary | **4.1** (High, provisional) | **4.9** (Very High) | **20.1** | **Manage Closely** |
| 5 | **S04** | Board of Directors | Corporate Governance | **4.5** (High) | **4.4** (High) | **19.8** | **Manage Closely** |
| 6 | **S10** | Developers | Project | **4.4** (High) | **4.1** (High) | **18.0** | **Manage Closely** |
| 7 | **S07** | Voting Scrutineers | Corporate Governance | **3.2** (Medium) | **4.7** (Very High) | **15.0** | **Consult & Enable Independence** |
| 8 | **S03** | Proxy Representatives | Primary | **3.0** (Medium) | **4.2** (High) | **12.6** | **Consult & Inform** |
| 9 | **S08** | Share Registry & Custody Providers | External | **3.2** (Medium) | **3.9** (High) | **12.5** | **Consult on Interface Contracts** |
| 10 | **S01** | Individual Shareholders | Primary | **2.0** *(indiv.; ~3.8 collective)* | **5.0** (Very High) | **10.0** *(19.0 collective)* | **Keep Informed & Empower** |

*(Exported standalone vector PDF: [`stakeholder-matrix.pdf`](./stakeholder-matrix.pdf). Numerical ratings are team estimates documented under Task 9 assumption `A18`.)*

---

## 3. Master Distinct Stakeholder Concerns Catalog (`30` Concerns)

Concerns are defined once under the originating stakeholder (`Sxx-Cyy`) and cross-referenced by other stakeholders to prevent duplicate identifiers.

| Concern ID | Originating Stakeholder | Concern Name | Stakeholder Expectation | Goal / NFR Operationalization |
|---|---|---|---|---|
| **S01-C01** | `S01` Individual Shareholders | Accessible Participation | I want to easily participate in shareholder voting before and during the AGM. | `G1`, `G1.1`, `T1.1a`, `QG2`; `FR-005`, `NFR-05`, `NFR-06`, `NFR-26`–`NFR-32` |
| **S01-C02** | `S01` Individual Shareholders | Voting Rights | I want to understand and exercise my entitled voting rights and voting power, including knowing which resolutions I may vote on. | `G3`, `T3.1`–`T3.4`, `QG5`; `FR-003`, `FR-004`, `NFR-01` |
| **S01-C03** | `S01` Individual Shareholders | Informed Decision-Making | I want accessible, reliable, and unbiased information about resolutions, supporting documents, and relevant updates. | *Candidate / Deferred (`OD-001`)*; conditional `NFR-39`, `NFR-40` |
| **S01-C04** | `S01` Individual Shareholders | Voting Flexibility | I want to cast, revise, or delegate my votes within permitted conditions. | `G1.1`, `G2`, `T1.1a`, `T2.1`, `T2.3`–`T2.5`, `QG1`; `FR-005`–`FR-012`, `NFR-03`, `NFR-05`, `NFR-07` |
| **S01-C05** | `S01` Individual Shareholders | Voting Transparency | I want confirmation that my votes are correctly recorded and counted, and access to voting outcomes. | `G1`, `G4`, `T1.2`, `T4.2`, `T4.4`–`T4.6`, `QG5`, `QG6`; `FR-009`, `FR-025`, `FR-026`, `NFR-02`, `NFR-04`, `NFR-30` |
| **S01-C06** | `S01` Individual Shareholders | Privacy & Security | I want my personal information and voting choices to be appropriately protected. | `G5`, `T5.1`–`T5.3`, `QG7`, `QG8`; `FR-001`, `FR-002`, `NFR-15`–`NFR-18`, `NFR-22`–`NFR-24`, `NFR-35`, `NFR-42`, `NFR-43` |
| **S02-C01** | `S02` Institutional Shareholders | Representation & Delegation | We want to designate authorized representatives and manage the scope and validity of their voting authority. | `G2`, `T2.1`, `T2.2`, `T2.4`, `T5.2`; `FR-010`–`FR-015`, `NFR-07`, `NFR-15`, `NFR-43` |
| **S02-C02** | `S02` Institutional Shareholders | Voting Instruction Management | We want our internally determined voting decisions to be accurately executed by our designated representatives. | `G1.1`, `G1.2`, `T1.1b`, `T1.3`–`T1.5`; `FR-016`–`FR-018`, `FR-020` |
| **S02-C03** | `S02` Institutional Shareholders | Accountability & Traceability | We want to trace how our voting rights were exercised, by whom, when, and under what authority. | `G4`, `T4.3`, `T4.4`, `T4.6`, `T4.7`, `QG6`; `FR-007`, `FR-022`–`FR-024`, `NFR-13`, `NFR-19`, `NFR-20` |
| **S02-C04** | `S02` Institutional Shareholders | Operational Efficiency | We want to efficiently manage our representatives, voting instructions, and voting activities across multiple resolutions. | `G1`, `T1.1b`, `T1.3`–`T1.6`, `T2.4`, `T2.5`, `QG9`; `FR-018`–`FR-021`, `FR-027`, `NFR-09`, `NFR-10`, `NFR-28`, `NFR-44` |
| **S03-C01** | `S03` Proxy Representatives | Authorization Awareness | I want to know whom I represent, which voting rights have been delegated to me, and the scope and validity of my authorizations. | `G2`, `T2.4`, `T2.5`, `T3.4`; `FR-028`, `NFR-43`, `NFR-44` |
| **S03-C02** | `S03` Proxy Representatives | Delegated Voting | I want to correctly exercise voting rights on behalf of each shareholder according to applicable authorizations and voting instructions. | `G1.1`, `G1.2`, `G2`, `T1.4`, `T2.2`, `T2.5`; `FR-002`, `FR-005`, `FR-011`, `FR-013`, `FR-017`, `FR-029`, `FR-030` |
| **S03-C03** | `S03` Proxy Representatives | Authorization Updates | I want to be informed of changes to my voting authorizations and instructions, including their revocation. | `G2`, `T1.3`, `T2.1`, `T2.3`–`T2.6`; `NFR-07` |
| **S04-C01** | `S04` Board of Directors | Proposal Management | We want to submit matters proposed for shareholder consideration, together with their relevant supporting documentation. | `G6`, `T6.1`, `T6.2`; `NFR-42`, `NFR-44` |
| **S04-C02** | `S04` Board of Directors | Proposal Integrity | We want the intended meaning and content of our proposals to be accurately preserved throughout voting, without unauthorized modifications. | `G6`, `T6.3`, `T6.4`, `QG5`; `NFR-41`, `NFR-42` |
| **S05-C01** | `S05` AGM Administrators | AGM Management | We want to efficiently prepare, organize, and manage shareholder voting activities associated with an AGM. | `G7`, `T7.1`–`T7.3`, `QG9`; `NFR-44` |
| **S05-C02** | `S05` AGM Administrators | Voting Preparation | We want to prepare authorized proposals, supporting documentation, and applicable voting conditions for shareholder participation. | `G7`, `T7.2`, `T7.4`, `T7.5`; `NFR-33` |
| **S05-C03** | `S05` AGM Administrators | Eligibility & Authorization Management | We want to ensure that shareholder participation and representative authorizations are established according to authoritative information and conditions. | `G2`, `G3`, `G7`, `T2.2`, `T3.1`–`T3.3`, `T7.6`, `T7.7`; `NFR-25` |
| **S05-C04** | `S05` AGM Administrators | Voting Process Control | We want to monitor and control the progression of voting activities according to established procedures and deadlines. | `G7`, `T7.3`, `T7.8`, `T7.9`, `QG3`; `NFR-03`, `NFR-08` |
| **S05-C05** | `S05` AGM Administrators | Operational Exception Management | We want to identify and appropriately address operational issues, inconsistencies, and exceptional situations during the voting process. | `G7`, `T7.3`, `T7.10`–`T7.12`, `QG10`; `NFR-12`, `NFR-35`, `NFR-45`, `NFR-46` |
| **S05-C06** | `S05` AGM Administrators | Voting Result Management | We want to coordinate vote counting, result verification, and publication of authorized voting outcomes. | `G4`, `T4.2`, `T4.4`–`T4.6`, `T4.8`, `T4.9`, `QG3`; `NFR-08`, `NFR-21` |
| **S06-C01** | `S06` Legal & Compliance | Proposal Compliance | We want to assess whether proposed matters and supporting documentation comply with applicable legal, regulatory, and governance requirements. | `G6`, `T6.5`, `T6.6`, `QG4` |
| **S06-C02** | `S06` Legal & Compliance | Voting Rule Compliance | We want to ensure conditions governing eligibility, voting rights, authorizations, and voting activities comply with legal and procedural rules. | `G7`, `T7.13`, `T7.14`, `T7.4`, `T7.5`, `QG4`; `NFR-03`, `NFR-33` |
| **S06-C03** | `S06` Legal & Compliance | Procedural Compliance Assessment | We want to assess whether voting activities followed established procedures using sufficient evidence to document deviations and track resolution. | `G7`, `T4.3`, `T4.4`, `T7.12`, `T7.15`, `T7.16`, `QG4`, `QG6`; `NFR-19`–`NFR-21`, `NFR-23` |
| **S07-C01** | `S07` Voting Scrutineers | Voting Integrity & Accuracy | We want to independently verify that voting records accurately reflect voting activities and results are correctly calculated under established rules. | `G4`, `T4.3`, `T4.4`, `T4.8`, `T4.10`, `T4.11`, `QG5`, `QG6`; `NFR-01`, `NFR-02`, `NFR-12`, `NFR-19`–`NFR-21` |
| **S08-C01** | `S08` Share Registry & Custody | Shareholder Information Exchange | We want relevant eligibility, entitlement, and representation information to be accurately, securely, and promptly exchanged and utilized. | `G3`, `T3.1`, `T3.2`, `T3.5` (`R3.1`), `T3.6`, `T5.3`, `QG11`; `NFR-14`, `NFR-17`, `NFR-25` |
| **S09-C01** | `S09` Product Owners | Product Value & Scope | We want GOSPL to deliver meaningful stakeholder value (*Ease, Accuracy, Validity*) within business and resource constraints. | `G0`, `QG1`, `QG2`, `QG4`, `QG5`; MoSCoW prioritization |
| **S09-C02** | `S09` Product Owners | Product Quality & Sustainability | We want GOSPL to meet stakeholder quality expectations while remaining economically and operationally sustainable. | `QG9`, `QG10`, `QG12`, `QG13`; `NFR-09`, `NFR-33`–`NFR-38`, `NFR-40` |
| **S10-C01** | `S10` Developers | Requirements Clarity & Feasibility | We want clear, consistent, verifiable, and technically feasible requirements implementable within established resource constraints. | Volere shell fit-criteria discipline across all FRs & NFRs |
| **S10-C02** | `S10` Developers | Software Quality & Technical Sustainability | We want to build a reliable, secure, testable, diagnosable, and maintainable platform throughout its lifecycle. | `QG5`, `QG7`, `QG8`, `QG10`, `QG12`, `QG14`, `QG15`; `NFR-11`, `NFR-12`, `NFR-22`, `NFR-33`–`NFR-38`, `NFR-46` |

---

## 4. Inter-Stakeholder Conflicts & Design Trade-Offs

| Conflict ID | Conflict Theme | Stakeholders in Tension | Competing Expectations | Architectural & Requirements Resolution in GOSPL |
|---|---|---|---|---|
| **SC-01** | **Voting Flexibility vs. Timely Finalization** | `S01`–`S03` vs. `S05` | Cast/revise votes and revoke proxies up to the last moment vs. close sessions and finalize counts promptly. | Revisions and proxy revocations apply in ≤ 1 s up to a hard UTC server-clock `Deadline` (`NFR-03`, `NFR-07`); prior valid votes cast under a revoked proxy stay effective unless revised (`UC-02 R3`). |
| **SC-02** | **Ease/Flexibility vs. Procedural Restrictions** | `S01`–`S03` vs. `S06` | Frictionless participation and delegation vs. strict adherence to statutory and articles-of-association rules. | Rules are enforced automatically from versioned, human-reviewed condition sets (`T7.4`, `T7.13`, `T7.14`), while rejections provide plain-language explanations and next steps (`NFR-31`). |
| **SC-03** | **Simplicity vs. Advanced Institutional Tools** | `S01` vs. `S02` | Clean, zero-training ballot experience vs. multi-account bulk voting, split allocations, and instruction dashboards. | Role-tailored workflows keep individual ballot views completely free of bulk/split UI controls (`T1.1a` vs. `T1.1b`, `NFR-27`, `NFR-28`). |
| **SC-04** | **Representative Autonomy vs. Shareholder Control** | `S03` vs. `S01`, `S02` | Discretion to respond to live AGM developments vs. strict adherence to shareholder mandate and binding instructions. | Explicit distinction between authorization scope (`T2.1`, `FR-010`) and binding instructions (`T1.3`, `T1.4`, `FR-016`, `FR-017`); conflicting submissions are rejected. |
| **SC-05** | **Proposal Intent/Flexibility vs. Legal Compliance & Integrity** | `S04` vs. `S05`, `S06` | Present Board intent and format proposals flexibly vs. enforce compliance review and preserve exact authorized substance. | Pre-publication amendments create new immutable `ProposalVersion`s requiring version-bound compliance review (`T6.3`, `T6.5`, `T6.6`); admins cannot alter substance; published content is frozen (`T6.4`, `NFR-41`). |
| **SC-06** | **Proposal/Corporate Confidentiality vs. Voter Transparency** | `S04`, `S08` vs. `S01`, `S02`, `S05` | Protect unpublished corporate drafts and registry PII vs. provide thorough decision materials and operational visibility. | Unpublished drafts are locked to authorized governance roles (`NFR-42`); external registry imports apply strict data minimization and role-scoped access (`T5.3`, `NFR-23`, `NFR-25`). |
| **SC-07** | **Operational Visibility vs. Voting Confidentiality** | `S05`, `S10` vs. `S01`–`S03` | Monitor live voting progress, exceptions, and technical logs vs. protect ballot secrecy and personal data. | Dashboards, exception records, and structured logs expose aggregate status/correlation IDs only—zero individual vote choices, zero provisional tallies before certification, and zero PII in logs (`NFR-18`, `NFR-35`, `NFR-45`). |
| **SC-08** | **Auditability & Verification Evidence vs. Privacy** | `S06`, `S07` vs. `S01`–`S03` | Retain immutable, reconstructable counting and compliance evidence vs. minimize personal data exposure and support GDPR erasure. | `AuditEntry` records use pseudonymous `Party` references so erasing personal identity leaves the cryptographic hash chain intact (`NFR-19`, `NFR-23`); evidence export is strictly role-restricted and logged (`NFR-21`). |
| **SC-09** | **Timely Publication vs. Thorough Independent Verification** | `S05` vs. `S06`, `S07` | Publish AGM outcomes rapidly after session close vs. allow thorough independent recount and compliance review. | Preliminary tallies (`≤ 10 min`, `NFR-08`) are separated from certified outcomes (`T4.8`, `T4.9`); unresolved mandatory verification discrepancies block formal publication (`T4.10`, `T4.11`). |
| **SC-10** | **Business Delivery Speed/Cost vs. Technical Sustainability** | `S09` vs. `S10` | Deliver high-value features within schedule and USD 20 AI budget vs. build modular, testable, resilient software. | Priority rule (§2.3 of `non-functional.md`): `Should`/`Could` items may be staged or capped (`NFR-40`), but `Must` security, correctness, and reliability requirements are non-negotiable. |

---

## 5. Detailed Stakeholder Role Boundaries & Separation of Duties

To prevent role conflation across corporate governance and technical maintenance, GOSPL enforces strict separation of responsibilities across `S04`–`S10`:

| Responsibility Domain | Authoritative Role | Platform Boundary & Separation Rule |
|---|---|---|
| **Proposal Substance** | `S04` Board of Directors (or entitled proposer) | Submits prepared proposals and authorized pre-publication amendments (`T6.1`, `T6.3`); cannot configure voting rules, alter votes, or declare results. |
| **Legal & Rule Interpretation** | `S06` Legal Counsel & Compliance Officers | Interprets law outside software, records established voting condition sets (`T7.13`), and reviews proposals/configurations/procedures (`T6.5`, `T7.14`, `T7.15`); cannot edit proposal text or cast/modify votes. |
| **Operational Execution** | `S05` AGM Administrators | Business role (not unrestricted sysadmin): configures established conditions (`T7.4`), publishes cleared materials (`T7.5`), opens/closes sessions (`T7.8`, `T7.9`), coordinates exceptions (`T7.10`–`T7.12`), and publishes certified outcomes (`T4.9`); cannot invent legal rules, fabricate holdings, view individual choices without logged justification, or self-certify results. |
| **Independent Verification** | `S07` Voting Scrutineers | Inspects scoped evidence, independently recounts tallies (`T4.10`), and logs discrepancies (`T4.11`) in read-only mode; cannot alter ballots or override legal conditions. |
| **Ownership Source of Truth** | `S08` Share Registry & Custody Providers | Maintains authoritative share registers externally; GOSPL validates and snapshots exchanged payloads (`R3.1`, `T3.1`, `T3.5`) without editing external ownership ledgers. |
| **Product & Technical Delivery** | `S09` Product Owners & `S10` Developers | Define scope/priorities and build/maintain the software; hold **zero automatic privilege** to read production shareholder PII, inspect individual ballot choices, or modify governance records (`NFR-16`, `NFR-35`). |
