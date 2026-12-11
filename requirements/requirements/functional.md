# GOSPL Functional Requirements Specification (Volere Section 9)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 7 – Derive Functional Requirements (`requirements/functional.md`)  
**Specification Style:** Volere Atomic Requirement Shells (Section 9: Functional and Data Requirements)  
**Companion Quality Specification:** [`non-functional.md`](./non-functional.md)  
**Version & Status:** Version 0.1 | Draft | 11 December 2026

---

## Scope and source basis

Selected requirements for S01, S02 and S03, not an exhaustive catalogue. Primary source: uploaded data.zip canonical nodes and edges; supplementary S02-C04, S03-C01 and S03-C02 review/traceability documents. Snapshot contains 22 use cases and 24 tasks; later review artifacts are not yet canonical. Requirements marked Review-derived require reconciliation before import. All requirements are authored drafts, not validated legal obligations. Adapted Volere atomic shell; satisfaction ratings not elicited; priorities proposed Must for selected behaviours, conditional on applicable rules. No formal NFRs or verification nodes.

## Numbered register
| ID | Name | Goals/tasks | Use cases | Basis |
|---|---|---|---|---|
| FR-001 | Authenticate actors | G5 T5.1 | UC-04 | Canonical snapshot |
| FR-002 | Authorize protected operations | G5 T5.2 | UC-15 | Canonical snapshot |
| FR-003 | Display voting power | G3 T3.3 T3.4 | UC-14 UC-05 | Canonical snapshot |
| FR-004 | Display resolution eligibility | G3 T3.4 | UC-14 | Canonical snapshot |
| FR-005 | Submit vote | G1.1 T1.1a | UC-01 | Canonical snapshot |
| FR-006 | Enforce voting period | G1.1 T1.1a | UC-01 | Canonical snapshot |
| FR-007 | Revise accepted vote | G1.1 T1.1a | UC-01 | Canonical snapshot |
| FR-008 | Preserve vote on rejection | G1.1 T1.1a | UC-01 | Canonical snapshot |
| FR-009 | Confirm recorded vote | G1 T1.2 | UC-01 | Canonical snapshot |
| FR-010 | Appoint representative | G2 T2.1 | UC-02 | Canonical snapshot |
| FR-011 | Activate accepted proxy | G2 T2.1 T2.2 | UC-02 UC-07 UC-06 | Canonical snapshot |
| FR-012 | Revoke proxy | G2 T2.3 | UC-02 | Canonical snapshot |
| FR-013 | Validate effective delegated authority | G2 T2.2 | UC-01 UC-06 UC-18 | Canonical snapshot |
| FR-014 | Expand delegation | G2 T2.4 | UC-16 | Canonical snapshot |
| FR-015 | Restrict delegation | G2 T2.4 | UC-16 | Canonical snapshot |
| FR-016 | Record assigned instructions | G1.2 T1.3 | UC-17 | Canonical snapshot |
| FR-017 | Enforce binding instructions | G1.2 T1.4 | UC-19 UC-01 UC-18 | Review-derived |
| FR-018 | Display instruction execution status | G1.2 T1.5 | UC-20 | Canonical snapshot |
| FR-019 | Submit bulk votes | G1.1 T1.1b | UC-18 | Canonical snapshot |
| FR-020 | Submit split votes | G1.1 T1.1b | UC-18 | Canonical snapshot |
| FR-021 | Preserve dependent-group atomicity | G1.1 T1.1b | UC-18 | Review-derived |
| FR-022 | Record governance evidence | G4 T4.3 | UC-21 | Canonical snapshot |
| FR-023 | Prevent unaudited mutation | G4 T4.3 | UC-21 UC-01 | Canonical snapshot |
| FR-024 | View institutional voting history | G4 T4.7 | UC-22 | Canonical snapshot |
| FR-025 | View certified outcomes | G4 T4.6 | UC-03 | Canonical snapshot |
| FR-026 | View individual counting evidence | G4 T4.5 | UC-03 | Canonical snapshot |
| FR-027 | View institutional activity overview | G1 T1.6 | UC-23 | Review-derived |
| FR-028 | Inspect received authorizations | G2 T2.5 | UC-24 | Review-derived |
| FR-029 | Inspect applicable instructions | G2 T2.5 | UC-24 | Review-derived |
| FR-030 | Separate represented shareholder contexts | G1.1 T1.1a T1.1b | UC-01 UC-18 | Review-derived |
## Individual Volere requirement shells
### FR-001 — Authenticate actors
| Volere field | Specification |
|---|---|
| Requirement number | FR-001 |
| Requirement type | Functional |
| Capability | Access |
| Event / use case | UC-04 |
| Description | The system shall establish an authenticated actor context only after successful identity verification. |
| Rationale | Prevent unauthenticated participation. |
| Originator | S01-C06 — Privacy & Security |
| Fit criterion | Valid identity evidence establishes a context; failed verification establishes none. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G5 T5.1 |
| Derivation evidence | Main 1–6 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-002 — Authorize protected operations
| Volere field | Specification |
|---|---|
| Requirement number | FR-002 |
| Requirement type | Functional |
| Capability | Access |
| Event / use case | UC-15 |
| Description | The system shall deny a protected resource operation unless the authenticated actor has applicable operation-specific permission. |
| Rationale | Prevent unauthorized access and actions. |
| Originator | S01-C06 — Privacy & Security; S02-C01 — Representation & Delegation; S03-C02 — Delegated Voting |
| Fit criterion | An authorized operation passes; unrelated shareholder access, missing permission or indeterminate authority is denied. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G5 T5.2 |
| Derivation evidence | Main 1–5 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-003 — Display voting power
| Volere field | Specification |
|---|---|
| Requirement number | FR-003 |
| Requirement type | Functional |
| Capability | Entitlement |
| Event / use case | UC-14 UC-05 |
| Description | The system shall display confirmed voting power and its share-class calculation basis for an authorized shareholder selecting an accessible AGM. |
| Rationale | Make entitlement understandable. |
| Originator | S01-C02 — Voting Rights |
| Fit criterion | With confirmed holdings, displayed power matches the applicable configured weights and shows the basis; unavailable data is not presented as confirmed zero. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Confirmed record-date holdings and configured weights; exact allocation formula open |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G3 T3.3 T3.4 |
| Derivation evidence | UC-14 main 4–5; UC-05 reference-only |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-004 — Display resolution eligibility
| Volere field | Specification |
|---|---|
| Requirement number | FR-004 |
| Requirement type | Functional |
| Capability | Entitlement |
| Event / use case | UC-14 |
| Description | The system shall display resolution-specific eligibility and restrictions separately from current authority to cast a vote. |
| Rationale | Distinguish rights from temporary voting restrictions. |
| Originator | S01-C02 — Voting Rights |
| Fit criterion | A shareholder with entitlement but a conflicting active proxy sees entitlement and the casting restriction separately. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G3 T3.4 |
| Derivation evidence | Main 6 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-005 — Submit vote
| Volere field | Specification |
|---|---|
| Requirement number | FR-005 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 |
| Description | The system shall allow an authorized actor to submit For, Against or Abstain for an eligible resolution within its permitted voting period. |
| Rationale | Enable participation before and during the AGM. |
| Originator | S01-C01 — Accessible Participation; S01-C04 — Voting Flexibility; S03-C02 — Delegated Voting |
| Fit criterion | For an eligible resolution and valid authority, each permitted choice can be recorded when all acceptance checks pass. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1a |
| Derivation evidence | Main 2–6 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-006 — Enforce voting period
| Volere field | Specification |
|---|---|
| Requirement number | FR-006 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 |
| Description | The system shall reject a voting submission when its applicable voting period is closed or deadline has passed. |
| Rationale | Enforce permitted voting conditions. |
| Originator | S01-C04 — Voting Flexibility |
| Fit criterion | A submission after the configured deadline is rejected without changing the effective ballot. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1a |
| Derivation evidence | Main 5; alternative 5a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-007 — Revise accepted vote
| Volere field | Specification |
|---|---|
| Requirement number | FR-007 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 |
| Description | The system shall supersede the corresponding effective vote instruction with a new version when an authorized revision passes acceptance validation, retaining earlier versions. |
| Rationale | Support flexible voting with history. |
| Originator | S01-C04 — Voting Flexibility; S02-C03 — Accountability & Traceability |
| Fit criterion | A valid revision changes the effective version; the original version remains retrievable as history. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1a |
| Derivation evidence | Main 6; alternative 3a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-008 — Preserve vote on rejection
| Volere field | Specification |
|---|---|
| Requirement number | FR-008 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 |
| Description | The system shall leave the previously effective vote unchanged when a proposed revision fails acceptance validation. |
| Rationale | Prevent loss of valid votes. |
| Originator | S01-C04 — Voting Flexibility |
| Fit criterion | A rejected revision leaves the previous choice, weight and effective version unchanged. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1a |
| Derivation evidence | Main 5; alternatives 5a, 5d, 5e |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-009 — Confirm recorded vote
| Volere field | Specification |
|---|---|
| Requirement number | FR-009 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 |
| Description | The system shall issue a recording confirmation only after successful vote recording and mandatory audit recording, identifying meeting, resolution, choice, weight, instruction version, timestamp and recording status. |
| Rationale | Give evidence of recording without claiming counting. |
| Originator | S01-C05 — Voting Transparency |
| Fit criterion | Successful recording returns all listed fields; audit failure produces no success receipt; receipt does not claim certified counting. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1 T1.2 |
| Derivation evidence | Main 7–8; alternative 7a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-010 — Appoint representative
| Volere field | Specification |
|---|---|
| Requirement number | FR-010 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-02 |
| Description | The system shall allow an authorized shareholder to propose a verified representative with resolution scope, allocated entitlement and validity period. |
| Rationale | Establish scoped delegated rights. |
| Originator | S01-C04 — Voting Flexibility; S02-C01 — Representation & Delegation |
| Fit criterion | A valid confirmed grant creates a pending proxy with the specified scope, allocation and validity. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.1 |
| Derivation evidence | Main 3–8 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-011 — Activate accepted proxy
| Volere field | Specification |
|---|---|
| Requirement number | FR-011 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-02 UC-07 UC-06 |
| Description | The system shall activate a pending proxy only after representative acceptance and successful revalidation of applicable delegation conditions. |
| Rationale | Prevent premature authority. |
| Originator | S02-C01 — Representation & Delegation; S03-C02 — Delegated Voting |
| Fit criterion | Pending or declined proxy cannot authorize a vote; accepted and revalidated proxy becomes effective. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.1 T2.2 |
| Derivation evidence | UC-02 main 8–9; UC-06 main 6 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-012 — Revoke proxy
| Volere field | Specification |
|---|---|
| Requirement number | FR-012 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-02 |
| Description | The system shall allow an authorized shareholder to revoke a proxy subject to applicable revocation conditions. |
| Rationale | Restore control over future delegated actions. |
| Originator | S01-C04 — Voting Flexibility; S02-C01 — Representation & Delegation |
| Fit criterion | Permitted revocation ends future authority; invalid revocation leaves authority unchanged; prior valid votes remain effective until permitted revision. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Provisional prior-vote preservation rule; legal validation pending |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.3 |
| Derivation evidence | Alternative R1; R2–R3 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-013 — Validate effective delegated authority
| Volere field | Specification |
|---|---|
| Requirement number | FR-013 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-01 UC-06 UC-18 |
| Description | The system shall reject a delegated vote unless the representative has effective authority covering its resolution and allocation at acceptance. |
| Rationale | Prevent voting outside delegated rights. |
| Originator | S03-C02 — Delegated Voting; S02-C01 — Representation & Delegation |
| Fit criterion | Expired, revoked, out-of-scope or conflicting authority rejects the affected vote even if earlier display indicated active authority. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.2 |
| Derivation evidence | UC-01 main 5; UC-06 main 4–6; UC-18 main 7 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-014 — Expand delegation
| Volere field | Specification |
|---|---|
| Requirement number | FR-014 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-16 |
| Description | The system shall keep proposed additional delegated authority pending until renewed representative acceptance and successful revalidation. |
| Rationale | Prevent unaccepted expansion. |
| Originator | S02-C01 — Representation & Delegation |
| Fit criterion | A pure expansion does not authorize new scope before acceptance; existing valid scope remains effective. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.4 |
| Derivation evidence | Main 8–10 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-015 — Restrict delegation
| Volere field | Specification |
|---|---|
| Requirement number | FR-015 |
| Requirement type | Functional |
| Capability | Delegation |
| Event / use case | UC-16 |
| Description | The system shall apply a permitted pure restriction at its applicable effective time without requiring renewed representative acceptance. |
| Rationale | Allow shareholders to reduce authority. |
| Originator | S02-C01 — Representation & Delegation |
| Fit criterion | After effective restriction, removed scope cannot authorize new votes; earlier valid votes retain historical authority. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Mixed expansion/restriction policy excluded |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G2 T2.4 |
| Derivation evidence | Main 8–10 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-016 — Record assigned instructions
| Volere field | Specification |
|---|---|
| Requirement number | FR-016 |
| Requirement type | Functional |
| Capability | Instructions |
| Event / use case | UC-17 |
| Description | The system shall allow an authorized institutional actor to record or revise externally determined voting instructions assigned to a representative and applicable voting allocation. |
| Rationale | Enable faithful execution of institutional decisions. |
| Originator | S02-C02 — Voting Instruction Management |
| Fit criterion | A valid assignment records choice, representative, resolution, allocation and version; invalid assignment does not become effective. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.2 T1.3 |
| Derivation evidence | Main 4–9 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-017 — Enforce binding instructions
| Volere field | Specification |
|---|---|
| Requirement number | FR-017 |
| Requirement type | Functional |
| Capability | Instructions |
| Event / use case | UC-19 UC-01 UC-18 |
| Description | The system shall reject a representative vote that conflicts with the effective binding voting instruction for its resolution and allocation. |
| Rationale | Prevent unauthorized voting choices. |
| Originator | S02-C02 — Voting Instruction Management; S03-C02 — Delegated Voting |
| Fit criterion | Matching instruction passes this check; conflicting choice or allocation fails; missing required institutional instruction fails. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Individual instruction creation remains open |
| Conflicts | None identified in selected scope |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G1.2 T1.4 |
| Derivation evidence | UC-19 main 1–4; alternatives 4a–4c; S03-C02 review generalization |
| History | v0.1 — draft; review-derived, reconciliation pending |

