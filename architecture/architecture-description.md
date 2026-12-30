# GOSPL – Shareholder Governance Platform: Software Architecture Description

**Framework & Standard:** arc42 aligned with ISO/IEC/IEEE 42010  
**Team:** Team Singapore (Sanjay Dutta, Maximilian Munz, Prateek Puranik, Naga-Bhuvana Karri, Yadnee Pawar, Atharva Vivek Dabeer)  
**Version & Date:** v0.4 — 30.12.2026  

---

## 1. Introduction and Goals

### 1.1 Requirements Overview

**GOSPL (Governance Shareholder Platform)** is a web-based corporate governance and electronic voting platform for listed companies conducting Annual General Meetings (AGMs). Conventional AGM voting processes impose early voting cutoffs that prevent shareholders from reacting to new information, rely on rigid power-of-attorney procedures, struggle to reconcile multi-class share weights transparently, and require manual oversight to prevent invalid veto usage or counting errors.

GOSPL addresses these challenges through four core capabilities:

| ID | Core Capability | Functional Scope |
|---|---|---|
| **CAP-01** | **Flexible Advance & Live Voting** | Enables individual shareholders, institutional investors, and authorized proxy representatives to cast and revise voting choices (`For`, `Against`, `Abstain`) up to authoritative meeting deadlines, supporting both streamlined single-ballot voting and high-volume institutional bulk and split-allocation voting with immediate electronic receipts. |
| **CAP-02** | **Real-Time Scoped Proxy Delegation** | Allows shareholders to appoint, switch, restrict, or revoke proxy representatives electronically before or during an AGM, enforces binding institutional voting instructions where assigned, isolates each represented shareholder's context, and notifies affected parties of authority changes. |
| **CAP-03** | **Entitlement, Proposal & Rule Management** | Validates shareholding records imported from external share registries into immutable record-date snapshots, computes exact integer voting entitlements across multiple share classes, manages versioned board proposals through human legal compliance review, and enforces configurable company voting conditions and session lifecycles. |
| **CAP-04** | **Compliant Tallying, Verification & Auditability** | Validates veto eligibility and filing windows, computes deterministic weighted resolution tallies, supports independent read-only recount and discrepancy tracking by designated scrutineers prior to formal certification and role-scoped result publication, and records every state change and rejected attempt in a tamper-evident audit trail. |

Operating the statutory share register or custody ledger itself, performing automated legal interpretation or software self-certification of election results, managing shareholders' internal investment decisions, and providing physical AGM venue or audio/video streaming infrastructure lie outside the platform boundary.

---

### 1.2 Quality Goals

Architectural design decisions and trade-offs in GOSPL are governed by five prioritized quality goals based on **ISO/IEC 25010**. Where quality attributes conflict, higher-ranked goals prevail; non-negotiable security, functional correctness, and transactional reliability invariants are never weakened in favor of delivery speed, user convenience, or optional features.

