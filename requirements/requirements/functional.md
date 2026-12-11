# GOSPL — Functional Requirements (Task 7)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 7 – Derive Functional Requirements (`requirements/functional.md`)  
**Specification Style:** Volere Atomic Requirement Shells (Section 9: Functional and Data Requirements)  
**Companion Quality Specification:** [`non-functional.md`](./non-functional.md)  
**Version & Status:** Version 0.1 | 11 December 2026

---

## Scope and source basis

This document specifies the consolidated catalogue of **184 functional requirements (`FR-001`–`FR-184`)** across **21 functional capability groups (`FC-01`–`FC-21`)** for the GOSPL Shareholder Governance Platform. Requirements are derived systematically from stakeholder concerns (`S01`–`S10`), regulatory obligations (`RS-02`–`RS-04`), the iStar 2.0 Goal Model (`G0`–`G7`, `56` operational tasks), the 50-class Conceptual Domain Model (`DM-*`), and the Use Case Model (`UC-01`–`UC-61`). Each requirement is specified using an adapted 13-field Volere atomic requirement shell with a unique stable identifier, explicit source/model references, dependencies, and a verifiable fit criterion. All requirements represent authored engineering specifications pending external stakeholder consultation and legal counsel sign-off (see [`../validation/verification-validation-report.md`](../validation/verification-validation-report.md)); non-functional quality requirements are specified separately in [`non-functional.md`](./non-functional.md).


## Capability inventory

| Capability | Requirements |
|---|---:|
| FC-01 — Authentication, Authorization & Privacy | 14 |
| FC-16 — Governance Audit & Activity History | 6 |
| FC-02 — AGM Management & Preparation | 5 |
| FC-03 — Proposal Management | 6 |
| FC-04 — Proposal Compliance | 7 |
| FC-05 — Voting Conditions & Configuration | 9 |
| FC-06 — Voting Material Publication | 5 |
| FC-07 — Shareholder Information Exchange | 9 |
| FC-08 — Eligibility & Voting Entitlement | 9 |
| FC-09 — Proxy & Delegation Management | 13 |
| FC-10 — Voting Instruction Management | 10 |
| FC-11 — Authorization & Instruction Notifications | 8 |
| FC-12 — Voting Session Management | 8 |
| FC-13 — Individual Voting & Revision | 10 |
| FC-14 — Bulk & Split Voting | 7 |
| FC-15 — Veto Rights | 5 |
| FC-18 — Vote Counting & Result Establishment | 10 |
| FC-19 — Independent Voting Verification | 11 |
| FC-20 — Voting Result Publication & Transparency | 9 |
| FC-17 — Operational Exception Management | 11 |
| FC-21 — Procedural Compliance & Issue Management | 12 |
| **Total** | **184** |


## FC-01 — Authentication, Authorization & Privacy

### FR-001 — Authenticate actors

| Field | Value |
|---|---|
| Requirement # | FR-001 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-04 |
| Goal / Task References | G5, T5.1 |
| Description | The system shall establish an authenticated actor context only after successful identity verification. |
| Rationale | Prevent unauthenticated participation. |
| Originator | S01-C06 |
| Fit Criterion | Valid identity evidence establishes a context for the verified actor; invalid or unverifiable evidence, including unavailable verification, grants no protected access. |
| Dependencies | None identified |
| Conflicts | None identified |
| Supporting Materials | RS-04.2; UC-04 steps 1–4, 6 and alternatives 3a, 3b. |
| History | Original creation date not recorded; revised 2026-12-10 |


### FR-002 — Authorize protected operations

| Field | Value |
|---|---|
| Requirement # | FR-002 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-15 |
| Goal / Task References | G5, T5.2 |
| Description | The system shall deny a protected resource operation unless the authenticated actor has applicable operation-specific permission. |
| Rationale | Prevent unauthorized access and actions. |
| Originator | S01-C06; S02-C01; S03-C02 |
| Fit Criterion | An authenticated actor with applicable permission passes the authorization check for the specified resource and operation only. Missing, invalid or indeterminate authority is denied without unauthorized disclosure or domain modification. Unrelated shareholder access and cross-principal access are denied; viewing permission does not imply export or mutation permission. |
| Dependencies | FR-001 |
| Conflicts | None identified |
| Supporting Materials | DM-OrganizationalAuthorization, DM-ProxyVersion; RS-04.2; UC-15 steps 1–5, alternatives 2a, 3a, 4a. |
| History | Original creation date not recorded; revised 2026-12-10 |


### FR-031 — Additional identity verification

| Field | Value |
|---|---|
| Requirement # | FR-031 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-04 |
| Goal / Task References | G5, T5.1 |
| Description | The system shall require successful additional identity verification before permitting an operation for which established authentication rules require it. |
| Rationale | Prevent sensitive operations using insufficient identity evidence. |
| Originator | S01-C06 |
| Fit Criterion | For an operation requiring additional verification, successful verification satisfies that prerequisite; failed or unavailable verification prevents the operation. Other authorization and business checks still apply. |
| Dependencies | FR-001 |
| Conflicts | None identified |
| Supporting Materials | UC-04 step 5 and alternative 5a; RS-04.2. |
| History | Created: 2026-12-10 |


### FR-032 — Renew expired authentication

| Field | Value |
|---|---|
| Requirement # | FR-032 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-04 |
| Goal / Task References | G5, T5.1 |
| Description | The system shall require renewed successful authentication before granting protected access using an expired authentication context. |
| Rationale | Prevent continued access using expired identity evidence. |
| Originator | S01-C06 |
| Fit Criterion | An expired context cannot authorize protected access; successful renewed authentication permits subsequent authorization evaluation, while unsuccessful renewal grants no protected access. |
| Dependencies | FR-001 |
| Conflicts | None identified |
| Supporting Materials | UC-04 alternative 4a; RS-04.2. |
| History | Created: 2026-12-10 |


### FR-033 — Revalidate authorization

| Field | Value |
|---|---|
| Requirement # | FR-033 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-15 |
| Goal / Task References | G5, T5.2 |
| Description | The system shall re-evaluate applicable authorization when relevant authority changes and at acceptance of a protected state-changing operation. |
| Rationale | Prevent acceptance using stale authority. |
| Originator | S01-C06; S02-C01; S03-C02 |
| Fit Criterion | If authority becomes ineffective or indeterminate before acceptance, the affected operation is denied without unauthorized mutation. A still-permitted operation passes the authorization check. Historical viewing is evaluated under its own permissions; prior accepted votes are not automatically invalidated. |
| Dependencies | FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-ProxyVersion, DM-OrganizationalAuthorization; UC-15 step 4; RS-04.2. |
| History | Created: 2026-12-10 |


### FR-034 — Minimize personal data processing

| Field | Value |
|---|---|
| Requirement # | FR-034 |
| Requirement Type | Functional |
| Event/BUC/PUC # | None assigned — T5.3 task-derived |
| Goal / Task References | G5, T5.3 |
| Description | The system shall limit personal data collected, processed and disclosed for an operation to the information necessary under its established applicable data-minimization rules. |
| Rationale | Avoid unnecessary processing and disclosure of personal information. |
| Originator | S01-C06; S08-C01 |
| Fit Criterion | Given established allowed and necessary data categories for an operation, unnecessary categories are not collected, processed or disclosed by that operation; required permitted information remains available. Use explicit allowed and necessary category fixtures and inspect collection, processing and disclosure evidence; actual policy compliance remains pending. |
| Dependencies | None identified |
| Conflicts | None identified Applicable processing rules pending. |
| Supporting Materials | RS-04.1; T5.3; S08-C01 review, exchange minimization decision. |
| History | Created: 2026-12-10 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-004). |


### FR-035 — Restrict personal data processing purposes

| Field | Value |
|---|---|
| Requirement # | FR-035 |
| Requirement Type | Functional |
| Event/BUC/PUC # | None assigned — T5.3 task-derived |
| Goal / Task References | G5, T5.3 |
| Description | The system shall restrict personal data processing to purposes permitted by established applicable processing rules. |
| Rationale | Prevent use of personal data for unauthorized purposes. |
| Originator | S01-C06 |
| Fit Criterion | Given established permitted purposes and applicable processing rules, processing for a permitted purpose passes the purpose check; processing for a prohibited purpose is prevented. Other access and business checks still apply. Use explicit permitted/prohibited purpose fixtures and inspect actual processing evidence; unknown applicable permission does not establish a permitted purpose. |
| Dependencies | FR-002 for protected actor operations |
| Conflicts | None identified Applicable processing rules pending. |
| Supporting Materials | RS-04.1; T5.3. |
| History | Created: 2026-12-10 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-004). |


### FR-174 — Enforce established personal data retention rules

| Field | Value |
|---|---|
| Requirement # | FR-174 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-56 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall determine and enforce the retention disposition of personal data according to established applicable retention policies and authorized exceptions. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given configured, approved policy fixtures for record category, purpose, retention trigger and exception, distinguish retention required, disposal eligible and unresolved applicability. An active applicable exception prevents disposal; expired eligibility does not authorize disposal by itself. Missing or conflicting policy blocks disposal and exposes the unresolved condition for authorized review; no indefinite retention is asserted as compliant. |
| Dependencies | FR-035 |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligations 1, 4; implications 1, 5; T5.3; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-56 steps 1–3, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-175 — Execute authorized personal data disposal

| Field | Value |
|---|---|
| Requirement # | FR-175 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-57 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall execute the applicable authorized deletion or anonymization of personal data only when its retention disposition permits that action. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given eligible data and authorized action, apply the specified disposal method to the defined scope and verify its outcome; retained required evidence remains protected. Reject stale, unauthorized, held or unresolved cases. Report incomplete execution without claiming successful disposal; preserve applicable minimized accountability evidence. |
| Dependencies | FR-174; FR-002 and FR-033 for protected actor operations; FR-023 where mandatory governance audit applies |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligations 1, 4; implications 4, 5; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-57 steps 1–4, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-176 — Provide personal data processing information

| Field | Value |
|---|---|
| Requirement # | FR-176 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-58 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall make established applicable personal data processing information available to affected individuals. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given approved information for an applicable processing context, make the correct current information available without disclosing another individual’s protected data; missing or unavailable information is reported rather than replaced by invented policy. Do not require authentication solely for public processing notices; authorize protected information separately. |
| Dependencies | FR-034; FR-035 |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligation 2; implication 2; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-58 steps 1–3, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-177 — Support authorized personal data access requests

| Field | Value |
|---|---|
| Requirement # | FR-177 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-59 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall provide the applicable personal data within the authorized scope of an approved data subject access request. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given an approved request with verified subject and scope, provide the applicable data with required third-party restrictions; deny unauthorized or indeterminate scope, and distinguish unavailable data from confirmed absence. |
| Dependencies | FR-002; FR-034; FR-035; FR-033 where applicable |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligation 3; implication 3; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-59 steps 1–3, 5, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-178 — Support authorized personal data correction requests

| Field | Value |
|---|---|
| Requirement # | FR-178 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-59 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall apply approved personal data corrections through the applicable authorized correction procedure. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given an approved correction, update the permitted data and report the actual outcome; for governance evidence use applicable versioned correction and reconciliation procedures without overwriting required historical facts or automatically activating changed voting rights. Reject unauthorized or unresolved corrections. |
| Dependencies | FR-002; FR-033; FR-074, FR-075, FR-076 where shareholder exchange reconciliation applies |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligation 3; implication 3; RS-04.1 accuracy; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-59 steps 1–3, 5, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2).; dependency reconciliation 2026-12-11 |


### FR-179 — Enforce authorized processing restrictions

| Field | Value |
|---|---|
| Requirement # | FR-179 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-59 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall enforce established applicable processing restrictions on personal data subject to an approved restriction decision. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given an approved restriction and defined scope, block affected prohibited processing while allowing only established permitted exceptions; preserve required evidence. Reject unauthorized restriction changes; unresolved applicability does not grant processing permission. |
| Dependencies | FR-002; FR-033; FR-035 |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligation 3; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-59 steps 1–2, 4–5, A1–A2. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-180 — Support authorized personal data erasure requests

| Field | Value |
|---|---|
| Requirement # | FR-180 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-59 |
| Goal / Task References | G5, T5.3 |
| Description | The system shall evaluate approved erasure instructions against applicable retention dispositions and route eligible data to authorized disposal. |
| Rationale | Address the distinct documented personal data protection responsibility without assuming legal adjudication by GOSPL. |
| Originator | RS-04.3; S01-C06 (supporting privacy concern) |
| Fit Criterion | Given an approved erasure instruction, distinguish eligible, retained under applicable exception and unresolved portions; invoke FR-175 only for eligible authorized scope and report actual disposition without claiming erasure for retained or failed portions. |
| Dependencies | FR-174, FR-002, FR-033; FR-175 only for eligible authorized disposal |
| Conflicts | Historical evidence preservation versus applicable retention/disposal or restriction; policy resolution pending. |
| Supporting Materials | RS-04.3 obligations 3, 4; implications 4, 5; P5-COV-002, 023, 032; P5-07A.1.; P5-07A4-export/nodes.json: UC-59 steps 1–2, 4–5, A1–A3; UC-56/57 conditional reuse. |
| History | Created: 2026-12-11 (candidate) Finalized working draft 2026-12-11 (P5-07B.2).; dependency reconciliation 2026-12-11 |


## FC-16 — Governance Audit & Activity History

### FR-022 — Record governance evidence

| Field | Value |
|---|---|
| Requirement # | FR-022 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-21 |
| Goal / Task References | G4, T4.3 |
| Description | The system shall append governance audit evidence immutable against unauthorized alteration during applicable retention identifying the affected governance principal and context, initiating and executing actors or automated operation, applicable artifact versions, authority evidence, event time and applicable effective ordering, and actual outcome. |
| Rationale | Establish attributable historical evidence across governance operations. |
| Originator | S02-C03 |
| Fit Criterion | For a delegated vote, automated revision and proposal amendment, recorded evidence identifies the actual initiator/executor, applicable principal, exact affected versions and historical authority, time/order and outcome. Earlier entries remain unchanged. Rejected attempts are not represented as effective changes. Only applicable evidence is recorded. During applicable retention, deny unauthorized overwrite. Authorized disposal under established rules must not fabricate historical evidence; retention and audit-chain policy remain pending. |
| Dependencies | None identified |
| Conflicts | None identified |
| Supporting Materials | DM-AuditEntry, DM-AuditTrail, DM-ProxyVersion, DM-OrganizationalAuthorization; UC-21 steps 1–8 and scope constraints. |
| History | Original creation date not recorded; revised 2026-12-10 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-009; P5-VER-009). |


### FR-023 — Prevent unaudited mutation

| Field | Value |
|---|---|
| Requirement # | FR-023 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-21 |
| Goal / Task References | G4, T4.3 |
| Description | The system shall prevent successful commitment of an affected governance mutation when its mandatory audit evidence cannot be recorded. |
| Rationale | Prevent effective changes without mandatory accountability evidence. |
| Originator | S02-C03 |
| Fit Criterion | When mandatory attribution is unavailable or recording fails for a system-controlled vote, proposal or configuration mutation, the affected mutation does not commit, prior effective state is preserved and explicit failure is returned. Read-only operations and rejected attempts are not treated as mutations. Independently effective deadlines or externally established revocations remain enforced. |
| Dependencies | FR-022 |
| Conflicts | None identified |
| Supporting Materials | UC-21 alternatives 5a, 7a; S05-C04 and S03-C03 reviews (independently effective conditions). |
| History | Original creation date not recorded; revised 2026-12-10 |


### FR-024 — View institutional voting history

| Field | Value |
|---|---|
| Requirement # | FR-024 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-22 |
| Goal / Task References | G4, T4.7 |
| Description | The system shall allow an authorized institutional actor to inspect ordered voting activity history including exercised rights, actors, timestamps, authority and outcomes. |
| Rationale | Explain how institutional voting rights were exercised. |
| Originator | S02-C03 |
| Fit Criterion | Authorized actor selects AGM and may filter by resolution, representative, event type or time; permitted events appear in effective historical order with permitted choices, power, actors, authority, timestamps, outcomes and associated versions. Missing authority is indeterminate; missing/unavailable evidence differs from a confirmed empty result. No cross-institution disclosure, unrestricted raw audit or provisional aggregate results; accepted activity is distinct from certified counting. Governance records remain unchanged. |
| Dependencies | FR-002, FR-022 |
| Conflicts | None identified |
| Supporting Materials | DM-AuditEntry, DM-AuditTrail, DM-ProxyVersion, DM-OrganizationalAuthorization, DM-VoteInstruction, DM-AssignedVotingInstruction; UC-22 steps 1–7 and alternatives 2a, 4a, 4b, 5a, 7a. |
| History | Original creation date not recorded; revised 2026-12-10 |


### FR-027 — View institutional activity overview

| Field | Value |
|---|---|
| Requirement # | FR-027 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-23 |
| Goal / Task References | G1, T1.6 |
| Description | The system shall provide an authorized read-only overview of institutional resolutions, representatives, allocations, assigned instructions and execution status. |
| Rationale | Reduce operational effort and identify activities requiring attention. |
| Originator | S02-C04 |
| Fit Criterion | For a selected AGM, authorized actor sees permitted entitlement, resolution, representative, allocation, instruction and execution information derived from authoritative records, with optional representative/resolution/status filters and authorized navigation. Unassigned items, mismatches and failed automatic revisions are identified; stale or unavailable information is not shown as success or confirmed zero. Closed voting does not prevent permitted viewing. No cross-institution disclosure, raw audit or provisional aggregates; no governance mutation. |
| Dependencies | FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingEntitlement, DM-VotingAllocation, DM-AssignedVotingInstruction, DM-VoteInstruction, DM-ProxyVersion; UC-23 steps 1–9 and alternatives. |
| History | Original creation date not recorded; revised 2026-12-10 |


### FR-036 — Record security-relevant rejected attempts

| Field | Value |
|---|---|
| Requirement # | FR-036 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-15, UC-21 |
| Goal / Task References | G5, T5.2; G4, T4.3 |
| Description | The system shall record security-relevant rejected access attempts with their actual rejection outcome while minimizing sensitive information in the recorded evidence. |
| Rationale | Support accountability without granting access or exposing unnecessary personal information. |
| Originator | S01-C06; S02-C03 |
| Fit Criterion | For a security-relevant denied operation, recorded evidence identifies the rejection and available permitted context without fabricating unknown identity or authority. The rejected operation grants no access and makes no protected domain mutation, including when evidence recording fails. Sensitive information is limited according to established logging rules. Test successful rejection logging separately from logging failure; on failure do not claim a recorded event exists. |
| Dependencies | FR-002, FR-022 |
| Conflicts | None identified |
| Supporting Materials | UC-15 alternative 4b; UC-21 steps 6–8 and alternative 7a; DM-AuditEntry; RS-04.1, RS-04.2 (applicability pending). |
| History | Created: 2026-12-10 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-011). |


### FR-037 — Export authorized voting history

| Field | Value |
|---|---|
| Requirement # | FR-037 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-22 |
| Goal / Task References | G4, T4.7 |
| Description | The system shall allow an institutional actor with applicable export-specific permission to export the permitted voting activity history derived from the same underlying evidence as the displayed history. |
| Rationale | Provide controlled portable evidence without expanding disclosure permissions. |
| Originator | S02-C03 |
| Fit Criterion | Authorized export contains only permitted selected history and preserves evidence limitations and historical order. View-only permission is insufficient; scope and export permission are revalidated immediately before release, and changed or absent permission prevents release. Export failure is reported without unauthorized disclosure or governance mutation. |
| Dependencies | FR-002, FR-024, FR-033 |
| Conflicts | None identified |
| Supporting Materials | UC-22 steps 8–10 and alternatives 9a, 9b, 10a; DM-AuditEntry, DM-OrganizationalAuthorization. |
| History | Created: 2026-12-10 Revised 2026-12-11 (P5-07B.1 draft; P5-DEP-001; P5-CON-011). |


## FC-02 — AGM Management & Preparation

### FR-038 — Create AGM record

| Field | Value |
|---|---|
| Requirement # | FR-038 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-28; UC-10 (general scope) |
| Goal / Task References | G7, T7.1 |
| Description | The system shall allow an authorized administrator to establish an AGM record for the applicable company with a unique meeting identity, meeting date, time, timezone and permitted scheduling information, including the externally established record date where available. |
| Rationale | Establish an identifiable meeting context for subsequent preparation. |
| Originator | S05-C01 |
| Fit Criterion | Given valid confirmed information and applicable permission, creation returns the accepted identifier, schedule and status with mandatory audit evidence. Missing required information, invalid chronology, unauthorized creation or unintended duplicate creation is rejected. An unknown record date may be explicitly recorded during draft preparation without implying readiness. Creation does not open voting or establish entitlements. |
| Dependencies | FR-001, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-AnnualGeneralMeeting, DM-Company, DM-AGMAdministrators, DM-OrganizationalAuthorization; UC-28 steps 2–7, A1–A5. |
| History | Created: 2026-12-11 |


### FR-039 — Maintain AGM record and schedule

| Field | Value |
|---|---|
| Requirement # | FR-039 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-28; UC-10 (general scope) |
| Goal / Task References | G7, T7.1 |
| Description | The system shall allow an authorized administrator to update an existing AGM record and its permitted schedule subject to current meeting state and established scheduling constraints. |
| Rationale | Maintain accurate meeting information without altering established rights or procedures through ordinary edits. |
| Originator | S05-C01 |
| Fit Criterion | The current record and applicable constraints are retrieved and proposed changes presented for confirmation. A valid confirmed update returns the accepted schedule and status with audit evidence. Stale updates are rejected and current information refreshed; invalid or unauthorized updates and audit/storage failures preserve the previous effective record. Ordinary edits affecting published schedules, existing entitlements, active voting or established deadlines are rejected and referred to an applicable controlled procedure if established. No automatic voting transition, publication, eligibility recalculation or vote change occurs. |
| Dependencies | FR-038, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-AnnualGeneralMeeting, DM-Deadline, DM-OrganizationalAuthorization; UC-28 steps 2–7, A1–A5; S05-C01 review. |
| History | Created: 2026-12-11 |


### FR-040 — Present AGM preparation information

| Field | Value |
|---|---|
| Requirement # | FR-040 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-29 |
| Goal / Task References | G7, T7.2 |
| Description | The system shall present authorized administrators with AGM-specific preparation information and outstanding applicable preparation prerequisites derived from available authoritative records. |
| Rationale | Enable administrators to identify preparation work and missing evidence before voting materials are published. |
| Originator | S05-C01 |
| Fit Criterion | For a selected AGM, permitted submitted proposals, exact proposal versions, permitted documents, existing agenda information, preparation status, missing authorization/configuration evidence, applicable review prerequisites and planned sessions from established conditions are presented where available. Missing or unavailable information is explicitly unknown rather than confirmed complete. No unauthorized information is disclosed, and viewing does not publish materials or open sessions. |
| Dependencies | FR-038, FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-AnnualGeneralMeeting, DM-Proposal, DM-ProposalVersion, DM-SupportingDocument, DM-Resolution, DM-VotingConfiguration, DM-VotingSession, DM-ProposalComplianceReview; UC-29 steps 1–3, A1 and AR-S05-C02/C04, AR-S06-C01 scope extensions. |
| History | Created: 2026-12-11 |