### FR-018 — Display instruction execution status
| Volere field | Specification |
|---|---|
| Requirement number | FR-018 |
| Requirement type | Functional |
| Capability | Instructions |
| Event / use case | UC-20 |
| Description | The system shall display institutional instruction execution status derived from comparison of assigned versions and accepted voting submissions. |
| Rationale | Enable institutions to verify execution. |
| Originator | S02-C02 — Voting Instruction Management; S02-C04 — Operational Efficiency |
| Fit criterion | Matching evidence shows executed as instructed; mismatch, awaiting execution, failed automatic revision and unavailable evidence are distinguished. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.2 T1.5 |
| Derivation evidence | Main 4–7; alternative 4a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-019 — Submit bulk votes
| Volere field | Specification |
|---|---|
| Requirement number | FR-019 |
| Requirement type | Functional |
| Capability | Bulk voting |
| Event / use case | UC-18 |
| Description | The system shall allow authorized actors to submit voting choices for multiple eligible resolutions in one operation. |
| Rationale | Reduce repetitive submissions. |
| Originator | S02-C04 — Operational Efficiency |
| Fit criterion | Two eligible resolutions can be submitted together and accepted entries receive individual confirmations. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1b |
| Derivation evidence | Main 3–9 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-020 — Submit split votes
| Volere field | Specification |
|---|---|
| Requirement number | FR-020 |
| Requirement type | Functional |
| Capability | Bulk voting |
| Event / use case | UC-18 |
| Description | The system shall allow authorized actors to distribute eligible voting allocations among permitted choices within a resolution where split voting is allowed. |
| Rationale | Support institutional voting allocations. |
| Originator | S02-C02 — Voting Instruction Management; S02-C04 — Operational Efficiency |
| Fit criterion | A permitted split within eligible allocations passes allocation validation; excessive or duplicate rights fail. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Configured split rules; account granularity unresolved |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G1.1 T1.1b |
| Derivation evidence | Main 4, 7; alternative 7a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-021 — Preserve dependent-group atomicity
| Volere field | Specification |
|---|---|
| Requirement number | FR-021 |
| Requirement type | Functional |
| Capability | Bulk voting |
| Event / use case | UC-18 |
| Description | The system shall prevent commit of every operation in a logically dependent voting group when any member fails mandatory acceptance validation. |
| Rationale | Avoid unintended partial split decisions. |
| Originator | S02-C04 — Operational Efficiency |
| Fit criterion | One invalid member prevents all changes in its dependent group; independent valid groups may succeed. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Detailed dependency rules pending |
| Conflicts | None identified in selected scope |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G1.1 T1.1b |
| Derivation evidence | S02-C04 review hybrid acceptance; UC-18 main 7–8 baseline |
| History | v0.1 — draft; review-derived, reconciliation pending |