| Rank | Quality Goal ID & Name (ISO/IEC 25010) | Architectural Target |
|---|---|---|
| **1** | **QG-01: Security, Ballot Confidentiality & Tamper-Evident Accountability** (Security) | Authenticate all actors (with step-up verification for delegations and vetoes), enforce least-privilege role-based access control re-evaluated within ≤ 1 s at acceptance time, conceal individual voting choices and uncertified tallies from unauthorized roles, and record every governance event in an append-only, cryptographically hash-chained audit trail compatible with GDPR data erasure. |
| **2** | **QG-02: Deterministic Voting & Tally Correctness** (Functional Suitability — Correctness) | Calculate voting power and resolution tallies using exact integer arithmetic (0 rounding discrepancy), resolve all deadline cutoffs and concurrent vote/revocation races via a single authoritative UTC server clock (≤ 100 ms drift), guarantee idempotent vote recording across retries, and bind every vote and tally to immutable published proposal versions. |
| **3** | **QG-03: Transactional Reliability & Fault Recoverability** (Reliability) | Maintain ≥ 99.9% availability across active voting windows (≤ 2 min maximum outage near deadlines), preserve RPO = 0 (RTO ≤ 30 min) for acknowledged votes and audit entries, commit ballot/proxy changes atomically with their audit records and dependent split-vote groups (0 partial or unaudited state mutations), and sustain voting autonomously from stored record-date snapshots if external registries are unavailable. |
| **4** | **QG-04: Deadline-Peak Responsiveness & Throughput** (Performance Efficiency) | Sustain pre-deadline traffic surges (50 ballot submissions/s and 5,000 concurrent sessions) with ballot confirmation latency p95 ≤ 2 s (p99 ≤ 5 s), proxy revocation enforcement within ≤ 1 s, 6,000-instruction institutional batch completion within p95 ≤ 30 s, and preliminary tally generation within ≤ 10 min of session close, degrading explicitly under severe overload without losing or corrupting data. |
| **5** | **QG-05: Rule Modifiability, Role-Isolated Usability & Testability** (Maintainability & Interaction Capability) | Express company-specific voting rules (share-class weights, quorum/majority thresholds, deadlines, proxy/split/veto permissions) purely as versioned configuration requiring 0 source-code changes; isolate zero-training, accessible (WCAG 2.2 AA) individual voter screens from institutional bulk/split controls; and encapsulate components behind contract-tested interfaces. |

---

### 1.3 Stakeholders, Concerns, and Architecture Viewpoints (ISO/IEC/IEEE 42010)

Following the conceptual model of **ISO/IEC/IEEE 42010**, GOSPL's architecture description links **Stakeholders** (`S01`–`S10`) to their **Architecture-Relevant Concerns** (`ARC-01`–`ARC-12`) and selects the **Architecture Viewpoints** (`VP-01`–`VP-04`) whose models address them.

#### 1.3.1 Stakeholders and Architectural Expectations

| ID | Stakeholder | Category | Role & Architectural Expectations |
|---|---|---|---|
| **S01** | **Individual Shareholders** | Primary | Natural persons owning shares; require intuitive zero-training browser/mobile access, transparent voting-power display, flexible vote revision up to deadlines, immediate receipts, ballot secrecy, and personal data privacy. |
| **S02** | **Institutional Shareholders** | Primary | Funds, banks, and asset managers managing multi-account holdings; require scoped delegation, binding instruction enforcement, high-throughput bulk and split-allocation voting with group atomicity, and exportable audit histories. |
| **S03** | **Proxy Representatives** | Primary | Natural or legal persons exercising delegated voting rights; require strict separation between personal and represented shareholder contexts, clear live visibility of authority and binding instructions, and prompt revocation notices. |
| **S04** | **Board of Directors** | Corporate Governance | Corporate governing body submitting proposals; requires strict confidentiality of unpublished draft proposals and cryptographic immutability of published proposal text and attachments throughout voting and tallying. |
| **S05** | **AGM Administrators** | Corporate Governance | Operational team managing AGM schedules, configured voting conditions, sessions, exceptions, and result publication; requires responsive operational controls, deterministic cutoffs, and privacy-safe monitoring without rule-override backdoors. |
| **S06** | **Legal Counsel & Compliance Officers** | Corporate Governance | Legal and compliance specialists reviewing proposals, voting rule configurations, and procedural adherence; require mandatory human review gates bound to exact artifact versions, statutory/GDPR compliance, and scoped audit evidence. |
| **S07** | **Voting Scrutineers** | Corporate Governance | Independent verifiers supervising vote counting; require read-only access to complete, hash-manifested voting and counting evidence, deterministic independent recount reproducibility, and discrepancy gating before certification. |
| **S08** | **Share Registry & Custody Providers** | External | External custodians and registrars supplying authoritative ownership records; require secure, schema-validated data-exchange contracts, duplicate/conflict detection, reconciliation tracking, and decoupled runtime availability. |
| **S09** | **Product Owners** | Project | Owners of product vision (Ease, Accuracy, Validity), scope, and budget; require alignment between architectural complexity, stakeholder value, horizontal scalability, and strict cost boundaries. |
| **S10** | **Developers** | Project | Engineering team building, testing, and operating GOSPL; require modular decomposition (high cohesion, low coupling), clear interface and data-ownership boundaries, automated testability, repeatable deployment, and PII-free diagnostics. |