### FR-041 — Organize draft AGM agenda

| Field | Value |
|---|---|
| Requirement # | FR-041 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-29; UC-10 (general scope) |
| Goal / Task References | G7, T7.2 |
| Description | The system shall allow an authorized administrator to arrange permitted draft agenda ordering of existing eligible items for an AGM while preserving substantive content and exact item versions. |
| Rationale | Support meeting preparation without bypassing proposal, approval or publication controls. |
| Originator | S05-C01 |
| Fit Criterion | Given eligible items belonging to the selected AGM, valid confirmed ordering is accepted with mandatory audit evidence and an updated preparation overview. Meeting association, identity, current versions, preparation constraints and permissions are checked again before acceptance. Unauthorized, stale or invalid changes and audit failures preserve the previous effective preparation state. Published agenda changes are not ordinary draft edits. No substantive content modification, published resolution creation, legal approval, publication, voting configuration or authority grant occurs. |
| Dependencies | FR-038, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-AnnualGeneralMeeting, DM-Proposal, DM-ProposalVersion, DM-Resolution; UC-29 steps 3–6 and alternatives; S05-C01 review (draft agenda representation pending). |
| History | Created: 2026-12-11 |


### FR-042 — Present AGM administration overview

| Field | Value |
|---|---|
| Requirement # | FR-042 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-30 |
| Goal / Task References | G7, T7.3 |
| Description | The system shall provide an authorized administrator with a read-only AGM administration overview derived from authoritative meeting and governance records within the applicable company and meeting scope. |
| Rationale | Support coordinated administration and identification of outstanding activities without creating a competing authoritative dataset. |
| Originator | S05-C01 |
| Fit Criterion | For a selected AGM, display permitted schedule, preparation, proposal/agenda, configuration/publication, eligibility and authorization-review, session, exception, tally/verification/result-publication, compliance and information-exchange/reconciliation statuses where available. Distinguish recorded and effective session state, operational and compliance status, and missing/stale/unavailable data from confirmed empty or complete information; show source/status time where available. Navigation is limited to authorized existing operations. Deny unauthorized disclosure; raw audit, individual voting choices, sensitive ownership, confidential review evidence and preliminary tally numbers are not disclosed by default. Retrieval failure is reported; no governance state is mutated. |
| Dependencies | FR-038, FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-AnnualGeneralMeeting, DM-Proposal, DM-Resolution, DM-Deadline, DM-VotingConfiguration, DM-VotingPublication, DM-VotingSession, DM-OperationalException, DM-ResolutionOutcome, DM-ResultVerificationRecord, DM-ResultPublication; UC-30 steps 1–4, A1–A2 and documented scope extensions. |
| History | Created: 2026-12-11 |


## FC-03 — Proposal Management

### FR-043 — Submit prepared proposal

| Field | Value |
|---|---|
| Requirement # | FR-043 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-25 |
| Goal / Task References | G6, T6.1 |
| Description | The system shall allow an authorized entitled proposer to submit externally prepared proposal content and its supporting document set for an identified AGM under applicable submission rules. |
| Rationale | Enable controlled submission of matters for shareholder consideration. |
| Originator | S04-C01; S04-C02 |
| Fit Criterion | Given valid title/content, zero or more permitted documents, applicable eligibility and submission window, preview and confirm the exact submission and revalidate authority and rules at acceptance. Return a stable proposal identifier, initial version identifier, submission time/status and receipt with mandatory audit evidence. Invalid data/documents, unknown or absent authority, closed submission or storage/audit failure prevent acceptance of any partial proposal or document set. Establish the outcome of an uncertain retry before accepting another submission; no unintended duplicate. Submission creates no published resolution, agenda item or vote. Review prerequisite status follows applicable procedure, not automatic clearance. |
| Dependencies | FR-001, FR-002, FR-033, FR-022, FR-023, FR-046 |
| Conflicts | None identified |
| Supporting Materials | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument, DM-AnnualGeneralMeeting, DM-OrganizationalAuthorization; UC-25 steps 1–7, A1–A4. |
| History | Created: 2026-12-11 |


### FR-044 — View proposal submission status

| Field | Value |
|---|---|
| Requirement # | FR-044 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-26 |
| Goal / Task References | G6, T6.2 |
| Description | The system shall present authorized proposers with the permitted current submission information for their selected AGM and proposer context. |
| Rationale | Enable proposers to monitor submission progress without changing governance state. |
| Originator | S04-C01 |
| Fit Criterion | Display permitted identifier, title, submission time, status, current accepted version and supporting documents; distinguish current accepted from published version and show later review findings, amendment requests and lifecycle stages only when modeled and authorized. Deny unauthorized unpublished content; distinguish unavailable information from no permitted submissions. Viewing does not change lifecycle or grant amendment or publication authority. |
| Dependencies | FR-002, FR-043 |
| Conflicts | None identified |
| Supporting Materials | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument; UC-26 steps 1–6, A1–A3; S06-C01/C03 scope extensions. |
| History | Created: 2026-12-11 |


### FR-045 — Amend accepted unpublished proposal

| Field | Value |
|---|---|
| Requirement # | FR-045 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-27 |
| Goal / Task References | G6, T6.3 |
| Description | The system shall allow an authorized entitled proposer to amend an accepted unpublished proposal by accepting a new immutable version under applicable amendment rules. |
| Rationale | Permit controlled correction without overwriting accepted evidence. |
| Originator | S04-C02 |
| Fit Criterion | Retrieve current base version and permitted documents; require revised content/document set and amendment reason, preview exact differences, confirm and revalidate base version, authority and lifecycle. Link applicable amendment request; accept new version and fixed documents with predecessor/new-version audit evidence and receipt/status. Prior review evidence remains version-specific and applicable reassessment is required; no inherited approval. Reject unauthorized, published/unsupported, stale-base, incomplete, missing-reason or invalid-document requests; stale base requires fresh preview and confirmation. Storage/audit failure preserves prior accepted version and documents without partial acceptance. Resolve uncertain retry outcome before accepting another version. No automatic publication. |
| Dependencies | FR-043, FR-046, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument, DM-OrganizationalAuthorization; UC-27 steps 1–8, A1–A6. |
| History | Created: 2026-12-11 |


### FR-046 — Preserve accepted proposal versions

| Field | Value |
|---|---|
| Requirement # | FR-046 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-25, UC-27 |
| Goal / Task References | G6, T6.1, T6.3 |
| Description | The system shall preserve each accepted proposal version as an immutable snapshot of exact content and fixed supporting document references. |
| Rationale | Maintain attributable historical content and prevent silent replacement. |
| Originator | S04-C02 |
| Fit Criterion | Initial acceptance creates one version; successful amendment creates a distinct version with predecessor, reason, acceptance time and actor/authority evidence. Earlier content and document references remain unchanged; replacement material has a new document identity. All referenced documents belong to the same proposal; at most one current accepted version exists, distinct from any published version. Failed acceptance leaves no partial version or document set. Preservation is subject to unresolved applicable retention rules. |
| Dependencies | FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument; UC-25 step 6; UC-27 steps 4–7; S04-C02 domain constraints. |
| History | Created: 2026-12-11 |


### FR-047 — View authorized proposal version history

| Field | Value |
|---|---|
| Requirement # | FR-047 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-26 |
| Goal / Task References | G6, T6.2, T6.3 |
| Description | The system shall allow an actor with applicable proposal-history permission to inspect permitted accepted proposal versions and their historical evidence. |
| Rationale | Enable accountable review of amendments without unrestricted disclosure. |
| Originator | S04-C02 |
| Fit Criterion | Given history-specific permission, show permitted historical versions, exact content and fixed document references, amendment reason/time/status, distinguishing current accepted and published versions. Current-view permission alone does not grant history access. Deny unauthorized information, distinguish unavailable from empty results, and leave all governance state unchanged. |
| Dependencies | FR-002, FR-046 |
| Conflicts | None identified |
| Supporting Materials | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument; UC-26 steps 3–6, A1–A3. |
| History | Created: 2026-12-11 |


### FR-048 — Preserve exact published resolution content

| Field | Value |
|---|---|
| Requirement # | FR-048 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-18, UC-17, UC-19, UC-03, UC-25, UC-27; UC-32 (publication) |
| Goal / Task References | G6, T6.4 |
| Description | The system shall preserve the immutable content identity of each published resolution and prevent silent substitution of its content or supporting document set throughout voting and result processing. |
| Rationale | Ensure votes, instructions and outcomes refer to the exact content considered. |
| Originator | S04-C02 |
| Fit Criterion | For a proposal-derived resolution, published content and documents match the exact selected accepted ProposalVersion; a non-proposal resolution retains its own immutable content identity. Reject ordinary in-place published changes and stale or mismatched content at vote acceptance, preserving previous valid votes. Assigned instructions and automatic revisions must match the applicable content identity; no silent migration of votes or instructions. Certified outcomes identify the exact content voted upon and do not silently combine distinct identities. Exceptional replacement/reopening and prior-vote treatment remain unresolved. |
| Dependencies | FR-046, FR-002, FR-033 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalVersion, DM-Resolution, DM-VotingPublication, DM-VoteInstruction, DM-AssignedVotingInstruction, DM-ResolutionOutcome; S04-C02 review, T6.4 and cross-use-case constraints. |
| History | Created: 2026-12-11 |


## FC-04 — Proposal Compliance

### FR-049 — Retrieve proposal assessment evidence

| Field | Value |
|---|---|
| Requirement # | FR-049 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-44 |
| Goal / Task References | G6, T6.5 |
| Description | The system shall present an authorized reviewer with the exact selected proposal version, its fixed supporting documents and permitted historical assessment evidence. |
| Rationale | Enable assessment of the actual submitted content. |
| Originator | S06-C01 |
| Fit Criterion | Given scoped review and evidence permission, retrieve the selected AGM, proposal version, fixed documents, permitted history and earlier findings. Deny unauthorized disclosure. Identify missing or unavailable documents and evidence explicitly; do not substitute a newer version or imply clearance. Retrieval leaves governance records unchanged. |
| Dependencies | FR-001, FR-002, FR-046 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalVersion, DM-SupportingDocument, DM-ProposalComplianceReview, DM-OrganizationalAuthorization; UC-44 steps 1–3, A1–A2. |
| History | Created: 2026-12-11 |


### FR-050 — Record version-specific compliance assessment

| Field | Value |
|---|---|
| Requirement # | FR-050 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-44 |
| Goal / Task References | G6, T6.5 |
| Description | The system shall allow an authorized human reviewer to record a scoped compliance assessment of an exact accepted proposal version and its fixed supporting documents. |
| Rationale | Support attributable human assessment against applicable requirements. |
| Originator | S06-C01 |
| Fit Criterion | Record reviewer and authority, exact version, scope, applicable legal/regulatory/corporate requirement references, findings, evidence, limitations and conclusion. Support no concerns identified, concerns identified, insufficient evidence, and justified not applicable per criterion. Missing documents or uncertain rules do not establish clearance. Preview and confirm, revalidate authority, version and evidence applicability, and accept assessment with mandatory audit evidence. Return assessment and outstanding prerequisites. Reject unauthorized or stale acceptance; audit failure preserves prior evidence. No automatic legal judgment, content mutation or publication authorization. |
| Dependencies | FR-049, FR-033, FR-022, FR-023, FR-051 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalComplianceReview, DM-ProposalVersion, DM-LegalCounsel; UC-44 steps 4–9, A1–A4. |
| History | Created: 2026-12-11 |


### FR-051 — Preserve historical compliance assessments

| Field | Value |
|---|---|
| Requirement # | FR-051 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-44 |
| Goal / Task References | G6, T6.5 |
| Description | The system shall preserve each accepted compliance assessment as an immutable identifiable record associated with exactly one proposal version. |
| Rationale | Prevent loss or silent transfer of historical review evidence. |
| Originator | S06-C01 |
| Fit Criterion | A subsequent assessment creates a distinct record with applicable predecessor reference, reviewer, authority, time and evidence; earlier records remain unchanged. After a new proposal version is accepted, earlier assessments remain historical and do not establish current clearance. Concurrent stale review is revalidated; failed acceptance leaves prior evidence unchanged. Preservation remains subject to applicable retention rules. |
| Dependencies | FR-046, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalComplianceReview, DM-ProposalVersion; UC-44 step 8, A3–A4; S06-C01 domain constraints. |
| History | Created: 2026-12-11 |


### FR-052 — Record and communicate proposal review feedback

| Field | Value |
|---|---|
| Requirement # | FR-052 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-45 |
| Goal / Task References | G6, T6.6 |
| Description | The system shall allow an authorized actor to record and communicate scoped review feedback or clarification/amendment requests to permitted recipients. |
| Rationale | Coordinate action on identified findings without bypassing proposal control. |
| Originator | S06-C01 |
| Fit Criterion | Select exact assessment/version, findings, permitted recipients, requested action and rationale; preview, confirm and revalidate permission and identity. Record feedback and mandatory audit evidence atomically and present its status. Distinguish recorded request from delivery; unavailable recipient or failed delivery leaves request outstanding without claiming delivery. Unauthorized or failed acceptance preserves prior state. No direct proposal amendment or clearance. |
| Dependencies | FR-050, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalReviewFeedback, DM-ProposalComplianceReview; UC-45 steps 1–8, A2, A4. |
| History | Created: 2026-12-11 |


### FR-053 — Record authorized feedback responses and disposition

| Field | Value |
|---|---|
| Requirement # | FR-053 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-45 |
| Goal / Task References | G6, T6.6 |
| Description | The system shall allow actors with applicable response or disposition permission to record responses and justified dispositions against the originating proposal review feedback. |
| Rationale | Maintain accountable resolution status and evidence of outstanding disagreement. |
| Originator | S06-C01 |
| Fit Criterion | Given exact request/version and permission, record response or justified no-amendment disposition with evidence, confirmation, revalidation and mandatory audit evidence. Preserve historical feedback and response events. Reject unauthorized responses; disagreement remains unresolved without forced content change. Audit failure preserves prior effective status. Feedback closure does not establish compliance or publication authorization. |
| Dependencies | FR-052, FR-002, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalReviewFeedback, DM-ProposalComplianceReview; UC-45 steps 4–8, A1–A4. |
| History | Created: 2026-12-11 |


### FR-054 — Coordinate proposal amendment and reassessment

| Field | Value |
|---|---|
| Requirement # | FR-054 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-45, UC-27, UC-44 |
| Goal / Task References | G6, T6.6 |
| Description | The system shall associate an applicable review feedback request with the resulting authorized proposal amendment and support reassessment of the exact new version where required. |
| Rationale | Maintain traceability from findings to amended content and subsequent assessment. |
| Originator | S06-C01 |
| Fit Criterion | For an authorized amendment performed separately through UC-27, link the resulting version to the applicable request, preserve the original reviewed version and evidence, and indicate review pending where applicable. Support a separate authorized reassessment through UC-44. No inherited clearance, forced amendment or mandatory automatic reassessment invocation. Invalid or unauthorized linkage and mandatory audit failure preserve prior state. |
| Dependencies | FR-045, FR-046, FR-050, FR-051, FR-052, FR-053, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalReviewFeedback, DM-ProposalVersion, DM-ProposalComplianceReview; UC-45 step 9, A4; S06-C01 UC-27 extension. |
| History | Created: 2026-12-11 |


### FR-055 — Enforce applicable proposal review prerequisites

| Field | Value |
|---|---|
| Requirement # | FR-055 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G6, T6.5, T6.6 |
| Description | The system shall prevent publication of proposal-derived voting materials unless applicable mandatory proposal review prerequisites are established and satisfied for the exact selected content version. |
| Rationale | Prevent publication based on missing, stale or inapplicable compliance evidence. |
| Originator | S06-C01 |
| Fit Criterion | Given established applicability and prerequisite rules, check exact version and document evidence at publication acceptance. Missing, stale, unresolved mandatory evidence or unknown applicability blocks publication. If no review is required under established rules, the review gate alone does not block publication. Feedback closure or a no-concerns assessment alone does not imply formal approval or release authority. Separate publication permission and other prerequisites remain necessary; failed gate leaves prior effective publication unchanged. |
| Dependencies | FR-048, FR-050, FR-051, FR-002, FR-033 |
| Conflicts | None identified |
| Supporting Materials | DM-ProposalComplianceReview, DM-ProposalVersion, DM-VotingPublication; UC-32 steps 3–6, A1; S06-C01 review (mandatory applicability and separate release authorization). |
| History | Created: 2026-12-11 |


## FC-05 — Voting Conditions & Configuration

### FR-056 — Record established voting conditions

| Field | Value |
|---|---|
| Requirement # | FR-056 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-46 |
| Goal / Task References | G7, T7.13 |
| Description | The system shall allow an authorized rule recorder to record human-established voting conditions for the applicable company, AGM and optional resolution scope. |
| Rationale | Establish attributable rule evidence. |
| Originator | S06-C02 |
| Fit Criterion | Record applicable eligibility, weighting, delegation, periods, revision, instruction, veto and tally conditions with source, applicability, effective period, limitations and establishment authority. Preview and confirm exact version; revalidate authority, source freshness and procedure. Accept with mandatory audit and return version/status and downstream impacts. Unauthorized or stale requests are rejected; audit failure preserves prior effective state. Acceptance does not activate or publish rules. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-057, FR-058 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConditionSet, DM-AnnualGeneralMeeting, DM-Resolution; UC-46 steps 1–7, A3–A5 |
| History | Created: 2026-12-11 |


### FR-057 — Validate condition applicability and consistency

| Field | Value |
|---|---|
| Requirement # | FR-057 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-46 |
| Goal / Task References | G7, T7.13 |
| Description | The system shall prevent establishment of voting conditions whose required source, authority, scope, applicability or consistency cannot be established. |
| Rationale | Avoid unsupported rules and invented precedence. |
| Originator | S06-C02 |
| Fit Criterion | Missing or ambiguous source/authority remains unresolved draft, not effective conditions. Distinguish justified not applicable from unknown. Conflicting sets require human clarification; multiple applicable sets require explicit compatible scope and precedence. Valid complete evidence passes this check only; no automatic legal interpretation. |
| Dependencies | FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConditionSet; UC-46 steps 3–6, A1–A2; S06-C02 review |
| History | Created: 2026-12-11 |


### FR-058 — Preserve accepted condition versions

| Field | Value |
|---|---|
| Requirement # | FR-058 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-46 |
| Goal / Task References | G7, T7.13 |
| Description | The system shall preserve each accepted voting condition set as an immutable identifiable version with its source and establishment evidence. |
| Rationale | Retain the historical basis of governance decisions. |
| Originator | S06-C02 |
| Fit Criterion | An accepted revision creates a distinct version with predecessor, scope, source, authority, recording actor and time; earlier versions remain unchanged. Failed acceptance creates no effective version. Retention remains subject to applicable rules. |
| Dependencies | FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConditionSet; UC-46 step 6; S06-C02 domain constraints |
| History | Created: 2026-12-11 |


### FR-059 — Configure resolution-specific voting conditions

| Field | Value |
|---|---|
| Requirement # | FR-059 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-31 |
| Goal / Task References | G7, T7.4 |
| Description | The system shall allow an authorized administrator to accept a resolution-specific voting configuration consistent with exact applicable established condition versions and content identity. |
| Rationale | Prepare voting without inventing rules. |
| Originator | S05-C02; S06-C02 |
| Fit Criterion | Retrieve established evidence and draft; enter applicable periods/timezone, deadline references, allowed choices, majority, weighting, veto and eligibility references. Validate consistency and content identity; preview, confirm and revalidate authority, base, lifecycle and evidence. Accept identifiable version with audit and status. Missing/ambiguous rules, invalid periods/choices, stale or unauthorized requests prevent acceptance; unresolved drafts may remain nonoperational. No substantive content edit or activation. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-057, FR-058, FR-060 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConfiguration, DM-VotingConditionSet, DM-Deadline, DM-Resolution; UC-31 steps 1–7, A1–A4 |
| History | Created: 2026-12-11 |


### FR-060 — Preserve accepted configuration versions

| Field | Value |
|---|---|
| Requirement # | FR-060 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-31 |
| Goal / Task References | G7, T7.4 |
| Description | The system shall preserve accepted voting configurations as immutable versions bound to their exact resolution content and established condition versions. |
| Rationale | Prevent silent alteration of voting rules. |
| Originator | S05-C02; S06-C02 |
| Fit Criterion | Accepted draft revision creates a distinct version; earlier accepted versions and published configuration remain unchanged. Ordinary overwrite of published configuration is rejected. Storage/audit failure preserves prior effective state; uncertain retry is resolved without duplicate accepted version. Exceptional replacement is deferred. |
| Dependencies | FR-058, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConfiguration, DM-VotingConditionSet, DM-VotingPublication; UC-31 step 7, A3–A4 |
| History | Created: 2026-12-11 |


### FR-061 — Compare configuration against established conditions

| Field | Value |
|---|---|
| Requirement # | FR-061 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-47 |
| Goal / Task References | G7, T7.14 |
| Description | The system shall present authorized reviewers with exact configuration and condition versions and discrepancies detectable from their structured values and applicability. |
| Rationale | Support human review of operational rule consistency. |
| Originator | S06-C02 |
| Fit Criterion | Retrieve exact versions, source references and permitted eligibility/authority evidence including UC-34/35 outputs where available. Show structured mismatches and missing evidence explicitly; deny unauthorized disclosure. Disputed or free-text legal meaning requires human clarification, not automatic interpretation. Viewing does not modify governance state. |
| Dependencies | FR-002, FR-058, FR-060 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConfiguration, DM-VotingConditionSet, DM-VotingEntitlement, DM-ProxyVersion; UC-47 steps 1–3, A1–A2 |
| History | Created: 2026-12-11 |


### FR-062 — Record version-specific configuration review