### FR-022 — Record governance evidence
| Volere field | Specification |
|---|---|
| Requirement number | FR-022 |
| Requirement type | Functional |
| Capability | Audit |
| Event / use case | UC-21 |
| Description | The system shall append immutable governance audit evidence identifying the affected shareholder, initiating and executing actors, applicable artifact versions, authority evidence, event time or effective ordering and outcome. |
| Rationale | Support accountability and historical traceability. |
| Originator | S02-C03 — Accountability & Traceability; S01-C05 — Voting Transparency |
| Fit criterion | A successful delegated vote records actual actor, principal, version and historical authority; rejected attempts are distinguished from effective changes. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable evidence scope and retention |
| Conflicts | QG7 privacy versus QG6 auditability |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G4 T4.3 |
| Derivation evidence | Main 1–8 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-023 — Prevent unaudited mutation
| Volere field | Specification |
|---|---|
| Requirement number | FR-023 |
| Requirement type | Functional |
| Capability | Audit |
| Event / use case | UC-21 UC-01 |
| Description | The system shall prevent successful commitment of an affected governance mutation when its mandatory audit evidence cannot be recorded. |
| Rationale | Preserve accountability of effective changes. |
| Originator | S02-C03 — Accountability & Traceability; S01-C05 — Voting Transparency |
| Fit criterion | Simulated mandatory audit failure leaves previous effective vote unchanged and returns no success confirmation. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G4 T4.3 |
| Derivation evidence | UC-21 alternative 7a; UC-01 alternative 7a |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-024 — View institutional voting history
| Volere field | Specification |
|---|---|
| Requirement number | FR-024 |
| Requirement type | Functional |
| Capability | Audit |
| Event / use case | UC-22 |
| Description | The system shall allow an authorized institutional actor to inspect ordered voting activity history including exercised rights, actors, timestamps, authority and outcomes. |
| Rationale | Explain how institutional rights were exercised. |
| Originator | S02-C03 — Accountability & Traceability |
| Fit criterion | Authorized history displays relevant events; missing authority evidence is indeterminate; another institution’s records are not disclosed. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G4 T4.7 |
| Derivation evidence | Main 4–7 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-025 — View certified outcomes
| Volere field | Specification |
|---|---|
| Requirement number | FR-025 |
| Requirement type | Functional |
| Capability | Results |
| Event / use case | UC-03 |
| Description | The system shall display authorized certified resolution outcomes with weighted totals, outcome status and certification information. |
| Rationale | Provide transparent voting outcomes. |
| Originator | S01-C05 — Voting Transparency |
| Fit criterion | Certified authorized results display totals and certification; uncertified results are not disclosed as certified. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Applicable configured meeting rules |
| Conflicts | None identified in selected scope |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G4 T4.6 |
| Derivation evidence | Main 4–5 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-026 — View individual counting evidence
| Volere field | Specification |
|---|---|
| Requirement number | FR-026 |
| Requirement type | Functional |
| Capability | Results |
| Event / use case | UC-03 |
| Description | The system shall display authorized individual counting evidence linked to the applicable certified tally and exact accepted vote instruction version. |
| Rationale | Distinguish recorded votes from counted votes. |
| Originator | S01-C05 — Voting Transparency |
| Fit criterion | Counted evidence displays actual counted weight and status; excluded evidence shows exclusion reason; missing evidence is not inferred from ballot history. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | Actual tally evidence generation remains unresolved |
| Conflicts | QG7 privacy versus QG6 transparency |
| Supporting materials | data.zip / data/nodes/use-cases.json and tasks.json |
| Goal / task references | G4 T4.5 |
| Derivation evidence | Main 6 |
| History | v0.1 — draft; canonical-source derived, team validation pending |