#### 1.3.2 Architecture-Relevant Stakeholder Concerns

From the stakeholder expectations and inter-stakeholder trade-offs (such as ballot secrecy vs. auditability, voting flexibility vs. timely finalization, and individual simplicity vs. institutional tooling), twelve architecture-relevant concerns shape GOSPL's structure, runtime behavior, and deployment:

| Concern ID | Architecture-Relevant Concern | Description & Architectural Impact | Stakeholders Concerned |
|---|---|---|---|
| **ARC-01** | **Identity Verification & Acceptance-Time Authorization** | Separating authentication (including step-up challenges) from operation-specific authorization that is re-evaluated within ≤ 1 s whenever a state-changing request is accepted. | `S01`–`S07`, `S10` |
| **ARC-02** | **Ballot Secrecy & Pre-Publication Confidentiality** | Preventing unauthorized roles (including administrators, board members, and developers) from viewing individual vote choices, uncertified provisional tallies, or unpublished draft proposals. | `S01`–`S06`, `S10` |
| **ARC-03** | **Atomic State Mutation & Tamper-Evident Auditing** | Guaranteeing that no vote, proxy change, or governance transition commits without its corresponding cryptographically hash-chained audit record (0 unaudited mutations). | `S01`, `S02`, `S06`, `S07`, `S10` |
| **ARC-04** | **GDPR Privacy & Pseudonymous Audit Erasure** | Structuring persistence so personal identity attributes can be erased upon retention expiry without breaking the cryptographic integrity of legally retained audit chains, inside EU/EEA boundaries. | `S01`, `S02`, `S06`–`S10` |
| **ARC-05** | **Authoritative UTC Ordering & Real-Time Proxy Control** | Enforcing hard session deadlines, zero-gap proxy switches, and ≤ 1 s proxy revocations deterministically via one server-side UTC clock rather than client timestamps. | `S01`–`S03`, `S05`, `S06` |
| **ARC-06** | **Deadline-Peak Performance & Overload Resilience** | Handling concentrated pre-deadline submission spikes (50 req/s, 5,000 concurrent sessions) and large institutional batches (6,000 instructions) within latency SLAs while degrading safely under overload. | `S01`–`S03`, `S05`, `S09`, `S10` |
| **ARC-07** | **Idempotency & Hybrid Dependent-Group Atomicity** | Preventing duplicate vote versions under network retries and committing coupled split-vote lines all-or-nothing while allowing independent items in an institutional batch to succeed separately. | `S01`–`S03`, `S10` |
| **ARC-08** | **External Registry Interoperability & Snapshot Autonomy** | Validating external share-registry feeds atomically at intake and freezing local immutable record-date snapshots so live AGM operations survive external registry outages. | `S01`, `S05`, `S08`, `S10` |
| **ARC-09** | **Deterministic Integer Tallying & Independent Scrutineering** | Ensuring exact integer vote weighting, immutable version binding across proposals/rules/outcomes, and self-contained evidence exports for independent scrutineer recounts. | `S01`, `S02`, `S04`–`S07` |
| **ARC-10** | **High Availability, Crash Recovery & Privacy-Safe Diagnostics** | Achieving ≥ 99.9% voting-window uptime, RPO = 0 datastore recovery, and correlation-ID fault alerting/exception tracking that never leaks PII or individual ballot choices. | `S01`–`S03`, `S05`, `S10` |
| **ARC-11** | **Role-Segregated Interaction & Web Accessibility** | Decoupling streamlined, accessible (WCAG 2.2 AA) individual voter workflows from complex institutional bulk/split and multi-principal representative interfaces. | `S01`–`S03`, `S05`, `S09` |
| **ARC-12** | **Configuration-Driven Rules, Modularity & Deployability** | Isolating company governance rules as declarative configuration, enforcing low-coupling module contracts verifiable by automated checks, and supporting repeatable deployment within budget constraints. | `S05`, `S06`, `S09`, `S10` |