| Field | Value |
|---|---|
| Requirement # | FR-062 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-47 |
| Goal / Task References | G7, T7.14 |
| Description | The system shall allow an authorized human reviewer to record an immutable scoped assessment of an exact configuration version against its applicable established condition versions. |
| Rationale | Preserve attributable review findings without granting release authority. |
| Originator | S06-C02 |
| Fit Criterion | Record reviewer/authority, exact versions, scope, findings, evidence, limitations and conclusion: no concerns, concerns, insufficient evidence or justified criterion-level not applicable. Preview/confirm and revalidate authority and versions; accept new immutable assessment with audit, preserve earlier evidence, show outstanding prerequisites and permitted feedback. Missing evidence is not clearance; stale evidence is historical only; unauthorized or audit-failed acceptance is rejected. Corrections use UC-31 separately; changed versions require applicable reassessment. No direct rights edit or legal certification. |
| Dependencies | FR-061, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConfigurationReview, DM-VotingConfiguration, DM-VotingConditionSet; UC-47 steps 4–7, A1–A4 |
| History | Created: 2026-12-11 |


### FR-063 — Enforce mandatory configuration review prerequisites

| Field | Value |
|---|---|
| Requirement # | FR-063 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32, UC-47 |
| Goal / Task References | G7, T7.14, T7.5 |
| Description | The system shall prevent publication unless applicable mandatory configuration review prerequisites are satisfied for the exact selected configuration and condition versions. |
| Rationale | Prevent release based on missing or stale rule review. |
| Originator | S06-C02; S05-C02 |
| Fit Criterion | At publication acceptance, verify established applicability and exact version evidence. Unknown applicability, mismatch, missing/stale evidence or unresolved mandatory findings block release; established nonapplicability passes this gate only. Separate release authority and other prerequisites remain necessary. Failure preserves prior effective publication. |
| Dependencies | FR-060, FR-062, FR-002, FR-033 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConfigurationReview, DM-VotingPublication, DM-VotingConditionSet; UC-32 steps 3–6; UC-47 A2; S06-C02 review |
| History | Created: 2026-12-11 |


### FR-064 — Control operational use of established rule versions

| Field | Value |
|---|---|
| Requirement # | FR-064 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-31, UC-46, UC-47, UC-32, UC-36; downstream operations |
| Goal / Task References | G7, T7.4, T7.13, T7.14 |
| Description | The system shall enforce applicable established rule-version references at relevant operational acceptance or calculation and prevent silent substitution of rule versions. |
| Rationale | Protect established rights and historical voting evidence when conditions change. |
| Originator | S06-C02; S05-C02 |
| Fit Criterion | Operational configuration binds at least one exact accepted applicable condition version; opening checks effective authorized publication/configuration. Relevant eligibility, delegation, instruction, voting, veto and tally operations revalidate applicable versions. New conditions do not automatically change effective published rules, deadlines, accepted votes or rights, reopen voting or trigger recount. Where safe continuation is uncertain, block affected new operations pending authorized resolution; preserve earlier accepted records. No blanket voting-period restriction on proxy operations. |
| Dependencies | FR-057, FR-058, FR-060, FR-033 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingPublication; S06-C02 review existing changes; UC-46 A5 and UC-47 scope notes |
| History | Created: 2026-12-11 |


## FC-06 — Voting Material Publication

### FR-065 — Validate publication prerequisites

| Field | Value |
|---|---|
| Requirement # | FR-065 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G7, T7.5 |
| Description | The system shall prevent publication of voting materials unless the exact prepared package satisfies established publication authority, timing, audience and completeness requirements. |
| Rationale | Prevent unauthorized or incomplete release. |
| Originator | S05-C02; S06-C01; S06-C02 |
| Fit Criterion | Given an identified AGM and resolution, verify exact content identity, approved document set, accepted configuration and applicable evidence, including FR-055 and FR-063 gates. Valid evidence, permitted timing and audience and separate release authority pass this check only. Missing, stale, ambiguous or mismatched evidence, documents or configuration, unauthorized timing or audience, or unknown mandatory review applicability block release. Revalidate at acceptance; no disclosure or effective state change on failure. |
| Dependencies | FR-002, FR-033, FR-048, FR-055, FR-060, FR-063, FR-064 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingPublication, DM-VotingConfiguration, DM-VotingConditionSet, DM-ProposalVersion, DM-SupportingDocument; UC-32 steps 2–4, 6, A1–A2; S05-C02, S06-C01, S06-C02 reviews. |
| History | Created: 2026-12-11 |


### FR-066 — Preview and confirm publication package

| Field | Value |
|---|---|
| Requirement # | FR-066 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G7, T7.5 |
| Description | The system shall present the exact proposed publication package and scope to the authorized publisher for confirmation before acceptance. |
| Rationale | Prevent accidental release of different materials or to a different audience. |
| Originator | S05-C02; S04-C02 |
| Fit Criterion | Preview identifies AGM, resolution content identity, exact documents, configuration version and intended audience. Confirmation applies only to that package. If relevant versions, scope or evidence change before acceptance, reject stale confirmation and require fresh preview and confirmation. Cancellation or failed revalidation leaves effective publication unchanged. |
| Dependencies | FR-002, FR-033, FR-048, FR-065 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingPublication, DM-ProposalVersion, DM-SupportingDocument, DM-VotingConfiguration; UC-32 steps 3–6, A3. |
| History | Created: 2026-12-11 |


### FR-067 — Publish complete authorized voting materials

| Field | Value |
|---|---|
| Requirement # | FR-067 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G7, T7.5 |
| Description | The system shall make the complete confirmed voting material package available to its authorized audience only upon successful acceptance with mandatory publication and audit evidence. |
| Rationale | Ensure complete controlled release without partial publication. |
| Originator | S05-C02 |
| Fit Criterion | Given confirmed exact materials and satisfied prerequisites, accept publication and make the complete package available, returning publication identifier, time and status. Audit or storage failure prevents partial effective publication and preserves prior effective state. Resolve uncertain retry outcome without duplicate publication. Publication does not open voting, establish legal validity, change substantive content or claim notification delivery. |
| Dependencies | FR-022, FR-023, FR-065, FR-066, FR-068, FR-069 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingPublication, DM-AuditEntry, DM-Resolution; UC-32 steps 6–8, A4; S05-C02 and S05-C04 reviews. |
| History | Created: 2026-12-11 |


### FR-068 — Preserve immutable publication evidence

| Field | Value |
|---|---|
| Requirement # | FR-068 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G7, T7.5 |
| Description | The system shall preserve each accepted publication as an immutable binding of exact resolution content, document set, configuration version, audience scope, publication time and authorization evidence. |
| Rationale | Establish the historical basis of released voting materials. |
| Originator | S05-C02; S04-C02 |
| Fit Criterion | For proposal-derived content bind the exact accepted ProposalVersion; for non-proposal resolutions bind their own immutable content identity. Bind one accepted configuration and exact permitted documents and evidence references. Earlier accepted evidence remains unchanged; ordinary overwrite or a second effective publication for the same resolution is rejected under the normal procedure. Failed acceptance leaves no partial effective record. Exceptional replacement and retention rules remain unresolved. |
| Dependencies | FR-048, FR-060, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingPublication, DM-Resolution, DM-ProposalVersion, DM-SupportingDocument, DM-VotingConfiguration, DM-AuditEntry; UC-32 step 7, A4; S05-C02 domain constraints. |
| History | Created: 2026-12-11 |


### FR-069 — Restrict voting material availability to authorized audience

| Field | Value |
|---|---|
| Requirement # | FR-069 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-32 |
| Goal / Task References | G7, T7.5 |
| Description | The system shall restrict availability of published voting materials to the intended audience under established applicable access and disclosure rules. |
| Rationale | Prevent unauthorized disclosure while making released materials accessible to intended participants. |
| Originator | S05-C02; S01-C06 |
| Fit Criterion | After successful publication, a permitted recipient can access the complete authorized package within applicable scope; an actor outside that scope cannot obtain restricted materials. Unpublished or partially accepted packages are not exposed as published. Access checks use applicable audience and permission rules; unavailable or indeterminate required permission prevents protected disclosure. Availability is not proof of delivery, reading or voting eligibility. No general browsing or notification workflow is implied. |
| Dependencies | FR-002, FR-048, FR-065, FR-068 |
| Conflicts | None identified |
| Supporting Materials | DM-VotingPublication, DM-SupportingDocument, DM-Resolution; UC-32 steps 2, 4, 7, A2; S05-C02 review (authorized audience availability). |
| History | Created: 2026-12-11 |


## FC-07 — Shareholder Information Exchange

### FR-070 — Receive authorized shareholder information

| Field | Value |
|---|---|
| Requirement # | FR-070 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52 |
| Goal / Task References | G3, T3.5 |
| Description | The system shall allow an authorized administrator to obtain shareholder information through an established exchange procedure and identify its source and scope. |
| Rationale | Establish attributable inputs without assuming a provider interface. |
| Originator | S08-C01 |
| Fit Criterion | Given authorized procedure and identified AGM, record source organization and record reference, information categories, scope, reference date, source version, receipt time and available integrity evidence. Distinguish reference date from receipt date. Unauthorized receipt is denied; unavailable provider is reported with clarification or escalation need, not fabricated data. Receipt alone establishes no rights. |
| Dependencies | FR-001, FR-002 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-AnnualGeneralMeeting, DM-ShareRegistry; R3.1; UC-52 steps 1–3, A4; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-071 — Validate received shareholder information

| Field | Value |
|---|---|
| Requirement # | FR-071 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52 |
| Goal / Task References | G3, T3.5 |
| Description | The system shall validate received shareholder information against established source authority, integrity, completeness, applicability and freshness conditions before authoritative use. |
| Rationale | Prevent unreliable information from becoming an authoritative input. |
| Originator | S08-C01 |
| Fit Criterion | Valid evidence passes validation only. Unauthorized source or integrity failure prevents authoritative use; rejected payload is retained only where permitted and minimized. Missing, outdated or indeterminate information remains unresolved, not zero holdings or confirmed absence of authority. Apply applicable reference-date rules rather than assuming latest ownership is correct. |
| Dependencies | FR-070, FR-064 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-RecordDateSnapshot; UC-52 step 4, A1, A3; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-072 — Detect duplicate and conflicting exchanges

| Field | Value |
|---|---|
| Requirement # | FR-072 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52 |
| Goal / Task References | G3, T3.5 |
| Description | The system shall identify duplicate exchanges and conflicting shareholder information and prevent duplicate effective processing or unsupported reconciliation. |
| Rationale | Avoid double processing and arbitrary source selection. |
| Originator | S08-C01 |
| Fit Criterion | Repeated identical exchange produces no duplicate effective processing. Conflicting records or uncertain source precedence are identified and remain unresolved pending authorized clarification; no arbitrary multi-source merge. Distinguish a correction from a duplicate using established source evidence. |
| Dependencies | FR-070, FR-071 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation; UC-52 step 5, A2–A3; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-073 — Accept and preserve validated exchange evidence

| Field | Value |
|---|---|
| Requirement # | FR-073 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52 |
| Goal / Task References | G3, T3.5 |
| Description | The system shall allow authorized acceptance of validated shareholder information and preserve its exact accepted evidence version with mandatory audit evidence. |
| Rationale | Provide reliable historical inputs for later governance operations. |
| Originator | S08-C01 |
| Fit Criterion | Review and confirm exact information and disposition; revalidate authority, source and version at acceptance. Record identifiable immutable accepted evidence, limitations, acceptance time and applicable predecessor with mandatory audit. Failure prevents acceptance and preserves effective rights; corrections do not overwrite earlier evidence. Make accepted evidence available only to separately authorized preparation operations. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-071, FR-072 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-AuditEntry; UC-52 steps 6–8, A5; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-074 — Investigate shareholder information discrepancies

| Field | Value |
|---|---|
| Requirement # | FR-074 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-53 |
| Goal / Task References | G3, T3.6 |
| Description | The system shall allow authorized reconciliation actors to compare original and correction evidence and record findings, affected artifacts and authoritative clarification. |
| Rationale | Identify impacts before any effective rights change. |
| Originator | S08-C01 |
| Fit Criterion | Retrieve exact original and correction evidence without overwrite; identify affected snapshots, entitlements, authority, instructions and accepted votes. Record findings, clarification evidence and procedural prerequisites. Missing clarification or unknown precedence remains unresolved; stale or unauthorized updates are rejected or require current authorized review. Surface applicable exception or escalation needs. |
| Dependencies | FR-002, FR-073 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation, DM-RecordDateSnapshot, DM-VotingEntitlement, DM-ProxyVersion, DM-OperationalException; UC-53 steps 1–5, A1–A3; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-075 — Record authorized reconciliation dispositions

| Field | Value |
|---|---|
| Requirement # | FR-075 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-53 |
| Goal / Task References | G3, T3.6 |
| Description | The system shall allow authorized acceptance of a reconciliation disposition as immutable evidence independent of effective-rights activation. |
| Rationale | Preserve accountable correction decisions and unresolved issues. |
| Originator | S08-C01 |
| Fit Criterion | Record exact original/correction references, findings, authority, disposition, affected artifacts, verification evidence where available and time. Distinguish unresolved, resolved and authorized disposition. Confirm and revalidate case version and authority; accept with mandatory audit and preserve prior dispositions. Audit failure or unauthorized acceptance leaves effective rights and historical votes unchanged. |
| Dependencies | FR-074, FR-033, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationReconciliation, DM-AuditEntry; UC-53 steps 5–6, A1–A4; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-076 — Control downstream use of shareholder information

| Field | Value |
|---|---|
| Requirement # | FR-076 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52, UC-53, UC-33, UC-34, UC-35 |
| Goal / Task References | G3, T3.5, T3.6 |
| Description | The system shall restrict downstream use of shareholder information and corrections to accepted applicable evidence and separately authorized governance procedures. |
| Rationale | Prevent silent changes to voting rights and historical evidence. |
| Originator | S08-C01 |
| Fit Criterion | Only accepted applicable exchange versions with established source applicability and precedence may support new snapshots and entitlement preparation. External representation evidence alone grants no proxy authority. Reconciliation disposition does not activate corrections; affected accepted votes require authorized impact assessment. Preserve historical snapshot, entitlement, authority and vote references; block affected new operations when safe continuation is uncertain. No automatic invalidation, recount, reopening or deadline change. |
| Dependencies | FR-002, FR-064, FR-073, FR-075 |
| Conflicts | None identified |
| Supporting Materials | DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation, DM-RecordDateSnapshot, DM-VotingEntitlement, DM-ProxyVersion; UC-52 step 8; UC-53 step 7, A3–A4; S08-C01 review; S08-C01 architectural review. |
| History | Created: 2026-12-11 |


### FR-182 — Request shareholder identification and holding confirmation

| Field | Value |
|---|---|
| Requirement # | FR-182 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52 |
| Goal / Task References | G3, T3.5 |
| Description | The system shall support authorized requests for shareholder identification or confirmation of eligible holdings through an established exchange procedure and correlate corresponding responses with the originating requests. |
| Rationale | Establish attributable request and response evidence for RS-03.1 without assuming an intermediary interface. |
| Originator | RS-03.1; S08-C01 supporting concern |
| Fit Criterion | Given established procedure and authorized scope, identify request, recipient, reference date, requested information and applicable format. Distinguish recorded, transmitted, failed and unresolved outcomes. Correlate matching responses; flag mismatched or duplicate responses without duplicate effective processing. Missing response is not zero holdings. Receipt is not acceptance or entitlement. Deny unauthorized disclosure. Preserve request acceptance separately from transmission outcome; reuse existing response acceptance procedure. |
| Dependencies | FR-001, FR-002, FR-033, FR-034, FR-035, FR-070, FR-071, FR-072 |
| Conflicts | Exchange authority, procedure and format pending |
| Supporting Materials | RS-03.1 regulatoryRequirements entries 1–2; UC-52; FR-073 and FR-076 downstream consistency; source defect P5-COV-028; P5-07A4-export/nodes.json: UC-52 A6.1–A6.3; main steps 3–8. |
| History | Created: 2026-12-11 Finalized working draft 2026-12-11 (P5-07B.2). |


### FR-183 — Validate participation notices against confirmed holdings

| Field | Value |
|---|---|
| Requirement # | FR-183 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-52, UC-53 |
| Goal / Task References | G3, T3.5, T3.6 |
| Description | The system shall validate applicable participation notices against the corresponding confirmed shareholding position before accepting them as authoritative participation evidence. |
| Rationale | Prevent unsupported participation evidence from establishing rights. |
| Originator | RS-03.1; S08-C01 supporting concern |
| Fit Criterion | Given applicable notice and confirmed holdings, compare established shareholder, meeting, account or allocation, reference date and holding scope as applicable. Matching evidence passes this check only; missing, stale, conflicting or mismatched evidence remains unresolved and is routed for authorized clarification. No automatic entitlement, correction activation or vote invalidation. |
| Dependencies | FR-071, FR-072; FR-074, FR-076 where reconciliation or authoritative downstream use applies |
| Conflicts | Notice applicability, direction and required fields pending |
| Supporting Materials | RS-03.1 regulatoryRequirements entry 3; FR-077 consistency; P5-COV-028; P5-07A4-export/nodes.json: UC-52, UC-53 UC-52 A7.1–A7.2; UC-53 conditional clarification. |
| History | Created: 2026-12-11 Finalized working draft 2026-12-11 (P5-07B.2).; dependency reconciliation 2026-12-11 |


## FC-08 — Eligibility & Voting Entitlement

### FR-003 — Display voting power

| Field | Value |
|---|---|
| Requirement # | FR-003 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-14, UC-01 |
| Goal / Task References | G3, T3.3, T3.4 |
| Description | The system shall display confirmed voting power and its share-class calculation basis to an authorized shareholder for a selected accessible AGM independently of whether voting is open. |
| Rationale | Make entitlement understandable. |
| Originator | S01-C02 |
| Fit Criterion | With effective confirmed inputs, display power matching FR-080 and applicable holdings, weights and basis. Confirmed zero is shown with reason; missing snapshot or calculation failure is explained without claiming zero or confirmed power; offer retry for calculation failure. Deny unauthorized access. Viewing does not mutate rights, proxies or votes. |
| Dependencies | FR-001, FR-002, FR-080, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-14 steps 1–5, 7, alternatives 2a, 3a, 4a–4c; UC-01 step 2; DM-VotingEntitlement, DM-RecordDateSnapshot; S01-C02, S05-C03 reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-004 — Display resolution eligibility

| Field | Value |
|---|---|
| Requirement # | FR-004 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-14, UC-01 |
| Goal / Task References | G3, T3.2, T3.4 |
| Description | The system shall display resolution-specific eligibility and applicable restrictions separately from current authority to cast a vote. |
| Rationale | Distinguish underlying rights from temporary submission restrictions. |
| Originator | S01-C02 |
| Fit Criterion | Show available resolutions, eligibility and reasons, including applicable proxy scope and voting-window restrictions. An entitled shareholder with conflicting effective proxy authority sees entitlement and casting restriction separately. Incomplete agenda or rules are identified as unknown, not confirmed eligibility. Unauthorized disclosure is denied; viewing changes no governance state. |
| Dependencies | FR-002, FR-003, FR-079, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-14 step 6, alternatives 6a–6b; UC-01 step 2; DM-Resolution, DM-VotingEntitlement, DM-ProxyVersion; S01-C02 review. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-077 — Establish authoritative record-date snapshot

| Field | Value |
|---|---|
| Requirement # | FR-077 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-33 |
| Goal / Task References | G3, G7, T3.1, T7.6 |
| Description | The system shall allow an authorized administrator to establish a record-date snapshot from accepted applicable authoritative shareholder information. |
| Rationale | Provide reliable ownership evidence for entitlement establishment. |
| Originator | S05-C03; S08-C01 |
| Fit Criterion | Identify AGM, authoritative source and established record date; validate date, completeness, duplicates, holdings/class references and consistency using FR-071/072/076. Present findings and proposed snapshot; confirm and revalidate source, version and authority. Accept with mandatory audit and return identity/status. Untrusted, incomplete or conflicting inputs remain unresolved; stale acceptance rejected; audit failure preserves prior state and uncertain retry avoids duplicate acceptance. No source ownership edits or automatic rights changes. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-071, FR-072, FR-076, FR-078 |
| Conflicts | None identified |
| Supporting Materials | UC-33 steps 1–7, A1–A3; DM-RecordDateSnapshot, DM-ShareRegistry, DM-Holding; R3.1; S05-C03, S08-C01 reviews.; RS-02.1 (record-date eligibility supporting evidence; legal applicability pending) |
| History | Created: 2026-12-11 |


### FR-078 — Preserve immutable snapshot evidence

| Field | Value |
|---|---|
| Requirement # | FR-078 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-33 |
| Goal / Task References | G3, T3.1 |
| Description | The system shall preserve each accepted record-date snapshot as an immutable identifiable version referencing its authoritative source and exact holding facts. |
| Rationale | Retain the historical ownership basis. |
| Originator | S05-C03; S08-C01 |
| Fit Criterion | Record AGM, record date, source reference, version, obtained/accepted times and validation status; bind immutable holding facts, not mutable current holdings. Corrected evidence creates a new version without overwriting earlier evidence. Missing historical exchange evidence is explicit, not fabricated. Acceptance alone does not activate changed rights. Preserve evidence subject to applicable retention rules. |
| Dependencies | FR-073, FR-076, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-33 step 7, A3; DM-RecordDateSnapshot, DM-Holding, DM-ShareRegistry; S05-C03 domain constraints, S08-C01 review. |
| History | Created: 2026-12-11 |


### FR-079 — Determine shareholder eligibility

| Field | Value |
|---|---|
| Requirement # | FR-079 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-34, UC-14 |
| Goal / Task References | G3, T3.2; G7, T7.6 |
| Description | The system shall determine shareholder eligibility using accepted applicable record-date evidence and established eligibility conditions. |
| Rationale | Prevent unsupported participation decisions. |
| Originator | S01-C02; S05-C03 |
| Fit Criterion | Given confirmed inputs, distinguish eligible and ineligible according to established conditions, with reasons and provenance; evaluate resolution-specific restrictions where applicable rules establish them. Missing or ambiguous source or rules remain unresolved, not zero or confirmed ineligible. No arbitrary administrative override; stale inputs require recalculation. |
| Dependencies | FR-057, FR-064, FR-076, FR-078 |
| Conflicts | None identified |
| Supporting Materials | UC-34 steps 2–5, A1–A2; UC-14 steps 4, 6; DM-VotingEntitlement, DM-RecordDateSnapshot, DM-VotingConditionSet; S01-C02, S05-C03 reviews.; RS-02.1 (record-date eligibility supporting evidence; legal applicability pending) |
| History | Created: 2026-12-11 |


### FR-080 — Calculate share-class weighted voting power