### FR-027 — View institutional activity overview
| Volere field | Specification |
|---|---|
| Requirement number | FR-027 |
| Requirement type | Functional |
| Capability | Overview |
| Event / use case | UC-23 |
| Description | The system shall provide an authorized read-only overview of institutional resolutions, representatives, allocations, assigned instructions and execution status. |
| Rationale | Reduce operational effort. |
| Originator | S02-C04 — Operational Efficiency |
| Fit criterion | Overview shows institution-specific data and identifies missing assignments or execution failures without changing governance records. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | UC-23 and T1.6 must be imported first |
| Conflicts | QG7 disclosure risk |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G1 T1.6 |
| Derivation evidence | S02-C04 review UC-23 main scenario |
| History | v0.1 — draft; review-derived, reconciliation pending |

### FR-028 — Inspect received authorizations
| Volere field | Specification |
|---|---|
| Requirement number | FR-028 |
| Requirement type | Functional |
| Capability | Overview |
| Event / use case | UC-24 |
| Description | The system shall allow a representative to inspect received authorizations by represented shareholder, including delegated allocations, resolution scope, validity and lifecycle status. |
| Rationale | Make received authority understandable. |
| Originator | S03-C01 — Authorization Awareness |
| Fit criterion | Active, pending and permitted historical records are distinguishable; pending authority is not shown as exercisable; personal rights remain separate. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | UC-24 and T2.5 must be imported first; historical disclosure rules pending |
| Conflicts | QG7 disclosure risk |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G2 T2.5 |
| Derivation evidence | S03-C01 review UC-24 main and alternatives |
| History | v0.1 — draft; review-derived, reconciliation pending |