#### 1.3.3 Selected Architecture Viewpoints

| Viewpoint ID | Viewpoint | Modeling Conventions & Focus | Framed Concerns | Stakeholders Served |
|---|---|---|---|---|
| **VP-01** | **Context Viewpoint** | Business & Technical Context models (UML or C4 System Context) defining external actors, neighboring systems, domain flows, and channel protocols. | `ARC-01`, `ARC-06`, `ARC-08`, `ARC-10`, `ARC-12` | `S01`–`S10` |
| **VP-02** | **Building Block Viewpoint** | Hierarchical static decomposition (UML Component/Composite Structure or C4 Container/Component) specifying component responsibilities, provided/required interfaces, and exclusive data ownership. | `ARC-01`–`ARC-09`, `ARC-11`, `ARC-12` | `S01`–`S07`, `S09`, `S10` |
| **VP-03** | **Runtime (Behavioral) Viewpoint** | UML Sequence or Activity diagrams bound strictly to `VP-02` interfaces, modeling core voting, proxy delegation, result verification, and failure/recovery interactions. | `ARC-01`–`ARC-08`, `ARC-10` | `S01`–`S03`, `S05`–`S08`, `S10` |
| **VP-04** | **Allocation (Deployment) Viewpoint** | UML or C4 Deployment models mapping software artifacts and `VP-02` components onto execution nodes, client devices, storage tiers, and encrypted network paths. | `ARC-01`, `ARC-03`, `ARC-04`, `ARC-06`, `ARC-08`, `ARC-10`, `ARC-12` | `S01`, `S02`, `S05`, `S06`, `S08`–`S10` |

---

## 2. Architecture Constraints

### 2.1 Technical Constraints

| ID | Constraint | Architectural Impact |
|---|---|---|
| **TC-01** | **Cross-Browser & Mobile Web Delivery** | All user-facing workflows must run natively without browser plugins across current desktop and mobile browsers (Chrome, Firefox, Safari, Edge, iOS Safari, Android Chrome) down to 360 px viewports over constrained mobile networks (1.6 Mbit/s, 150 ms RTT) while conforming to WCAG 2.2 Level AA. |
| **TC-02** | **Encryption & EU/EEA Data Residency** | All external network communication must use TLS ≥ 1.2 with HSTS, and all stored personal data, ballots, and audit trails must be encrypted at rest (AES-256 or equivalent) within EU/EEA hosting environments. |
| **TC-03** | **Exact Integer Arithmetic & Single UTC Clock** | Floating-point representation is forbidden in share-holding, entitlement, split-allocation, and tally calculations. All deadline cutoffs and concurrent authority/voting orderings must rely on a single NTP-synchronized UTC server clock (≤ 100 ms offset). |
| **TC-04** | **External Share-Registry Ownership Boundary** | Authoritative share ownership ledgers remain external (`S08`); GOSPL must ingest shareholding data via versioned, checksum- and schema-validated exchanges (0 partial imports) and operate from immutable local record-date snapshots. |
| **TC-05** | **Automated Build, Contract Testing & Deployment** | The platform must expose machine-readable module/API contracts verifiable in automated CI pipelines (≤ 15 min runtime) and support repeatable single-command deployment (≤ 60 min) and rollback (≤ 15 min). |

### 2.2 Legal, Regulatory, and Governance Constraints