| Field | Value |
|---|---|
| Requirement # | FR-080 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-05, UC-34, UC-14 |
| Goal / Task References | G3, T3.3; G7, T7.6 |
| Description | The system shall calculate voting power from accepted applicable record-date holdings and established share-class weighting conditions, retaining the calculation basis. |
| Rationale | Ensure reproducible voting power without invented weighting rules. |
| Originator | S01-C02; S05-C03 |
| Fit Criterion | For confirmed holdings and established weights, computed power matches the applicable configured calculation and identifies snapshot, holding facts, share classes and rule versions. Confirmed zero is distinguishable from unavailable or failed calculation. Missing or ambiguous rules or inputs produce unresolved results; stale calculations are rejected and recalculated. Do not infer allocation-specific rounding or weights from aggregate power. |
| Dependencies | FR-064, FR-076, FR-078, FR-079 |
| Conflicts | None identified |
| Supporting Materials | UC-05 scope notes (diagram-only); UC-34 steps 2–5, A1–A2; UC-14 steps 4–5; DM-Holding, DM-ShareClass, DM-VotingEntitlement; S05-C03, S06-C02 reviews. |
| History | Created: 2026-12-11 |


### FR-081 — Establish effective voting entitlement

| Field | Value |
|---|---|
| Requirement # | FR-081 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-34 |
| Goal / Task References | G3, T3.2, T3.3; G7, T7.6 |
| Description | The system shall allow an authorized administrator to establish a permitted entitlement baseline from confirmed eligibility and voting-power results. |
| Rationale | Separate calculated results from effective rights. |
| Originator | S05-C03 |
| Fit Criterion | Present eligible, ineligible and unresolved results with source/rule provenance; confirm exact proposed baseline and revalidate inputs and authority. Establish only permitted results with mandatory audit; return status and discrepancies. Reject stale computations and preserve previous effective state on audit failure. Unresolved results cannot become confirmed rights; no assumed partial activation policy. Corrections affecting established rights require separately authorized controlled reconciliation before activation. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-076, FR-079, FR-080, FR-082 |
| Conflicts | None identified |
| Supporting Materials | UC-34 steps 5–8, A1–A4; DM-VotingEntitlement, DM-RecordDateSnapshot, DM-AuditEntry; S05-C03, S08-C01 reviews. |
| History | Created: 2026-12-11 |


### FR-082 — Preserve historical entitlement evidence

| Field | Value |
|---|---|
| Requirement # | FR-082 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-34 |
| Goal / Task References | G3, T3.2, T3.3; G7, T7.6 |
| Description | The system shall preserve identifiable historical entitlement baselines and their exact snapshot and rule basis when effective entitlements change. |
| Rationale | Protect the evidence underlying accepted votes and authority. |
| Originator | S05-C03; S08-C01 |
| Fit Criterion | Each established entitlement references exactly one accepted snapshot and identifiable applicable rule basis. Authorized changes preserve earlier evidence and effective ordering. No silent migration or invalidation of accepted votes, instructions or authority; corrected evidence does not automatically activate rights. Failed acceptance preserves previous effective state; affected new operations are blocked where safe continuation is uncertain. Retention remains subject to applicable rules. |
| Dependencies | FR-064, FR-076, FR-078, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-34 steps 7–8, A3–A4; DM-VotingEntitlement, DM-RecordDateSnapshot, DM-ProxyVersion; S05-C03 domain constraints, S08-C01 review. |
| History | Created: 2026-12-11 |


### FR-083 — Review representative authorizations and conflicts

| Field | Value |
|---|---|
| Requirement # | FR-083 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-35 |
| Goal / Task References | G7, T7.7; G2, T2.2 |
| Description | The system shall allow authorized administrators to review effective and historical representative authorizations and potential authority conflicts without modifying governance state. |
| Rationale | Support accountable administrative oversight without granting authority. |
| Originator | S05-C03 |
| Fit Criterion | For permitted AGM/principal/representative, display exact authorization versions, scope, validity, entitlement basis, determination time, status and reasons. Apply established shared validation semantics; overlap alone is not proof of conflict. Distinguish missing/stale records from confirmed absence; identify clarification/escalation needs. Deny unauthorized disclosure; no individual voting choices by default, grant, revoke, override, scope change or vote edit. |
| Dependencies | FR-001, FR-002, FR-064, FR-076, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-35 steps 1–6, A1–A3; UC-06 shared semantics only; DM-ProxyVersion, DM-VotingEntitlement; S05-C03 review. |
| History | Created: 2026-12-11 |


## FC-09 — Proxy & Delegation Management

### FR-010 — Appoint representative

| Field | Value |
|---|---|
| Requirement # | FR-010 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02 |
| Goal / Task References | G2, T2.1 |
| Description | The system shall allow an authorized shareholder or organizational delegation manager to propose a scoped representative grant. |
| Rationale | Establish attributable scoped authority. |
| Originator | S01-C04; S02-C01 |
| Fit Criterion | Select known verified representative, AGM, resolution scope, allocation, validity and binding/discretion conditions. Validate applicable proxy rules and deadline, require confirmation and step-up authentication, revalidate permission and eligibility at acceptance. Valid grant creates Pending only, with audit and applicable notification obligation. Invalid selection, failed verification or acceptance leaves effective authority unchanged. Institutional voting permission alone is insufficient. |
| Dependencies | FR-002, FR-031, FR-033, FR-022, FR-023, FR-085, FR-088 |
| Conflicts | None identified |
| Supporting Materials | UC-02 steps 1–8, alternatives 1a,3a,3b,4a,6a,7a; DM-Proxy, DM-VotingAllocation, DM-OrganizationalAuthorization; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-011 — Activate accepted proxy

| Field | Value |
|---|---|
| Requirement # | FR-011 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-07, UC-06 |
| Goal / Task References | G2, T2.1, T2.2 |
| Description | The system shall activate a pending proxy only after authorized representative acceptance and successful current delegation validation. |
| Rationale | Prevent premature authority. |
| Originator | S02-C01; S03-C02 |
| Fit Criterion | Authenticate representative and verify exact pending grant, current permission, validity, entitlement, conflicts and applicable acceptance conditions. Valid acceptance establishes effective version with audit and applicable notification obligation. Failed authentication leaves pending until expiry; invalid or stale acceptance does not activate. Replacement follows FR-087. Pending and declined grants confer no effective rights. |
| Dependencies | FR-010, FR-033, FR-085, FR-088, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-02 steps 9–10, 9a,9b,10a; UC-07 diagram-only; UC-06 step 6; DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-012 — Revoke proxy

| Field | Value |
|---|---|
| Requirement # | FR-012 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02 |
| Goal / Task References | G2, T2.3 |
| Description | The system shall allow authorized revocation of effective proxy authority under applicable revocation conditions. |
| Rationale | Restore control over future actions. |
| Originator | S01-C04; S02-C01 |
| Fit Criterion | Select exact effective proxy, validate management permission, revocation rules and separate deadline, confirm and revalidate at acceptance. Permitted revocation is immediately effective under working UC-02 rule, without representative acceptance; record audit and notification obligation. Invalid request or failed system-controlled acceptance preserves prior effective authority. Prior valid votes remain until permitted revision. Independently established external revocation is not extended by recording failure. |
| Dependencies | FR-002, FR-033, FR-022, FR-023, FR-088, FR-089 |
| Conflicts | None identified |
| Supporting Materials | UC-02 R1–R3,10a; DM-ProxyVersion; S03-C03 review; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-013 — Validate effective delegated authority

| Field | Value |
|---|---|
| Requirement # | FR-013 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-06, UC-18 |
| Goal / Task References | G2, T2.2 |
| Description | The system shall reject delegated voting actions unless effective authority covers the exact principal, resolution and underlying allocation at acceptance. |
| Rationale | Prevent exercise outside effective rights. |
| Originator | S02-C01; S03-C02 |
| Fit Criterion | Revalidate current actor permission, exact effective proxy version, confirmed entitlement, scope, allocation, validity and conflicts. Pending, expired, revoked, out-of-scope, conflicting or indeterminate authority rejects affected operation even with earlier active display. No pooled principal rights; applicable instructions checked separately under FR-017. Preserve earlier valid votes; hard expiry enforced even if status recording fails. |
| Dependencies | FR-002, FR-033, FR-064, FR-076, FR-081, FR-085, FR-089 |
| Conflicts | None identified |
| Supporting Materials | UC-06 steps 2–6,6a; UC-02 R2–R3; S03-C02 review; DM-ProxyVersion, DM-VotingEntitlement; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-014 — Expand delegation

| Field | Value |
|---|---|
| Requirement # | FR-014 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-16, UC-07 |
| Goal / Task References | G2, T2.4 |
| Description | The system shall keep proposed additional delegated authority pending until renewed representative acceptance and successful revalidation. |
| Rationale | Prevent unaccepted expansion. |
| Originator | S02-C01 |
| Fit Criterion | Validate exact base version, management permission, applicable modification deadline, allocation and instruction compatibility; confirm with additional verification where required. Pure expansion preserves existing valid scope; additional scope becomes effective only after renewed acceptance and revalidation with audit and notification obligation. Decline or expiry preserves existing effective scope. Mixed requests remain unresolved until policy established. |
| Dependencies | FR-011, FR-033, FR-085, FR-086, FR-088, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-16 steps 1–10,2a,6a–6c,7a,8a,9a,10a; DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-015 — Restrict delegation

| Field | Value |
|---|---|
| Requirement # | FR-015 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-16 |
| Goal / Task References | G2, T2.4 |
| Description | The system shall apply a permitted pure restriction at its applicable effective time without renewed representative acceptance. |
| Rationale | Allow reduction of delegated authority. |
| Originator | S02-C01 |
| Fit Criterion | Validate exact base, management permission, deadline, allocation and instruction compatibility; confirm and revalidate with additional verification where required. Removed scope cannot authorize future votes after effective time; record audit and notification obligation. Preserve prior valid votes and previously committed independent transitions. No silent restoration of removed rights. Mixed requests unresolved; complete revocation uses FR-012. |
| Dependencies | FR-033, FR-085, FR-088, FR-089, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-16 steps 1–10,2a,6a–6c,7a,8a,9b,10a; DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-028 — Inspect received authorizations

| Field | Value |
|---|---|
| Requirement # | FR-028 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-24 |
| Goal / Task References | G2, T2.5 |
| Description | The system shall allow representatives to inspect received authorizations separately by represented shareholder within permitted disclosure scope. |
| Rationale | Make received authority understandable. |
| Originator | S03-C01 |
| Fit Criterion | Select AGM and authorization; show principal, allocation, resolution, delegated power, exact effective version, validity, restrictions, status and determination time. Separate active from currently exercisable, pending expansion from effective scope, personal from delegated rights. Show historical states only where permitted; missing or stale evidence explicit, empty only if confirmed none. No own shareholding or open voting required; deny unrelated disclosure; no mutation. Instruction detail deferred to FR-029. |
| Dependencies | FR-001, FR-002, FR-003, FR-013, FR-081, FR-088 |
| Conflicts | None identified |
| Supporting Materials | UC-24 steps 1–10,3a,5a–5b,6a–6f,7a,9a–9b; DM-ProxyVersion, DM-VotingAllocation; applicable stakeholder architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-084 — Inspect existing outgoing delegations

| Field | Value |
|---|---|
| Requirement # | FR-084 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-16 |
| Goal / Task References | G2, T2.1, T2.4 |
| Description | The system shall present existing delegations to authorized shareholder delegation managers within the relevant principal and AGM scope. |
| Rationale | Support informed management of existing grants. |
| Originator | S01-C04; S02-C01 |
| Fit Criterion | After authorization show selectable existing grants, current scope, allocation, validity, status and pending changes where applicable. Deny unrelated principal disclosure; distinguish unavailable evidence from confirmed empty list. Inspection alone changes no authority. |
| Dependencies | FR-001, FR-002, FR-088 |
| Conflicts | None identified |
| Supporting Materials | UC-02 step 1; UC-16 steps 1–4; DM-Proxy, DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 |


### FR-085 — Validate proposed delegation eligibility

| Field | Value |
|---|---|
| Requirement # | FR-085 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-06, UC-02, UC-16 |
| Goal / Task References | G2, T2.2 |
| Description | The system shall validate proposed delegation or modification against established eligibility, allocation, scope, validity and conflict conditions. |
| Rationale | Prevent invalid or excessive delegated rights. |
| Originator | S02-C01; S03-C02 |
| Fit Criterion | Identify principal, representative, AGM, underlying holding/share-class allocation, scope and interval; evaluate verified representative, entitlement, applicable rules and relevant instruction assignments. Reject invalid or insufficient evidence with reason. Evaluate overlapping validity and underlying rights; overlapping resolution alone does not prove conflict. Permit nonconflicting grants where rules allow; actual conflict requires correction or permitted replacement. Revalidate before activation; actor permission remains separate. |
| Dependencies | FR-002, FR-064, FR-076, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-06 steps 1–6,3a,4a,5a,6a; UC-02 step 6; UC-16 step 6; DM-VotingAllocation, DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 |


### FR-086 — Handle declined and expired delegations

| Field | Value |
|---|---|
| Requirement # | FR-086 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-07, UC-16 |
| Goal / Task References | G2, T2.1, T2.4 |
| Description | The system shall record permitted decline and expiry outcomes without granting pending authority or reversing independently effective authority changes. |
| Rationale | Prevent abandoned grants from affecting effective rights. |
| Originator | S02-C01; S03-C01 |
| Fit Criterion | Authorized representative decline or applicable timeout ends pending grant/expansion as declined or expired, records outcome and applicable notification obligation. Failed authentication is not decline. Declined or expired replacement preserves existing valid authority. Effective validity expiry prevents future voting even if recording fails; preserve prior votes and historical evidence. Do not restore independently removed scope. |
| Dependencies | FR-002, FR-022, FR-023, FR-088 |
| Conflicts | None identified |
| Supporting Materials | UC-02 9a–9b; UC-16 9a; UC-06 6a; DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 |


### FR-087 — Atomically replace conflicting delegation

| Field | Value |
|---|---|
| Requirement # | FR-087 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-09 |
| Goal / Task References | G2, T2.1, T2.2, T2.3 |
| Description | The system shall replace an actual conflicting effective delegation only through an authorized atomic effective transition. |
| Rationale | Avoid replacement-induced gaps and duplicate authority. |
| Originator | S01-C04; S02-C01 |
| Fit Criterion | Where rules permit actual conflicting replacement, confirm old and proposed grants with step-up verification; new grant pending until authorized acceptance and current validation. Revoke old and activate new together with mandatory audit and applicable notification obligations. Failure, decline or expiry leaves prior valid authority unchanged subject to independent expiry or revocation. No switch merely because another active nonconflicting grant exists. |
| Dependencies | FR-010, FR-011, FR-012, FR-033, FR-085, FR-088, FR-089, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-02 6b,7–10,9a,10a; UC-09 diagram-only; DM-ProxyVersion; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 |


### FR-088 — Preserve immutable delegation versions

| Field | Value |
|---|---|
| Requirement # | FR-088 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-16 |
| Goal / Task References | G2, T2.1, T2.3, T2.4 |
| Description | The system shall preserve immutable identifiable delegation authority versions and attributable lifecycle transitions. |
| Rationale | Retain historical authority evidence. |
| Originator | S02-C01; S02-C03 |
| Fit Criterion | Record exact principal, representative, AGM, scope, allocation, validity, authority basis, status, predecessor, actor, effective ordering and audit outcome. Accepted changes preserve earlier versions and vote references; failed system-controlled transition does not create effective authority. Uncertain retry resolves existing outcome without duplicate transition. Retention subject to applicable rules. |
| Dependencies | FR-022, FR-023, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-02 step 10,R2–R3,10a; UC-16 step 10,10a; DM-ProxyVersion, DM-OrganizationalAuthorization; S02-C03 review; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 |


### FR-089 — Resolve concurrent authority changes and voting

| Field | Value |
|---|---|
| Requirement # | FR-089 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-02, UC-16, UC-01, UC-18 |
| Goal / Task References | G2, T2.2, T2.3, T2.4 |
| Description | The system shall establish unambiguous effective ordering between delegation transitions and voting acceptance. |
| Rationale | Preserve valid votes while preventing unauthorized future actions. |
| Originator | S01-C04; S02-C01 |
| Fit Criterion | For concurrent revocation, restriction, replacement or expiry and voting, evaluate exact authority at acceptance. Valid vote accepted before effective loss remains effective until permitted revision; affected attempt after loss is rejected without changing prior ballot. Mandatory audit records effective ordering; failed system-controlled transition preserves prior state but cannot extend hard expiry or independently effective revocation. No prescribed concurrency technology. Ordering establishes the effective authority basis consumed by FR-013; it does not depend on FR-013 validation or independently authorize voting. |
| Dependencies | FR-022, FR-023, FR-033, FR-088 |
| Conflicts | None identified |
| Supporting Materials | UC-02 R2–R3; UC-16 step 10; UC-06 6a; S01-C04 review; DM-ProxyVersion, DM-VoteInstruction; applicable stakeholder architectural reviews. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-003; P5-DEP-002). |


## FC-10 — Voting Instruction Management

### FR-016 — Record assigned instructions

| Field | Value |
|---|---|
| Requirement # | FR-016 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17 |
| Goal / Task References | G1.2, T1.3 |
| Description | The system shall allow an authorized institutional instruction manager to record, assign and revise externally determined voting decisions for exact representative and allocation contexts. |
| Rationale | Enable faithful execution without internal investment workflows |
| Originator | S02-C02 |
| Fit Criterion | Select AGM, permitted resolution, allocation and representative; identify exact published content including non-proposal identity, choice and quantity. Preview and confirm exact assignment; revalidate under FR-090 and record version and mandatory audit under FR-092. Reject stale or unauthorized assignments without effective change. Return explicit outcome; assignment alone is not vote execution. Record applicable notification obligation. |
| Dependencies | FR-002, FR-033, FR-048, FR-064, FR-081, FR-090, FR-092, FR-022, FR-023 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 1–9, 11, 9a; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-017 — Enforce binding instructions

| Field | Value |
|---|---|
| Requirement # | FR-017 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-19, UC-01, UC-18, UC-17 |
| Goal / Task References | G1.2, T1.4 |
| Description | The system shall reject delegated voting submissions and revisions that do not comply with the applicable effective instruction and exact voting context at acceptance. |
| Rationale | Prevent unauthorized choices and quantities |
| Originator | S02-C02; S03-C02; S04-C02 |
| Fit Criterion | Matching effective binding choice, allocation, quantity and exact published content passes this check only. Reject missing required institutional instruction, contradictory, stale, ambiguous or unavailable applicability, or mismatched content. Enforce applicable individual binding instructions; individual discretion passes only if explicitly permitted and no binding instruction prohibits choice. Personal voting unaffected. Apply to automated revisions; preserve previous valid vote on rejection. |
| Dependencies | FR-013, FR-033, FR-048, FR-064, FR-092 |
| Conflicts | None identified |
| Supporting Materials | UC-19 steps 1–4, 4a–4d; UC-17 step 10; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-018 — Display instruction execution status

| Field | Value |
|---|---|
| Requirement # | FR-018 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-20 |
| Goal / Task References | G1.2, T1.5 |
| Description | The system shall display authorized institutional instruction execution status derived from exact assigned versions and accepted voting evidence. |
| Rationale | Enable verification of actual execution |
| Originator | S02-C02; S02-C04; S02-C03 |
| Fit Criterion | Compare exact choices, allocations, quantities and applicable versions. Distinguish awaiting execution, executed as instructed, mismatch, automatic revision failed and unavailable or uncertain evidence. Allow scoped evidence inspection; deny unauthorized disclosure. No assignment-only success, certified counting claim or mutation. |
| Dependencies | FR-002, FR-024, FR-092, FR-095 |
| Conflicts | None identified |
| Supporting Materials | UC-20 steps 1–7, 4a, 2a; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-029 — Inspect applicable instructions

| Field | Value |
|---|---|
| Requirement # | FR-029 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-24 |
| Goal / Task References | G2, T2.5; G1.2, T1.4 |
| Description | The system shall display applicable voting instructions separately from received authority within each authorized represented shareholder context. |
| Rationale | Enable correct delegated voting |
| Originator | S03-C02 |
| Fit Criterion | Display permitted principal, resolution, allocation, choice, quantity, version, effective status and binding/discretion distinction. Pending changes not effective; missing, ambiguous or unavailable instructions explicit. Separate personal and other principal contexts; no unauthorized disclosure or modification. Display does not authorize later voting. |
| Dependencies | FR-002, FR-028, FR-092 |
| Conflicts | None identified |
| Supporting Materials | UC-24 instruction details and S03-C02 scope notes; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-090 — Validate proposed instruction assignments

| Field | Value |
|---|---|
| Requirement # | FR-090 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17 |
| Goal / Task References | G1.2, T1.3 |
| Description | The system shall validate proposed assignments against established authority, entitlement, allocation, content and procedural conditions. |
| Rationale | Prevent invalid directives becoming effective |
| Originator | S02-C02; S04-C02 |
| Fit Criterion | Check instruction-management permission, representative scope and validity, exact published content, eligible resolution, choice, quantity, underlying rights and applicable period/deadline. Reject missing or conflicting evidence and duplicate underlying rights. Revalidate exact item and group at acceptance; stale confirmation requires fresh review. Management permission does not imply revision authority. |
| Dependencies | FR-002, FR-033, FR-048, FR-064, FR-076, FR-081, FR-085 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 4–8; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Created: 2026-12-11 |


### FR-091 — Manage bulk instruction assignments

| Field | Value |
|---|---|
| Requirement # | FR-091 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17 |
| Goal / Task References | G1.2, T1.3 |
| Description | The system shall support confirmed bulk instruction assignments with hybrid acceptance of independent items and atomic dependent groups. |
| Rationale | Support efficient assignment without inconsistent partial decisions |
| Originator | S02-C02; S02-C04 |
| Fit Criterion | Preview common or item-specific assignments and dependency groups before confirmation. Establish independence from shared rights, allocation, split intent, authority and instruction constraints; different resolutions alone insufficient. Revalidate each item/group and cross-group constraints. Independent valid items may commit separately; dependent or uncertain groups cannot partially commit. Audit failure prevents affected commit. Return accepted, rejected and not-committed outcomes with reasons; retry only intended failed items/groups with fresh validation and no duplicate accepted operations. Report revision outcomes separately; do not resolve directive activation policy. For uncertain assignment acceptance, resolve the actual committed outcome before retrying or claiming rejection; if unresolved, retain unknown status and prevent duplicate acceptance. Test independent and dependent groups separately. |
| Dependencies | FR-016, FR-022, FR-023, FR-033, FR-090, FR-092 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 3–4, 8–11; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-001). |


### FR-092 — Preserve immutable assigned instruction versions