### FR-029 — Inspect applicable instructions
| Volere field | Specification |
|---|---|
| Requirement number | FR-029 |
| Requirement type | Functional |
| Capability | Overview |
| Event / use case | UC-24 |
| Description | The system shall display applicable effective voting instructions within the representative’s authorized shareholder and allocation context. |
| Rationale | Enable correct delegated voting. |
| Originator | S03-C02 — Delegated Voting |
| Fit criterion | Effective choice and version are shown separately from authorization; pending or unavailable instructions are not presented as effective. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | UC-24 and T2.5 must be imported first; individual instruction creation open |
| Conflicts | None identified in selected scope |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G2 T2.5 |
| Derivation evidence | S03-C02 review CR-02 |
| History | v0.1 — draft; review-derived, reconciliation pending |

### FR-030 — Separate represented shareholder contexts
| Volere field | Specification |
|---|---|
| Requirement number | FR-030 |
| Requirement type | Functional |
| Capability | Voting |
| Event / use case | UC-01 UC-18 |
| Description | The system shall associate each representative voting submission with its explicit represented shareholder and applicable voting allocation. |
| Rationale | Prevent mixing rights across principals. |
| Originator | S03-C02 — Delegated Voting |
| Fit criterion | Two principals with different choices retain separate accepted versions and confirmations; personal votes are not pooled. |
| Customer satisfaction | Not assessed |
| Customer dissatisfaction | Not assessed |
| Priority | Must (proposed) |
| Dependencies | S03-C02 working changes must be reconciled |
| Conflicts | None identified in selected scope |
| Supporting materials | Later review documents and canonical data.zip |
| Goal / task references | G1.1 T1.1a T1.1b |
| Derivation evidence | S03-C02 review CR-03; baseline UC-01 main 5–7 |
| History | v0.1 — draft; review-derived, reconciliation pending |

## Deferred scope and validation notes
Automatic vote revision, individual instruction creation, bulk instruction assignment, notification lifecycle, export, veto, registry acquisition, tally generation and detailed privacy processing are not exhaustively specified in this selected catalogue. Mixed delegation changes and instruction activation after failed automatic revision remain unresolved. S01-C03 and S03-C03 excluded. No legal rules or numerical thresholds inferred. Fit criteria are proposed verification examples, not executed tests.
## Import guidance
Preserve stable FR identifiers after approval; use SPECIFIED_BY from relevant tasks/use cases and DERIVES from originating concerns where justified. Check all endpoints and reconcile review-derived artifacts before import. Do not mark requirements validated or declare coverage complete.