| ID | Constraint | Architectural Impact |
|---|---|---|
| **LC-01** | **Company-Neutral Statutory & By-Law Configurability** | Applicable national corporate statutes and issuer articles of association vary in share-class weights, quorum/majority formulas, deadlines, proxy rules, split-voting permissions, and veto rights; the architecture must treat these rules as versioned configuration rather than hard-coded logic, and support externalized UI localization. |
| **LC-02** | **EU Shareholder Rights Directive (SRD II) & Implementing Regulation (EU) 2018/1212** | Mandates equal shareholder treatment based on record-date holdings, immediate standardized electronic vote-receipt confirmations, multi-account and multi-principal electronic proxy appointment/revocation (with company notification), and post-AGM counting confirmations within 15 days. |
| **LC-03** | **General Data Protection Regulation (GDPR — (EU) 2016/679)** | Requires strict data minimization, purpose limitation, subject access/rectification/restriction workflows, and right-to-erasure disposal without corrupting legally retained audit evidence. |
| **LC-04** | **Human Legal Judgment & Non-Self-Certification** | Software components must never autonomously interpret legal compliance, grant administrators ad-hoc rule-override powers, or self-certify meeting outcomes; publication and formal result establishment require recorded human authorization and scrutineer verification gates. |

### 2.3 Organizational and Project Constraints

| ID | Constraint | Architectural Impact |
|---|---|---|
| **OC-01** | **Team Structure & Delivery Schedule** | Designed, documented, evaluated, prototyped, and acceptance-tested by a six-person engineering team by 22.01.2027, favoring clean modular boundaries and operational simplicity over high distributed-systems overhead. |
| **OC-02** | **Prohibition of Sensitive Data in External AI Services** | Zero personal data, stakeholder communication records, or real voting data may be transmitted to external AI providers (including OpenRouter) during development, testing, or runtime; all development and test datasets must be synthetic. |
| **OC-03** | **External AI Budget Cap & Core Functional Independence** | Project expenditure on external AI APIs is capped at USD 20. Any optional AI document-assistance capability must be strictly decoupled so 100% of core voting, proxy, tallying, and verification workflows operate without degradation when AI services are disabled. |
| **OC-04** | **Human Accountability for Architecture Decisions** | AI-generated architectural suggestions are treated solely as candidate alternatives; every structural, behavioral, and technology decision must be justified by the team against GOSPL's prioritized quality goals and documented as an Architecture Decision Record (MADR). |

---

## 3. Context and Scope

### 3.1 Business Context

GOSPL operates as the central shareholder-governance system connecting voters, representatives, corporate governance bodies, independent scrutineers, and external custody/registry infrastructure around an AGM lifecycle.