| Field | Value |
|---|---|
| Requirement # | FR-092 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17 |
| Goal / Task References | G1.2, T1.3 |
| Description | The system shall preserve identifiable immutable accepted assigned instruction versions and their exact authority and content basis. |
| Rationale | Maintain historical decision evidence |
| Originator | S02-C02; S02-C03; S04-C02 |
| Fit Criterion | Record principal, representative, AGM, resolution content identity, allocation, choice, quantity, status/effective time, predecessor, initiating actor and organizational authority evidence. Preserve prior versions and accepted vote references. Mandatory audit failure prevents affected assignment acceptance. Distinguish pending from effective; do not invent activation or rollback policy after failed automatic revision. Retention subject to applicable rules. |
| Dependencies | FR-022, FR-023, FR-048, FR-088, FR-090 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 9–11, 9a; S03-C02 domain generalization; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Created: 2026-12-11 |


### FR-093 — Automatically initiate permitted vote revisions

| Field | Value |
|---|---|
| Requirement # | FR-093 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17, UC-19 |
| Goal / Task References | G1.2, T1.3, T1.4 |
| Description | The system shall automatically initiate the applicable revision of a corresponding previously accepted vote when an institutional assigned instruction is revised, without manual representative resubmission. |
| Rationale | Keep accepted votes aligned with authorized revised decisions |
| Originator | S02-C02 |
| Fit Criterion | No corresponding accepted vote means no automatic first vote. For corresponding accepted vote, require explicit separate automatic revision authority; validate current period/deadline, entitlement, eligibility, allocation, proxy, effective instruction, exact same published content and duplicate-rights constraints. No impersonation or reuse of representative session. Successful acceptance with mandatory audit creates new allocation-specific vote version linked to revised directive and supersedes only corresponding prior effective vote. Preserve history and report outcome; failures follow FR-094. An accepted assignment alone does not establish an effective instruction or automatic revision authority. Reuse applicable FR-005/007 acceptance checks without requiring interactive representative confirmation; activation versus rollback policy remains unresolved. |
| Dependencies | FR-013, FR-017, FR-022, FR-023, FR-033, FR-048, FR-064, FR-081, FR-089, FR-092, FR-094, FR-095, FR-006 |
| Conflicts | None identified Instruction activation versus rollback pending. |
| Supporting Materials | UC-17 step 10, 10a–10b; UC-19 step 3; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. Applicable FR-005/007 acceptance checks; no unconditional FR-111 interaction. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-005; P5-DEP-003). |


### FR-094 — Handle failed automatic revisions

| Field | Value |
|---|---|
| Requirement # | FR-094 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17 |
| Goal / Task References | G1.2, T1.3, T1.5 |
| Description | The system shall report automatic revision outcomes, preserving previously accepted votes on confirmed rejection and resolving uncertain acceptance before asserting effective state. |
| Rationale | Prevent failed automation from destroying valid votes |
| Originator | S02-C02 |
| Fit Criterion | Closed period, passed deadline, absent revision authority, expired/revoked proxy, invalid entitlement/allocation, instruction/content conflict or audit failure rejects revision; previous accepted vote remains unchanged. Report separate assignment and revision outcomes and reason; no silent discard or post-deadline retry. Directive activation versus rollback remains unresolved; do not claim atomic directive/vote update or invent effective state. For response loss or uncertain commitment, use FR-114 to resolve actual acceptance before claiming prior vote remains effective or retrying. Unresolved outcome is explicitly unknown. |
| Dependencies | FR-017, FR-022, FR-023, FR-089, FR-092, FR-114 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 10–11, 10a, 9a; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-006; P5-VER-005). |


### FR-095 — Preserve automatic revision attribution

| Field | Value |
|---|---|
| Requirement # | FR-095 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-17, UC-20 |
| Goal / Task References | G1.2, T1.3, T1.5 |
| Description | The system shall record attributable evidence of automatic revision operations and their relationship to original and revised assigned and accepted vote versions. |
| Rationale | Distinguish institutional decision, original representative and actual executor |
| Originator | S02-C02; S02-C03 |
| Fit Criterion | For each attempted revision record institutional initiator, original representative context, actual automated executor, explicit applicable revision authority, exact original/revised assigned versions and original/new accepted vote versions where they exist, time/order and outcome. No fabricated new vote on failure. Mandatory acceptance audit failure preserves previous vote. Authorized execution view derives from this evidence, not a second audit trail. |
| Dependencies | FR-022, FR-023, FR-088, FR-092 |
| Conflicts | None identified |
| Supporting Materials | UC-17 steps 9–11; UC-20 steps 4–7; DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation; applicable S02-C02/S03-C02 architectural reviews. |
| History | Created: 2026-12-11 |


## FC-11 — Authorization & Instruction Notifications

### FR-096 — Identify notifiable authority and instruction changes

| Field | Value |
|---|---|
| Requirement # | FR-096 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-54, UC-02, UC-16, UC-17 |
| Goal / Task References | G2, T2.6, T2.1, T2.3, T2.4; G1.2, T1.3 |
| Description | The system shall identify each relevant accepted authority or instruction transition and its affected representative recipients. |
| Rationale | Ensure relevant changes are communicated without inventing effective transitions |
| Originator | S03-C03 |
| Fit Criterion | For appointment, activation, pending and effective expansion, restriction, validity change, expiry, revocation and supported instruction assignment, amendment or withdrawal, identify exact event, recipient, principal, AGM, version and actual effective status/time. Distinguish pending from effective changes; rejected changes must not be presented as effective. Preserve actual instruction activation outcome without selecting unresolved rollback policy. |
| Dependencies | FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, FR-016, FR-086, FR-087, FR-088, FR-092, FR-094 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-051; S03-C03 Behaviour paragraphs 1 and 3; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11; dependency reconciliation 2026-12-11 |


### FR-097 — Record mandatory notification obligations

| Field | Value |
|---|---|
| Requirement # | FR-097 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-54, UC-02, UC-16, UC-17, UC-21 |
| Goal / Task References | G2, T2.6 |
| Description | The system shall record a durable recipient-specific notification obligation atomically with each applicable system-controlled accepted transition and mandatory audit evidence. |
| Rationale | Prevent accepted changes from losing mandatory communication obligations |
| Originator | S03-C03 |
| Fit Criterion | Given a relevant proposed transition, accept only when source change, notification obligation and mandatory audit evidence can be committed together. Failure preserves previous effective state for affected system-controlled mutation; independent hard expiry or legally effective external revocation remains enforced and is reconciled under FR-100. Inherit validated initiating context; no interactive login for background expiry. |
| Dependencies | FR-022, FR-023, FR-033, FR-096, FR-098 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-051; CR-UC-002, CR-UC-010, CR-UC-011; S03-C03 Behaviour; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-098 — Preserve immutable and unique notification evidence

| Field | Value |
|---|---|
| Requirement # | FR-098 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-54 |
| Goal / Task References | G2, T2.6 |
| Description | The system shall preserve immutable notification event content and traceable communication status, uniquely identified by source event and recipient. |
| Rationale | Preserve attributable history and prevent duplicate notices |
| Originator | S03-C03 |
| Fit Criterion | Record notification identity, source event, event type, exactly one recipient, principal and AGM, at least one exact authorization or instruction version, recorded/effective times, effective status, availability and communication evidence. Validate context consistency. Reprocessing same event/recipient does not create another notice; later events retain distinct records. Status updates do not overwrite event content and remain traceable. Minimize personal data and unnecessary vote choices. |
| Dependencies | FR-022, FR-023, FR-034, FR-035, FR-088, FR-092, FR-096 |
| Conflicts | None identified |
| Supporting Materials | CR-DM-083, CR-DM-124–129; S03-C03 Domain; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-099 — Make recorded notifications available

| Field | Value |
|---|---|
| Requirement # | FR-099 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-54, UC-55 |
| Goal / Task References | G2, T2.6 |
| Description | The system shall make recorded notification obligations available in the authenticated recipient notification view under applicable disclosure rules. |
| Rationale | Provide a reliable means for representatives to obtain updates |
| Originator | S03-C03 |
| Fit Criterion | For a recorded obligation with permitted recipient access, make the exact notice retrievable and record availability evidence. If unavailable, retain obligation and explicit pending or failed status for reconciliation. Do not claim delivery, reading or acknowledgement from availability. No external channel or numerical latency mandated. |
| Dependencies | FR-001, FR-002, FR-097, FR-098 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-051, CR-UC-052; S03-C03 Behaviour; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-100 — Handle notification failures and reconciliation

| Field | Value |
|---|---|
| Requirement # | FR-100 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-54, UC-38, UC-39, UC-40 |
| Goal / Task References | G2, T2.6 |
| Description | The system shall preserve effective governance state and reconcile missing or failed notification evidence according to applicable policy. |
| Rationale | Prevent communication failures from weakening authority enforcement |
| Originator | S03-C03 |
| Fit Criterion | After committed change, communication failure preserves authority and instruction state; retain pending/failed evidence and retry only under applicable policy without duplicate notices. Hard expiry or legally effective external revocation blocks new voting even if notification or audit recording fails; identify missing evidence for reconciliation. Escalate operationally material failures through existing exception procedures. Never extend authority or reverse committed change due solely to communication failure. |
| Dependencies | FR-013, FR-022, FR-023, FR-089, FR-094, FR-097, FR-098 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-051; CR-UC-032–034; S03-C03 Behaviour and Verification; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-101 — View authorization and instruction notifications

| Field | Value |
|---|---|
| Requirement # | FR-101 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-55 |
| Goal / Task References | G2, T2.6 |
| Description | The system shall allow authenticated representatives to retrieve recipient-specific authorization and instruction notices within permitted disclosure scope. |
| Rationale | Provide secure access to relevant updates |
| Originator | S03-C03 |
| Fit Criterion | Authenticate and authorize recipient and principal/AGM scope; show change category, source reference, effective status/time and permitted context. Distinguish missing/unavailable information from confirmed empty results. Deny cross-recipient or cross-principal disclosure. Former representatives may retrieve only permitted minimal termination notice under established access and retention rules; no ongoing confidential details. Viewing is read-only and requires no read receipt or acknowledgement mutation. |
| Dependencies | FR-001, FR-002, FR-034, FR-035, FR-098, FR-099 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-052; S03-C03 Behaviour paragraph 2; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-102 — Distinguish historical notices from current authority

| Field | Value |
|---|---|
| Requirement # | FR-102 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-55, UC-24 |
| Goal / Task References | G2, T2.6, T2.5 |
| Description | The system shall identify stale or superseded notices and allow authorized navigation to current authority and instruction details independently of notification history. |
| Rationale | Prevent reliance on obsolete notices as current authorization |
| Originator | S03-C03 |
| Fit Criterion | For pending expansion followed by activation, or grant followed by revocation, show original event status and identify superseded/stale notice using available authoritative versions. If current status cannot be established, indicate uncertainty. Permit navigation to UC-24 only with current permission; no mandatory include. Reading or acknowledging a notice never grants authority or changes effective instructions. Current acceptance checks remain independent of notices. |
| Dependencies | FR-013, FR-017, FR-028, FR-029, FR-088, FR-092, FR-101 |
| Conflicts | None identified |
| Supporting Materials | CR-UC-018, CR-UC-052; S03-C03 Behaviour paragraphs 2–3; MASTER-ARCHITECTURAL-CHANGES.md; DM-AuthorizationNotification. |
| History | Created: 2026-12-11 |


### FR-181 — Notify the company of proxy appointments and revocations

| Field | Value |
|---|---|
| Requirement # | FR-181 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-60 |
| Goal / Task References | G2, T2.7 |
| Description | The system shall notify the applicable company of proxy appointments and revocations through the established authorized notification procedure, preserving the actual event status and traceable notification outcome. |
| Rationale | Address the distinct company notification obligation documented in RS-02.3 without duplicating representative notification mechanisms or equating passive review with notification. |
| Originator | RS-02.3; related S02-C01 and S03-C03 context, not independent evidence of a company notification obligation. |
| Fit Criterion | Given an established policy fixture defining reportable appointment and revocation events, company recipient scope, permitted payload and notification procedure, identify each applicable event and exact proxy version, principal, AGM, recorded and effective status/time. For a system-controlled accepted transition requiring a durable obligation, record it atomically with the transition and mandatory audit evidence using FR-097 semantics. Notify only the authorized company recipient through the configured procedure and record actual outcome; distinguish pending, available, delivered and acknowledged only where evidenced and applicable. Reprocessing the same event and recipient does not duplicate the obligation. Pending appointment is never described as effective; rejected operations are not reported as accepted changes. Failed communication retains the obligation and does not reverse committed authority changes. Independently effective external revocation is enforced even if notification recording fails; reconcile missing evidence. Reject cross-company disclosure and unnecessary voting choices. Unknown applicability or missing procedure is surfaced for authorized resolution, not represented as successful notification. |
| Dependencies | FR-002, FR-033, FR-034, FR-035; FR-022, FR-023 where mandatory governance evidence applies |
| Conflicts | Privacy and disclosure constraints; company recipient identity, reportable event timing and notification procedure unresolved. Existing DM-Company represents issuer, not recipient authentication or mandate. |
| Supporting Materials | RS-02.3 / systemImplications; FR-010, FR-012, FR-042, FR-083, FR-096–102; P5-COV-027; DM-AuthorizationNotification (restored).; P5-07A4-export/nodes.json: UC-60 steps 1–4, A1–A3; DM-AuthorizationNotification, DM-Company. FR-097, FR-098 and FR-100: scoped consistency/reuse of durable obligation, event identity and failure reconciliation semantics only; representative-specific prerequisites are not company prerequisites. FR-099: related recipient-view behaviour only if an approved company procedure uses it; no company view mandated. |
| History | Created: 2026-12-11 (candidate). Finalized working draft 2026-12-11 (P5-07B.2).; dependency reconciliation 2026-12-11 |


## FC-12 — Voting Session Management

### FR-006 — Enforce effective voting period

| Field | Value |
|---|---|
| Requirement # | FR-006 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-18, UC-17, UC-37 |
| Goal / Task References | G1.1, T1.1a, T1.1b; G7, T7.9 |
| Description | The system shall reject voting submissions and revisions unless the applicable session and established voting conditions permit acceptance at the effective acceptance time. |
| Rationale | Prevent voting outside established periods |
| Originator | S01-C04, S05-C04 |
| Fit Criterion | Test individual, bulk and automatic revision attempts before opening, during permitted availability, after effective closure and after deadline expiry with recorded status still Open. Reject affected attempts outside permitted conditions or with indeterminate applicable evidence; preserve previous valid votes and dependent-group atomicity. Apply exact established boundary semantics, not request arrival time. Do not apply this gate indiscriminately to proxy, instruction management or veto operations. |
| Dependencies | FR-033, FR-064, FR-103, FR-105, FR-106 |
| Conflicts | None identified |
| Supporting Materials | UC-37 A4; S05-C04 existing use-case changes; DM-Deadline, DM-VotingSession; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-103 — Validate voting session opening readiness

| Field | Value |
|---|---|
| Requirement # | FR-103 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-36 |
| Goal / Task References | G7, T7.8 |
| Description | The system shall validate the exact session opening prerequisites against current established governance evidence. |
| Rationale | Prevent premature or unauthorized opening |
| Originator | S05-C04, S06-C02 |
| Fit Criterion | Given a Scheduled session, verify exact effective publication, accepted configuration, applicable established conditions and required reviews, established eligibility baseline and permitted opening time. Reject missing, stale, inconsistent or indeterminate mandatory evidence. Individual unresolved eligibility blocks that actor, not the entire session unless established readiness rules require it. |
| Dependencies | FR-064, FR-065, FR-067, FR-077, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-36 steps 3–4, A1; DM-VotingSession, DM-VotingPublication, DM-VotingConfiguration; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


### FR-104 — Open authorized voting session

| Field | Value |
|---|---|
| Requirement # | FR-104 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-36 |
| Goal / Task References | G7, T7.8 |
| Description | The system shall allow an authorized administrator to open a scheduled session only after confirmation and current readiness validation. |
| Rationale | Ensure controlled opening |
| Originator | S05-C04 |
| Fit Criterion | Select AGM/resolution/session, authorize opening, present confirmation and revalidate state, authority and readiness at acceptance. Commit Open transition with mandatory audit evidence and return effective time/order/status. Reject stale, unauthorized, closed or invalid requests without mutation; audit failure preserves prior state. Authorized retry of same accepted transition returns existing status without duplication. Publication alone does not open voting. |
| Dependencies | FR-001, FR-002, FR-022, FR-023, FR-033, FR-103 |
| Conflicts | None identified |
| Supporting Materials | UC-36 steps 1–7, A1–A4; DM-VotingSession, DM-AuditEntry; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


### FR-105 — Close authorized voting session

| Field | Value |
|---|---|
| Requirement # | FR-105 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-37 |
| Goal / Task References | G7, T7.9 |
| Description | The system shall allow an authorized administrator to close an open or expired session awaiting recorded closure under established closure conditions. |
| Rationale | Ensure controlled closure without invalidating accepted votes |
| Originator | S05-C04 |
| Fit Criterion | Select exact session and inspect authoritative deadline; require explicit procedural permission for early closure, confirmation and current revalidation. Commit Closed transition with mandatory audit and return recorded/effective status and time/order. Never backdate manual closure. Reject unauthorized or stale requests; audit failure preserves recorded state but never extends deadline. Authorized retry returns existing status without duplicate transition. Preserve earlier accepted votes and other sessions; no automatic tally or publication. |
| Dependencies | FR-001, FR-002, FR-022, FR-023, FR-033, FR-064, FR-106 |
| Conflicts | None identified |
| Supporting Materials | UC-37 steps 1–7, A1–A3; DM-VotingSession, DM-Deadline; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


### FR-106 — Establish effective session and vote ordering

| Field | Value |
|---|---|
| Requirement # | FR-106 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-36, UC-37, UC-01, UC-18, UC-17 |
| Goal / Task References | G7, T7.8, T7.9 |
| Description | The system shall establish unambiguous effective ordering of session transitions, applicable deadlines and voting acceptance. |
| Rationale | Prevent races from accepting votes outside permitted sessions |
| Originator | S05-C04 |
| Fit Criterion | For concurrent opening/closure and vote acceptance, accept only when all gates hold at effective acceptance; preserve valid votes accepted before effective closure and reject affected later attempts. Preserve dependent-group atomicity. Record exact ordering and authoritative deadline basis; no silent deadline extension, reopening or rule substitution. Apply FR-006 effective-period semantics: hard deadline overrides recorded Open even when closure recording fails. Ordering supplies evidence to the period check rather than a second independent acceptance gate. |
| Dependencies | FR-022, FR-023, FR-064, FR-089 |
| Conflicts | None identified |
| Supporting Materials | UC-36 step 7; UC-37 steps 5–7, A4; S05-C04 existing use-case changes; S05-C04-review.md; USE-CASE-MODEL.md FR-006 effective period semantics (consistency reference). |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-001). |


### FR-107 — Preserve session basis of accepted votes

| Field | Value |
|---|---|
| Requirement # | FR-107 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-18, UC-17, UC-36, UC-37 |
| Goal / Task References | G7, T7.8, T7.9 |
| Description | The system shall preserve exact accepting session and historical rule basis for each newly accepted vote version. |
| Rationale | Enable historical verification without migrating votes |
| Originator | S05-C04 |
| Fit Criterion | Each newly accepted vote version references exactly one accepting session and its exact resolution, configuration, publication and applicable deadline basis consistently. Preserve references after closure or subsequent sessions and revisions; do not silently migrate prior votes. Identify legacy missing references as unresolved rather than inventing them. |
| Dependencies | FR-022, FR-048, FR-060, FR-064, FR-068, FR-106 |
| Conflicts | None identified |
| Supporting Materials | S05-C04 Domain model and existing use-case changes; DM-VoteInstruction, DM-VotingSession; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


### FR-108 — Expose session closure discrepancies for reconciliation

| Field | Value |
|---|---|
| Requirement # | FR-108 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-37, UC-30, UC-38, UC-39, UC-40 |
| Goal / Task References | G7, T7.9 |
| Description | The system shall identify discrepancies between recorded session lifecycle and effective voting availability and make them available for authorized reconciliation. |
| Rationale | Preserve hard deadline enforcement during recording failures |
| Originator | S05-C04, S05-C05 |
| Fit Criterion | When deadline expires with recorded Open state or closure recording fails, expose exact session, recorded/effective status, deadline and available failure evidence to permitted operations. Maintain effective gate independently of case-management success. Reconciliation must use authorized transitions and preserve actual effective time; no automatic reopening, fabricated audit or mandatory case per rejection. Automated recording policy remains unresolved. |
| Dependencies | FR-006, FR-022, FR-023, FR-105, FR-106 |
| Conflicts | None identified |
| Supporting Materials | UC-37 A2/A4; UC-30 AR-S05-C04; S05-C04 review; AR-S05-C05 scope; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


### FR-109 — Present voting session monitoring information

| Field | Value |
|---|---|
| Requirement # | FR-109 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-30 |
| Goal / Task References | G7, T7.3, T7.8, T7.9 |
| Description | The system shall present authorized read-only session monitoring information derived from authoritative governance records. |
| Rationale | Enable administrators to distinguish operational state from effective availability |
| Originator | S05-C04 |
| Fit Criterion | Display session identity, resolution, applicable window, recorded/effective status, permitted participation counts and freshness where available. Distinguish missing/stale/unavailable data from confirmed zero. No individual choices or interim tally by default; no independent authoritative dashboard or mutation. Navigation requires separate permission. |
| Dependencies | FR-002, FR-042, FR-064, FR-106, FR-108 |
| Conflicts | None identified |
| Supporting Materials | UC-30 steps 2–4, A1/A2, AR-S05-C04 scope; DM-VotingSession; S05-C04-review.md; USE-CASE-MODEL.md |
| History | Created: 2026-12-11 |


## FC-13 — Individual Voting & Revision

### FR-005 — Submit vote

| Field | Value |
|---|---|
| Requirement # | FR-005 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall accept a new voting instruction for an authorized actor only when all applicable acceptance conditions and mandatory audit obligations succeed. |
| Rationale | Enable valid voting participation |
| Originator | S01-C01, S01-C04, S03-C02 |
| Fit Criterion | Given a confirmed submission, revalidate identity/permission, exact content, rule versions, entitlement, allocation, eligibility, effective session, authority and applicable instructions. Accept only a configured permitted choice and weight; atomically record vote version, ballot update and audit. Reject invalid or indeterminate evidence without partial affected mutation. |
| Dependencies | FR-002, FR-006, FR-013, FR-017, FR-022, FR-023, FR-030, FR-033, FR-048, FR-064, FR-081, FR-107, FR-111, FR-112 |
| Conflicts | None identified |
| Supporting Materials | UC-01 steps 4–8; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-007 — Revise accepted vote

