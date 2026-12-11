# GOSPL Goal Model Specification (Volere Template)

**Project:** GOSPL – Shareholder Governance Platform  
**Specification Style:** [Volere](https://www.volere.org/templates/) Goal & Requirement Shell with verifiable *fit criteria*  
**Modeling Notation:** iStar 2.0 (runnable in [piStar v2.1.0](https://www.cin.ufpe.br/~jhcp/pistar/tool/))  
**Editable piStar Model:** [`goal-model.txt`](./goal-model.txt)  
**Deliverable:** Task 5 – Derive the Goal Model (`models/goal-model/goal-model.md`)  
**Rendered & Exported Diagrams:** [`goal-model.png`](./goal-model.png) · [`goal-model.pdf`](./goal-model.pdf)

---

## Diagram Overview

![GOSPL Goal Model](./goal-model.png)

### How to Run and Edit in piStar
1. Open the online [piStar v2.1.0 Tool](https://www.cin.ufpe.br/~jhcp/pistar/tool/).
2. Click **File → Load Model**, choose [`models/goal-model/goal-model.txt`](./goal-model.txt), and click **Load model**.
3. *(Optional)* Click **Options → Pixel-perfect links** to snap link endpoints tightly to node borders.
4. Click **File → Save Image** to export **PNG** or **SVG** (or **File → Save Model** after making edits).

### Visual Reading Guide (iStar 2.0 Notation)
* **System Boundary (`istar.Agent`):** All **81 elements** (`10` Goals, `55` Tasks, `1` Resource, `15` Quality Goals) and **232 links** reside inside the **`GOSPL Platform`** boundary (`actor-gospl`). Out-of-scope external activities (internal investor decision-making, statutory share-register operation, legal judgment/certification authority, and physical venue logistics) remain outside the platform boundary.
* **Node Shapes & Color Coding:**
  * **Rounded Pills (Goals, `G0`–`G7`, `G1.1`, `G1.2`):** Desired states of affairs. Core voting goals are shaded soft green (`#C3E6CB` / `#D4EDDA`); newly added institutional, security, proposal, and administration goals (`G1.2`, `G5`, `G6`, `G7`) are shaded soft sky-blue (`#D1ECF1`).
  * **Hexagons (Tasks, `T1.1a`–`T7.16`):** Concrete platform operationalizations that fulfill parent goals.
  * **Rectangle (Resource, `R3.1`):** Informational entity (`Share Registry Records`, `#D6EAF8`) required by both `T3.1` and `T3.5`.
  * **Curved Clouds (Quality Goals / Softgoals, `QG1`–`QG15`):** Operational and product qualities (`#FFF3CD` for task-linked softgoals; `#FDEBD0` on the bottom-right for system/lifecycle softgoals `QG12`–`QG14` motivated directly by product/developer sustainability concerns).
* **Link Types:**
  * **AND-refinement (`—|` crossbar at parent):** *Every* child sub-goal/task must be satisfied to fulfill the parent goal.
  * **OR-refinement (`▲` filled triangle at parent):** *At least one* alternative fulfills the parent goal.
  * **Needed-By (`●` filled circle at task):** The target task requires the connected resource (`R3.1 → T3.1` and `R3.1 → T3.5`).
  * **Contribution (`make`, `help`, `hurt` arrow to Quality Goal):** Qualitative strong positive (`make`, green), partial positive (`help`, blue), or partial negative trade-off (`hurt`, red dashed) impact on a Quality Goal. In the rendered diagram ([`goal-model.png`](./goal-model.png)), every contribution badge explicitly displays its originating element ID and polarity (e.g., `T3.3: make`, `T5.2: help`, `T7.15: hurt`) right near the target softgoal so readers never need to trace long lines across the canvas.

---

## 1. Volere Project Drivers & Specification Conventions

### 1.1 Purpose of the System (`G0`)
Traditional Annual General Meeting (AGM) voting processes restrict shareholder participation through early voting cutoffs, rigid power-of-attorney procedures, complex multi-class share weighting, veto rules, external ownership reconciliation delays, and fragmented compliance/administrative workflows. **GOSPL** addresses these drivers through a unified Shareholder Governance Platform that supports flexible advance and live voting, real-time scoped proxy delegation with change notifications, validated shareholder information exchange and understandable entitlements, independent result verification and compliant tallying, end-to-end security and personal data protection, structured proposal compliance and content preservation, and controlled, auditable AGM administration.

### 1.2 Volere Shell Conventions
To maintain seamless traceability with [non-functional.md](../../requirements/non-functional.md), every element in this Goal Model is specified with the following Volere attributes:

| Volere Attribute | Convention in This Specification |
|---|---|
| **ID & Type** | Unique hierarchical identifier: `Gx` / `Gx.y` (Goal), `Tx.y` (Task), `Rx.y` (Resource), `QGn` (Quality Goal). |
| **Refinement / Parent** | Authoritative `AND(...)` or `OR(...)` decomposition in `goal-model.txt`. |
| **Description** | Clear, unambiguous statement of the platform capability or quality objective within the `GOSPL Platform` boundary. |
| **Rationale & Source** | Originating PIBA problem/benefit/idea and stakeholder concern IDs (`S01`–`S10`). |
| **Operationalization** | Downstream Use Cases (`UC-01`–`UC-55`) or Non-Functional Requirements (`NFR-01`–`NFR-40`) realizing the goal/task. |
| **Fit Criterion** | Verifiable acceptance condition confirming structural completeness, rule enforcement, and absence of unauthorized side effects. |

---

## 2. Functional Goal Hierarchy (`G0` – `G7`)

### 2.1 Summary of Authoritative Goal Refinements

| Parent Goal | Refinement Type | Complete Child Expression | Node Count |
|---|---|---|---|
| **G0** | `AND` | `AND(G1, G2, G3, G4, G5, G6, G7)` | 7 main goals |
| **G1** | `AND` | `AND(G1.1, T1.2, G1.2, T1.6)` | 2 sub-goals, 2 tasks |
| **G1.1** | `OR` | `OR(T1.1a, T1.1b)` | 2 tasks |
| **G1.2** | `AND` | `AND(T1.3, T1.4, T1.5)` | 3 tasks |
| **G2** | `AND` | `AND(T2.1, T2.2, T2.3, T2.4, T2.5, T2.6)` | 6 tasks |
| **G3** | `AND` | `AND(T3.1, T3.2, T3.3, T3.4, T3.5, T3.6)` *(with `R3.1` needed by `T3.1` and `T3.5`)* | 6 tasks, 1 resource |
| **G4** | `AND` | `AND(T4.1, T4.2, T4.3, T4.4, T4.5, T4.6, T4.7, T4.8, T4.9, T4.10, T4.11)` | 11 tasks |
| **G5** | `AND` | `AND(T5.1, T5.2, T5.3)` | 3 tasks |
| **G6** | `AND` | `AND(T6.1, T6.2, T6.3, T6.4, T6.5, T6.6)` | 6 tasks |
| **G7** | `AND` | `AND(T7.1, T7.2, T7.3, T7.4, T7.5, T7.6, T7.7, T7.8, T7.9, T7.10, T7.11, T7.12, T7.13, T7.14, T7.15, T7.16)` | 16 tasks |

### 2.2 Volere Goal Specifications

| ID | Goal Name | Parent & Refinement | Volere Description & Scope | Rationale & Source | Fit Criterion (Acceptance Check) |
|---|---|---|---|---|---|
| **G0** | **Enable Flexible, Accurate & Compliant AGM Voting** | Root (`AND` → `G1`–`G7`) | Provide an integrated shareholder governance platform supporting flexible voting, real-time proxy delegation, validated and understandable entitlements, independent verification and compliant tallying, secure access and data protection, compliant proposal management, and controlled AGM administration. | PIBA Vision; `S09-C01` (*Ease, Accuracy, Validity*); `S01-C06`, `S04-C01`, `S05-C01` | All 7 primary functional branches (`G1`–`G7`) are AND-linked to `G0` inside `GOSPL Platform` with complete leaf task operationalizations. |
| **G1** | **Support Flexible Shareholder Voting** | `G0` (`AND` → `G1.1`, `T1.2`, `G1.2`, `T1.6`) | Enable individual and institutional shareholders (and authorized representatives) to cast, revise, confirm, and oversee voting activities across resolutions within permitted windows. | PIBA Problem/Benefit 1; `S01-C01`, `S01-C04`, `S01-C05`, `S02-C02`, `S02-C04` | Supports single-ballot and bulk/split casting (`G1.1`), recorded-vote confirmation (`T1.2`), faithful institutional instruction execution (`G1.2`), and consolidated institutional overview (`T1.6`). |
| **G1.1** | **Cast & Revise Votes Within Permitted Voting Periods** | `G1` (`OR` → `T1.1a`, `T1.1b`) | Enable eligible voters to submit and revise voting instructions during permitted advance voting and live AGM voting periods, subject to applicable deadlines and governance rules. | PIBA Benefit 1; `S01-C01`, `S01-C04`, `S02-C02`, `S02-C04`, `S03-C02` | Submissions within open windows succeed via single (`T1.1a`) or bulk/split (`T1.1b`) workflows; out-of-window revisions are deterministically rejected while preserving prior accepted votes. |
| **G1.2** | **Ensure Faithful Execution of Institutional Voting Instructions** | `G1` (`AND` → `T1.3`, `T1.4`, `T1.5`) | Enable institutional shareholders to record and assign externally determined voting decisions and ensure representatives execute binding instructions accurately within authorized voting entitlement. | `S02-C02`, `S02-C04`, `S03-C02` | Binding instructions are recorded (`T1.3`), representative submissions violating active instructions are blocked (`T1.4`), and execution status/discrepancies are verifiable (`T1.5`) without impersonating representatives. |
| **G2** | **Enable Real-Time Proxy Delegation** | `G0` (`AND` → `T2.1`–`T2.6`) | Allow shareholders to assign, scope, modify, validate, and revoke Power of Attorney in real time while giving representatives clear visibility and timely notifications of authorization/instruction updates. | PIBA Problem/Benefit 2 & Idea 1; `S01-C04`, `S02-C01`, `S03-C01`–`C03`, `S05-C03` | Scoped delegations can be created (`T2.1`), validated (`T2.2`), revoked (`T2.3`), updated/expired (`T2.4`), inspected independently (`T2.5`), and communicated with auditable notice evidence (`T2.6`). |
| **G3** | **Ensure Accurate and Understandable Voting Entitlement** | `G0` (`AND` → `T3.1`–`T3.6`) | Receive, validate, and reconcile external shareholder/custody records, establish immutable record-date snapshots, compute exact share-class weights, and clearly explain resolution-specific eligibility to voters. | PIBA Problem/Benefit 3 & Idea 2; `S01-C02`, `S05-C03`, `S08-C01` | External registry inputs (`R3.1`) are validated (`T3.5`) and reconciled (`T3.6`) before snapshot loading (`T3.1`), eligibility verification (`T3.2`), integer weight calculation (`T3.3`), and voter presentation (`T3.4`). |
| **G4** | **Ensure Compliant Tallying & Transparent Voting Results** | `G0` (`AND` → `T4.1`–`T4.11`) | Enforce veto rights and voting rules in tallying, maintain reconstructable audit and verification evidence, support independent scrutineer recount/discrepancy management, coordinate formal establishment, and publish certified outcomes. | PIBA Problem/Benefit 4 & Idea 4; `S01-C05`, `S02-C03`, `S05-C06`, `S06-C02`–`C03`, `S07-C01` | Versioned tallies (`T4.2`) respect veto rules (`T4.1`), link to immutable evidence (`T4.3`, `T4.4`, `T4.7`), incorporate independent scrutineer verification and findings (`T4.10`, `T4.11`) into non-self-certified establishment (`T4.8`), and expose confirmations/outcomes (`T4.5`, `T4.6`, `T4.9`). |
| **G5** | **Ensure Secure Access & Personal Data Protection** | `G0` (`AND` → `T5.1`–`T5.3`) | Ensure only authenticated and authorized actors access protected data or execute permitted operations, and handle all personal and exchanged registry data in compliance with data-protection rules. | `S01-C06`, `S08-C01` | Identity verification (`T5.1`) is separated from resource/operation authorization (`T5.2`, re-evaluated on authority changes), and personal data minimization/retention rules (`T5.3`) forbid sending personal data to external AI services (OpenRouter). |
| **G6** | **Manage Submitted Proposals for Shareholder Consideration** | `G0` (`AND` → `T6.1`–`T6.6`) | Support platform-side intake of prepared proposals and supporting documents, track submission status, manage immutable pre-publication versions, coordinate human legal compliance assessment and feedback, and preserve exact published content throughout voting. | `S04-C01`, `S04-C02`, `S06-C01` | `Proposal` intake (`T6.1`, `T6.2`) is separated from `Resolution` publication; pre-publication compliance review/feedback (`T6.5`, `T6.6`) and amendments (`T6.3`) bind to exact `ProposalVersion`s; published content cannot be edited in place (`T6.4`). |
| **G7** | **Enable Controlled and Efficient AGM Administration** | `G0` (`AND` → `T7.1`–`T7.16`) | Enable controlled meeting schedule maintenance, preparation organization, recording and compliance review of established voting conditions, material publication, eligibility/proxy review, session control, procedural compliance assessment, and exception/compliance-issue tracking. | `S05-C01`–`C05`, `S06-C02`, `S06-C03` | All 16 administrative and compliance-support tasks (`T7.1`–`T7.16`) operate strictly within externally established governance rules without granting administrators power to invent legal rules, edit proposal substance, alter holdings/votes, or self-certify results. |

---

## 3. Operational Task & Resource Specifications (`T1.1a` – `T7.16`, `R3.1`)

### 3.1 Branch G1 — Flexible Shareholder & Institutional Voting Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T1.1a** | Task (`G1.1` OR) | **Submit / Revise Single Ballot** | Allow an eligible individual shareholder or proxy representative to submit or revise a single ballot within an open voting window. | `UC-01` | `S01-C01`, `S01-C04` | Valid submission within deadline creates a new `VoteInstruction` version and audit entry; late submission is rejected without altering prior vote. |
| **T1.1b** | Task (`G1.1` OR) | **Execute Bulk & Split Voting** | Allow authorized institutional voters/representatives to submit or revise bulk ballots and permitted split allocations across multiple accounts/resolutions. | `UC-18` | `S02-C02`, `S02-C04` | Per-ballot validation and audit logging; failure of one ballot in a batch does not corrupt independent valid ballots. |
| **T1.2** | Task (`G1` AND) | **Confirm Recorded Votes** | Provide immediate, verifiable confirmation to the voter that submitted or revised voting instructions have been recorded. | `UC-01` | `S01-C05` | 100% of acknowledged ballot submissions return a retrievable confirmation matching the recorded `VoteInstruction` version. |
| **T1.3** | Task (`G1.2` AND) | **Record & Assign Voting Instructions** | Record, assign, and revise externally determined institutional voting decisions across resolutions/allocations, initiating permitted automatic vote revision and triggering representative change communication (`T2.6`). | `UC-17`, `UC-54` | `S02-C02`, `S02-C04`, `S03-C03` | Assigned instructions bind to specific allocations/versions, trigger auditable change notices (`T2.6`), and preserve prior accepted votes on failed automatic revision. |
| **T1.4** | Task (`G1.2` AND) | **Validate Instruction Compliance** | Verify that representative voting submissions and revisions comply with applicable binding shareholder instructions and allocation scope. | `UC-19` | `S02-C02`, `S02-C04`, `S03-C02` | 0 representative submissions contradicting an active binding `AssignedVotingInstruction` are accepted. |
| **T1.5** | Task (`G1.2` AND) | **Verify Voting Instruction Execution** | Compare assigned institutional voting instructions against accepted ballot submissions and expose authorized execution status and discrepancies. | `UC-20` | `S02-C02`, `S02-C04` | Discrepancies or pending executions are accurately reported per resolution and allocation to authorized institutional actors. |
| **T1.6** | Task (`G1` AND) | **Provide Institutional Voting Activity Overview** | Provide authorized institutional actors a consolidated overview of resolutions, representatives, instructions, allocations, and execution status. | `UC-23` | `S02-C04` | Displays only authorized institutional scope without leaking other shareholders' confidential holdings or votes. |

### 3.2 Branch G2 — Real-Time Proxy Delegation & Notification Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T2.1** | Task (`G2` AND) | **Assign Scoped Power of Attorney** | Enable eligible shareholders to designate a proxy representative with explicit meeting, resolution, and validity scope, reusing `T2.6` to communicate newly granted authority. | `UC-02`, `UC-54` | PIBA Idea 1; `S02-C01`, `S03-C03` | Creates a versioned `Proxy` record restricted to the shareholder's entitled scope, logs an `AuditEntry`, and triggers representative notification (`T2.6`). |
| **T2.2** | Task (`G2` AND) | **Validate Delegation Authority** | Verify effective proxy scope, non-revocation, validity window, and consistency with established voting conditions (`S06-C02`) before accepting delegated actions and during administrative reviews. | `UC-02`, `UC-06`, `UC-35` | `S02-C01`, `S03-C02`, `S05-C03`, `S06-C02` | Unauthorized, expired, conflicting, or revoked delegations are deterministically blocked from casting votes. |
| **T2.3** | Task (`G2` AND) | **Revoke Delegation & Notify Proxy** | Allow shareholders to revoke active proxy delegations in real time before the deadline and trigger `T2.6` revocation communication to the affected representative. | `UC-02`, `UC-54` | PIBA Benefit 2; `S03-C03` | Subsequent voting attempts by the revoked proxy are immediately rejected (`NFR-07`) regardless of notification delivery latency. |
| **T2.4** | Task (`G2` AND) | **Manage Delegation Scope & Validity** | Allow authorized shareholders to inspect and modify resolution scope and validity of existing delegations, enforcing automatic expiry and triggering `T2.6` change notices. | `UC-16`, `UC-54` | `S02-C01`, `S02-C04`, `S03-C01`, `S03-C03` | Scope/validity updates create traceable `ProxyVersion`s, emit change notices (`T2.6`), and cease authority upon expiry. |
| **T2.5** | Task (`G2` AND) | **Present Received Voting Authorizations** | Allow representatives to inspect represented shareholders, delegated power/allocations, resolution scope, validity, restrictions, and applicable instructions directly from authoritative state (independent of `T2.6` notice delivery). | `UC-14`, `UC-24` | `S01-C04`, `S02-C04`, `S03-C01`–`C03` | Clearly distinguishes delegated authority from binding voting instructions and always reflects live authoritative status even if a notice is unread. |
| **T2.6** | Task (`G2` AND) | **Communicate Authorization and Voting Instruction Changes** | Communicate grant, modification, expiry, or revocation of proxy authorizations and assigned voting instructions to affected representatives, recording source, effective status, and communication evidence. | `UC-54`, `UC-55` | `S03-C03` | Every authority/instruction change generates an auditable `DM-AuthorizationNotification` record; notifications inform recipients but never independently confer or delay effective authority (`OD-025`). |

### 3.3 Branch G3 — Shareholder Information Exchange & Voting Entitlement Tasks (`+ R3.1`)

| ID | Type & Parent | Name | Volere Task / Resource Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T3.1** | Task (`G3` AND) | **Load Shareholding & Ownership Data** | Establish immutable, versioned record-date snapshots (`DM-RecordDateSnapshot`) strictly from validated and accepted `R3.1` shareholder information inputs (`T3.5`/`T3.6`). | `UC-05`, `UC-33` | `S01-C02`, `S05-C03`, `S08-C01` | Snapshot creation requires validated source provenance; unaccepted or malformed exchange payloads never overwrite established snapshots. |
| **R3.1** | Resource (`T3.1`, `T3.5`) | **Share Registry Records** | External authoritative share-register and custody ownership/representation records supplied by registry/custody providers, needed by both `T3.5` (intake validation) and `T3.1` (snapshot loading). | `UC-33`, `UC-52` | PIBA Idea 2; `S08-C01` | Linked via `istar.NeededByLink` to `T3.1` and `T3.5`; platform treats registry records as external authoritative input and never edits shareholdings directly. |
| **T3.2** | Task (`G3` AND) | **Verify Shareholder Eligibility** | Evaluate shareholder participation and resolution-specific voting eligibility against accepted snapshots and established voting conditions (`S06-C02`), distinguishing *eligible*, *ineligible*, and *unresolved*. | `UC-01`, `UC-34` | `S01-C02`, `S05-C03`, `S06-C02`, `S08-C01` | Missing, disputed, or unverified records are flagged *unresolved* (never silently rendered as zero entitlement). |
| **T3.3** | Task (`G3` AND) | **Compute Share-Class Weighted Votes** | Calculate exact share-class weighted voting power per holding/allocation using integer arithmetic bound to accepted snapshot and established condition-set versions (`S06-C02`). | `UC-05`, `UC-34` | PIBA Benefit 3; `S01-C02`, `S05-C03`, `S06-C02` | 0 deviations against an independent integer reference oracle across all share classes (`NFR-01`). |
| **T3.4** | Task (`G3` AND) | **Present Voting Entitlement & Eligible Resolutions** | Present shareholders a read-only view of their voting power, calculation basis, voting rights, and resolution-specific eligibility/restrictions (including prior to session opening when confirmed). | `UC-01`, `UC-14` | `S01-C02`, `S03-C01` | Displays exact formula basis and per-resolution eligibility status without requiring the voter to initiate ballot submission. |
| **T3.5** | Task (`G3` AND) | **Receive and Validate Shareholder Information** | Receive external shareholding and representation payloads from `R3.1` and validate source authenticity, scope, schema integrity, completeness, applicability, and freshness via authorized procedures. | `UC-52` | `S08-C01` | Invalid, stale, or unauthenticated payloads are quarantined with audit evidence before reaching `T3.1` snapshot derivation. |
| **T3.6** | Task (`G3` AND) | **Reconcile Shareholder Information Discrepancies and Updates** | Record ownership/custody exchange discrepancies, authoritative clarifications, impact assessments, and permitted dispositions (`DM-ShareholderInformationReconciliation`). | `UC-53` | `S08-C01` | Discrepancies and post-snapshot updates are tracked explicitly without silently migrating or overwriting already-established entitlements or votes (`OD-024`). |

### 3.4 Branch G4 — Veto Enforcement, Tallying, Independent Verification & Result Publication Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T4.1** | Task (`G4` AND) | **Validate Veto Eligibility & Window** | Verify that a veto action is submitted only by a shareholder/class holding veto rights under established voting conditions (`S06-C02`) and within the active veto window. | `UC-01`, `UC-03` | PIBA Problem/Benefit 4; `S06-C02` | Unauthorized or post-deadline veto submissions are rejected with 0 effect on tally state (`NFR-03`). |
| **T4.2** | Task (`G4` AND) | **Apply Veto & Rules in Tally** | Compute deterministic, versioned preliminary tallies and `VoteCountingRecord`s applying share-class weights, established voting rules (`S06-C02`), and valid vetoes. | `UC-03`, `UC-11`, `UC-41` | PIBA Idea 2; `S01-C05`, `S05-C06`, `S06-C02` | Repeated tally runs and independent recounts from exported evidence differ by 0 votes (`NFR-02`). |
| **T4.3** | Task (`G4` AND) | **Log Immutable Audit Trail** | Record append-only, tamper-evident, reconstructable `AuditEntry` records for all voting, delegation, instruction, proposal, compliance, session, exception, verification, and result events. | `UC-01`, `UC-02`, `UC-21` | PIBA Idea 4; `S01-C06`, `S02-C03`, `S06-C03`, `S07-C01` | Every state-changing governance event records actor, authority, affected rights, timestamp, sequence, and outcome; if audit write fails, state change aborts. |
| **T4.4** | Task (`G4` AND) | **Provide Evidence for Verification** | Provide version-exact, role-scoped counting and procedural audit evidence to Voting Scrutineers (`S07`) and Compliance Officers (`S06`). | `UC-03`, `UC-11`–`13`, `UC-42`, `UC-48`, `UC-51` | `S01-C05`–`C06`, `S02-C03`, `S05-C06`, `S06-C03`, `S07-C01` | Evidence package enables deterministic independent recount and procedural assessment while enforcing strict least-privilege access (`T5.2`). |
| **T4.5** | Task (`G4` AND) | **Confirm Counted Votes** | Provide authorized voters confirmation of how their effective voting instructions were treated in the tally linked to the certified result. | `UC-03` | `S01-C05`, `S01-C06` | Voter can verify inclusion/treatment of their own effective ballot without viewing any other voter's choices. |
| **T4.6** | Task (`G4` AND) | **Provide Certified Voting Outcomes** | Provide authorized actors read access to formally established resolution outcomes (weighted totals, veto impact, certification metadata) once released. | `UC-03` | `S01-C05`–`C06`, `S02-C03`, `S05-C06` | Only formally certified and released outcomes are presented as final; uncertified tallies are never exposed to general voters. |
| **T4.7** | Task (`G4` AND) | **Provide Authorized Voting Activity History** | Allow authorized shareholders/institutions to retrieve, inspect, and export historical evidence of how their voting rights were exercised over time. | `UC-22` | `S02-C03` | Export includes choices, power, actor, authority basis, timestamps, and outcomes scoped strictly to the requester's entitlement. |
| **T4.8** | Task (`G4` AND) | **Coordinate Result Verification and Formal Establishment** | Coordinate formal result establishment (`DM-ResultVerificationRecord`) incorporating independent scrutineer findings (`T4.10`, `T4.11`) per outcome version. | `UC-42` | `S05-C06`, `S07-C01` | Enforces separation of duties: administrative coordinators cannot self-certify outcomes or bypass unresolved mandatory verification discrepancies. |
| **T4.9** | Task (`G4` AND) | **Publish Authorized Voting Outcomes** | Release formally established voting outcomes (`DM-ResultPublication`) to authorized recipient audiences according to governance rules. | `UC-43` | `S05-C06` | Publication requires a valid verification record for the exact outcome version and logs an immutable release audit entry. |
| **T4.10** | Task (`G4` AND) | **Independently Verify Voting Records and Calculated Results** | Enable Voting Scrutineers (`S07`) to independently inspect scoped voting records, recompute tallies against rules/vetoes, and assess accuracy per outcome version. | `UC-11`, `UC-12`, `UC-13`, `UC-51` | `S07-C01` | Scrutineer verification operates read-only on exact counting-record versions without altering underlying ballots or tallies. |
| **T4.11** | Task (`G4` AND) | **Manage Verification Findings and Discrepancies** | Record independent scrutineer verification conclusions, identified counting discrepancies, and reconciliation statuses (`DM-VerificationFinding`) linked to exact tally versions. | `UC-12`, `UC-51` | `S07-C01` | Unresolved mandatory verification discrepancies block formal certification/release (`T4.8`, `T4.9`) and preserve full audit history. |

### 3.5 Branch G5 — Security & Personal Data Protection Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T5.1** | Task (`G5` AND) | **Authenticate Actors** | Verify the identity of every human or institutional actor accessing protected platform functionality before establishing an authenticated session. | `UC-04` | `S01-C06` | Unauthenticated requests to protected endpoints are rejected; authentication never implicitly grants resource authorization. |
| **T5.2** | Task (`G5` AND) | **Enforce Access Permissions** | Enforce resource- and operation-specific authorization across all viewing and state-changing actions, re-evaluating authority at acceptance time. | `UC-15` | `S01-C06`, `S02-C01`, `S02-C03`, `S03-C01`–`C02`, `S04`–`S07` | 0 unauthorized reads or mutations succeed across principal, proxy, Board, legal counsel, scrutineer, or administrator boundaries. |
| **T5.3** | Task (`G5` AND) | **Enforce Personal Data Protection Rules** | Apply data minimization, purpose limitation, disclosure restrictions, retention rules, external-exchange privacy safeguards (`S08-C01`), and external-AI prohibition. | *Cross-cutting policy (UC pending)* | `S01-C06`, `S08-C01` | Personal and registry data are minimized in views/exports/diagnostics, and 0 bytes of personal shareholder data are transmitted to OpenRouter or unauthorized third parties. |

### 3.6 Branch G6 — Proposal Submission, Compliance Review & Content Integrity Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T6.1** | Task (`G6` AND) | **Submit Prepared Proposals and Supporting Documentation** | Enable authorized Board actors or entitled proposers to submit prepared proposals with zero or more supporting documents (`DM-Proposal`, `DM-SupportingDocument`). | `UC-25` | `S04-C01` | Intake records immutable initial `ProposalVersion` without automatically publishing to the AGM agenda or creating a `Resolution`. |
| **T6.2** | Task (`G6` AND) | **Present Proposal Submission Status** | Present authorized proposers with the current intake, compliance review, version, and administrative handling status of their submitted proposals. | `UC-26` | `S04-C01` | Status view reflects current version-specific state and restricts pre-publication visibility to authorized actors. |
| **T6.3** | Task (`G6` AND) | **Manage Authorized Proposal Versions** | Record permitted pre-publication proposal amendments as new immutable `ProposalVersion` snapshots (exact title, text, and fixed document set). | `UC-26`, `UC-27` | `S04-C02` | Prior accepted `ProposalVersion` records are never overwritten; compliance review evidence remains strictly version-specific. |
| **T6.4** | Task (`G6` AND) | **Preserve Published Proposal Content Throughout Voting** | Freeze published proposal content and attachments throughout voting, binding resolutions, ballots, instructions, and outcomes to the published version. | `UC-01`, `UC-03`, `UC-17`–`UC-19`, `UC-25`, `UC-27` | `S04-C02` | In-place post-publication edits or document swaps are rejected; accepted votes/instructions are never silently migrated to altered text. |
| **T6.5** | Task (`G6` AND) | **Assess Proposal Compliance and Record Findings** | Enable authorized Legal Counsel / Compliance Officers (`S06`) to assess an exact `ProposalVersion` and its fixed supporting documents against applicable legal/procedural rules and record structured findings (`DM-ProposalComplianceAssessment`). | `UC-44` | `S06-C01` | Assessment binds to an exact `ProposalVersion` (never auto-transferring to later amended versions) and performs no automated legal judgment (`OD-019`). |
| **T6.6** | Task (`G6` AND) | **Coordinate Proposal Review Feedback and Amendments** | Communicate permitted compliance review feedback to authorized proposers, request pre-publication amendments (`T6.3`), and track responses through reassessment (`T6.5`). | `UC-45` | `S06-C01` | Feedback and amendment requests preserve version lineage and block publication (`T7.5`) while mandatory compliance findings remain unresolved. |

### 3.7 Branch G7 — AGM Administration, Voting-Rule Compliance, Session Control & Exception Tasks

| ID | Type & Parent | Name | Volere Task Specification | Operationalizing UCs | Source | Fit Criterion |
|---|---|---|---|---|---|---|
| **T7.1** | Task (`G7` AND) | **Establish and Maintain AGM Records and Schedules** | Create and maintain `AnnualGeneralMeeting` master records and milestone dates/deadlines within permitted lifecycle states. | `UC-28` | `S05-C01` | Schedule updates obey governance constraints (no arbitrary alteration of locked/published deadlines) and are fully audited. |
| **T7.2** | Task (`G7` AND) | **Organize AGM Preparation** | Organize draft agenda items, associate exact `ProposalVersion` and permitted documents, and flag missing compliance approvals or configurations. | `UC-29` | `S05-C01`, `S05-C02` | Flags incomplete prerequisites accurately; never performs substantive text edits or unauthorized publication. |
| **T7.3** | Task (`G7` AND) | **Present AGM Administration Overview** | Provide authorized administrators/compliance roles a consolidated read-only overview of preparation readiness, session progression, result processing, operational exceptions, and procedural compliance issue status. | `UC-30` | `S05-C01`, `S05-C04`–`C06`, `S06-C03` | Exposes aggregate operational and compliance-issue metrics without disclosing individual voter ballot choices. |
| **T7.4** | Task (`G7` AND) | **Configure Established Voting Conditions** | Configure operational resolution voting parameters (`DM-VotingConfiguration`) strictly against human-established voting condition-set versions (`T7.13`). | `UC-31` | `S05-C02`, `S06-C02` | Rejects operational configurations referencing unestablished, incomplete, or contradictory voting condition sets. |
| **T7.5** | Task (`G7` AND) | **Publish Authorized Voting Materials** | Publish authorized resolutions, linked `ProposalVersion`, supporting documents, and `VotingConfiguration` (`DM-VotingPublication`) after verifying mandatory proposal/configuration compliance review prerequisites (`T6.5`, `T7.14`). | `UC-32` | `S05-C02`, `S06-C02` | Missing or unknown-applicability compliance review evidence blocks publication (`OD-019`, `OD-020`); publication does not prematurely open voting. |
| **T7.6** | Task (`G7` AND) | **Review and Establish Shareholder Eligibility Information** | Coordinate record-date snapshot derivation from validated inputs (`T3.5`/`T3.6`) and review shareholder eligibility readiness and unresolved anomalies. | `UC-33`, `UC-34` | `S05-C03`, `S08-C01` | Administrators can verify snapshot derivation and flag anomalies but cannot manually fabricate or override shareholdings. |
| **T7.7** | Task (`G7` AND) | **Review Representative Authorizations and Authority Conflicts** | Inspect representative authorizations, external representation evidence (`S08-C01`), and detected authority conflicts in read-only mode. | `UC-35` | `S05-C03`, `S08-C01` | External representation evidence does not automatically grant proxy authority; administrators cannot grant or alter shareholder proxies. |
| **T7.8** | Task (`G7` AND) | **Open Voting Sessions Under Established Conditions** | Open resolution/meeting voting sessions (`DM-VotingSession`) once publication, configuration review, eligibility, and schedule preconditions hold. | `UC-36` | `S05-C04` | Session opening fails safely if mandatory publication or reviewed configuration prerequisites are missing; transition is logged. |
| **T7.9** | Task (`G7` AND) | **Close Voting Sessions Under Established Conditions** | Close active voting sessions deterministically according to authoritative deadline rules and transition resolutions into tally readiness. | `UC-37` | `S05-C04` | Server-clock deadline cutoff stops late submissions immediately (`NFR-03`) even if administrative closure logging experiences delay. |
| **T7.10** | Task (`G7` AND) | **Identify and Record Operational Exceptions** | Detect or intake operational issues, data inconsistencies, and disruptions as structured `DM-OperationalException` records with audit provenance. | `UC-38` | `S05-C05` | Every recorded exception captures classification, timestamp, affected scope, and audit entry without exposing raw ballot secrets. |
| **T7.11** | Task (`G7` AND) | **Investigate and Escalate Operational Exceptions** | Support authorized investigation of recorded exceptions and structured escalation to responsible legal, governance, or technical authorities. | `UC-39` | `S05-C05` | Escalation updates responsibility, age, and evidence trail under strict role permissions (`T5.2`). |
| **T7.12** | Task (`G7` AND) | **Coordinate and Verify Exception Resolution** | Record authorized remediation actions, coordinate related compliance-issue dispositions (`T7.16`), and formally close resolved operational exceptions. | `UC-40` | `S05-C05`, `S06-C03` | Exception closure requires verified disposition evidence and grants no generic bypass of voting, deadline, or tally rules. |
| **T7.13** | Task (`G7` AND) | **Record and Maintain Established Voting Conditions** | Record human-established statutory and articles-of-association voting conditions, legal sources, applicability, effective periods, and separate authority evidence (`DM-EstablishedVotingConditionSet`). | `UC-46` | `S06-C02` | Each condition set is immutable once versioned and carries explicit source provenance and effective authority metadata (`OD-020`). |
| **T7.14** | Task (`G7` AND) | **Review Operational Voting Configurations Against Established Conditions** | Enable `S06` compliance officers to assess an operational `VotingConfiguration` version against an exact established condition-set version (`T7.13`) and record findings. | `UC-47` | `S06-C02` | Review conclusions bind strictly to exact configuration and condition-set versions; non-compliant configurations cannot be published (`T7.5`). |
| **T7.15** | Task (`G7` AND) | **Assess Procedural Compliance** | Enable `S06` compliance officers to inspect permitted procedural evidence (`T4.4`) across AGM preparation, voting, delegation, session control, and counting to assess compliance (`DM-ProceduralComplianceAssessment`). | `UC-48`, `UC-49` | `S06-C03` | Read-only compliance assessment preserves ballot secrecy restrictions while linking findings to exact audited governance events. |
| **T7.16** | Task (`G7` AND) | **Track Compliance Issues and Verify Disposition** | Record identified procedural compliance deviations (`DM-ComplianceIssue`), track escalation and corrective actions, and verify authorized disposition prior to closure. | `UC-48`, `UC-50` | `S06-C03` | Open mandatory compliance issues surface in governance overviews and require designated disposition authority (`OD-021`) to close. |

---

## 4. Quality Goals / Softgoals (`QG1` – `QG15`)

| ID | Quality Goal | ISO/IEC 25010 Characteristic | Volere Quality Definition & Scope | Motivating Concerns | Linked NFRs / Fit Criteria |
|---|---|---|---|---|---|
| **QG1** | **Voting Flexibility** | Interaction Capability / Performance Efficiency | Enable voters to cast, revise, and delegate voting rights freely up to the applicable deadline across advance and live phases. | PIBA Benefits 1 & 2; `S01-C04`, `S09-C01` | `NFR-05`, `NFR-07`, `NFR-09`, `NFR-10` |
| **QG2** | **Simplicity & Usability** | Interaction Capability (Usability) | Keep voting, entitlement inspection, notifications, and role-specific overviews clear, accessible, and low-error. | `S01-C01`, `S03-C03`, `S09-C01` (*Ease*) | `NFR-06`, `NFR-27`–`NFR-32` |
| **QG3** | **Timely Result Finalization** | Performance Efficiency (Time Behaviour) | Minimize delay between voting session closure, preliminary tallying, independent verification, and authorized result publication. | `S05-C04`, `S05-C06` | `NFR-08` |
| **QG4** | **Legal & Procedural Compliance** | Security / Functional Correctness / Constraints | Enforce applicable company-law rules, articles of association, established voting conditions, deadlines, authorization scopes, and data-protection obligations. | `S06-C01`–`C03`, `S07-C01`, `S09-C01` (*Validity*) | `NFR-03`, `NFR-23`, `NFR-24` |
| **QG5** | **Voting Accuracy & Integrity** | Functional Suitability (Correctness) & Security (Integrity) | Guarantee exact share-class vote weighting, deterministic tallying, valid authority/instruction enforcement, validated registry inputs, and immutable preservation of published proposal content. | PIBA Benefits 3 & 4; `S01`–`S04`, `S06`–`S10` (*Accuracy*) | `NFR-01`–`NFR-04`, `NFR-18` |
| **QG6** | **Auditability & Transparency** | Security (Accountability & Non-Repudiation) | Maintain immutable, reconstructable audit trails and provide role-appropriate confirmation, notice evidence, compliance evidence, and outcome transparency. | PIBA Idea 4; `S01-C05`, `S02-C03`, `S03-C03`, `S06`–`S08` | `NFR-19`–`NFR-22` |
| **QG7** | **Confidentiality & Privacy** | Security (Confidentiality) | Protect personal shareholder data, exchanged registry records, individual voting choices, unpublished proposals, and technical diagnostics against unauthorized disclosure. | `S01-C05`–`C06`, `S02`–`S08`, `S10-C02` | `NFR-15`–`NFR-17`, `NFR-23`, `NFR-24` |
| **QG8** | **Security & Resistance to Unauthorized Actions** | Security (Authenticity & Resistance) | Resist unauthorized access, actor impersonation, unauthenticated external payloads, privilege escalation, and tampering across protected operations. | `S01-C06`, `S04-C02`, `S08-C01`, `S10-C02` | `NFR-15`–`NFR-18` |
| **QG9** | **Operational Efficiency** | Performance Efficiency & Interaction Capability | Minimize time, manual effort, and repetitive interactions for authorized actors managing institutional voting, delegations, proposal reviews, and AGM administration. | `S02-C04`, `S03-C01`, `S05-C01`, `S09-C02` | `NFR-10`; candidate workflow efficiency NFRs |
| **QG10** | **Operational Resilience & Recoverability** | Reliability (Availability, Fault Tolerance, Recoverability) | Ensure dependable operation during active voting windows, withstand disruptions, and support safe technical/operational recovery preserving accepted records and authority evidence. | `S05-C05`, `S09-C02`, `S10-C02` | `NFR-11`–`NFR-14`; candidate recovery NFRs |
| **QG11** | **Timely and Up-to-Date Shareholder Information** | Performance Efficiency / Functional Appropriateness | Ensure exchanged shareholder and custody information and authorized updates are available within operational time constraints and sufficiently current for each governance activity. | `S08-C01` | `NFR-25`; candidate freshness/exchange latency NFRs (`OD-024`) |
| **QG12** | **Maintainability & Adaptability** | Maintainability (Modularity, Analysability, Modifiability) | Ensure GOSPL is understandable, modular, diagnosable, supportable, and adaptable to evolving voting rules and governance conditions without disproportionate effort or unintended regressions. | `S09-C02`, `S10-C02` | `NFR-33`–`NFR-36` *(system/lifecycle softgoal)* |
| **QG13** | **Economic Sustainability** | *Project / Lifecycle Constraint (`OD-030`, non-ISO 25010)* | Ensure GOSPL is developed, operated, and maintained within established budget, staffing, and resource constraints while preserving essential quality expectations. | `S09-C02` | `NFR-39`, `NFR-40` *(project constraint softgoal)* |
| **QG14** | **Software Testability** | Maintainability (Testability) | Enable repeatable, isolated verification of voting, authorization, and rule-processing behaviour with controlled inputs and observable results. | `S10-C02` | `NFR-35`, `NFR-36` *(system/lifecycle softgoal)* |
| **QG15** | **Runtime Performance Efficiency** | Performance Efficiency (Time Behaviour, Capacity, Resource Utilization) | Process concurrent voting, delegation, and notification workloads within latency, throughput, and resource-utilization bounds under peak demand. | `S10-C02`, `S03-C03` | `NFR-05`–`NFR-10` |

---

## 5. Contribution Relationships & Stakeholder Trade-Offs (166 Links)

All **166 contribution links** modeled in [`goal-model.txt`](./goal-model.txt) express **qualitative support (`make`/`help`) or tension (`hurt`)**—never automatic proof of quality satisfaction.

### 5.1 Core Strong (`make`) & Foundational Trade-Off Links (15 Baseline Links)

| Source | Polarity | Target | Architectural Rationale / Stakeholder Conflict |
|---|---|---|---|
| **G1.1** | `make` | **QG1** | Casting and revising votes within permitted windows directly delivers voter flexibility (PIBA Benefit 1). |
| **T1.1a** | `help` | **QG2** | Streamlined single-ballot flow keeps voting simple for individual shareholders (`S01`). |
| **T1.1b** | `hurt` | **QG2** | Multi-account bulk and split-voting controls increase interface complexity (**`S01` vs. `S02`**). |
| **T2.1** | `make` | **QG1** | Scoped real-time Power of Attorney directly fulfills delegation flexibility (PIBA Benefit 2). |
| **T2.2** | `help` | **QG4** | Delegation validation blocks unauthorized or conflicting representative votes (`S02`, `S03`, `S06`). |
| **T2.3** | `help` | **QG1** | Real-time proxy revocation lets principals reclaim or redirect voting rights dynamically. |
| **T2.3** | `hurt` | **QG3** | Late proxy revocations near deadlines complicate session closing reconciliation (**`S01–S03` vs. `S05`**). |
| **T3.2** | `help` | **QG4** | Eligibility verification ensures only entitled voters participate on permitted resolutions. |
| **T3.3** | `make` | **QG5** | Exact share-class integer weighting directly anchors voting accuracy (PIBA Benefit 3). |
| **T4.1** | `help` | **QG5** | Veto eligibility and window checks prevent invalid vetoes from distorting outcomes. |
| **T4.2** | `make` | **QG5** | Deterministic rule and veto application in tallying directly fulfills counting accuracy. |
| **T4.3** | `make` | **QG6** | Append-only immutable audit logging directly establishes platform auditability (PIBA Idea 4). |
| **T4.3** | `hurt` | **QG7** | Retaining granular, long-term event trails creates privacy exposure tension (**`S06/S07` vs. `S01–S03`**). |
| **T4.4** | `help` | **QG5** | Version-specific counting evidence enables independent scrutineer verification (`S07`). |
| **T4.4** | `hurt` | **QG7** | Verification evidence access requires strict role boundaries to protect ballot confidentiality (`QG7`). |

### 5.2 Complete Branch-by-Branch Contribution Matrix (151 Added Links, `CR-QG-006` – `CR-QG-161`)

| Source Task | Positive Contributions (`help`) | Negative Trade-Offs (`hurt`) | Trade-Off Summary |
|---|---|---|---|
| **T1.1b** | `QG1`, `QG9` | *(see `QG2` above)* | Institutional bulk/split voting boosts voter flexibility & operational efficiency. |
| **T1.2** | `QG6` | — | Immediate recording confirmation improves voter-facing transparency. |
| **T1.3** | `QG6`, `QG9` | — | Structured instruction assignment reduces repetitive work and creates traceable directives. |
| **T1.4** | `QG4`, `QG5` | — | Instruction compliance checks protect procedural validity and faithful vote execution. |
| **T1.5** | `QG5`, `QG6`, `QG9` | — | Automated instruction-vs-ballot comparison surfaces discrepancies rapidly. |
| **T1.6** | `QG2`, `QG9` | `QG7` | Consolidated institutional overview simplifies navigation/efficiency but aggregates sensitive holdings (`hurt QG7`). |
| **T2.2** | `QG5` *(+ `QG4` above)* | — | Authority validation prevents invalid proxy ballots from corrupting vote integrity. |
| **T2.4** | `QG1`, `QG4` | — | Delegation scope/validity updates and auto-expiry balance flexibility with legal compliance. |
| **T2.5** | `QG2`, `QG5`, `QG9` | `QG7` | Representative overview aids clarity, accuracy, and efficiency while aggregating principal data (`hurt QG7`). |
| **T2.6** | `QG2`, `QG6`, `QG10` | `QG7`, `QG15` | Authorization/instruction change notices aid usability, auditability, and recovery, while adding disclosure exposure (`hurt QG7`) and runtime dispatch overhead (`hurt QG15`). |
| **T3.1** | `QG5`, `QG6` | — | Immutable record-date snapshots anchor entitlement accuracy and source auditability. |
| **T3.4** | `QG2` | — | Understandable entitlement and restriction explanations improve voter usability. |
| **T3.5** | `QG5`, `QG6`, `QG7`, `QG8`, `QG11` | `QG9` | Validating external registry payloads protects accuracy, traceability, privacy, security, and currency (`QG11`) at the cost of intake validation effort (`hurt QG9`). |
| **T3.6** | `QG4`, `QG5`, `QG6`, `QG10`, `QG11` | `QG3`, `QG7` | Structured discrepancy reconciliation protects compliance, integrity, resilience, and currency, while potentially delaying finalization (`hurt QG3`) and exposing ownership details (`hurt QG7`). |
| **T4.2** | `QG3`, `QG6` *(+ `make QG5`)* | — | Automated versioned tallying accelerates result finalization and produces auditable counting records. |
| **T4.5** | `QG6` | — | Counted-vote confirmation provides post-tally transparency to voters. |
| **T4.6** | `QG6` | — | Certified outcome access provides authoritative result transparency. |
| **T4.7** | `QG6` | `QG7` | Historical voting-activity export supports institutional accountability vs. data-exposure risk (`hurt QG7`). |
| **T4.8** | `QG4`, `QG5`, `QG6` | `QG3`, `QG7` | Formal verification/establishment strengthens compliance & accuracy at the cost of finalization time (`hurt QG3`) and verification data exposure (`hurt QG7`). |
| **T4.9** | `QG3`, `QG6` | `QG7` | Timely authorized outcome publication aids transparency while requiring strict audience controls (`hurt QG7`). |
| **T4.10** | `QG4`, `QG5`, `QG6` | `QG3`, `QG7` | Independent scrutineer verification strengthens validity, accuracy, and auditability, while requiring verification time (`hurt QG3`) and scoped record access (`hurt QG7`). |
| **T4.11** | `QG5`, `QG6`, `QG10` | `QG3`, `QG7` | Structured verification-discrepancy management improves integrity and recoverability, while delaying final sign-off (`hurt QG3`) and retaining investigative details (`hurt QG7`). |
| **T5.1** | `QG8` | — | Verified authentication resists actor impersonation. |
| **T5.2** | `QG5`, `QG6`, `QG7`, `QG8` | — | Fine-grained access control mitigates integrity, privacy, and unauthorized-action risks across all tasks. |
| **T5.3** | `QG4`, `QG7` | — | Data minimization and retention enforcement protect statutory compliance and privacy. |
| **T6.1** | `QG6` | `QG7` | Audited proposal intake supports traceability while storing sensitive pre-publication drafts (`hurt QG7`). |
| **T6.2** | `QG6`, `QG9` | `QG7` | Submission status tracking improves visibility/efficiency with minor pre-publication confidentiality exposure. |
| **T6.3** | `QG5`, `QG6`, `QG8` | `QG7` | Immutable proposal versioning resists unauthorized edits (`QG5`, `QG8`) while retaining sensitive draft history (`hurt QG7`). |
| **T6.4** | `QG4`, `QG5`, `QG6` | *(none — see Section 7 `OD-015`)* | Preserving exact published proposal content protects legal validity, voter accuracy, and auditability. |
| **T6.5** | `QG4`, `QG5`, `QG6` | `QG7`, `QG9` | Human proposal compliance review strengthens legality, integrity, and auditability, while adding review workload (`hurt QG9`) and pre-publication draft exposure (`hurt QG7`). |
| **T6.6** | `QG4`, `QG5`, `QG6`, `QG9` | `QG7` | Structured review-feedback and amendment coordination streamlines compliance resolution (`help QG9`) while sharing draft review notes (`hurt QG7`). |
| **T7.1** | `QG4`, `QG6` | — | Controlled AGM record and schedule management supports procedural compliance and auditability. |
| **T7.2** | `QG6`, `QG9` | — | Structured preparation coordination improves administrative efficiency and readiness tracking. |
| **T7.3** | `QG2`, `QG9` | `QG7` | Consolidated admin overview improves usability/efficiency while concentrating operational status (`hurt QG7`). |
| **T7.4** | `QG4`, `QG5`, `QG6` | — | Explicit voting-condition configuration ensures compliant, accurate, and auditable rules. |
| **T7.5** | `QG2`, `QG4`, `QG6` | `QG7` | Authorized material publication improves clarity, compliance, and transparency while broadening disclosure (`hurt QG7`). |
| **T7.6** | `QG4`, `QG5` | `QG7` | Eligibility review supports compliant, accurate entitlements while inspecting sensitive ownership snapshots (`hurt QG7`). |
| **T7.7** | `QG4`, `QG5`, `QG6` | `QG7` | Proxy conflict inspection protects authority accuracy/compliance while viewing representation records (`hurt QG7`). |
| **T7.8** | `QG4`, `QG5`, `QG6` | — | Precondition-gated session opening prevents unauthorized or unconfigured voting. |
| **T7.9** | `QG3`, `QG4`, `QG5`, `QG6` | `QG1` | Deterministic session closing enables timely, compliant tallying while terminating voter revision flexibility (`hurt QG1`). |
| **T7.10** | `QG6`, `QG10` | `QG7` | Structured exception logging supports auditability and resilience while capturing incident details (`hurt QG7`). |
| **T7.11** | `QG4`, `QG10` | `QG7` | Exception investigation/escalation supports compliant governance recovery while sharing diagnostic context (`hurt QG7`). |
| **T7.12** | `QG4`, `QG5`, `QG6`, `QG10` | `QG3` | Verified exception remediation protects compliance, accuracy, and resilience but can delay final result sign-off (`hurt QG3`). |
| **T7.13** | `QG4`, `QG5`, `QG6` | — | Versioned recording of human-established voting conditions anchors rule compliance, accuracy, and provenance. |
| **T7.14** | `QG4`, `QG5`, `QG6` | `QG9` | Reviewing operational configurations against established conditions prevents rule errors at the cost of compliance review effort (`hurt QG9`). |
| **T7.15** | `QG4`, `QG5`, `QG6` | `QG7`, `QG9` | Procedural compliance assessment strengthens legality, integrity, and auditability while adding oversight effort (`hurt QG9`) and evidence inspection (`hurt QG7`). |
| **T7.16** | `QG4`, `QG6`, `QG10` | `QG3`, `QG7` | Tracking compliance issues to verified disposition strengthens validity and resilience while potentially delaying finalization (`hurt QG3`) and retaining case context (`hurt QG7`). |

---

## 6. Volere Stakeholder-to-Goal Traceability Summary (29 of 30 Concerns Reviewed)

| Stakeholder & Concern | Review Status | Motivated / Constrained Goals & Tasks | Motivated Quality Goals | Operationalizing Use Cases |
|---|---|---|---|---|
| **S01-C01** Accessible Participation | Reviewed | `G1`, `G1.1`, `T1.1a` | `QG2` | `UC-01` |
| **S01-C02** Voting Rights | Reviewed | `G3`, `T3.1`–`T3.4` | `QG2`, `QG4`, `QG5` | `UC-01`, `UC-05`, `UC-14`, `UC-33`, `UC-34` |
| **S01-C03** Informed Decision-Making | *Deferred* | *On hold (`OD-001`)* | — | — |
| **S01-C04** Voting Flexibility | Reviewed | `G1.1`, `G2`, `T1.1a`, `T2.1`, `T2.3`–`T2.5` | `QG1` | `UC-01`, `UC-02`, `UC-14`, `UC-16`, `UC-24` |
| **S01-C05** Voting Transparency | Reviewed | `G1`, `G4`, `T1.2`, `T4.2`, `T4.4`–`T4.6` | `QG5`, `QG6`, `QG7` | `UC-01`, `UC-03`, `UC-41`–`UC-43` |
| **S01-C06** Privacy & Security | Reviewed | `G0`, `G5`, `T4.3`–`T4.6`, `T5.1`–`T5.3` | `QG4`–`QG8` | `UC-04`, `UC-15`, `UC-21` |
| **S02-C01** Representation & Delegation | Reviewed | `G2`, `T2.1`, `T2.2`, `T2.4`, `T5.2` | `QG1`, `QG4`, `QG5` | `UC-02`, `UC-06`, `UC-16` |
| **S02-C02** Voting Instruction Management | Reviewed | `G1`, `G1.1`, `G1.2`, `T1.1b`, `T1.3`–`T1.5` | `QG1`, `QG4`–`QG6`, `QG9` | `UC-17`–`UC-20` |
| **S02-C03** Accountability & Traceability | Reviewed | `G4`, `T4.3`, `T4.4`, `T4.6`, `T4.7`, `T5.2` | `QG6`, `QG7` | `UC-03`, `UC-21`, `UC-22` |
| **S02-C04** Operational Efficiency | Reviewed | `G1`, `G1.1`, `G1.2`, `T1.1b`, `T1.3`–`T1.6`, `T2.4`, `T2.5` | `QG2`, `QG7`, `QG9` | `UC-16`–`UC-20`, `UC-23`, `UC-24` |
| **S03-C01** Authorization Awareness | Reviewed | `G2`, `T2.4`, `T2.5`, `T3.4`, `T5.2` | `QG2`, `QG5`, `QG7`, `QG9` | `UC-14`, `UC-16`, `UC-24` |
| **S03-C02** Delegated Voting | Reviewed | `G1.1`, `G1.2`, `G2`, `T1.4`, `T2.2`, `T2.5`, `T5.2` | `QG4`, `QG5` | `UC-01`, `UC-06`, `UC-19`, `UC-24` |
| **S03-C03** Authorization Updates | Reviewed (*working*) | `G2`, `T1.3`, `T2.1`, `T2.3`–`T2.6` | `QG1`–`QG3`, `QG6`, `QG7`, `QG10`, `QG15` | `UC-02`, `UC-24`, `UC-54`, `UC-55` |
| **S04-C01** Proposal Management | Reviewed (*working*) | `G0`, `G6`, `T6.1`, `T6.2`, `T5.2` | `QG6`, `QG7`, `QG9` | `UC-25`, `UC-26` |
| **S04-C02** Proposal Integrity | Reviewed (*working*) | `G6`, `T6.3`, `T6.4`, `T5.2` (*constrains `T6.1`*) | `QG4`–`QG8` | `UC-01`, `UC-03`, `UC-17`–`UC-19`, `UC-25`–`UC-27` |
| **S05-C01** AGM Management | Reviewed (*working*) | `G0`, `G7`, `T7.1`–`T7.3`, `T5.2` | `QG2`, `QG4`, `QG6`, `QG7`, `QG9` | `UC-28`–`UC-30` |
| **S05-C02** Voting Preparation | Reviewed (*working*) | `G7`, `T7.2`, `T7.4`, `T7.5`, `T5.2` | `QG2`, `QG4`–`QG7` | `UC-29`, `UC-31`, `UC-32` |
| **S05-C03** Eligibility & Authorization Mgmt | Reviewed (*working*) | `G2`, `G3`, `G7`, `T2.2`, `T3.1`–`T3.3` (`R3.1`), `T7.6`, `T7.7`, `T5.2` | `QG4`–`QG7` | `UC-33`–`UC-35` |
| **S05-C04** Voting Process Control | Reviewed (*working*) | `G7`, `T7.3`, `T7.8`, `T7.9`, `T5.2` | `QG1`, `QG3`–`QG6` | `UC-30`, `UC-36`, `UC-37` |
| **S05-C05** Operational Exception Mgmt | Reviewed (*working*) | `G7`, `T7.3`, `T7.10`–`T7.12`, `T5.2` | `QG3`–`QG7`, `QG10` | `UC-30`, `UC-38`–`UC-40` |
| **S05-C06** Voting Result Management | Reviewed (*working*) | `G4`, `T4.2`, `T4.4`–`T4.6`, `T4.8`, `T4.9`, `T7.3`, `T5.2` | `QG3`–`QG7` | `UC-03`, `UC-30`, `UC-41`–`UC-43` |
| **S06-C01** Proposal Compliance | Reviewed (*working*) | `G6`, `T6.5`, `T6.6`, `T5.2` | `QG4`–`QG7`, `QG9` | `UC-44`, `UC-45` |
| **S06-C02** Voting Rule Compliance | Reviewed (*working*) | `G7`, `T7.13`, `T7.14`, `T7.4`, `T7.5` (*constrains `T2.2`, `T3.2`, `T3.3`, `T4.1`, `T4.2`*) | `QG4`–`QG6`, `QG9` | `UC-31`, `UC-32`, `UC-46`, `UC-47` |
| **S06-C03** Procedural Compliance Assessment | Reviewed (*working*) | `G7`, `T4.4`, `T7.3`, `T7.12`, `T7.15`, `T7.16`, `T5.2` | `QG3`–`QG7`, `QG9`, `QG10` | `UC-48`–`UC-50` |
| **S07-C01** Voting Integrity & Accuracy | Reviewed (*working*) | `G4`, `T4.3`, `T4.4`, `T4.8`, `T4.10`, `T4.11`, `T5.2` | `QG3`–`QG7`, `QG10` | `UC-11`–`UC-13`, `UC-51` |
| **S08-C01** Shareholder Information Exchange | Reviewed (*working*) | `G3`, `T3.1`, `T3.2`, `T3.5` (`R3.1`), `T3.6`, `T5.3`, `T7.6`, `T7.7` | `QG3`–`QG11` | `UC-33`–`UC-35`, `UC-52`, `UC-53` |
| **S09-C01** Product Value & Scope | Reviewed (*working*) | `G0` (*validates root scope boundary*) | `QG1`, `QG2`, `QG4`, `QG5` | `UC-01`–`UC-03` |
| **S09-C02** Product Quality & Sustainability | Reviewed (*working*) | *System-wide lifecycle quality* | `QG9`, `QG10`, `QG12`, `QG13` | Cross-cutting NFRs |
| **S10-C01** Requirements Clarity & Feasibility | Reviewed (*working*) | *Cross-cutting Volere specification & feasibility discipline (`OD-028`)* | — | All UCs / FRs / NFRs |
| **S10-C02** Software Quality & Tech Sustainability | Reviewed (*working*) | *System-wide technical quality & diagnostics* | `QG5`, `QG7`, `QG8`, `QG10`, `QG12`, `QG14`, `QG15` | Cross-cutting NFRs |

---

## 7. Volere Assumptions, Open Issues & Waiting Room (Task 9 Validation)

1. **Company-Neutral Statutory & Governance Rules (`OD-020`):** Specific statutory company-law provisions and corporate articles of association governing advance/live vote revision cutoffs, split voting, proposal eligibility, quorum/majority formulas, who establishes voting conditions, and audit retention periods remain provisional assumptions pending Task 3 legal source validation. No single reference company is hard-coded in this Goal Model.
2. **Working Proposal Status of Round 1/2 Extensions (`OD-018`):** All `S03-C03` and `S04`–`S10` extensions (`G6`, `G7`, `T2.6`, `T3.5`–`T3.6`, `T4.8`–`T4.11`, `T6.1`–`T6.6`, `T7.1`–`T7.16`, `QG10`–`QG15`) represent reviewed working architectural decisions awaiting formal team ratification and legal validation.
3. **`G1.1` OR-Refinement & Individual Instructions (`OD-002`, `OD-027`):** `G1.1 = OR(T1.1a, T1.1b)` expresses that a single ballot *or* bulk/split submission satisfies casting/revising a vote in a given instance; whether product scope requires both simultaneously, and whether individual shareholders require separate instruction-management workflows beyond direct ballot casting/scoped PoA, remain open for team validation.
4. **Deliberate Omission of `T6.4 --hurt--> QG1` (`OD-015`):** `QG1` (*Voting Flexibility*) is scoped strictly to shareholder voting/delegation flexibility rather than post-publication proposal amendment by governance bodies; therefore `T6.4` does not carry a `hurt` link to `QG1`, whereas `T7.9` (*Close Voting Sessions*) explicitly carries `hurt QG1`.
5. **Proposal, Configuration & Procedural Compliance Gates (`OD-019`, `OD-020`, `OD-021`):** Mandatory compliance review applicability, reviewer/disposition authorities, and escalation rules must be established by corporate governance procedures; unknown mandatory review applicability blocks publication (`T7.5`), and the platform never performs automated legal interpretation.
6. **Independent Scrutineer Mandate & Separation of Duties (`OD-014`, `OD-022`):** Formal result certification authority, recount thresholds, and independent scrutineer separation from AGM coordinators require governance confirmation; coordinators (`T4.8`) cannot self-certify outcomes or override unresolved scrutineer findings (`T4.11`).
7. **External Registry Exchange, Freshness & Corrections (`OD-011`, `OD-023`, `OD-024`):** Registry/custody provider protocols, multi-source precedence, freshness thresholds (`QG11`), and activation of post-snapshot ownership corrections remain open; discrepancy reconciliation (`T3.6`) never silently migrates already-accepted entitlements or votes.
8. **Authorization Change Notifications (`OD-025`, `OD-026`):** Delivery channels, retry/expiry policies, acknowledgements, former-representative historical access, and latency/overhead thresholds (`QG15`) remain open; notifications (`T2.6`) are informational evidence and never grant or delay effective authority (`T2.5`).
9. **System/Lifecycle Quality Goals, Feasibility & Economic Constraint (`OD-016`, `OD-028`–`OD-030`):** `QG12`–`QG14` are cross-cutting architectural/project softgoals without single-task contribution arrows; `QG13` (*Economic Sustainability*) is explicitly recorded as a project-level resource/budget constraint rather than an ISO/IEC 25010 product quality characteristic. Technical feasibility estimates and quantitative thresholds remain governed by [non-functional.md](../../requirements/non-functional.md).
10. **Data Protection & AI Usage Constraint (`T5.3`):** Dedicated use-case operationalization for `T5.3` (*Enforce Personal Data Protection Rules*) remains open; across all project artifacts and tooling, **no personal data may be sent to OpenRouter**.
11. **Remaining Waiting-Room Concern (`OD-001`):** `S01-C03` (*Informed Decision-Making*) remains *Deferred / On hold* pending team scope confirmation; all other 29 stakeholder concerns are now represented.