| Partner ID | External Partner | Category | Business Inputs to GOSPL | Business Outputs from GOSPL |
|---|---|---|---|---|
| **S01** | **Individual Shareholders** | Human Actor | Authentication credentials, direct ballot submissions/revisions, proxy appointments/revocations, veto exercises (where eligible), personal data requests. | Confirmed integer voting entitlement, published resolutions & documents, electronic vote receipts, proxy confirmations, certified outcomes, individual counting evidence. |
| **S02** | **Institutional Shareholders** | Human / Org Actor | Organizational representative authorizations, binding voting instructions, multi-resolution bulk and split-allocation vote batches, audit history export requests. | Multi-account entitlement and allocation views, instruction execution tracking, per-item/per-group batch outcomes, ordered institutional voting history exports. |
| **S03** | **Proxy Representatives** | Human Actor | Proxy acceptances/declines, principal-scoped delegated single or bulk ballot submissions within assigned authority and instructions. | Consolidated per-principal authorization & instruction views, real-time grant/modification/revocation notifications, delegated vote receipts, validity-scoped result records. |
| **S04** | **Board of Directors** | Human Actor | Prepared AGM proposals, supporting documents, and authorized pre-publication proposal amendments. | Proposal submission and compliance-review status, published resolution confirmation, certified AGM resolution outcomes. |
| **S05** | **AGM Administrators** | Human Actor | AGM schedules, operational voting configurations, publication confirmations, record-date snapshot & entitlement activation triggers, session open/close commands, exception tracking, result release triggers. | Preparation readiness & prerequisite status, aggregate privacy-safe session monitoring, operational exception tracking views, preliminary tally and verification coordination status. |
| **S06** | **Legal Counsel & Compliance Officers** | Human Actor | Human-established voting condition sets, version-bound proposal and voting-configuration compliance assessments, procedural compliance reviews, compliance issue dispositions. | Exact proposal/configuration/rule versions for comparison, discrepancy highlights, scoped historical procedural and audit evidence exports. |
| **S07** | **Voting Scrutineers** | Human Actor | Independent recount executions, verification assessments, registered counting discrepancies/findings, finding-resolution verifications. | Read-only, hash-manifested verification packages (snapshot hashes, rule versions, effective vote versions, counting records, audit trail). |
| **S08** | **Share Registry & Custody Providers** | External System | Standardized record-date shareholding, account holding, and intermediary participation/representation payloads. | Shareholder identification/confirmation requests, schema/integrity validation dispositions, discrepancy reconciliation references. |
| **EXT-01** | **Identity & Authentication Provider** | External Service | Verified identity assertions and step-up authentication confirmations. | Authentication and step-up verification challenges. |
| **EXT-02** | **Notification Delivery Service** | External Service | Channel delivery acknowledgments or failure statuses. | Outbound proxy appointment/revocation notices and issuer proxy notifications (free of confidential ballot choices). |

### 3.2 Technical Context

GOSPL interacts with its technical environment exclusively through explicit, encrypted, contract-validated boundary channels:

| Interface ID | Boundary Interface | Connected Partner(s) | Channel & Protocol | Payload & Security Characteristics |
|---|---|---|---|---|
| **TI-01** | **Web & API Client Ingress** | Browser/mobile clients of `S01`–`S07` | `HTTPS` (TLS ≥ 1.2, HSTS) | Responsive web UI and JSON API requests carrying session/token credentials, idempotency keys for state-changing operations, and role-scoped responses (`TC-01`, `TC-02`). |
| **TI-02** | **Share Registry Data Exchange** | Share Registry & Custody Providers (`S08`) | Authenticated `HTTPS` API / secure batch file intake (TLS ≥ 1.2) | Versioned, machine-readable structured payloads (JSON/CSV/ISO-aligned schema) verified via cryptographic checksums, source authentication, and all-or-nothing schema validation (`TC-02`, `TC-04`). |
| **TI-03** | **Identity & Step-Up Auth Channel** | Identity & Authentication Provider (`EXT-01`) | `HTTPS` (OIDC / SAML / MFA API over TLS ≥ 1.2) | Federated or token-based identity verification and step-up confirmation tokens bound to actor sessions (`ARC-01`, `TC-02`). |
| **TI-04** | **Outbound Notification Channel** | Notification Delivery Service (`EXT-02`) | `HTTPS` / `SMTPS` (TLS ≥ 1.2) | Idempotent notification dispatches keyed by `(sourceEventId, recipientId)` driven from durable notification obligations (`LC-02`, `TC-02`). |
| **TI-05** | **Authoritative Time Synchronization** | Infrastructure NTP Time Source | `NTP` (secured host/container clock sync) | Maintains single authoritative UTC server time (≤ 100 ms offset) governing all session cutoffs, proxy revocations, and audit timestamps (`ARC-05`, `TC-03`). |

---

## 4. Solution Strategy

GOSPL's overarching architectural strategy translates the prioritized quality goals (`QG-01`–`QG-05`), stakeholder concerns (`ARC-01`–`ARC-12`), and constraints (`TC-01`–`TC-05`, `LC-01`–`LC-04`, `OC-01`–`OC-04`) into five traceable design approaches:

| Strategy ID | Strategic Area | Architectural Approach & Rationale | Addressed Goals, Concerns & Constraints |
|---|---|---|---|
| **SS-01** | **Domain-Aligned Modular Decomposition with Exclusive Data Ownership** | Partition the system along cohesive governance capabilities: *Identity & Access*, *Registry Intake & Entitlement*, *Proxy Delegation & Instructions*, *Proposal, Rule & AGM Control*, *Ballot & Voting Execution*, *Tally, Scrutineering & Results*, and *Immutable Audit Trail*. Each module encapsulates its own domain entities behind explicit interfaces (0 shared mutable database tables across modules), enabling automated dependency compliance checks, contract testing, and low cognitive overhead for a six-person team. | `QG-05`; `ARC-02`, `ARC-11`, `ARC-12`; `TC-05`, `OC-01`, `OC-03`; `VP-02` |
| **SS-02** | **Transactional State-Plus-Audit Atomicity & Pseudonymous PII Separation** | Couple every state-changing governance mutation (ballot submission, dependent split-vote group, proxy grant/switch/revocation, rule/proposal publication, result establishment) in a single ACID transaction with an append-only, cryptographically hash-chained `AuditEntry` (`SHA-256` link to predecessor hash) and any mandatory notification obligation. Store mutable personal data (`Party` identity attributes) in an isolated identity store referenced only by pseudonymous opaque `Party` IDs inside ballots and audit entries, satisfying both zero unaudited mutations and GDPR right-to-erasure without invalidating historical hash chains. | `QG-01`, `QG-03`; `ARC-03`, `ARC-04`, `ARC-07`; `TC-02`, `LC-02`, `LC-03`; `VP-02`, `VP-03` |
| **SS-03** | **Acceptance-Time Policy Enforcement & Role-Segregated Read Projections** | Separate authentication from authorization: re-evaluate operation-specific permissions, active proxy scope, binding institutional instructions, and authoritative UTC server-clock deadlines atomically at the moment a write is accepted (≤ 1 s revocation enforcement). Serve read workflows through role-segregated projections that structurally exclude individual vote choices from administrative/exception views, block provisional tally exposure prior to formal certification, and separate streamlined individual voter UIs from institutional bulk/split endpoints. | `QG-01`, `QG-05`; `ARC-01`, `ARC-02`, `ARC-05`, `ARC-11`; `TC-01`, `TC-03`, `LC-04`; `VP-02`, `VP-03` |
| **SS-04** | **Immutable Versioning, Exact Integer Engines & Snapshot Decoupling** | Freeze validated external registry imports into immutable local `RecordDateSnapshot` records so live voting, proxy checks, and tallying have zero runtime availability dependency on external registries (`S08`). Represent proposals, established voting condition sets, operational configurations, proxy grants, vote instructions, and resolution tallies as immutable versioned artifacts linked by explicit version IDs and content hashes, evaluated purely with exact integer arithmetic and declarative rule-configuration evaluators (0 code changes per issuer rule set). | `QG-02`, `QG-03`, `QG-05`; `ARC-08`, `ARC-09`, `ARC-12`; `TC-03`, `TC-04`, `LC-01`, `LC-04`; `VP-01`–`VP-03` |
| **SS-05** | **Stateless Compute Scaling, Idempotent Ingress & Graceful Overload Control** | Keep application request handlers stateless behind TLS-terminating ingress so compute capacity scales horizontally for pre-deadline traffic spikes (50 submissions/s, 5,000 sessions) while co-locating compute with durable EU-hosted storage (RPO = 0). Require client idempotency keys on voting and batch endpoints to absorb retries safely, process institutional bulk batches with hybrid per-group atomicity, and apply explicit rate limiting / admission control (`HTTP 429/503`) under extreme overload to preserve core transactional integrity. | `QG-03`, `QG-04`; `ARC-06`, `ARC-07`, `ARC-10`; `TC-02`, `LC-02`; `VP-03`, `VP-04` |