| Field | Value |
|---|---|
| Requirement # | FR-007 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall supersede the corresponding effective vote version only through a permitted successfully accepted revision. |
| Rationale | Support flexible voting with history |
| Originator | S01-C04, S02-C03 |
| Fit Criterion | Given an effective vote, including one previously cast by a representative, accept a permitted revision under current authority and exact content/allocation basis; create a new version, retain prior version and historical authority, update effective ballot and audit atomically. Do not silently migrate content or unrelated allocations. |
| Dependencies | FR-005, FR-008, FR-048, FR-082, FR-088, FR-089, FR-107 |
| Conflicts | None identified |
| Supporting Materials | UC-01 step 6 and 3a; S01-C04-review.md; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-008 — Preserve vote on rejection

| Field | Value |
|---|---|
| Requirement # | FR-008 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall preserve previously effective votes when an affected submission or revision fails acceptance. |
| Rationale | Prevent loss of valid votes |
| Originator | S01-C04 |
| Fit Criterion | Test expired period, invalid entitlement, conflicting authority, binding instruction mismatch, stale content and mandatory audit failure. Preserve previous effective choice, weight, version and ballot; no successful receipt or partial affected mutation. Explain permitted failure reason and reuse rejected-attempt logging. Preserve dependent-group atomicity. |
| Dependencies | FR-006, FR-022, FR-023, FR-036, FR-089, FR-106 |
| Conflicts | None identified |
| Supporting Materials | UC-01 5a, 5b, 5d, 5e, 7a; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-009 — Confirm recorded vote

| Field | Value |
|---|---|
| Requirement # | FR-009 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1, T1.2 |
| Description | The system shall provide a recording confirmation for each successfully accepted vote version only after mandatory recording and audit succeed. |
| Rationale | Provide recording evidence without claiming counting |
| Originator | S01-C05 |
| Fit Criterion | Return meeting, resolution, recorded choice, weight, VoteInstruction version, recording timestamp and status; associate exact principal and allocation for representative operations. Failed recording/audit yields no success confirmation. Authorized retrieval of existing receipt does not create another vote. Do not claim counting or certification. Return a stable unique receipt identifier and applicable established standardized meeting and voting-party information; retrieval preserves receipt identity. Immediate receipt timing is a quality handover; exact standardized fields require validation. |
| Dependencies | FR-005, FR-007, FR-022, FR-023, FR-030, FR-114 |
| Conflicts | None identified |
| Supporting Materials | UC-01 step 8, 7a; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable RS-03.3; RS-02.2; P5-07A3 (legal validation pending). |
| History | Original creation date not recorded; revised 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-COV-029). |


### FR-030 — Separate represented shareholder contexts

| Field | Value |
|---|---|
| Requirement # | FR-030 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-18 |
| Goal / Task References | G1.1, T1.1a, T1.1b |
| Description | The system shall keep personal and represented shareholder voting operations separate and bind each representative operation to its explicit principal and allocation. |
| Rationale | Prevent mixing rights across principals |
| Originator | S03-C02 |
| Fit Criterion | For two principals with different choices, retain separate entitlement, resolution, allocation, authority, applicable instruction, choice, weight, accepted version and receipt. Confirm exact context before submission; reject ambiguous or mismatched context. Never pool personal and delegated rights. Apply per item in multi-principal bulk operations. |
| Dependencies | FR-002, FR-013, FR-017, FR-028, FR-029, FR-081, FR-088, FR-092 |
| Conflicts | None identified |
| Supporting Materials | UC-01 steps 4–8; UC-18; S03-C02 working policy; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-110 — Present current ballot and permitted choices

| Field | Value |
|---|---|
| Requirement # | FR-110 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall present authorized current ballot choices and applicable permitted voting choices for the selected voting context. |
| Rationale | Enable informed preparation within voting scope |
| Originator | S01-C01, S01-C02, S01-C04 |
| Fit Criterion | Display exact published resolution, effective accepted choices if present, confirmed entitlement and eligibility, and permitted configured choices. Distinguish no prior vote from unavailable evidence and zero from missing entitlement. Block voting on unresolved entitlement and offer retry for calculation failure. Make affected ballot read-only after applicable closure; no mutation on viewing. |
| Dependencies | FR-002, FR-003, FR-004, FR-006, FR-048, FR-064, FR-081 |
| Conflicts | None identified |
| Supporting Materials | UC-01 steps 2–3, 2a, 2b, 3a, 5a; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Created: 2026-12-11 |


### FR-111 — Confirm or cancel prepared voting submission

| Field | Value |
|---|---|
| Requirement # | FR-111 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall allow an authorized actor to confirm or cancel a prepared voting submission before acceptance. |
| Rationale | Prevent unintended voting changes |
| Originator | S01-C04, S03-C02 |
| Fit Criterion | Present exact principal, allocation, resolution/content identity, choice and weight before confirmation. Cancellation creates no accepted vote or ballot change. Confirmation does not bypass fresh acceptance checks; stale material context requires fresh confirmation rather than silent substitution. |
| Dependencies | FR-030, FR-033, FR-048, FR-110 |
| Conflicts | None identified |
| Supporting Materials | UC-01 step 4, 4a, 5; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Created: 2026-12-11 |


### FR-112 — Prevent conflicting direct and delegated voting

| Field | Value |
|---|---|
| Requirement # | FR-112 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall reject direct voting for underlying rights subject to conflicting effective delegated authority. |
| Rationale | Prevent competing exercise of the same rights |
| Originator | S01-C04, S03-C02 |
| Fit Criterion | Given conflicting effective proxy scope/allocation, reject affected direct operation and offer authorized proxy-management navigation. Pending grant alone does not block direct authority; nonconflicting rights remain subject to normal checks. After effective revocation revalidate direct authority; preserve earlier valid votes. No automatic revocation. |
| Dependencies | FR-013, FR-030, FR-085, FR-089 |
| Conflicts | None identified |
| Supporting Materials | UC-01 step 5, 5b; S01-C04-review.md; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Created: 2026-12-11 |


### FR-113 — Preserve unsaved voting choices during reauthentication

| Field | Value |
|---|---|
| Requirement # | FR-113 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall preserve unsaved voting choices during required reauthentication only within the same authorized actor and voting context. |
| Rationale | Avoid losing permitted draft choices without cross-context disclosure |
| Originator | S01-C06, S01-C04 |
| Fit Criterion | Expire authentication with unsaved choices; require renewed authentication and authorization before restoring them to the same actor/context. Different actor or lost permission cannot retrieve choices. Revalidate current content, authority and session before confirmation/acceptance; restoration never submits a vote. |
| Dependencies | FR-001, FR-002, FR-032, FR-033, FR-034, FR-035, FR-111 |
| Conflicts | None identified |
| Supporting Materials | UC-01 5c; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Created: 2026-12-11 |


### FR-114 — Resolve uncertain voting submission outcomes

| Field | Value |
|---|---|
| Requirement # | FR-114 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01 |
| Goal / Task References | G1.1, T1.1a |
| Description | The system shall allow an authorized actor to determine the outcome of an uncertain voting submission without duplicate acceptance of the same operation. |
| Rationale | Avoid duplicate acceptance and misleading receipts |
| Originator | S01-C05, S02-C03 |
| Fit Criterion | Simulate response loss after commit and before commit. Authorized retry/status resolution identifies existing accepted version and receipt if committed; if outcome remains unknown report uncertainty, not success or rejection. A new acceptance requires fresh applicable checks; do not silently retry after deadline or create duplicate vote versions. |
| Dependencies | FR-002, FR-006, FR-022, FR-023, FR-033 |
| Conflicts | None identified |
| Supporting Materials | Derived safeguard from UC-01 steps 6–8 and 7a; architect-selected retry behaviour; USE-CASE-MODEL.md; DM-Ballot, DM-VoteInstruction; original FR specification where applicable |
| History | Created: 2026-12-11 |


## FC-14 — Bulk & Split Voting

### FR-019 — Submit bulk votes

| Field | Value |
|---|---|
| Requirement # | FR-019 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall allow authorized actors to prepare and submit multiple resolution-specific voting operations together under the confirmed hybrid acceptance policy. |
| Rationale | Reduce repetitive execution without weakening governance checks. |
| Originator | S02-C04, S03-C02 |
| Fit Criterion | Given two eligible resolutions, submit both in one operation with explicit item contexts and exact published content. Revalidate each item and group at acceptance using shared voting gates; record accepted versions, ballot updates and audit evidence. Preserve prior votes on rejection; return separate outcomes. Never pool principals. |
| Dependencies | FR-005, FR-006, FR-007, FR-008, FR-017, FR-030, FR-107, FR-115, FR-116, FR-021 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 1–9; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement; original FR specification |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-020 — Submit split votes

| Field | Value |
|---|---|
| Requirement # | FR-020 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall allow authorized actors to distribute eligible underlying voting allocations among permitted choices within one resolution only where established rules permit. |
| Rationale | Support faithful split decisions. |
| Originator | S02-C02, S02-C04 |
| Fit Criterion | Accept a permitted split with valid distinct underlying rights, choices and weights and applicable instructions; reject prohibited splits, invalid share-class allocations or duplicate/excessive rights. Treat jointly intended distributions as dependent groups; preserve previous effective distribution on failure. Do not infer permission from aggregate weight. |
| Dependencies | FR-005, FR-017, FR-021, FR-030, FR-064, FR-081, FR-116 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 3–8; alternative 7a; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement; original FR specification |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-021 — Preserve dependent-group atomicity

| Field | Value |
|---|---|
| Requirement # | FR-021 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall commit logically dependent voting operations only as a complete group with mandatory audit evidence, while permitting independently valid operations to commit separately. |
| Rationale | Prevent unintended partial decisions. |
| Originator | S02-C04 |
| Fit Criterion | Given a dependent split with one invalid member or mandatory audit failure, commit none of its changes and preserve prior effective votes. Independently valid groups may succeed. If independence is uncertain, prohibit partial commit of the uncertain group. Revalidate group membership and cross-group constraints at acceptance; reject materially changed confirmed grouping pending fresh confirmation. |
| Dependencies | FR-008, FR-022, FR-023, FR-106, FR-115, FR-116 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 6–8; alternatives 7a, 8a; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement; original FR specification |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-115 — Preview bulk voting dependency groups

| Field | Value |
|---|---|
| Requirement # | FR-115 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall determine and present intended voting items, dependency groups and hybrid acceptance policy before confirmation. |
| Rationale | Enable informed confirmation of partial acceptance boundaries. |
| Originator | S02-C04, S03-C02 |
| Fit Criterion | Present each item with principal, resolution/content, allocation, applicable authority/instruction, choice and weight; show grouping based on shared rights, constraints, intended distributions and instruction/authority relationships. Different resolutions alone do not prove independence. Cancellation changes no votes; material grouping or context change requires fresh confirmation. |
| Dependencies | FR-030, FR-110, FR-111, FR-017 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 3–6; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement |
| History | Created: 2026-12-11 |


### FR-116 — Prevent duplicate or excessive allocation exercise

| Field | Value |
|---|---|
| Requirement # | FR-116 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall validate underlying voting rights across all affected items and groups at acceptance, including existing effective votes and applicable allocation restrictions. |
| Rationale | Protect voting integrity beyond aggregate weight checks. |
| Originator | S02-C02, S02-C04, S03-C02 |
| Fit Criterion | Test overlapping allocations with a numerically valid aggregate, excessive rights, wrong share class and concurrent conflicting operations; reject affected items/groups without double exercise. Distinguish permitted replacement from additional exercise; apply exact entitlement, authority, instruction and session basis. Unresolved allocation evidence blocks affected acceptance. Do not invent allocation formulas or arbitrary conflict precedence. |
| Dependencies | FR-005, FR-007, FR-013, FR-017, FR-030, FR-081, FR-089, FR-106 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 6–8; alternative 7a; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement |
| History | Created: 2026-12-11 |


### FR-117 — Report item and group voting outcomes

| Field | Value |
|---|---|
| Requirement # | FR-117 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b; G1, T1.2 |
| Description | The system shall provide explicit item-specific and group-specific outcomes and reasons for bulk voting execution. |
| Rationale | Prevent false whole-submission success and support traceable execution. |
| Originator | S02-C04, S02-C03 |
| Fit Criterion | For mixed acceptance report accepted, rejected and not-committed items/groups with reasons; distinguish unresolved outcomes from definite failure. Provide FR-009 recording confirmations only for accepted versions, with exact principal, resolution, allocation, choice and weight. Preserve actual initiator/executor and historical authority; do not claim counting. Restrict disclosure to authorized scope. |
| Dependencies | FR-002, FR-009, FR-022, FR-030, FR-114, FR-021 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 8–9; alternatives 7a, 8a; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement |
| History | Created: 2026-12-11 |


### FR-118 — Retry intended failed voting groups

| Field | Value |
|---|---|
| Requirement # | FR-118 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-18 |
| Goal / Task References | G1.1, T1.1b |
| Description | The system shall allow authorized actors to retry only intended failed or uncommitted voting operations or complete dependent groups after fresh validation. |
| Rationale | Recover from partial failure without duplicate execution. |
| Originator | S02-C04, S02-C03 |
| Fit Criterion | Given a partially accepted submission, select failed items or whole dependent groups, preview and confirm again and revalidate all current gates. Do not re-execute accepted items unintentionally; resolve uncertain outcomes through FR-114 before new acceptance. Reject expired or stale retries and preserve prior votes. A deliberate revision is a separate authorized operation. |
| Dependencies | FR-006, FR-007, FR-021, FR-111, FR-114, FR-115, FR-117 |
| Conflicts | None identified |
| Supporting Materials | UC-18 steps 6, 9; S02-C04-review.md CR-S02-C04-04; DM-VotingAllocation, DM-VoteInstruction, DM-VotingEntitlement |
| History | Created: 2026-12-11 |


## FC-15 — Veto Rights

### FR-119 — Present applicable veto availability

| Field | Value |
|---|---|
| Requirement # | FR-119 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-01, UC-08 |
| Goal / Task References | G4, T4.1 |
| Description | The system shall present authorized veto availability for the selected resolution and shareholder context, distinguishing confirmed eligibility, ineligibility and unresolved evidence. |
| Rationale | Prevent misleading offers of special rights. |
| Originator | S06-C02, S05-C02 |
| Fit Criterion | Given a vetoable resolution and confirmed applicable share-class right, present the permitted exercise option and applicable scope/window; for nonvetoable resolution or absent right do not offer exercise; for unknown evidence show unresolved without enabling exercise. Restrict disclosure to authorized context. |
| Dependencies | FR-002, FR-030, FR-048, FR-064, FR-081 |
| Conflicts | None identified; legal veto semantics pending |
| Supporting Materials | UC-01 alternative 3b; UC-08 reference-only; DM-VetoRight, DM-ShareClass, DM-Resolution |
| History | Created: 2026-12-11 |


### FR-120 — Validate veto exercise conditions

| Field | Value |
|---|---|
| Requirement # | FR-120 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-08, UC-01 |
| Goal / Task References | G4, T4.1 |
| Description | The system shall validate the applicable veto right, resolution, actor authority, scope and independent veto window at effective acceptance. |
| Rationale | Prevent unauthorized or late vetoes. |
| Originator | S06-C02, S05-C04 |
| Fit Criterion | Test valid right and scope, missing or conflicting evidence, unauthorized actor, expired veto window and stale configuration. Reject affected invalid or unresolved requests. Ordinary voting closure alone does not reject a separately permitted veto; ordinary voting availability alone does not permit veto. Do not infer delegated veto authority from ordinary proxy authority. |
| Dependencies | FR-002, FR-033, FR-048, FR-064, FR-081, FR-119 |
| Conflicts | None identified; legal veto semantics pending |
| Supporting Materials | UC-01 alternative 3b; UC-08 scope notes AR-S05-C02, AR-S05-C04, AR-S06-C02; DM-VetoRight, DM-Deadline, DM-VotingConfiguration |
| History | Created: 2026-12-11 |


### FR-121 — Accept authorized veto exercise

| Field | Value |
|---|---|
| Requirement # | FR-121 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-08 |
| Goal / Task References | G4, T4.1 |
| Description | The system shall record an authorized confirmed veto exercise only when all applicable acceptance conditions and mandatory audit obligations succeed. |
| Rationale | Ensure attributable and valid veto recording. |
| Originator | S06-C02, S02-C03 |
| Fit Criterion | Preview exact principal, resolution/content, right, scope and applicable rule basis; cancel without mutation; revalidate on confirmation and commit veto and mandatory audit together. Reject stale or invalid context and audit failure without altering prior accepted records. Resolve uncertain retries without duplicate acceptance of the same operation. Return recording evidence only after commit, not a final outcome. |
| Dependencies | FR-022, FR-023, FR-033, FR-120 |
| Conflicts | None identified; legal veto semantics pending |
| Supporting Materials | UC-08 reference-only; UC-01 alternative 3b; derived acceptance safeguards; DM-Veto, DM-AuditEntry |
| History | Created: 2026-12-11 |


### FR-122 — Preserve historical veto evidence

| Field | Value |
|---|---|
| Requirement # | FR-122 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-08, UC-41 |
| Goal / Task References | G4, T4.1, T4.3 |
| Description | The system shall preserve exact accepted veto evidence and its historical right, authority, content, rule and effective-time basis. |
| Rationale | Enable later verification without retroactive substitution. |
| Originator | S02-C03, S07-C01 |
| Fit Criterion | Retrieve accepted veto identity, principal, actor, right/scope, resolution/content, applicable configuration and deadline, effective time/order and audit reference. Subsequent authority or rule changes do not silently rewrite or invalidate earlier evidence. Missing legacy evidence remains unresolved. Restrict access and apply established retention rules. |
| Dependencies | FR-022, FR-034, FR-035, FR-048, FR-064, FR-121 |
| Conflicts | None identified; legal veto semantics pending |
| Supporting Materials | DM-Veto, DM-VetoRight, DM-AuditEntry; S06-C02-review.md; S05-C06-review.md; derived historical evidence safeguard |
| History | Created: 2026-12-11 |


### FR-123 — Establish applicable veto input for tallying

| Field | Value |
|---|---|
| Requirement # | FR-123 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall establish the applicable accepted veto evidence and established veto-effect rules for the exact resolution tally basis. |
| Rationale | Prevent premature or unsupported veto effects. |
| Originator | S06-C02, S05-C06, S07-C01 |
| Fit Criterion | Before complete tally acceptance verify all applicable veto windows and other required voting activities concluded, exact accepted veto evidence and applicable rules established. Distinguish confirmed absence from unresolved evidence; reject complete tally when material veto applicability or effect is unresolved. Preserve earlier outcomes. Pass exact evidence and rules to FC-18 calculation; no invented veto algorithm or automatic certification. |
| Dependencies | FR-064, FR-120, FR-122 |
| Conflicts | None identified; legal veto semantics pending |
| Supporting Materials | UC-41; S05-C06-review.md; T4.2; DM-Veto, DM-ResolutionOutcome, DM-VotingConfiguration |
| History | Created: 2026-12-11 |


## FC-18 — Vote Counting & Result Establishment

### FR-124 — Establish exact tally input basis

| Field | Value |
|---|---|
| Requirement # | FR-124 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall establish the exact authorized resolution tally input basis only after all applicable voting activities have concluded and applicable rules and evidence are established. |
| Rationale | Prevent counting against incomplete or substituted inputs. |
| Originator | S05-C06, S06-C02, S08-C01 |
| Fit Criterion | Select exact published content, configuration, entitlement snapshot, accepted instructions, allocations, historical authority and veto evidence. Revalidate closure including independent veto windows and applicable rules. Missing, stale or materially conflicting evidence blocks complete tally; never substitute latest registry or rule versions silently. |
| Dependencies | FR-002, FR-033, FR-048, FR-064, FR-076, FR-081, FR-123 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 steps 1–2, A1; DM-ResolutionOutcome, DM-VotingConfiguration, DM-RecordDateSnapshot |
| History | Created: 2026-12-11 |


### FR-125 — Select effective voting instructions and allocations

| Field | Value |
|---|---|
| Requirement # | FR-125 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall select effective accepted instruction versions for the exact tally basis without duplicate exercise of underlying rights. |
| Rationale | Preserve valid revisions and split allocations. |
| Originator | S05-C06, S07-C01 |
| Fit Criterion | Given superseded instructions and distinct permitted split allocations, select only effective versions per applicable allocation. Detect overlapping rights and ambiguous supersession; block complete tally for unresolved material conflicts. Preserve historical authority and prior valid votes despite subsequent revocation. |
| Dependencies | FR-007, FR-030, FR-089, FR-116, FR-124 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 step 3, A1–A2; DM-VoteInstruction, DM-VotingAllocation |
| History | Created: 2026-12-11 |


### FR-126 — Calculate weighted voting results

| Field | Value |
|---|---|
| Requirement # | FR-126 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall calculate resolution-specific voting totals using established applicable weighting rules and selected effective allocations. |
| Rationale | Ensure reproducible weighted totals. |
| Originator | S05-C06, S06-C02, S07-C01 |
| Fit Criterion | For a fixture with established share-class weights and permitted choices, produce exact expected totals from selected allocations without double weighting or duplication. Apply established precision and treatment of choices; missing material weighting rules block complete tally. |
| Dependencies | FR-064, FR-124, FR-125 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 step 4, A1; DM-VotingEntitlement, DM-ShareClass, DM-VotingConfiguration |
| History | Created: 2026-12-11 |


### FR-127 — Apply established majority and veto rules

| Field | Value |
|---|---|
| Requirement # | FR-127 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall determine the proposed resolution result using the established majority and veto-effect rules for the exact tally basis. |
| Rationale | Avoid invented decision rules. |
| Originator | S05-C06, S06-C02 |
| Fit Criterion | Given configured denominator, threshold, comparison and applicable veto-effect rules, produce expected proposed result for passing, failing and applicable veto cases. Missing material rules or unresolved veto effect blocks complete tally. Do not equate proposed result with formal establishment. |
| Dependencies | FR-064, FR-123, FR-126 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 step 4, A1; DM-Veto, DM-ResolutionOutcome |
| History | Created: 2026-12-11 |


### FR-128 — Generate actual vote counting records

| Field | Value |
|---|---|
| Requirement # | FR-128 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2, T4.4 |
| Description | The system shall generate actual counting evidence linking each applicable counted or explicitly excluded instruction version to the exact preliminary outcome version. |
| Rationale | Support reconciliation and later individual counting confirmation. |
| Originator | S05-C06, S07-C01, S01-C05 |
| Fit Criterion | For each instruction requiring counted or excluded evidence under established rules produce exactly one applicable counting record per outcome version, with actual counted choice/weight or established exclusion reason and zero counted weight. Do not automatically create exclusion records for superseded history. Records reconcile with actual calculation and retain exact input references. Flag missing required counting records during reconciliation; completeness applies only to instructions requiring evidence under established rules. |
| Dependencies | FR-125, FR-126, FR-127 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 step 5, A2; DM-VoteCountingRecord, DM-ResolutionOutcome; S05-C06 review |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-012; P5-COV-020). |


