# GOSPL Non-Functional Requirements 

**Project:** GOSPL – Governance Shareholder Platform (Reference Company: Kesko Oyj)
**Course:** Software Architecture Lab, WS 2026/27 – Sheet 2, Task 8
**Document status:** Draft v0.1 (2026-12-09) – all stakeholder-derived content is *assumed – pending validation* (see Section 7)
**Specification style:** [Volere](https://www.volere.org/templates/) requirement "shell" with a *fit criterion* per requirement; section mapping to IEEE Std 830-1998 is given in Section 1.3
**Quality model:** ISO/IEC 25010 (product quality model, 2023 edition; 2011 names given where they differ)

**Derived from:**
[PIBA](../../PIBA/PIBATemplate.tex) ·
[Goal model (QG1–QG7)](../../goal-model/goal-model.md) ·
[Stakeholder register and concerns S01–S10](../../Stakeholders/GOSPL_Stakeholder_Register.md) ·
[Domain model and glossary](../../models/domain-model/domain-model.md) ·
[Use cases UC-01 – UC-03](../../models/use-case-model/use-case-model.md)



---

## 1. Introduction

### 1.1 Purpose and scope

This document specifies the non-functional requirements (NFRs) of GOSPL. It defines **how well** the system must perform its functions, not what the functions are. The functional requirements are in `functional.md`. The NFRs apply to the whole platform: Identity & Delegation Gateway, Dynamic Rules & Weighting Engine, Live Ballot Broker, and Security & Auditability (PIBA, *Idea*).

Out of scope, consistent with the stakeholder analysis: legal interpretation or certification by the software, the authoritative share register itself, shareholders' internal decision making, and venue logistics. Requirements are written for a production-like system. The Sprint 3 prototype verifies them at reduced scale where full scale is not feasible (this is stated in the *Verification* column where relevant).

### 1.2 Conventions

| Item | Convention |
|---|---|
| **ID** | `NFR-nn`, unique and never reused. Requirements are grouped by ISO/IEC 25010 characteristic. |
| **Terminology** | Domain terms in `code font` follow the [glossary](../../models/domain-model/domain-model.md) (e.g. `Ballot`, `VoteInstruction`, `VotingEntitlement`, `Proxy`, `AuditEntry`, `AuditTrail`, `Deadline`). |
| **Requirement** | One verifiable statement using "shall". |
| **Fit criterion** | The measurable acceptance criterion (Volere term). A requirement is accepted only if its fit criterion is met. |
| **Operating context** | Phase, workload and environment under which the criterion applies. Context IDs `OC-A…OC-G` and workload assumptions `WA-01…WA-11` are defined in Section 3. |
| **Verification** | How the criterion is checked: *Test* (automated, load, security, usability), *Inspection* (review, checklist), *Analysis* (calculation, architectural argument), *Demonstration* (walkthrough on the running system). |
| **Source** | Origin and rationale: stakeholder concern (`Sxx-Cyy`), quality goal (`QGn`), goal-model element (`Gx`, `Tx.y`), use-case step (`UC-nn`), PIBA item. |
| **Priority** | MoSCoW: **Must** (needed for a valid system), **Should** (important, can be deferred with justification), **Could** (desirable, conditional). Priorities are proposals of the Requirement Engineer. |
| **Percentiles** | `p95`/`p99` = 95th/99th percentile of the measured sample. |

### 1.3 Mapping to IEEE Std 830-1998

| IEEE 830 section (5.3) | Covered by |
|---|---|
| 5.3.3 Performance requirements | NFR-05 – NFR-10 |
| 5.3.5 Design constraints (standards compliance, legal) | NFR-23, NFR-24, NFR-40 |
| 5.3.6.1 Reliability | NFR-04, NFR-12, NFR-13, NFR-14 |
| 5.3.6.2 Availability | NFR-11 |
| 5.3.6.3 Security | NFR-15 – NFR-22 |
| 5.3.6.4 Maintainability | NFR-33 – NFR-36 |
| 5.3.6.5 Portability | NFR-26, NFR-37, NFR-38 |
| 5.2.1 / 5.3.1 External interfaces (usability, data exchange) | NFR-25, NFR-27 – NFR-32, NFR-39 |
| Correctness attributes (5.3.6 "Other requirements") | NFR-01 – NFR-03 |

---

## 2. Selection of quality characteristics (ISO/IEC 25010)

ISO/IEC 25010 defines eight product quality characteristics in the 2011 edition (a ninth, *Safety*, was added in 2023, when *Usability* became *Interaction capability* and *Portability* became *Flexibility*). We examined every characteristic and sub-characteristic against the PIBA, the goal model quality goals, the stakeholder concerns and the use cases. The team rates relevance as **Critical**, **High**, **Medium** or **Not relevant**.

### 2.1 Relevance assessment

| Rank | Characteristic | Relevant sub-characteristics | Relevance | Justification | NFRs |
|---|---|---|---|---|---|
| 1 | **Security** | Confidentiality, integrity, non-repudiation, accountability, authenticity, resistance | **Critical** | The product handles voting choices and shareholder identity, and its value rests on trust. The PIBA names "Security & Auditability" as a core component and an *immutable audit trail* as a legal requirement. QG6 (Auditability) and QG7 (Confidentiality) come from S01-C06, S02-C03, S06-C03, S07-C01, S08-C01. The conflicts *Auditability vs. Privacy* and *Operational Visibility vs. Confidentiality* must be resolved by measurable rules. | NFR-15 – NFR-24 |
| 2 | **Functional suitability** | Functional correctness (completeness is covered by the functional requirements) | **Critical** | PIBA Benefits 3 and 4 and the product vision "Accuracy and Validity" (S09) require exact voting-power allocation and tallies. An error here misrepresents shareholders' influence and can invalidate a resolution (QG5, S07-C01). | NFR-01 – NFR-04 |
| 3 | **Reliability** | Availability, fault tolerance, recoverability, faultlessness | **Critical** | Voting is bound to hard `Deadline`s; a failure during a voting window can deprive eligible shareholders of their rights (S10-C02, S01-C01). Votes must survive failures (S10 *Failure Handling & Recovery*). A vote must never be accepted without an audit entry (UC-01 7a, UC-02 10a). | NFR-11 – NFR-14 |
| 4 | **Interaction capability** (2011: Usability) | Learnability, operability, user error protection, inclusivity (accessibility), user assistance | **High** | Individual shareholders are non-expert, primary users (S01-C01, QG2, product vision "Ease"). Simplicity competes with institutional tooling (conflict S01 vs. S02). | NFR-27 – NFR-32 |
| 5 | **Performance efficiency** | Time behaviour, capacity (resource utilisation) | **High** | Votes concentrate just before a `Deadline`, and revisions are allowed until then (QG1, PIBA Benefit 1). Proxy revocation must take effect immediately (S03-C03). Results must be final in time (QG3, S05-C04/C06). Operational efficiency is a shared concern (S02-C04). | NFR-05 – NFR-10 |
| 6 | **Maintainability** | Modularity, analysability, modifiability, testability | **High** | Voting rules differ by company and change with law and by-laws (PIBA Problem 3; goal-model assumption 5). Developers and product owners require testable, modifiable software (S10-C02, S09-C02). Sprint 2 produces the architecture, so structural qualities must be fixed now. | NFR-33 – NFR-36 |
| 7 | **Compatibility** | Interoperability (co-existence: not relevant) | **Medium** | Entitlements derive from external share-registry data (S08-C01, resource R3.1). Shareholders use heterogeneous browsers and devices. No other system shares the platform's runtime environment. | NFR-25, NFR-26 |
| 8 | **Flexibility** (2011: Portability) | Scalability, installability; adaptability is covered by NFR-33 | **Medium** | The platform must handle larger shareholder bases and be deployable repeatably (S09-C02 sustainability, S10-C02). Replaceability and hardware adaptability are not driving concerns. | NFR-37, NFR-38 |
| — | **Safety** | – | **Not relevant** | GOSPL poses no risk to life, health or property. The harm of failure (disenfranchisement, wrong outcome) is a reliability and correctness matter. | – |

### 2.2 Additional constraints considered

* **Quality in use** (effectiveness, efficiency, satisfaction, freedom from risk, context coverage) is assessed through the usability criteria NFR-27, NFR-28 and NFR-30.
* **Legal and regulatory constraints** (GDPR, company law, accessibility law) cannot be derived from ISO/IEC 25010. They are specified as constraints in NFR-23, NFR-24 and NFR-29. Their exact applicability is to be confirmed under Task 3 (requirements sources).
* **Project constraints**: no personal data may be sent to OpenRouter; the team's OpenRouter budget is USD 20 (Sheet 2 Task 1, S01 *Extra information*). These apply to NFR-24, NFR-39 and NFR-40.

### 2.3 Priority rule between characteristics

Where requirements conflict, trade-offs are resolved in the order of the rank above. In particular, **security, correctness and reliability requirements marked *Must* shall not be weakened to gain delivery speed, features or convenience** (resolves S09 vs. S10, see Section 6).

---

## 3. Operating context and workload assumptions

### 3.1 Operating contexts

| ID | Context | Description |
|---|---|---|
| **OC-A** | Normal voting period | Meeting open for voting before the AGM (advance voting) and during the AGM, typical load. |
| **OC-B** | Deadline peak | The last 10 minutes before a voting, proxy-change or veto `Deadline`; highest load (WA-05). |
| **OC-C** | Live AGM phase | The meeting is in progress; voting and proxy changes continue until the `Deadline`. |
| **OC-D** | Closing, verification and results | Voting closed; tally, verification by `VoteScrutineer`s, certification, publication. |
| **OC-E** | Preparation and configuration | Before opening: agenda, voting conditions, record-date snapshot import. |
| **OC-F** | Failure conditions | Component, network, datastore or external-source failure while the system is in use. |
| **OC-G** | Development and maintenance | Build, test, deployment and change of the software. |

### 3.2 Workload and environment assumptions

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

---

## 4. Non-functional requirements

**Reading guide.** Each row is one requirement. *Source & rationale* gives the origin (and, implicitly, the reason the requirement exists). Priorities are MoSCoW (Section 1.2).

### 4.1 Functional suitability – correctness

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-01** | The system shall compute each shareholder's `VotingEntitlement` exactly as Σ (shares of each `ShareClass` × votes per share), taken from the record-date `Holding` snapshot, using integer arithmetic only. | 0 deviations between the system and an independent reference calculation over ≥ 1,000 test shareholders. The set covers every `ShareClass` combination (WA-03), zero holdings, a single share, and a holding ≥ 10,000,000 shares. | OC-A to OC-D; any load | *Test:* unit and property-based tests against an independent oracle (script or spreadsheet) written by a team member who did not implement the engine. | PIBA Benefit 3; G3, T3.3; UC-01 step 2; S01-C02, S07-C01; QG5. A wrong weight misrepresents a shareholder's influence. | Must |
| **NFR-02** | The system shall compute each `ResolutionOutcome` (weighted For/Against/Abstain, veto effect, result) deterministically, and the outcome shall be reproducible from the stored `VoteInstruction` versions and the `AuditTrail`. | On a seeded data set of ≥ 50,000 `Ballot`s × 30 resolutions (including ≥ 5 % revised `Ballot`s, ≥ 5 % proxy votes, ≥ 1 vetoed resolution): an independent recount from the evidence export (NFR-21) differs by 0 votes for 100 % of resolutions; two tally runs on the same input are identical. | OC-D | *Test:* seeded end-to-end test and independent recount script. *Demonstration:* walkthrough by a person in the `VoteScrutineer` role. | G4, T4.2, T4.4; UC-03; S07-C01, S01-C05; QG5. Verification is only meaningful if the result can be recomputed. | Must |
| **NFR-03** | The system shall decide all deadline-dependent actions (vote submission, proxy change, veto filing) with one authoritative server clock, and shall order competing events by a server-assigned sequence. | (a) 0 submissions accepted with a server receive time after the `Deadline`, and 0 rejected before it, in a boundary test of ≥ 1,000 submissions within ±5 s of the `Deadline`. (b) Server clock offset to a UTC time source ≤ 100 ms (monitored). (c) In ≥ 1,000 concurrent revoke-versus-instruction races, 0 instructions are committed after the revocation. | OC-B, OC-C | *Test:* boundary and concurrency tests. *Inspection:* time-source configuration. | UC-01 5a; UC-02 3a, R2; T2.3, T4.1; S05-C04, S06-C02; QG4, QG5. Deadline enforcement is a legal precondition (PIBA Problem 4). | Must |
| **NFR-04** | The system shall record each submitted `VoteInstruction` exactly once, regardless of client retries, double submission or network retransmission. | In a test of ≥ 10,000 submissions with ≥ 20 % duplicated or retried requests and injected connection drops: 0 duplicate and 0 lost `VoteInstruction` versions; 100 % of acknowledged submissions are retrievable in the `Ballot`. | OC-B, OC-F | *Test:* integration and fault-injection test; *Inspection:* idempotency design. | UC-01 steps 6–8; T1.2; S01-C05; QG5. Users retry when a response is slow. | Must |

### 4.2 Performance efficiency

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-05** | The system shall confirm a submitted `Ballot` change promptly (UC-01 from step 4 *submit* to step 8 *confirm*). | At design peak (WA-05): p95 ≤ 2 s, p99 ≤ 5 s; error rate (timeouts, 5xx) ≤ 0.1 % over 30 min; `Ballot` of up to 30 resolutions (WA-02). Measured at the server edge. | OC-B | *Test:* load test with synthetic data (e.g. k6, Locust). At prototype scale: 10 % of WA-05, with linear extrapolation argued in the design. | G1.1, T1.1a; S01-C01, S02-C04; QG1. Revisions are only useful if they register before the `Deadline`. | Must |
| **NFR-06** | The system shall show the agenda, the shareholder's `VotingEntitlement` and the `Ballot` status promptly after authentication (UC-01 steps 1–2). | At design peak: p95 ≤ 3 s, p99 ≤ 6 s server time; Largest Contentful Paint ≤ 2.5 s on the slow-4G profile (Lighthouse, WA-10). | OC-A, OC-B | *Test:* load test and Lighthouse run. | UC-01 steps 1–2; S01-C01; QG2. | Should |
| **NFR-07** | The system shall apply a `Proxy` revocation immediately and switch an active `Proxy` without a gap, and shall notify the affected parties promptly. | (a) After the system confirms a revocation, 100 % of instructions from that `Representative` are rejected; propagation ≤ 1 s. (b) In ≥ 1,000 *Switch active proxy* operations: 0 intervals with no or with two Active `Proxy`s. (c) Notification sent to the other party within 60 s (p95) and 5 min (p99). | OC-A to OC-C; ≤ 5 changes/s (WA-08) | *Test:* automated scenario and timing tests; trace analysis of `AuditEntry` timestamps. | G2, T2.1–T2.3; UC-02 postconditions, 6b, R1, R2; S03-C03; QG1. "Real-time" delegation is PIBA Benefit 2. | Must |
| **NFR-08** | The system shall make results available soon after voting closes: preliminary tally, then certified results. | Preliminary tally at WA-01/WA-02/WA-04 scale completed ≤ 10 min after voting closes. Certified results visible to entitled actors ≤ 1 min after certification is recorded. Results view p95 ≤ 3 s. | OC-D | *Test:* timed run on seeded data (NFR-02 data set). | QG3; S05-C04, S05-C06; UC-03. Conflict *Timely publication vs. thorough verification* is handled by separating preliminary from certified results (Section 6). | Should |
| **NFR-09** | The system shall sustain the design peak load without loss of correctness and shall degrade explicitly beyond it. | Design peak (WA-05) of 50 submissions/s, 5,000 concurrent sessions and 5 proxy changes/s for ≥ 30 min meets NFR-05 and NFR-06; CPU and memory per node ≤ 70 %. At 150 % of peak: 0 data loss, NFR-01 to NFR-04 still hold, and excess requests receive an explicit "busy, retry" response (HTTP 429/503) instead of silent failure. | OC-B | *Test:* load and stress test; *Analysis:* capacity model for full scale. | S02-C04, S10-C02; QG1. Peak behaviour decides whether shareholders can use the revision right. | Must |
| **NFR-10** | The system shall process an institutional bulk or split submission within a time that supports efficient operation, without one failed `Ballot` blocking the others. | A bulk submission of 6,000 `VoteInstruction`s (WA-07) completes in ≤ 30 s (p95) and returns a per-`Ballot` result report. Each `Ballot` is audited individually. Injected failure of any `Ballot` leaves all others processed. | OC-A, OC-B | *Test:* performance test and failure-injection test. | T1.1b; S02-C02, S02-C04; QG1. Bulk voting is optional functionality (goal model T1.1b), so this NFR applies only if it is implemented. | Should |

### 4.3 Reliability

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-11** | The system shall be available for viewing and submitting `Ballot`s during the whole voting window. | Availability ≥ 99.9 % per voting window (≤ 20 min downtime in a 14-day window), from a synthetic probe every 60 s. In the last 2 h before each `Deadline` and in the live AGM phase, no single outage longer than 2 min. No planned maintenance in the voting window or in the 24 h before a `Deadline`. | OC-A to OC-C (24/7), WA-06 | *Test:* soak test (prototype: 72 h) with probing. *Analysis:* removal of single points of failure in the architecture. *Inspection:* release calendar. | S10-C02, S01-C01; QG1, QG5. An outage near the `Deadline` can disenfranchise shareholders. | Must |
| **NFR-12** | The system shall recover from the loss of a service or datastore without losing any acknowledged vote or audit record. | RPO = 0 for acknowledged `VoteInstruction`s and `AuditEntry`s; RTO ≤ 30 min from loss of the primary component to voting resumed; after recovery the `AuditTrail` hash chain verifies (NFR-19). | OC-F | *Test:* failure-injection drill under load (terminate primary datastore) and restore-from-backup drill; time and compare counts. | S10-C02 (*Failure Handling & Recovery*), S07-C01; QG5. | Must |
| **NFR-13** | The system shall change a `Ballot` or `Proxy` state only together with its `AuditEntry` (atomically), and shall report a failure instead. | In ≥ 1,000 forced `AuditEntry` write failures across UC-01 and UC-02 operations: 0 state changes persist without an `AuditEntry` and 0 `AuditEntry`s describe a state change that did not happen; the user sees an error with a retry option within 5 s; the `Ballot` is unchanged. | OC-F | *Test:* fault-injection test. | UC-01 7a; UC-02 10a; T4.3; S02-C03; QG5, QG6. "No vote without an audit entry." | Must |
| **NFR-14** | The system shall continue ballot, proxy and result operations when the external share-registry source is unreachable, using the stored record-date snapshot. | With the registry source disabled for ≥ 24 h within a voting window: 100 % of operations for shareholders in the loaded snapshot succeed and NFR-05 is still met. The snapshot is versioned and read-only during voting. | OC-F | *Test:* simulated registry outage. | UC-01 2b; R3.1, T3.1; S08-C01; QG1. The entitlement is fixed at the record date, so voting need not depend on a live external source. | Should |

### 4.4 Security

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-15** | The system shall authenticate every user and shall require a second authentication step for critical actions. | (a) 100 % of non-public pages and endpoints reject unauthenticated requests (automated crawl of the route inventory: 0 exceptions). (b) Step-up authentication (second factor or re-authentication) for 100 % of proxy delegations, revocations and vetoes. (c) Idle session timeout ≤ 15 min, absolute session lifetime ≤ 8 h. (d) After 5 failed log-ins within 10 min the account is throttled or locked for ≥ 15 min. | All contexts | *Test:* automated security test and route-inventory scan. | PIBA *Identity & Delegation Gateway*; UC-01 1a, 5c; UC-02 7, 7a; S01-C06, S02-C01. | Must |
| **NFR-16** | The system shall enforce role-based access control with least privilege for all roles. | The authorization matrix (roles: Shareholder, Representative, Board member, AGM Administrator, Legal/Compliance, `VoteScrutineer`, Developer/Operator × all operations, ≥ 40 operations) passes 100 % of positive and negative tests. No role other than the owner or the authorized `Representative` can create or alter a `VoteInstruction`. 0 horizontal escalation findings (reading another shareholder's `Ballot`) and 0 High/Critical vertical findings in a penetration test. | All contexts | *Test:* automated access-control matrix test and penetration test. *Inspection:* role model review. | UC-03 4b; S05 and S06 *candidate permissions*; S10 *Scope boundaries* (maintainers get no automatic access); S01-C06. | Must |
| **NFR-17** | The system shall protect data in transit and at rest. | 100 % of external connections use TLS ≥ 1.2 with no weak cipher suites (scanner grade A or better) and HSTS. Personal data, `Ballot` content and `AuditEntry`s are encrypted at rest (AES-256 or equivalent). Secret scan of the repository: 0 findings. Data hosted in the EU/EEA (WA-11). | All contexts | *Test:* TLS scan, secret scan. *Inspection:* storage and key configuration. | S01-C06, S08-C01 ("securely communicated"); QG7. | Must |
| **NFR-18** | The system shall keep individual voting choices and provisional results confidential from roles that do not need them. | (a) 0 responses to AGM Administrator, Board, Legal/Compliance or Developer roles disclose an individual's `VoteInstruction` choice outside an approved, justified access (access test plus API fuzzing). (b) Before certification, 0 responses to Shareholder, `Representative`, Board member and AGM Administrator roles contain provisional tallies (UC-03 4a). (c) The identity of a shareholder who filed a veto is visible only to AGM Administrators (UC-03 5a). (d) 100 % of justified accesses to individual choices are logged with who, when and why. | OC-A to OC-D | *Test:* access test and data-flow review. *Inspection:* sampled access log. | UC-03 4a, 5a; S01-C06; S05 conflict *Operational visibility vs. confidentiality*; S06-C03, S07-C01 conflicts; QG7. | Must |
| **NFR-19** | The system shall keep the `AuditTrail` append-only and tamper-evident. | Hash-chained `AuditEntry`s. An integrity check detects 100 % of ≥ 100 injected tampering cases (modification, deletion, insertion, reordering), including cases made with administrative database access. Verifying a full meeting trail (≥ 1,000,000 entries) takes ≤ 15 min. The chain head hash is exported to an independent location at voting close and at certification. Retention: WA-09. | OC-A to OC-D | *Test:* tamper tests and timed verification. *Inspection:* export configuration. | PIBA *Security & Auditability*; T4.3; domain `AuditEntry`; S06-C03, S07-C01; QG6. | Must |
| **NFR-20** | The system shall record every vote, proxy and veto event with the information needed to determine who acted, when and under what authority. | 100 % of ≥ 1,000 sampled `AuditEntry`s contain: acting `Party`, represented shareholder (if any), `Proxy` reference, resolution, action and version, UTC timestamp (ms), outcome (accepted or rejected with reason), previous hash. Rejected attempts are logged too. The full history of a shareholder and resolution is retrievable in ≤ 10 s (p95) by an authorized role. | OC-A to OC-D | *Test:* sampled schema check and timed query. | UC-01 postconditions; UC-02 postconditions, R3; S02-C03; QG6. | Must |
| **NFR-21** | The system shall export the evidence needed to verify and review a meeting to authorized roles. | A complete evidence package (`AuditTrail`, `VoteInstruction` versions, a hash of the `Holding` snapshot, the configured voting conditions, the tally) is exported in machine-readable form (JSON or CSV) with a hash manifest in ≤ 10 min at WA-01 scale. Only authorized verification and compliance roles can export; every export is audited. The export alone suffices for the independent recount of NFR-02. | OC-D | *Test:* timed export and recount. *Inspection:* access rules. | T4.4; S07-C01, S06-C03, S05-C06; QG6. Supports the conflict *Verification evidence vs. confidentiality* by proportionate access. | Should |
| **NFR-22** | The system shall resist common attacks and shall be free of known serious vulnerabilities at release. | Before each release: 0 open High/Critical findings (CVSS ≥ 7.0) from static analysis, dependency scan and dynamic scan. ≥ 95 % of the applicable OWASP ASVS Level 2 requirements pass, the remainder with a documented justification. Rate limiting on authentication and submission endpoints. | OC-G; OC-A to OC-C | *Test:* SAST, SCA, DAST in CI; peer penetration test of UC-01 to UC-03 before the prototype is accepted. *Inspection:* ASVS checklist. | PIBA *Security*; S10 *Secure Development & Maintenance*, S01-C06; S09 trustworthiness. | Must |
| **NFR-23** | The system shall process personal data in compliance with data-protection law (data minimisation, retention, data-subject access) without breaking the integrity of the `AuditTrail`. | (a) The personal-data inventory lists a purpose for 100 % of stored attributes. (b) Retention periods per data category are defined and enforced: in a test, expired personal data is deleted or anonymised within 24 h. (c) A data-subject export is produced by the system in ≤ 10 min (legal response period: 1 month). (d) `AuditEntry`s reference `Party`s by pseudonymous identifier. Erasing a person's identity record leaves the hash chain valid (test). | OC-A to OC-D; WA-09, WA-11 | *Inspection:* data inventory and retention review. *Test:* deletion, export and chain-validity tests. | S01-C06; S06 conflict *Compliance evidence vs. privacy*; S08 (data minimisation); QG7. Legal basis (GDPR, applicable company law) to be confirmed in Task 3. | Must |
| **NFR-24** | The system shall not transmit personal data or voting data to external AI services (including OpenRouter), and development and test environments shall use synthetic data only. | 0 outbound requests to OpenRouter or other external AI endpoints contain personal or voting data over a corpus of ≥ 100 queries seeded with synthetic personal identifiers (egress log or proxy inspection). 0 real personal data in the repository and in test environments (data scan). Only document text approved for publication may be sent. | OC-A to OC-G | *Test:* egress inspection and data scan. *Inspection:* code review of AI integration points. | Course constraint (Sheet 1 Task 1, Sheet 2 Task 1); S01 *Extra information*, S06 *AI-related considerations*, S09. | Must |

### 4.5 Compatibility

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-25** | The system shall import record-date shareholder and holding data from a documented, versioned structured format and shall validate it completely before use. | Format (e.g. CSV or JSON) with a published schema. 100 % of schema-violating records are rejected with a per-record error report; imports are atomic (0 partially applied imports). A WA-01 import (50,000 shareholders, ≥ 100,000 holdings) completes in ≤ 5 min. Every import is logged (source, time, file hash, record counts). A file with a wrong checksum or signature is rejected in 100 % of tests. | OC-E | *Test:* import tests with valid, invalid and tampered files; timed import. | R3.1, T3.1; S08-C01, S05-C03; QG5. The exchange mechanism with S08 is not yet fixed (S08 *Scope boundaries*); this NFR constrains whichever is chosen. | Should |
| **NFR-26** | The system shall work on current mainstream browsers and on mobile devices. | The UC-01 to UC-03 functional test suite passes 100 % (0 blocker defects) on the latest two major versions of Chrome, Firefox, Safari and Edge, and on iOS Safari and Android Chrome. Layouts are usable down to 360 px width. | OC-A to OC-D; WA-10 | *Test:* cross-browser automated tests plus manual device check. | S01-C01 (accessible participation); S09 (accessible to intended users); QG2. | Must |

### 4.6 Interaction capability (usability)

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-27** | A first-time individual shareholder shall be able to cast and confirm votes without training or help. | In a moderated usability test with ≥ 10 participants representing lay shareholders: ≥ 90 % complete "vote on all resolutions and see the confirmation" unaided within 5 min; mean System Usability Scale (SUS) score ≥ 75. | OC-A; WA-10 | *Test:* moderated usability test with a task script. | S01-C01; QG2; product vision "Ease" (S09); T1.1a. | Must |
| **NFR-28** | The system shall let users work with few interaction steps, and individual workflows shall not be burdened by institutional tools. | Revising a vote on one resolution takes ≤ 3 interactions from the `Ballot` view (excluding authentication); voting on N resolutions takes ≤ N + 3 interactions; a `Representative` switches between represented shareholders in ≤ 2 interactions. The individual shareholder's ballot page shows no institutional functions (bulk, split). | OC-A, OC-B | *Inspection:* task analysis counting interactions. *Demonstration:* UI review. | S01-C04, S02-C04, S03 (*Multi-shareholder representation*); QG1, QG2. Conflict *Advanced functionality vs. simplicity* (S01 vs. S02). | Should |
| **NFR-29** | The system shall be accessible to users with disabilities. | All shareholder- and `Representative`-facing pages conform to WCAG 2.2 Level AA: 0 critical or serious violations in an automated scan (e.g. axe-core) of all pages; 100 % pass in a manual keyboard-only and screen-reader walkthrough of the main flows of UC-01 to UC-03; text contrast ≥ 4.5 : 1. | OC-A to OC-D | *Test:* automated scan. *Demonstration:* manual walkthrough. | S01-C01 (accessible participation); S09. Whether accessibility law applies to GOSPL is to be confirmed in Task 3. | Should |
| **NFR-30** | The system shall protect users from input errors and shall preserve work when a session expires. | (a) 100 % of `Ballot` submissions show a summary of the chosen options and need an explicit confirmation; delegation, revocation and veto also need explicit confirmation. (b) In ≥ 50 test cases, unsaved choices are restored after session expiry (up to 30 min earlier) and re-authentication. (c) The confirmation shows the version reference of the stored `VoteInstruction`. | OC-A to OC-C | *Test:* UI automation and session-expiry tests. *Inspection:* UI review. | UC-01 4a, 5c, postconditions; UC-02 7; S01-C05; QG2, QG5. | Must |
| **NFR-31** | The system shall explain every rejection in plain language with the reason and the next step. | 100 % of the rejection reasons in the alternative flows of UC-01 to UC-03 (≥ 20, e.g. deadline passed, zero entitlement, proxy conflict, ineligible `Representative`) have a message stating cause, consequence and next step. ≥ 90 % of test users correctly state reason and next action in the usability test. | OC-A to OC-C | *Inspection:* message catalogue against the use-case flow list. *Test:* usability test. | UC-01 2a, 5a, 5b; UC-02 3a, 3b, 6a; S01-C01; QG2. Rejections are often legally caused, so users need to understand them. | Should |
| **NFR-32** | The user interface shall support English, and Finnish if the Kesko reference case is used with Finnish-speaking users. | English UI complete; Finnish UI provided for 100 % of strings when selected. 100 % of user-visible strings are externalized (static check: 0 hard-coded strings). Language switch in ≤ 2 interactions. Deadline notices have identical content in both languages (review). | OC-A to OC-D | *Inspection:* static check and bilingual review. | S01-C01; Kesko as a Finnish company (reference case). Language needs are an assumption (Section 7). | Should |

### 4.7 Maintainability

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-33** | Voting conditions (votes per share of a `ShareClass`, `VetoRight` scope, required majorities, `Deadline`s, proxy rules) shall be changeable as configuration, not as code. | In a change-scenario exercise, adding a `ShareClass` with a new votes-per-share value and changing a majority threshold needs 0 source-code changes and ≤ 4 person-hours including the regression run; the NFR-01 and NFR-02 tests pass with the new configuration. | OC-E, OC-G | *Demonstration:* timed change scenario. *Test:* regression suite. | PIBA *Dynamic Rules & Weighting Engine*; S10 (*Modifiability*), S06-C02, S09-C02; QG4. Rules differ between companies and change with the law. | Must |
| **NFR-34** | The software shall be testable with automated tests, including all use-case flows. | Line coverage ≥ 80 % overall and branch coverage ≥ 90 % in the weighting, tally, deadline, proxy-validation and audit modules; 100 % of the alternative flows of UC-01 to UC-03 have ≥ 1 automated test; the CI pipeline runs all tests in ≤ 15 min and blocks the merge on failure. | OC-G | *Inspection:* coverage report and flow-to-test mapping. *Test:* CI run. | S10 (*Software Testability*), S07-C01; G4. | Should |
| **NFR-35** | The system shall be diagnosable without exposing sensitive data. | 100 % of requests and `AuditEntry`s carry a correlation ID. Structured logs contain 0 personal data and 0 individual vote choices (log scan for seeded values over a full test run). In a seeded-defect exercise (≥ 5 defects) a developer who did not write the code locates the cause from logs and metrics in ≤ 30 min (median). An alert is raised ≤ 2 min after an error rate > 1 % or an audit-atomicity failure (NFR-13). | OC-A to OC-D, OC-G | *Test:* log scan, alert test. *Demonstration:* defect-seeding exercise. | S10-C02 (*Monitoring & Diagnostics*), S01-C06, S05-C05. Conflict *Developer diagnosability vs. confidentiality*. | Should |
| **NFR-36** | The system shall be modular, with documented interface contracts. | 100 % of internal and external interfaces have a machine-readable contract (OpenAPI/AsyncAPI) covered by contract tests in CI. The architecture documentation maps the four PIBA components to modules. In a change-impact analysis of 3 sample changes (new voting condition, new tally rule, new notification type), each affects ≤ 1 component plus configuration. | OC-G (Sprint 2 design review) | *Inspection:* architecture and contract review. *Analysis:* change-impact analysis. | PIBA *Idea* and Sprint 2; S10 (*Modularity*, *Analysability*); S09-C02. | Should |

### 4.8 Flexibility (portability)

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-37** | The system shall scale to a larger shareholder base by adding resources, without design changes. | At 2× design load (100,000 eligible shareholders, 100 submissions/s) NFR-05, NFR-06 and NFR-09 are met by adding instances only (0 code or schema changes); throughput rises ≥ 1.7× when instances are doubled. | OC-B | *Test:* scaled load test. *Analysis:* if infeasible in the prototype, analysis of the architecture's scaling units. | WA-01; S09-C02 (sustainability); S10-C02. Applies to a company larger than the reference case. | Should |
| **NFR-38** | The system shall be deployable repeatably and reversibly. | A full system is deployed to a clean environment by one developer in ≤ 60 min using only the version-controlled artefacts and the README, with 0 manual database steps. Rollback to the previous release in ≤ 15 min. No deployment in a voting window except an emergency fix (see NFR-11). | OC-G | *Demonstration:* deployment on a fresh environment. | S10-C02, S09-C02; QG4. | Should |

### 4.9 Conditional requirements for the candidate AI assistant

These apply only if the AI-assisted resolution explanation proposed in S01 is implemented. The assistant is a candidate capability, not a committed feature.

| ID | Requirement | Fit criterion (measurable) | Operating context | Verification | Source & rationale | Prio |
|---|---|---|---|---|---|---|
| **NFR-39** | The AI assistant shall answer only from authorized resolution documents, cite its sources, and shall neither recommend how to vote nor make legal determinations. | On a test set of ≥ 50 questions, including ≥ 10 that ask for a vote recommendation or a legal determination: 100 % of answers cite ≥ 1 source passage or say that information is insufficient; 0 answers give a vote recommendation or a definitive legal statement; ≥ 90 % of factual answers are judged correct by two reviewers; 0 fabricated citations; p95 response time ≤ 10 s. | OC-A | *Test:* scripted question set with two independent reviewers. | S01-C03 and *Extra information*; S06 *AI-related considerations*; S09; QG2, QG4. AI output may be wrong or biased (Sheet 2 Task 9). | Could |
| **NFR-40** | The AI assistant shall stay within the project budget and shall not be required for core voting. | Cumulative external AI cost ≤ USD 20 (hard spending limit on the API key). With the AI service disabled or the budget exhausted, 100 % of UC-01 to UC-03 functions still work. | OC-A, OC-F | *Test:* disabled-service test. *Inspection:* key spending limit. | Course constraint (USD 20 OpenRouter credit); S09-C02. | Could |

---

## 5. Coverage of quality goals and stakeholder concerns

### 5.1 Quality goals of the goal model

| Quality goal | Description | NFRs |
|---|---|---|
| QG1 | Voting Flexibility | NFR-05, 06, 07, 09, 10, 11, 14, 28 |
| QG2 | Simplicity & Usability | NFR-06, 26 – 32, 39 |
| QG3 | Timely Result Finalization | NFR-03, 07, 08 |
| QG4 | Legal & Procedural Compliance | NFR-03, 33, 38, 39 |
| QG5 | Voting Accuracy & Integrity | NFR-01 – 04, 11 – 13, 19, 25, 30 |
| QG6 | Auditability & Transparency | NFR-13, 19, 20, 21 |
| QG7 | Confidentiality & Privacy | NFR-15 – 18, 23, 24, 35 |

### 5.2 Main stakeholder concerns

| Concern | NFRs |
|---|---|
| S01-C01 Accessible Participation | NFR-05, 06, 26 – 32 |
| S01-C02 Voting Rights | NFR-01 |
| S01-C04 Voting Flexibility | NFR-03, 05, 07, 28 |
| S01-C05 Voting Transparency | NFR-02, 04, 30 |
| S01-C06 Privacy & Security | NFR-15 – 18, 22 – 24, 35 |
| S02-C03 Accountability & Traceability | NFR-13, 19, 20 |
| S02-C04 Operational Efficiency | NFR-09, 10, 28 |
| S03-C03 Authorization Updates | NFR-07 |
| S05-C04/C06 Process control, Result management | NFR-03, 08 |
| S06-C02/C03 Voting rule and procedural compliance | NFR-03, 21, 23, 33 |
| S07-C01 Voting Integrity & Accuracy | NFR-01, 02, 12, 19 – 21 |
| S08-C01 Shareholder Information Exchange | NFR-14, 17, 25 |
| S09-C02 Product Quality & Sustainability | NFR-33 – 38, 40 |
| S10-C02 Software Quality & Technical Sustainability | NFR-11, 12, 33 – 38 |

The full traceability between goals, use cases, functional and non-functional requirements is maintained in `traceability/traceability-matrix.md` (Task 10).

---

## 6. Conflicts and trade-offs between requirements

| Conflict (stakeholders) | NFRs in tension | Resolution |
|---|---|---|
| Auditability vs. privacy (S06, S07 vs. S01 – S03) | NFR-19, 20, 21 vs. NFR-18, 23 | `AuditEntry`s hold pseudonymous references; identity is stored separately and can be erased without breaking the hash chain; evidence export and access to choices are role-restricted, justified and logged. |
| Voting flexibility vs. timely finalization (S01 – S03 vs. S05) | NFR-05, 07 vs. NFR-03, 08 | Revisions and revocations are effective immediately but only until the hard server-side `Deadline`; instructions already cast under a revoked `Proxy` remain valid until revised (UC-02 R3). |
| Simplicity vs. advanced institutional tools (S01 vs. S02) | NFR-27, 28 vs. NFR-10 | Institutional tools are separate from the individual ballot flow (NFR-28). |
| Operational visibility vs. confidentiality (S05 vs. S01 – S03) | NFR-18 vs. S05 monitoring needs | Dashboards show operational status only, not individual choices or provisional tallies. |
| Timely publication vs. thorough verification (S05 vs. S07) | NFR-08 vs. NFR-21 | Preliminary results are distinguished from certified results; only certified results are published to non-verifying roles. |
| Business priorities vs. technical sustainability (S09 vs. S10) | NFR-33 – 38 (mostly *Should*) vs. delivery pressure | Maintainability requirements may be scheduled, but *Must* requirements for security, correctness and reliability are never traded away (Section 2.3). |
| Performance and availability vs. cost (S09-C02) | NFR-09, 11, 37 vs. NFR-40 | Capacity targets are tied to WA-05; AI features are optional (*Could*) and capped in cost. |

---

## 7. Assumptions, open issues and revision triggers

### 7.1 Assumptions and items to validate (input to Task 9)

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

### 7.2 Revise this document when (Sheet 2, Task 8)

* The functional scope changes (new or removed use cases, e.g. bulk voting, AI assistant, proposal management).
* A workload assumption (WA-01 – WA-11) changes.
* Stakeholder priorities or concerns change, or validation (Task 9) contradicts an assumption.
* A feasibility constraint appears in the architecture (Sprint 2) or the prototype (Sprint 3).
* Requirement sources from Task 3 introduce legal or standards constraints (e.g. retention, accessibility).

### 7.3 Change history

| Version | Date | Description |
|---|---|---|
| 0.1 | 2026-12-09 | First draft of NFR-01 – NFR-40 derived from PIBA, goal model, stakeholder concerns, domain model and use cases UC-01 – UC-03. |