### FR-129 — Reconcile and accept complete preliminary tally

| Field | Value |
|---|---|
| Requirement # | FR-129 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall accept a complete identifiable preliminary outcome version only after reconciliation of totals, counting evidence and material findings and successful mandatory audit recording. |
| Rationale | Prevent partial or misleading effective tallies. |
| Originator | S05-C06, S07-C01, S02-C03 |
| Fit Criterion | Compare counting records with totals and rule-derived result; surface unresolved material discrepancies without silent exclusion. On success atomically accept immutable calculation facts, input basis, counting records and audit, returning identity/time/status. On discrepancy or audit failure preserve earlier outcomes and votes; no partial effective tally or certification. |
| Dependencies | FR-022, FR-023, FR-124, FR-126, FR-127, FR-128 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 steps 5–7, A1, A4; DM-ResolutionOutcome, DM-AuditEntry |
| History | Created: 2026-12-11 |


### FR-130 — Perform authorized recount

| Field | Value |
|---|---|
| Requirement # | FR-130 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-41 |
| Goal / Task References | G4, T4.2 |
| Description | The system shall allow an authorized recount to create a distinct preliminary outcome version under applicable established conditions while preserving earlier outcome versions. |
| Rationale | Maintain reproducible history and prevent inherited approval. |
| Originator | S05-C06, S07-C01 |
| Fit Criterion | Require authorized recount scope and exact applicable input basis; repeat validation, calculation, reconciliation and audit. New version has distinct identity and historical predecessor reference; earlier verification, establishment and publication do not transfer. Failed recount preserves earlier records; no silent replacement of released outcome or accepted votes. |
| Dependencies | FR-002, FR-064, FR-124, FR-129 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-41 A3–A4; DM-ResolutionOutcome; S05-C06 and S07-C01 reviews |
| History | Created: 2026-12-11 |


### FR-131 — Assemble version-specific verification evidence

| Field | Value |
|---|---|
| Requirement # | FR-131 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-42 |
| Goal / Task References | G4, T4.4, T4.8 |
| Description | The system shall assemble specifically authorized verification evidence for the selected exact preliminary outcome version. |
| Rationale | Enable independent assessment without unrestricted disclosure. |
| Originator | S05-C06, S07-C01 |
| Fit Criterion | Retrieve permitted exact input basis, actual counting records, rules, veto evidence and relevant audit history. Preserve version references and limitations; missing evidence is explicit, never replaced with newer records. Deny unauthorized scope and recipients; no independent assessment or certification implied. |
| Dependencies | FR-002, FR-034, FR-035, FR-122, FR-128, FR-129 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-42 steps 1–2; DM-ResultVerificationRecord, DM-VoteCountingRecord |
| History | Created: 2026-12-11 |


### FR-132 — Coordinate verification requests and findings

| Field | Value |
|---|---|
| Requirement # | FR-132 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-42 |
| Goal / Task References | G4, T4.8 |
| Description | The system shall record version-specific verification requests, make permitted evidence available to authorized recipients and record received finding evidence or references to authoritative findings with their provenance and coordination status. |
| Rationale | Maintain accountable coordination distinct from independent assessment. |
| Originator | S05-C06, S07-C01, S02-C03 |
| Fit Criterion | Identify authorized recipients and exact outcome/evidence scope; record request and mandatory audit, distinguish recorded/available/delivered/acknowledged and failed delivery. Record returned findings with source, scope, version and limitations; stale findings cannot satisfy current prerequisites. Audit failure preserves previous effective coordination state. Returned findings are received evidence with provenance or references to existing authoritative findings, not new independent assessments or coordinator dispositions. Do not duplicate authoritative findings. |
| Dependencies | FR-002, FR-022, FR-023, FR-033, FR-131 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-42 steps 3–6, A1–A3; DM-ResultVerificationRecord |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-02; P5-CON-012). |


### FR-133 — Record formal result establishment

| Field | Value |
|---|---|
| Requirement # | FR-133 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-42 |
| Goal / Task References | G4, T4.8 |
| Description | The system shall record formal establishment of the exact preliminary outcome version only on validated competent-authority evidence and satisfaction of applicable verification and procedural prerequisites. |
| Rationale | Prevent coordinator self-certification or transfer of approval. |
| Originator | S05-C06, S06-C02, S07-C01 |
| Fit Criterion | Validate provenance, authority, scope, exact outcome version and applicable prerequisites at acceptance. Missing, stale or unresolved mandatory evidence or blocking discrepancy prevents establishment. Atomically record establishment evidence/state and audit separately from immutable calculation facts. Preserve previous effective state on failure; no automatic publication or independent certification by coordinator. Established nonapplicability passes only the relevant gate; unknown applicability or conflicting mandatory evidence blocks establishment. |
| Dependencies | FR-002, FR-022, FR-023, FR-033, FR-129, FR-132, FR-143, FR-172 |
| Conflicts | None identified; applicable rule and authority details pending |
| Supporting Materials | UC-42 steps 4–6, A1, A3; DM-ResultVerificationRecord, DM-ResolutionOutcome |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-DEP; P5-CON-012). |


## FC-19 — Independent Voting Verification

### FR-134 — Authorize mandate-scoped verification

| Field | Value |
|---|---|
| Requirement # | FR-134 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11, UC-12, UC-51 |
| Goal / Task References | G4, T4.10, T4.11 |
| Description | The system shall restrict verification operations to actors with a verified applicable mandate and operation-specific permission. |
| Rationale | Prevent unauthorized evidence access and self-verification. |
| Originator | S07-C01, S01-C06 |
| Fit Criterion | Given a verified mandate, permit only its AGM, resolution, version, evidence and operation scope; deny missing, expired or conflicting mandate and unauthorized operations. Check applicable independence from tally production; revalidate before mutations. Viewing, export, assessment, finding updates and establishment permissions remain distinct. |
| Dependencies | FR-002, FR-033 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 steps 1,5,A4; UC-12 step 1,A2; UC-51 steps 1,5; DM-VoteScrutineer; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-135 — Retrieve exact verification evidence

| Field | Value |
|---|---|
| Requirement # | FR-135 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11, UC-12 |
| Goal / Task References | G4, T4.4, T4.10 |
| Description | The system shall retrieve authorized exact-version voting and counting evidence with provenance and limitations. |
| Rationale | Enable reproducible independent examination. |
| Originator | S07-C01, S08-C01 |
| Fit Criterion | Retrieve exact outcome, configuration, conditions, entitlement, historical authority, periods, revisions, allocations, counting records and permitted audit evidence. Preserve corrected source history; never substitute latest records. Distinguish missing, stale or inaccessible evidence from empty data; restrict personal choices and raw logs. |
| Dependencies | FR-034, FR-035, FR-076, FR-124, FR-128, FR-131, FR-134 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 step 2,A1; UC-12 steps 2,5,A1–A2; DM-VoteCountingRecord, DM-AuditEntry; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-136 — Reconcile voting records and audit evidence

| Field | Value |
|---|---|
| Requirement # | FR-136 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-12, UC-11 |
| Goal / Task References | G4, T4.4, T4.10 |
| Description | The system shall support scoped reconciliation of voting records and audit evidence against the exact tally basis. |
| Rationale | Identify integrity and completeness discrepancies. |
| Originator | S07-C01, S02-C03 |
| Fit Criterion | Given altered ordering, overlapping allocations, superseded versions, inconsistent exclusions or missing records, expose the corresponding discrepancy or incomplete evidence. Check integrity and available independent evidence; intact chain alone never establishes real-world completeness. Return read-only provenance and limitations, not clearance. |
| Dependencies | FR-022, FR-125, FR-128, FR-135 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-12 steps 3–5,A1; UC-11 step 3; DM-AuditTrail, DM-VoteInstruction; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-137 — Support independent tally examination

| Field | Value |
|---|---|
| Requirement # | FR-137 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11 |
| Goal / Task References | G4, T4.10 |
| Description | The system shall support independent examination of effective instructions, weights, exclusions, split allocations, totals, majority and veto effects against applicable underlying and available independent evidence. |
| Rationale | Avoid treating display of calculated totals as independent verification. |
| Originator | S07-C01, S06-C02 |
| Fit Criterion | For a known discrepancy between independent checks and tally, permit comparison and recording of the difference with exact evidence and method. Support internal or external checks; do not require a second engine. Missing material evidence yields incomplete assessment, not clearance. |
| Dependencies | FR-123, FR-126, FR-127, FR-135, FR-136 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 steps 3–4,A1–A2; DM-ResolutionOutcome, DM-VotingConfiguration; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-138 — Export authorized verification evidence

| Field | Value |
|---|---|
| Requirement # | FR-138 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11, UC-12 |
| Goal / Task References | G4, T4.4, T4.10 |
| Description | The system shall allow separately authorized export of scoped verification evidence for independent examination. |
| Rationale | Support external verification without blanket disclosure. |
| Originator | S07-C01, S01-C06 |
| Fit Criterion | Given export permission, provide only permitted exact-version evidence with provenance, scope, redaction and limitations; revalidate permission before release. Viewing permission alone does not permit export. Deny unauthorized or unresolved scope and distinguish export failure from successful release. |
| Dependencies | FR-002, FR-033, FR-034, FR-035, FR-134, FR-135 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 A2; UC-12 step 5,A2; DM-AuditEntry; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-139 — Record independent verification assessment

| Field | Value |
|---|---|
| Requirement # | FR-139 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11 |
| Goal / Task References | G4, T4.10 |
| Description | The system shall accept an immutable scoped independent verification assessment with mandatory audit evidence. |
| Rationale | Preserve accountable independent conclusions. |
| Originator | S07-C01, S02-C03 |
| Fit Criterion | Record exact tally, verifier, mandate, method, scope, evidence, findings, conclusion and limitations. Preview and confirm; revalidate authority and evidence identity. Accept assessment and audit together or preserve prior state. Insufficient evidence records incomplete conclusion; conflicting findings remain distinct and escalated. Show outstanding findings; no formal declaration or release. |
| Dependencies | FR-022, FR-023, FR-033, FR-134, FR-137 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 steps 4–7,A1,A3–A4; DM-ResultVerificationRecord; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-140 — View authorized outcome and evidence status

| Field | Value |
|---|---|
| Requirement # | FR-140 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-13 |
| Goal / Task References | G4, T4.4 |
| Description | The system shall present only authorized outcome versions and evidence status without invoking independent verification. |
| Rationale | Separate viewing from verification and release. |
| Originator | S07-C01, S05-C06, S01-C06 |
| Fit Criterion | Show exact version, freshness and permitted preliminary or established/released status. Deny preliminary access without explicit scope; ordinary viewers require formal establishment and authorized release. Distinguish unavailable status from no findings; no personal-choice access inferred. Read-only; no verification invoked. |
| Dependencies | FR-002, FR-033, FR-129, FR-133, FR-134 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-13 steps 1–4,A1–A2; DM-ResolutionOutcome, DM-ResultPublication; FC-20 release dependency pending; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-141 — Register verification findings

| Field | Value |
|---|---|
| Requirement # | FR-141 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-51 |
| Goal / Task References | G4, T4.11 |
| Description | The system shall accept confirmed authorized registration of scoped verification findings against exact assessments and tally versions. |
| Rationale | Establish accountable discrepancy evidence without changing votes. |
| Originator | S07-C01, S02-C03 |
| Fit Criterion | Record discrepancy, evidence, impact, classification, applicable requested action; link compatible same-AGM operational or compliance issues where applicable. Confirm and revalidate mandate, case and evidence; commit finding and audit together. Cancellation, stale mandate/evidence or audit failure prevents accepted registration. Communication is separately specified by candidate FR-173. |
| Dependencies | FR-022, FR-023, FR-033, FR-134, FR-139 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-51 steps 1–5,A1,A3; DM-VerificationFinding, DM-OperationalException, DM-ComplianceIssue; S07-C01-review.md Registration: UC-51 steps 2, 3, 5; communication step 4/A1 reserved for FR-173. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-002; P5-COV-012). |


### FR-142 — Verify finding responses and disposition

| Field | Value |
|---|---|
| Requirement # | FR-142 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-51 |
| Goal / Task References | G4, T4.11 |
| Description | The system shall record independent examination and authorized disposition of verification findings using exact-version response evidence. |
| Rationale | Prevent administrative closure from substituting for independent resolution. |
| Originator | S07-C01, S05-C06 |
| Fit Criterion | Examine responses and evidence of separately authorized corrective operations. Record verified correction, not substantiated, other explicitly authorized disposition or reassessment request with rationale and audit. Preserve disputed and unresolved findings; mandatory unresolved prerequisites remain blocking even if administratively closed. Reject unauthorized changes or audit failure; no automatic recount or reopening. |
| Dependencies | FR-022, FR-023, FR-130, FR-134, FR-141 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-51 steps 5–7,A1–A3; DM-VerificationFinding; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-143 — Preserve version-specific verification applicability

| Field | Value |
|---|---|
| Requirement # | FR-143 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-11, UC-51, UC-42 |
| Goal / Task References | G4, T4.10, T4.11, T4.8 |
| Description | The system shall preserve historical assessments and findings and prevent their unsupported reuse as verification of another tally version. |
| Rationale | Ensure recounts and conflicting assessments do not inherit clearance. |
| Originator | S07-C01, S05-C06 |
| Fit Criterion | Given a new tally version, retain prior assessment and findings unchanged and require applicable reassessment. Preserve conflicting findings and escalation; stale or incomplete evidence cannot satisfy current mandatory prerequisites. Expose unresolved blocking status to authorized establishment and release operations; do not invent universal approval gate. |
| Dependencies | FR-130, FR-132, FR-139, FR-142 |
| Conflicts | None identified; mandate, disclosure and applicable prerequisites pending |
| Supporting Materials | UC-11 A3; UC-51 step 7,A2; UC-42; DM-ResultVerificationRecord, DM-VerificationFinding; S07-C01-review.md |
| History | Created: 2026-12-11 |


### FR-173 — Communicate registered verification findings

| Field | Value |
|---|---|
| Requirement # | FR-173 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-51 |
| Goal / Task References | G4, T4.11 |
| Description | The system shall communicate registered verification findings to authorized recipients according to the applicable procedure and preserve the actual communication outcome. |
| Rationale | Separate communication from audited finding registration so failure does not invalidate accepted evidence. |
| Originator | S07-C01, S02-C03 |
| Fit Criterion | Given an accepted finding and established recipient scope, revalidate authority and communicate the exact registered finding, permitted evidence and applicable requested action. Record actual communication outcome; distinguish recorded, delivered and acknowledged only where evidenced and applicable. Unauthorized or stale scope prevents disclosure. Failed communication preserves the registered finding and exposes unresolved communication; do not mark the finding resolved or roll back registration. |
| Dependencies | FR-141, FR-002, FR-033; FR-022, FR-023 where mandatory governance evidence applies |
| Conflicts | None identified; mandate, disclosure and communication procedure pending |
| Supporting Materials | UC-51 step 4/A1; DM-VerificationFinding, DM-OperationalException, DM-ComplianceIssue; S07-C01-review.md; P5-VER-002, P5-COV-012; FR-142 independent disposition |
| History | Created: 2026-12-11 (split from FR-141); dependency reconciliation 2026-12-11 |


## FC-20 — Voting Result Publication & Transparency

### FR-025 — View certified outcomes

| Field | Value |
|---|---|
| Requirement # | FR-025 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-03 |
| Goal / Task References | G4, T4.6 |
| Description | The system shall present authorized formally established and released resolution outcomes for the exact published content and outcome version. |
| Rationale | Enable transparent results without premature disclosure. |
| Originator | S01-C05, S05-C06 |
| Fit Criterion | Given an authorized released outcome, display title, type, required majority, weighted FOR/AGAINST/ABSTAIN totals, veto indicator, result, certification time and certifying scrutineers where applicable, exact content identity and configuration. Do not invent missing certifier or content evidence; identify inconsistency explicitly and withhold misleading results. Before establishment and release show permitted pending status only. List only permitted meetings; distinguish no permitted meetings from retrieval failure and offer retry. Deny unauthorized access and reuse security logging. No domain mutation. |
| Dependencies | FR-002, FR-036, FR-048, FR-133, FR-146, FR-148 |
| Conflicts | None identified; applicable release policies pending |
| Supporting Materials | UC-03 steps 1–5,7; 1a,2a,4a,4b,7a; DM-ResolutionOutcome, DM-ResultPublication; S05-C06 review |
| History | Original creation date not recorded; revised 2026-12-11 |


### FR-026 — View individual counting evidence

| Field | Value |
|---|---|
| Requirement # | FR-026 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-03 |
| Goal / Task References | G4, T4.5 |
| Description | The system shall present authorized individual counting evidence from actual tally processing for the exact released outcome and accepted instruction versions. |
| Rationale | Distinguish recorded votes from actual counted contributions. |
| Originator | S01-C05, S01-C06, S02-C03 |
| Fit Criterion | For a counted instruction display resolution, exact instruction version, choice, actual counted weight, status, outcome reference and certification timestamp; for an explicitly excluded instruction show established reason and zero counted weight. Preserve authorized split allocations and distinguish superseded history from exclusions. Do not combine tally versions or infer counted status from latest ballot. If evidence is missing or inconsistent, show confirmation unavailable and retain safe authorized aggregates. No creation of counting records or mutation. Enforce FR-148. Include applicable established standardized recording/counting confirmation fields for the exact released outcome; missing required information is reported as unavailable, not fabricated. |
| Dependencies | FR-025, FR-009, FR-128, FR-146, FR-148 |
| Conflicts | QG6 transparency versus QG7 confidentiality |
| Supporting Materials | UC-03 step 6, alternatives 6a,6b,7a; DM-VoteCountingRecord, DM-VoteInstruction; S01-C05 and S05-C06 reviews RS-03.3; RS-02.2; P5-07A3 (legal validation pending). |
| History | Original creation date not recorded; revised 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-COV-029). |


### FR-144 — Validate outcome release prerequisites

| Field | Value |
|---|---|
| Requirement # | FR-144 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-43 |
| Goal / Task References | G4, T4.9 |
| Description | The system shall validate exact-version formal establishment, applicable mandatory verification and procedural prerequisites, separate release authority and permitted audience before accepting outcome publication. |
| Rationale | Prevent premature or unauthorized release. |
| Originator | S05-C06, S06-C03, S07-C01 |
| Fit Criterion | Given exact established outcome and current applicable evidence, permit progression only when release authority, audience, documentation and mandatory prerequisites are satisfied. Reject missing/stale approval, wrong audience, unresolved applicability or blocking issues. Administrative closure alone does not clear a mandatory issue. No universal legal counsel or scrutineer approval gate. Revalidate at acceptance. Established nonapplicability passes only the relevant gate; conflicting mandatory evidence blocks release. |
| Dependencies | FR-002, FR-033, FR-133, FR-143, FR-172 |
| Conflicts | None identified; applicable release policies pending |
| Supporting Materials | UC-43 steps 1–2,4,A1; DM-ResultVerificationRecord, DM-ResultPublication; S05-C06, S06-C03, S07-C01 reviews |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-DEP; P5-CON-012). |


### FR-145 — Preview and confirm outcome release

| Field | Value |
|---|---|
| Requirement # | FR-145 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-43 |
| Goal / Task References | G4, T4.9 |
| Description | The system shall present the exact permitted outcome, documentation and audience for authorized confirmation before publication. |
| Rationale | Prevent accidental release of wrong version or audience. |
| Originator | S05-C06 |
| Fit Criterion | Preview exact outcome/content/configuration identity, permitted documentation and audience. Cancellation leaves effective state unchanged. On confirmation revalidate FR-144 and exact preview basis; concurrent change requires fresh preview and confirmation. No individual choices in aggregate package. |
| Dependencies | FR-033, FR-144 |
| Conflicts | None identified; applicable release policies pending |
| Supporting Materials | UC-43 steps 1,3–4,A1; DM-ResultPublication; S05-C06 review |
| History | Created: 2026-12-11 |


### FR-146 — Publish authorized voting outcomes

| Field | Value |
|---|---|
| Requirement # | FR-146 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-43 |
| Goal / Task References | G4, T4.9 |
| Description | The system shall accept a complete authorized outcome release and mandatory audit evidence as one effective operation. |
| Rationale | Ensure consistent release and accountable publication. |
| Originator | S05-C06, S02-C03 |
| Fit Criterion | After valid confirmation, atomically accept release and mandatory audit; return publication identity and time only after acceptance. Audit or publication failure leaves prior effective state unchanged and no partial release. Resolve uncertain retry without duplicate acceptance of same operation. Release does not imply notification delivery or new formal establishment. |
| Dependencies | FR-022, FR-023, FR-144, FR-145 |
| Conflicts | None identified; applicable release policies pending |
| Supporting Materials | UC-43 steps 4–6,A1–A2; DM-ResultPublication, DM-AuditEntry; S05-C06 review; retry safeguard derived |
| History | Created: 2026-12-11 |


### FR-147 — Preserve version-specific result publication evidence

| Field | Value |
|---|---|
| Requirement # | FR-147 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-43 |
| Goal / Task References | G4, T4.9 |
| Description | The system shall preserve exact historical release evidence and prevent silent replacement of an effective released outcome. |
| Rationale | Maintain reliable historical results across recounts. |
| Originator | S05-C06, S02-C03 |
| Fit Criterion | Retrieve publication identity, exact outcome/content/configuration, permitted documentation, audience, authorization evidence and publication time. Preserve historical records; enforce at most one effective release per resolution/audience under normal procedure. Recount creates no automatic release or replacement; exceptional correction/retraction requires separately established procedure. Apply established retention rules. |
| Dependencies | FR-048, FR-130, FR-146 |
| Conflicts | None identified; applicable release policies pending |
| Supporting Materials | UC-43 A3, steps 5–6; DM-ResultPublication; S05-C06 review section domain model |
| History | Created: 2026-12-11 |


### FR-148 — Enforce result and counting evidence disclosure scope

| Field | Value |
|---|---|
| Requirement # | FR-148 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-03, UC-43 |
| Goal / Task References | G4, T4.5, T4.6, T4.9 |
| Description | The system shall restrict aggregate results, individual counting evidence and historical representative access and nominated-third-party confirmation access to their separately authorized audience, principal and scope. |
| Rationale | Protect confidential voting choices while enabling transparency. |
| Originator | S01-C06, S01-C05, S02-C03, S05-C06 |
| Fit Criterion | Aggregate access grants no personal-choice or raw-audit access. Ordinary UC-03 viewers receive no provisional numbers. Separately authorized UC-13 operational access remains distinct. For revoked proxy, disclose only permitted historical data within former validity and scope when current viewing permission exists; revocation alone neither grants nor removes all historical access. Deny cross-principal or unresolved permission; aggregate release contains no individual choices. A nominated third party receives only separately established confirmation-specific permission; deny absent, stale or indeterminate authority and unrelated principal or voting access. Revalidate permission before disclosure. |
| Dependencies | FR-002, FR-034, FR-035, FR-140, FR-146 |
| Conflicts | QG6 transparency versus QG7 confidentiality |
| Supporting Materials | UC-03 steps 2,4,6; 4a,4b,6a; UC-43 step 6; S01-C06, S02-C03, S05-C06 reviews RS-03.3; RS-02.2; P5-07A3 (legal validation pending). |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-COV-029). |


### FR-149 — Present confidential veto summary

| Field | Value |
|---|---|
| Requirement # | FR-149 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-03 |
| Goal / Task References | G4, T4.6 |
| Description | The system shall present the applicable veto indicator and authorized summary for the exact released outcome without disclosing filing identity to ordinary viewers. |
| Rationale | Explain veto effects without exposing confidential identity. |
| Originator | S01-C05, S01-C06 |
| Fit Criterion | For a released blocked outcome show applicable veto indicator and permitted summary. Do not reveal filing shareholder identity to ordinary viewers, including through detail views or summary fields. UC-03 administrator identity access requires explicit scoped authorization; no blanket role access. Missing or inconsistent veto evidence is explicit; do not infer veto effect from acceptance alone. |
| Dependencies | FR-025, FR-122, FR-127, FR-148 |
| Conflicts | QG6 transparency versus QG7 confidentiality |
| Supporting Materials | UC-03 steps 5,7,A5a (source ID 5a); DM-Veto, DM-ResolutionOutcome; S01-C06 review |
| History | Created: 2026-12-11 |


### FR-184 — Manage counting confirmation requests

| Field | Value |
|---|---|
| Requirement # | FR-184 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-61 |
| Goal / Task References | G4, T4.5 |
| Description | The system shall support authorized requests for voting recording and counting confirmation, preserve their applicable scope and track their fulfilment against the established response deadline. |
| Rationale | Address request-based confirmation obligations distinct from viewing already available evidence. |
| Originator | RS-03.3, RS-02.2; S01-C05 supporting concern |
| Fit Criterion | For authorized shareholder or separately authorized nominated third party, identify request, principal, meeting, scope and receipt time. If applicable confirmation already available, provide it under FR-026/148. Otherwise retain pending request and calculate applicable deadline using established policy; test the project 15-day later-of-meeting-or-request fixture subject to validation. Report pending, fulfilled, failed or overdue accurately; revalidate disclosure permission before provision. Missing or inconsistent evidence cannot be reported as confirmation. No bypass of establishment or release gates; surface unresolved conflict. Repeated processing of the same request does not create duplicate obligations. Recording receipt alone does not establish counted status; use exact instruction/outcome version. |
| Dependencies | FR-002, FR-033, FR-148; FR-009 for recording confirmation; FR-026 for counting confirmation when applicable evidence is available |
| Conflicts | QG6 transparency versus QG7 confidentiality; deadline versus release prerequisites pending |
| Supporting Materials | RS-03.3 regulatoryRequirements entries 2–3; RS-02.2 entry 2; UC-03 read-only related context; P5-COV-029; P5-07A4-export/nodes.json: UC-61 steps 1–5, A1–A3; UC-03 read-only related context. |
| History | Created: 2026-12-11 Finalized working draft 2026-12-11 (P5-07B.2).; dependency reconciliation 2026-12-11 |


## FC-17 — Operational Exception Management

### FR-150 — Surface material operational findings

| Field | Value |
|---|---|
| Requirement # | FR-150 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-38 |
| Goal / Task References | G7, T7.10 |
| Description | The system shall present permitted material operational findings for authorized exception registration. |
| Rationale | Enable investigation without treating every rejection as an incident. |
| Originator | S05-C05 |
| Fit Criterion | Given an unresolved material discrepancy from an existing operation, expose its permitted AGM, affected artifact versions, observed time and uncertainty to an authorized administrator. Routine valid revocation and expected rejection do not automatically create cases. System findings do not impersonate a human or automatically register a case. Failure to surface a finding does not weaken the original safety gate. |
| Dependencies | FR-002, FR-034, FR-035, FR-108 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-38 A4 and scope; S05-C05 review; DM-OperationalException; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-151 — Prepare and validate scoped exception registration

| Field | Value |
|---|---|
| Requirement # | FR-151 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-38 |
| Goal / Task References | G7, T7.10 |
| Description | The system shall allow authorized preparation of an exception registration scoped to exactly one AGM and affected historical artifacts. |
| Rationale | Establish useful and privacy-aware case evidence. |
| Originator | S05-C05, S01-C06 |
| Fit Criterion | Capture category, description, observed time, evidence references and potential impact. Validate AGM and artifact scope, minimize sensitive data, distinguish uncertainty from confirmed fault, identify possible duplicates. Reject unauthorized references; link duplicates only with authorization and never silently merge. |
| Dependencies | FR-002, FR-033, FR-034, FR-035 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-38 steps 1–4, A1–A2; DM-OperationalException, DM-AnnualGeneralMeeting; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-152 — Accept audited operational exception registration

| Field | Value |
|---|---|
| Requirement # | FR-152 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-38 |
| Goal / Task References | G7, T7.10 |
| Description | The system shall accept confirmed operational exception registration together with mandatory audit evidence. |
| Rationale | Preserve accountable registration. |
| Originator | S05-C05, S02-C03 |
| Fit Criterion | After confirmation revalidate reporting scope and case basis; atomically record case, registration time, Open status and audit. Return case identifier only after acceptance. Audit/storage failure leaves no accepted case mutation. Registration does not suspend voting or grant corrective authority. |
| Dependencies | FR-022, FR-023, FR-033, FR-151 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-38 steps 5–6, A3; DM-OperationalException, DM-AuditEntry; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-153 — Retrieve scoped case and historical evidence

| Field | Value |
|---|---|
| Requirement # | FR-153 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-39, UC-40 |
| Goal / Task References | G7, T7.11, T7.12 |
| Description | The system shall retrieve authorized operational case evidence and exact affected historical artifact versions. |
| Rationale | Support investigation without unrestricted disclosure. |
| Originator | S05-C05, S01-C06 |
| Fit Criterion | For an accessible case retrieve permitted findings, action references and historical evidence with provenance and missing/stale indicators. Reject out-of-scope AGM or evidence access. Do not silently substitute current records or expose raw diagnostics, individual choices or audit evidence without separate permission. |
| Dependencies | FR-002, FR-034, FR-035, FR-152 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-39 step 1,A1; UC-40 step 1; DM-OperationalException, DM-AuditEntry; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-154 — Record operational investigation findings

| Field | Value |
|---|---|
| Requirement # | FR-154 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-39 |
| Goal / Task References | G7, T7.11 |
| Description | The system shall record authorized investigation findings with evidence, uncertainty and mandatory audit evidence. |
| Rationale | Distinguish confirmed facts from hypotheses. |
| Originator | S05-C05, S02-C03 |
| Fit Criterion | Record findings against exact case and evidence versions; distinguish confirmed facts, hypotheses and missing evidence. Revalidate authority and case version; accept findings and audit together. Preserve prior state on failure and prior evidence on later updates. No independent legal adjudication. |
| Dependencies | FR-022, FR-023, FR-033, FR-153 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-39 steps 2,5,A1,A3; DM-OperationalException, DM-AuditEntry; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-155 — Coordinate authorized exception escalation

| Field | Value |
|---|---|
| Requirement # | FR-155 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-39 |
| Goal / Task References | G7, T7.11 |
| Description | The system shall record confirmed escalation requests to authorized responsible recipients with minimum necessary evidence. |
| Rationale | Enable accountable coordination without assuming recipient permissions. |
| Originator | S05-C05, S01-C06 |
| Fit Criterion | Identify responsible party and permitted evidence, confirm required escalation and revalidate case/scope. Atomically accept request and audit; distinguish recorded request, delivery and acknowledgment. No authorized recipient leaves an explicit blocker; failed delivery leaves unresolved status and does not imply receipt. Preserve findings where independently accepted. |
| Dependencies | FR-022, FR-023, FR-033, FR-034, FR-154 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-39 steps 3–5,A1–A3; DM-OperationalException, DM-AuditEntry; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-156 — Coordinate separately authorized corrective operations

| Field | Value |
|---|---|
| Requirement # | FR-156 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-40 |
| Goal / Task References | G7, T7.12 |
| Description | The system shall coordinate required corrective actions only through existing independently authorized domain-specific operations. |
| Rationale | Prevent exception management from becoming an override mechanism. |
| Originator | S05-C05, S05-C06, S08-C01 |
| Fit Criterion | Identify required action and responsible authority from applicable procedures; permit navigation only subject to separate authorization. Missing procedure or authority leaves action unresolved. Case permissions cannot modify votes, ownership, proxy, entitlement, deadlines, published content or certification, reopen voting or bypass acceptance gates. Record action/outcome references without asserting success before evidence exists. |
| Dependencies | FR-002, FR-033, FR-064, FR-106, FR-153, FR-154 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-40 steps 1–4,A1 and scope; S05-C05/S05-C06/S08-C01 reviews; DM-OperationalException; S05-C05 architectural review |
| History | Created: 2026-12-11 |


### FR-157 — Verify operational exception disposition

| Field | Value |
|---|---|
| Requirement # | FR-157 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-40 |
| Goal / Task References | G7, T7.12 |
| Description | The system shall support authorized human verification of proposed operational disposition against applicable procedures and exact corrective-action evidence. |
| Rationale | Prevent unsupported closure or claims of correction. |
| Originator | S05-C05, S07-C01, S06-C03 |
| Fit Criterion | Examine action/outcome references and verification evidence. Failed correction returns to investigation or remains open; missing approval or incomplete verification prevents closure. False alarm requires supporting evidence. Explicitly permitted unresolved disposition remains labeled unresolved, never corrected. Verify separate closure authority. An authorized human determines evidence-supported disposition; the system checks established prerequisites and records that decision, not automated legal judgment. |
| Dependencies | FR-002, FR-033, FR-153, FR-156 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-40 steps 4–5,A1–A3; DM-OperationalException; S05-C05 architectural review |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-013; P5-VER-006). |


### FR-158 — Record audited exception lifecycle transitions

| Field | Value |
|---|---|
| Requirement # | FR-158 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-38, UC-39, UC-40 |
| Goal / Task References | G7, T7.10, T7.11, T7.12 |
| Description | The system shall preserve authorized exception lifecycle transitions and disposition evidence with mandatory audit recording. |
| Rationale | Maintain accountable case history. |
| Originator | S05-C05, S02-C03 |
| Fit Criterion | For permitted Open, Under Investigation, Escalated, Awaiting Verification and Closed transitions record actor, time, prior/new state, evidence and action references; escalation optional. Revalidate concurrent changes and closure evidence before acceptance; audit failure preserves previous case state. Authorized reopening records a case transition only, not a voting-session reopening. Preserve historical dispositions and separate status from disposition. Lifecycle evidence is accepted atomically with the corresponding case transition, not in a separate later commit. Failed case update does not reverse independently accepted corrective action or effective expiry/revocation. |
| Dependencies | FR-022, FR-023, FR-033, FR-152, FR-154, FR-155, FR-157 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-38 step 5; UC-39 step 5,A3; UC-40 step 6,A4–A5; S05-C05 lifecycle; DM-OperationalException, DM-AuditEntry; S05-C05 architectural review |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-008). |


### FR-159 — Preserve independent issue and governance dispositions

| Field | Value |
|---|---|
| Requirement # | FR-159 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-38, UC-39, UC-40 |
| Goal / Task References | G7, T7.10, T7.11, T7.12 |
| Description | The system shall maintain authorized related issue references without transferring closure or governance authority across records. |
| Rationale | Preserve independent verification, compliance and reconciliation responsibilities. |
| Originator | S05-C05, S05-C06, S06-C03, S07-C01, S08-C01 |
| Fit Criterion | Permit compatible same-AGM links to verification findings, compliance issues and source reconciliation evidence only within authorized scope. Do not automatically create or close related records. Operational closure does not certify/release results, activate rights, invalidate votes or clear mandatory verification/compliance prerequisites. Preserve original safety gates even on case-management failure; do not block all voting merely because a case exists. |
| Dependencies | FR-076, FR-106, FR-142, FR-143, FR-158 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-38/39/40 scope notes AR-S05-C06, AR-S06-C03, AR-S07-C01, AR-S08-C01; DM-OperationalException, DM-VerificationFinding, DM-ComplianceIssue; S05-C05 architectural review Consistency references (not prerequisites): FR-133, FR-144, FR-167, FR-170, FR-171, FR-172. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-DEP; P5-COV-022). |


### FR-160 — Present authorized operational exception overview

| Field | Value |
|---|---|
| Requirement # | FR-160 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-30 |
| Goal / Task References | G7, T7.3 |
| Description | The system shall present a read-only derived overview of permitted operational exception status. |
| Rationale | Support administrative awareness without expanding access. |
| Originator | S05-C05, S01-C06 |
| Fit Criterion | For authorized AGM show permitted case status, impact, age, responsible party and outstanding actions with source/status time where available. Distinguish missing/stale/unavailable data from zero cases. Keep compliance and operational status separate. No raw diagnostics, individual choices or preliminary tallies by default; navigation grants no operation authority. No independent authoritative dashboard dataset. |
| Dependencies | FR-002, FR-034, FR-035, FR-042, FR-158 |
| Conflicts | None identified; applicable procedures and privacy constraints pending |
| Supporting Materials | UC-30 steps 1–4,A1–A2 and AR-S05-C05/AR-S06-C03 scope; DM-OperationalException; S05-C05 architectural review |
| History | Created: 2026-12-11 |


## FC-21 — Procedural Compliance & Issue Management

### FR-161 — Retrieve scoped procedural evidence

| Field | Value |
|---|---|
| Requirement # | FR-161 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-48, UC-49 |
| Goal / Task References | G7, G4, T4.4, T7.15, T7.16 |
| Description | The system shall retrieve permitted actual activity evidence and exact applicable historical procedure versions. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Given authorized AGM, subject and purpose, retrieve permitted proposal/configuration reviews, eligibility, authority, session, tally, publication, exceptions and independent findings. Identify version, provenance, freshness and missing/conflicting evidence; never substitute current rules or grant default individual choices, raw audit or preliminary access. |
| Dependencies | FR-002, FR-034, FR-035, FR-058, FR-135 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-48 1–4, A1–A3; UC-49 1–3; DM-VotingConditionSet, DM-VotingConfiguration, DM-AuditEntry; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-162 — Present procedural compliance overview

| Field | Value |
|---|---|
| Requirement # | FR-162 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-48 |
| Goal / Task References | G7, T7.15, T7.16 |
| Description | The system shall present a read-only scoped procedural compliance overview with evidence limitations and outstanding actions. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Filter permitted evidence by activity, issue and outstanding action; distinguish no events from unavailable, stale or partial evidence; allow retrieval retry and separately authorized navigation. Show operational and independent verification dispositions separately; no ordinary preliminary release. |
| Dependencies | FR-161, FR-042, FR-140 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-48 3–5, A2–A3; DM-ProceduralComplianceAssessment, DM-ComplianceIssue; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-163 — Export authorized procedural evidence

| Field | Value |
|---|---|
| Requirement # | FR-163 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-48 |
| Goal / Task References | G7, G4, T4.4, T7.15 |
| Description | The system shall export procedural evidence reports only under separate scoped export authorization. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | A viewer without export permission is denied without losing permitted view. Authorized export preserves exact evidence identity, scope, redaction and limitations; no unauthorized data or domain mutation. Revalidate export permission and exact scope immediately before release; changed or absent permission prevents release. Report export failure without unauthorized disclosure or mutation. |
| Dependencies | FR-002, FR-034, FR-035, FR-161, FR-033 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-48 6, A1; DM-ProceduralComplianceAssessment; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-011; P5-VER-010). |


### FR-164 — Prepare scoped human procedural assessment

| Field | Value |
|---|---|
| Requirement # | FR-164 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-49 |
| Goal / Task References | G7, T7.15 |
| Description | The system shall support an authorized human reviewer in preparing a procedural assessment against established historical procedures. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Record procedure references, observed evidence, findings, limitations and conclusion: no deviation within scope, potential/identified deviation, insufficient evidence or justified not applicable. Missing/conflicting evidence permits limited assessment only, never automatic clearance. Preview and confirm exact scope and evidence. |
| Dependencies | FR-161, FR-033 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-49 1–5, A1–A2; DM-ProceduralComplianceAssessment; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-165 — Accept audited procedural assessment

| Field | Value |
|---|---|
| Requirement # | FR-165 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-49 |
| Goal / Task References | G7, T7.15 |
| Description | The system shall accept confirmed procedural assessment and mandatory audit evidence atomically. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Revalidate authority, scope and evidence identity at acceptance. Changed evidence requires fresh reassessment or explicitly historical submission; reject stale current claims. On audit failure no accepted mutation. Return accepted findings and permitted next actions; issue registration remains separate. |
| Dependencies | FR-022, FR-023, FR-033, FR-164 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-49 5–8, A2–A4; DM-ProceduralComplianceAssessment, DM-AuditEntry; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-166 — Preserve historical procedural assessments

| Field | Value |
|---|---|
| Requirement # | FR-166 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-49 |
| Goal / Task References | G7, T7.15 |
| Description | The system shall preserve version-specific procedural assessments protected against unauthorized alteration during applicable retention and distinguish historical conclusions from current applicability. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Retain reviewer, authority, time, scope, exact procedures/evidence, findings, conclusion, limitations and predecessor reference. New assessment does not overwrite prior evidence; changed basis does not inherit clearance. During applicable retention deny unauthorized overwrite; authorized disposal follows established rules and does not fabricate evidence. Historical preservation is not indefinite retention or retention enforcement. |
| Dependencies | FR-165 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-49 7, A3; S06-C03 domain definition; DM-ProceduralComplianceAssessment; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-009; P5-COV-023). |


### FR-167 — Register scoped compliance issues

| Field | Value |
|---|---|
| Requirement # | FR-167 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50 |
| Goal / Task References | G7, T7.16 |
| Description | The system shall allow authorized registration of suspected or identified procedural deviations independently of operational exceptions or prior assessments. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Capture one AGM, classification, description, observed/recorded time, evidence, impact and applicable assessment links. Permit multiple authorized same-AGM exception links or none. Reject unauthorized links; accept confirmed registration with audit; no automatic related case creation. Cancellation, stale context, cross-AGM links or audit failure must not create an accepted case. Neither prior assessment nor operational exception is required. |
| Dependencies | FR-002, FR-022, FR-023, FR-033, FR-161 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 1–3,7, A1,A4; DM-ComplianceIssue, DM-OperationalException; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-VER-003). |


### FR-168 — Coordinate compliance issue actions and escalation

| Field | Value |
|---|---|
| Requirement # | FR-168 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50 |
| Goal / Task References | G7, T7.16 |
| Description | The system shall record authorized responsible recipients, requested actions, escalation and responses for compliance issues. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Validate recipient and minimum necessary evidence; distinguish recorded request, delivery and acknowledgment. Failed delivery remains outstanding; disputed findings remain visible. Record actual responses and action references with audit, without granting corrective authority. |
| Dependencies | FR-022, FR-023, FR-034, FR-155, FR-167 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 4–5,7–8, A2–A4; DM-ComplianceIssue, DM-AuditEntry; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-169 — Track independently authorized compliance corrections

| Field | Value |
|---|---|
| Requirement # | FR-169 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50 |
| Goal / Task References | G7, T7.16 |
| Description | The system shall track corrective actions through existing independently authorized governance operations. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Record actual action and outcome evidence; reject unpermitted correction. Missing authority or procedure leaves action outstanding. No automatic vote alteration, deadline extension, reopening, recount or publication. |
| Dependencies | FR-156, FR-159, FR-167 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 5, A3; scope; DM-ComplianceIssue; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-170 — Verify compliance issue disposition

| Field | Value |
|---|---|
| Requirement # | FR-170 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50 |
| Goal / Task References | G7, T7.16 |
| Description | The system shall support authorized reviewer verification of compliance issue disposition against exact resolution evidence. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Record corrected-and-verified only with sufficient evidence; not substantiated requires evidence; unresolved disposition requires explicit authority and remains unresolved. Preserve disputes and outstanding reassessment needs. Closure is not legal clearance or independent verification. |
| Dependencies | FR-161, FR-169, FR-157, FR-159 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 6–8, A2–A3; DM-ComplianceIssue, DM-ProceduralComplianceAssessment; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |


### FR-171 — Accept audited compliance issue transitions

| Field | Value |
|---|---|
| Requirement # | FR-171 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50 |
| Goal / Task References | G7, T7.16 |
| Description | The system shall accept confirmed authorized compliance issue transitions and mandatory audit evidence while preserving historical dispositions. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Preview and revalidate current case version, authority and evidence; concurrent update requires refresh. Audit failure preserves previous case state. Record actor, time, prior/new state, evidence and disposition; preserve separately accepted corrective actions. Display outstanding actions and reassessment needs. Accept mandatory lifecycle evidence atomically with its corresponding transition, not as a separate later commit; failed case update does not reverse independently effective expiry/revocation or separately accepted corrections. |
| Dependencies | FR-022, FR-023, FR-033, FR-167, FR-168, FR-170 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 7–8, A4; domain definition; DM-ComplianceIssue, DM-AuditEntry; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 Revised 2026-12-11 (P5-07B.1 draft; P5-CON-008). |


### FR-172 — Enforce applicable procedural prerequisites

| Field | Value |
|---|---|
| Requirement # | FR-172 |
| Requirement Type | Functional |
| Event/BUC/PUC # | UC-50, UC-42, UC-43 |
| Goal / Task References | G7, G4, T7.16, T4.8, T4.9 |
| Description | The system shall enforce established mandatory procedural prerequisites for affected formal establishment and release using exact applicable evidence. |
| Rationale | Support evidence-based procedural review and accountable disposition without expanding governance authority. |
| Originator | S06-C03 |
| Fit Criterion | Given mandatory unresolved, missing, stale or conflicting procedural evidence, block affected establishment or release even if case administratively closed. Established non-applicability does not block this gate; unknown applicability cannot be treated as satisfied. No universal S06 approval, automatic legal clearance or automatic invalidation of prior accepted results. |
| Dependencies | FR-064, FR-143, FR-166, FR-170, FR-171, FR-159 |
| Conflicts | None identified; applicable authority and procedures pending |
| Supporting Materials | UC-50 8 and scope; S06-C03 cumulative UC-42/43 constraints; DM-ProceduralComplianceAssessment, DM-ComplianceIssue, DM-ResolutionOutcome; S06-C03 architectural review; S07-C01 separation of dispositions where applicable. |
| History | Created: 2026-12-11 |