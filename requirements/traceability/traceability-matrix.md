# GOSPL — Requirements Traceability Matrix (Task 10)
**Functional and non-functional requirements traceability — 11 December 2026**

## 1. Scope and evidence
To guarantee that every requirement in GOSPL is justified by an originating stakeholder need or external source—and that every system goal is operationalized by concrete use cases, functional requirements, and verifiable quality criteria—all artifacts share a uniform identifier scheme:

* **Origins:** Stakeholders `S01`–`S10` & Distinct Concerns `S01-C01`–`S10-C02` ([`../stakeholders/stakeholder-table.md`](../stakeholders/stakeholder-table.md)) · Non-Stakeholder Sources `RS-01`–`RS-05`, `STD-01`–`STD-03`, `PRJ-01` ([`../sources/requirements-sources.md`](../sources/requirements-sources.md))
* **Models:** Domain Concepts (`50` classes `DM-*` in [`../models/domain-model/domain-model.md`](../models/domain-model/domain-model.md)) · Functional Goals `G0`–`G7`, Sub-Goals `G1.1`–`G1.2`, `56` Tasks `T1.1a`–`T7.16` (incl. `T2.7`), Resource `R3.1`, and Quality Goals `QG1`–`QG15` ([`../models/goal-model/goal-model.md`](../models/goal-model/goal-model.md))
* **Scenarios:** UML Use Case Model ([`../models/use-case-model/use-case-diagram.md`](../models/use-case-model/use-case-diagram.md)) & Detailed Textual Use Cases `UC-01`–`UC-03` ([`../use-cases/`](../use-cases/)) + Extended Decomposition Catalog `UC-04`–`UC-61` ([`../models/use-case-model/extended-use-case-catalog.md`](../models/use-case-model/extended-use-case-catalog.md))
* **Requirements:** Functional Requirements `FR-001`–`FR-184` ([`../requirements/functional.md`](../requirements/functional.md)) · Non-Functional Requirements `NFR-01`–`NFR-46` ([`../requirements/non-functional.md`](../requirements/non-functional.md))


## 2. Requirement-centred matrix

Every row identifies direct canonical sources. A dash means no direct link of that type, not necessarily missing justification. Supporting references are kept separate in section 6.

| FR | Name | Goals | Tasks | Use cases | Concerns | Regulatory |
|---|---|---|---|---|---|---|
| FR-001 | Authenticate actors | G5 | T5.1 | UC-04 | S01-C06 | RS-04.2 |
| FR-002 | Authorize protected operations | G5 | T5.2 | UC-15 | S01-C06, S02-C01, S03-C02 | RS-04.2 |
| FR-003 | Display voting power | G3 | T3.3, T3.4 | UC-01, UC-05, UC-14 | S01-C02 | — |
| FR-004 | Display resolution eligibility | G3 | T3.2, T3.4 | UC-01, UC-14 | S01-C02 | — |
| FR-005 | Submit vote | G1.1 | T1.1a | UC-01 | S01-C01, S01-C04, S03-C02 | — |
| FR-006 | Enforce effective voting period | G1.1, G7 | T1.1a, T1.1b, T7.9 | UC-01, UC-17, UC-18, UC-37 | S01-C04, S05-C04 | — |
| FR-007 | Revise accepted vote | G1.1 | T1.1a | UC-01 | S01-C04, S02-C03 | — |
| FR-008 | Preserve vote on rejection | G1.1 | T1.1a | UC-01 | S01-C04 | — |
| FR-009 | Confirm recorded vote | G1 | T1.2 | UC-01 | S01-C05 | — |
| FR-010 | Appoint representative | G2 | T2.1 | UC-02 | S01-C04, S02-C01 | — |
| FR-011 | Activate accepted proxy | G2 | T2.1, T2.2 | UC-02, UC-06, UC-07 | S02-C01, S03-C02 | — |
| FR-012 | Revoke proxy | G2 | T2.3 | UC-02 | S01-C04, S02-C01 | — |
| FR-013 | Validate effective delegated authority | G2 | T2.2 | UC-01, UC-06, UC-18 | S02-C01, S03-C02 | — |
| FR-014 | Expand delegation | G2 | T2.4 | UC-07, UC-16 | S02-C01 | — |
| FR-015 | Restrict delegation | G2 | T2.4 | UC-16 | S02-C01 | — |
| FR-016 | Record assigned instructions | G1.2 | T1.3 | UC-17 | S02-C02 | — |
| FR-017 | Enforce binding instructions | G1.2 | T1.4 | UC-01, UC-17, UC-18, UC-19 | S02-C02, S03-C02, S04-C02 | — |
| FR-018 | Display instruction execution status | G1.2 | T1.5 | UC-20 | S02-C02, S02-C03, S02-C04 | — |
| FR-019 | Submit bulk votes | G1.1 | T1.1b | UC-18 | S02-C04, S03-C02 | — |
| FR-020 | Submit split votes | G1.1 | T1.1b | UC-18 | S02-C02, S02-C04 | — |
| FR-021 | Preserve dependent-group atomicity | G1.1 | T1.1b | UC-18 | S02-C04 | — |
| FR-022 | Record governance evidence | G4 | T4.3 | UC-21 | S01-C05, S02-C03 | — |
| FR-023 | Prevent unaudited mutation | G4 | T4.3 | UC-01, UC-21 | S01-C05, S02-C03 | — |
| FR-024 | View institutional voting history | G4 | T4.7 | UC-22 | S02-C03 | — |
| FR-025 | View certified outcomes | G4 | T4.6 | UC-03 | S01-C05, S05-C06 | — |
| FR-026 | View individual counting evidence | G4 | T4.5 | UC-03 | S01-C05, S01-C06, S02-C03 | — |
| FR-027 | View institutional activity overview | G1 | T1.6 | UC-23 | S02-C04 | — |
| FR-028 | Inspect received authorizations | G2 | T2.5 | UC-24 | S03-C01 | — |
| FR-029 | Inspect applicable instructions | G1.2, G2 | T1.4, T2.5 | UC-24 | S03-C02 | — |
| FR-030 | Separate represented shareholder contexts | G1.1 | T1.1a, T1.1b | UC-01, UC-18 | S03-C02 | — |
| FR-031 | Additional identity verification | G5 | T5.1 | UC-04 | S01-C06 | RS-04.2 |
| FR-032 | Renew expired authentication | G5 | T5.1 | UC-04 | S01-C06 | RS-04.2 |
| FR-033 | Revalidate authorization | G5 | T5.2 | UC-15 | S01-C06, S02-C01, S03-C02 | RS-04.2 |
| FR-034 | Minimize personal data processing | G5 | T5.3 | — | S01-C06, S08-C01 | RS-04.1 |
| FR-035 | Restrict personal data processing purposes | G5 | T5.3 | — | S01-C06 | RS-04.1 |
| FR-036 | Record security-relevant rejected attempts | G4, G5 | T4.3, T5.2 | UC-15, UC-21 | S01-C06, S02-C03 | RS-04.1, RS-04.2 |
| FR-037 | Export authorized voting history | G4 | T4.7 | UC-22 | S02-C03 | — |
| FR-038 | Create AGM record | G7 | T7.1 | UC-10, UC-28 | S05-C01 | — |
| FR-039 | Maintain AGM record and schedule | G7 | T7.1 | UC-10, UC-28 | S05-C01 | — |
| FR-040 | Present AGM preparation information | G7 | T7.2 | UC-29 | S05-C01 | — |
| FR-041 | Organize draft AGM agenda | G7 | T7.2 | UC-10, UC-29 | S05-C01 | — |
| FR-042 | Present AGM administration overview | G7 | T7.3 | UC-30 | S05-C01 | — |
| FR-043 | Submit prepared proposal | G6 | T6.1 | UC-25 | S04-C01, S04-C02 | — |
| FR-044 | View proposal submission status | G6 | T6.2 | UC-26 | S04-C01 | — |
| FR-045 | Amend accepted unpublished proposal | G6 | T6.3 | UC-27 | S04-C02 | — |
| FR-046 | Preserve accepted proposal versions | G6 | T6.1, T6.3 | UC-25, UC-27 | S04-C02 | — |
| FR-047 | View authorized proposal version history | G6 | T6.2, T6.3 | UC-26 | S04-C02 | — |
| FR-048 | Preserve exact published resolution content | G6 | T6.4 | UC-01, UC-03, UC-17, UC-18, UC-19, UC-25, UC-27, UC-32 | S04-C02 | — |
| FR-049 | Retrieve proposal assessment evidence | G6 | T6.5 | UC-44 | S06-C01 | — |
| FR-050 | Record version-specific compliance assessment | G6 | T6.5 | UC-44 | S06-C01 | — |
| FR-051 | Preserve historical compliance assessments | G6 | T6.5 | UC-44 | S06-C01 | — |
| FR-052 | Record and communicate proposal review feedback | G6 | T6.6 | UC-45 | S06-C01 | — |
| FR-053 | Record authorized feedback responses and disposition | G6 | T6.6 | UC-45 | S06-C01 | — |
| FR-054 | Coordinate proposal amendment and reassessment | G6 | T6.6 | UC-27, UC-44, UC-45 | S06-C01 | — |
| FR-055 | Enforce applicable proposal review prerequisites | G6 | T6.5, T6.6 | UC-32 | S06-C01 | — |
| FR-056 | Record established voting conditions | G7 | T7.13 | UC-46 | S06-C02 | — |
| FR-057 | Validate condition applicability and consistency | G7 | T7.13 | UC-46 | S06-C02 | — |
| FR-058 | Preserve accepted condition versions | G7 | T7.13 | UC-46 | S06-C02 | — |
| FR-059 | Configure resolution-specific voting conditions | G7 | T7.4 | UC-31 | S05-C02, S06-C02 | — |
| FR-060 | Preserve accepted configuration versions | G7 | T7.4 | UC-31 | S05-C02, S06-C02 | — |
| FR-061 | Compare configuration against established conditions | G7 | T7.14 | UC-47 | S06-C02 | — |
| FR-062 | Record version-specific configuration review | G7 | T7.14 | UC-47 | S06-C02 | — |
| FR-063 | Enforce mandatory configuration review prerequisites | G7 | T7.14, T7.5 | UC-32, UC-47 | S05-C02, S06-C02 | — |
| FR-064 | Control operational use of established rule versions | G7 | T7.13, T7.14, T7.4 | UC-31, UC-32, UC-36, UC-46, UC-47 | S05-C02, S06-C02 | — |
| FR-065 | Validate publication prerequisites | G7 | T7.5 | UC-32 | S05-C02, S06-C01, S06-C02 | — |
| FR-066 | Preview and confirm publication package | G7 | T7.5 | UC-32 | S04-C02, S05-C02 | — |
| FR-067 | Publish complete authorized voting materials | G7 | T7.5 | UC-32 | S05-C02 | — |
| FR-068 | Preserve immutable publication evidence | G7 | T7.5 | UC-32 | S04-C02, S05-C02 | — |
| FR-069 | Restrict voting material availability to authorized audience | G7 | T7.5 | UC-32 | S01-C06, S05-C02 | — |
| FR-070 | Receive authorized shareholder information | G3 | T3.5 | UC-52 | S08-C01 | — |
| FR-071 | Validate received shareholder information | G3 | T3.5 | UC-52 | S08-C01 | — |
| FR-072 | Detect duplicate and conflicting exchanges | G3 | T3.5 | UC-52 | S08-C01 | — |
| FR-073 | Accept and preserve validated exchange evidence | G3 | T3.5 | UC-52 | S08-C01 | — |
| FR-074 | Investigate shareholder information discrepancies | G3 | T3.6 | UC-53 | S08-C01 | — |
| FR-075 | Record authorized reconciliation dispositions | G3 | T3.6 | UC-53 | S08-C01 | — |
| FR-076 | Control downstream use of shareholder information | G3 | T3.5, T3.6 | UC-33, UC-34, UC-35, UC-52, UC-53 | S08-C01 | — |
| FR-077 | Establish authoritative record-date snapshot | G3, G7 | T3.1, T7.6 | UC-33 | S05-C03, S08-C01 | — |
| FR-078 | Preserve immutable snapshot evidence | G3 | T3.1 | UC-33 | S05-C03, S08-C01 | — |
| FR-079 | Determine shareholder eligibility | G3, G7 | T3.2, T7.6 | UC-14, UC-34 | S01-C02, S05-C03 | — |
| FR-080 | Calculate share-class weighted voting power | G3, G7 | T3.3, T7.6 | UC-05, UC-14, UC-34 | S01-C02, S05-C03 | — |
| FR-081 | Establish effective voting entitlement | G3, G7 | T3.2, T3.3, T7.6 | UC-34 | S05-C03 | — |
| FR-082 | Preserve historical entitlement evidence | G3, G7 | T3.2, T3.3, T7.6 | UC-34 | S05-C03, S08-C01 | — |
| FR-083 | Review representative authorizations and conflicts | G2, G7 | T2.2, T7.7 | UC-35 | S05-C03 | — |
| FR-084 | Inspect existing outgoing delegations | G2 | T2.1, T2.4 | UC-02, UC-16 | S01-C04, S02-C01 | — |
| FR-085 | Validate proposed delegation eligibility | G2 | T2.2 | UC-02, UC-06, UC-16 | S02-C01, S03-C02 | — |
| FR-086 | Handle declined and expired delegations | G2 | T2.1, T2.4 | UC-02, UC-07, UC-16 | S02-C01, S03-C01 | — |
| FR-087 | Atomically replace conflicting delegation | G2 | T2.1, T2.2, T2.3 | UC-02, UC-09 | S01-C04, S02-C01 | — |
| FR-088 | Preserve immutable delegation versions | G2 | T2.1, T2.3, T2.4 | UC-02, UC-16 | S02-C01, S02-C03 | — |
| FR-089 | Resolve concurrent authority changes and voting | G2 | T2.2, T2.3, T2.4 | UC-01, UC-02, UC-16, UC-18 | S01-C04, S02-C01 | — |
| FR-090 | Validate proposed instruction assignments | G1.2 | T1.3 | UC-17 | S02-C02, S04-C02 | — |
| FR-091 | Manage bulk instruction assignments | G1.2 | T1.3 | UC-17 | S02-C02, S02-C04 | — |
| FR-092 | Preserve immutable assigned instruction versions | G1.2 | T1.3 | UC-17 | S02-C02, S02-C03, S04-C02 | — |
| FR-093 | Automatically initiate permitted vote revisions | G1.2 | T1.3, T1.4 | UC-17, UC-19 | S02-C02 | — |
| FR-094 | Handle failed automatic revisions | G1.2 | T1.3, T1.5 | UC-17 | S02-C02 | — |
| FR-095 | Preserve automatic revision attribution | G1.2 | T1.3, T1.5 | UC-17, UC-20 | S02-C02, S02-C03 | — |
| FR-096 | Identify notifiable authority and instruction changes | G1.2, G2 | T1.3, T2.1, T2.3, T2.4, T2.6 | UC-02, UC-16, UC-17, UC-54 | S03-C03 | — |
| FR-097 | Record mandatory notification obligations | G2 | T2.6 | UC-02, UC-16, UC-17, UC-21, UC-54 | S03-C03 | — |
| FR-098 | Preserve immutable and unique notification evidence | G2 | T2.6 | UC-54 | S03-C03 | — |
| FR-099 | Make recorded notifications available | G2 | T2.6 | UC-54, UC-55 | S03-C03 | — |
| FR-100 | Handle notification failures and reconciliation | G2 | T2.6 | UC-38, UC-39, UC-40, UC-54 | S03-C03 | — |
| FR-101 | View authorization and instruction notifications | G2 | T2.6 | UC-55 | S03-C03 | — |
| FR-102 | Distinguish historical notices from current authority | G2 | T2.5, T2.6 | UC-24, UC-55 | S03-C03 | — |
| FR-103 | Validate voting session opening readiness | G7 | T7.8 | UC-36 | S05-C04, S06-C02 | — |
| FR-104 | Open authorized voting session | G7 | T7.8 | UC-36 | S05-C04 | — |
| FR-105 | Close authorized voting session | G7 | T7.9 | UC-37 | S05-C04 | — |
| FR-106 | Establish effective session and vote ordering | G7 | T7.8, T7.9 | UC-01, UC-17, UC-18, UC-36, UC-37 | S05-C04 | — |
| FR-107 | Preserve session basis of accepted votes | G7 | T7.8, T7.9 | UC-01, UC-17, UC-18, UC-36, UC-37 | S05-C04 | — |
| FR-108 | Expose session closure discrepancies for reconciliation | G7 | T7.9 | UC-30, UC-37, UC-38, UC-39, UC-40 | S05-C04, S05-C05 | — |
| FR-109 | Present voting session monitoring information | G7 | T7.3, T7.8, T7.9 | UC-30 | S05-C04 | — |
| FR-110 | Present current ballot and permitted choices | G1.1 | T1.1a | UC-01 | S01-C01, S01-C02, S01-C04 | — |
| FR-111 | Confirm or cancel prepared voting submission | G1.1 | T1.1a | UC-01 | S01-C04, S03-C02 | — |
| FR-112 | Prevent conflicting direct and delegated voting | G1.1 | T1.1a | UC-01 | S01-C04, S03-C02 | — |
| FR-113 | Preserve unsaved voting choices during reauthentication | G1.1 | T1.1a | UC-01 | S01-C04, S01-C06 | — |
| FR-114 | Resolve uncertain voting submission outcomes | G1.1 | T1.1a | UC-01 | S01-C05, S02-C03 | — |
| FR-115 | Preview bulk voting dependency groups | G1.1 | T1.1b | UC-18 | S02-C04, S03-C02 | — |
| FR-116 | Prevent duplicate or excessive allocation exercise | G1.1 | T1.1b | UC-18 | S02-C02, S02-C04, S03-C02 | — |
| FR-117 | Report item and group voting outcomes | G1, G1.1 | T1.1b, T1.2 | UC-18 | S02-C03, S02-C04 | — |
| FR-118 | Retry intended failed voting groups | G1.1 | T1.1b | UC-18 | S02-C03, S02-C04 | — |
| FR-119 | Present applicable veto availability | G4 | T4.1 | UC-01, UC-08 | S05-C02, S06-C02 | — |
| FR-120 | Validate veto exercise conditions | G4 | T4.1 | UC-01, UC-08 | S05-C04, S06-C02 | — |
| FR-121 | Accept authorized veto exercise | G4 | T4.1 | UC-08 | S02-C03, S06-C02 | — |
| FR-122 | Preserve historical veto evidence | G4 | T4.1, T4.3 | UC-08, UC-41 | S02-C03, S07-C01 | — |
| FR-123 | Establish applicable veto input for tallying | G4 | T4.2 | UC-41 | S05-C06, S06-C02, S07-C01 | — |
| FR-124 | Establish exact tally input basis | G4 | T4.2 | UC-41 | S05-C06, S06-C02, S08-C01 | — |
| FR-125 | Select effective voting instructions and allocations | G4 | T4.2 | UC-41 | S05-C06, S07-C01 | — |
| FR-126 | Calculate weighted voting results | G4 | T4.2 | UC-41 | S05-C06, S06-C02, S07-C01 | — |
| FR-127 | Apply established majority and veto rules | G4 | T4.2 | UC-41 | S05-C06, S06-C02 | — |
| FR-128 | Generate actual vote counting records | G4 | T4.2, T4.4 | UC-41 | S01-C05, S05-C06, S07-C01 | — |
| FR-129 | Reconcile and accept complete preliminary tally | G4 | T4.2 | UC-41 | S02-C03, S05-C06, S07-C01 | — |
| FR-130 | Perform authorized recount | G4 | T4.2 | UC-41 | S05-C06, S07-C01 | — |
| FR-131 | Assemble version-specific verification evidence | G4 | T4.4, T4.8 | UC-42 | S05-C06, S07-C01 | — |
| FR-132 | Coordinate verification requests and findings | G4 | T4.8 | UC-42 | S02-C03, S05-C06, S07-C01 | — |
| FR-133 | Record formal result establishment | G4 | T4.8 | UC-42 | S05-C06, S06-C02, S07-C01 | — |
| FR-134 | Authorize mandate-scoped verification | G4 | T4.10, T4.11 | UC-11, UC-12, UC-51 | S01-C06, S07-C01 | — |
| FR-135 | Retrieve exact verification evidence | G4 | T4.10, T4.4 | UC-11, UC-12 | S07-C01, S08-C01 | — |
| FR-136 | Reconcile voting records and audit evidence | G4 | T4.10, T4.4 | UC-11, UC-12 | S02-C03, S07-C01 | — |
| FR-137 | Support independent tally examination | G4 | T4.10 | UC-11 | S06-C02, S07-C01 | — |
| FR-138 | Export authorized verification evidence | G4 | T4.10, T4.4 | UC-11, UC-12 | S01-C06, S07-C01 | — |
| FR-139 | Record independent verification assessment | G4 | T4.10 | UC-11 | S02-C03, S07-C01 | — |
| FR-140 | View authorized outcome and evidence status | G4 | T4.4 | UC-13 | S01-C06, S05-C06, S07-C01 | — |
| FR-141 | Register verification findings | G4 | T4.11 | UC-51 | S02-C03, S07-C01 | — |
| FR-142 | Verify finding responses and disposition | G4 | T4.11 | UC-51 | S05-C06, S07-C01 | — |
| FR-143 | Preserve version-specific verification applicability | G4 | T4.10, T4.11, T4.8 | UC-11, UC-42, UC-51 | S05-C06, S07-C01 | — |
| FR-144 | Validate outcome release prerequisites | G4 | T4.9 | UC-43 | S05-C06, S06-C03, S07-C01 | — |
| FR-145 | Preview and confirm outcome release | G4 | T4.9 | UC-43 | S05-C06 | — |
| FR-146 | Publish authorized voting outcomes | G4 | T4.9 | UC-43 | S02-C03, S05-C06 | — |
| FR-147 | Preserve version-specific result publication evidence | G4 | T4.9 | UC-43 | S02-C03, S05-C06 | — |
| FR-148 | Enforce result and counting evidence disclosure scope | G4 | T4.5, T4.6, T4.9 | UC-03, UC-43 | S01-C05, S01-C06, S02-C03, S05-C06 | — |
| FR-149 | Present confidential veto summary | G4 | T4.6 | UC-03 | S01-C05, S01-C06 | — |
| FR-150 | Surface material operational findings | G7 | T7.10 | UC-38 | S05-C05 | — |
| FR-151 | Prepare and validate scoped exception registration | G7 | T7.10 | UC-38 | S01-C06, S05-C05 | — |
| FR-152 | Accept audited operational exception registration | G7 | T7.10 | UC-38 | S02-C03, S05-C05 | — |
| FR-153 | Retrieve scoped case and historical evidence | G7 | T7.11, T7.12 | UC-39, UC-40 | S01-C06, S05-C05 | — |
| FR-154 | Record operational investigation findings | G7 | T7.11 | UC-39 | S02-C03, S05-C05 | — |
| FR-155 | Coordinate authorized exception escalation | G7 | T7.11 | UC-39 | S01-C06, S05-C05 | — |
| FR-156 | Coordinate separately authorized corrective operations | G7 | T7.12 | UC-40 | S05-C05, S05-C06, S08-C01 | — |
| FR-157 | Verify operational exception disposition | G7 | T7.12 | UC-40 | S05-C05, S06-C03, S07-C01 | — |
| FR-158 | Record audited exception lifecycle transitions | G7 | T7.10, T7.11, T7.12 | UC-38, UC-39, UC-40 | S02-C03, S05-C05 | — |
| FR-159 | Preserve independent issue and governance dispositions | G7 | T7.10, T7.11, T7.12 | UC-38, UC-39, UC-40 | S05-C05, S05-C06, S06-C03, S07-C01, S08-C01 | — |
| FR-160 | Present authorized operational exception overview | G7 | T7.3 | UC-30 | S01-C06, S05-C05 | — |
| FR-161 | Retrieve scoped procedural evidence | G4, G7 | T4.4, T7.15, T7.16 | UC-48, UC-49 | S06-C03 | — |
| FR-162 | Present procedural compliance overview | G7 | T7.15, T7.16 | UC-48 | S06-C03 | — |
| FR-163 | Export authorized procedural evidence | G4, G7 | T4.4, T7.15 | UC-48 | S06-C03 | — |
| FR-164 | Prepare scoped human procedural assessment | G7 | T7.15 | UC-49 | S06-C03 | — |
| FR-165 | Accept audited procedural assessment | G7 | T7.15 | UC-49 | S06-C03 | — |
| FR-166 | Preserve historical procedural assessments | G7 | T7.15 | UC-49 | S06-C03 | — |
| FR-167 | Register scoped compliance issues | G7 | T7.16 | UC-50 | S06-C03 | — |
| FR-168 | Coordinate compliance issue actions and escalation | G7 | T7.16 | UC-50 | S06-C03 | — |
| FR-169 | Track independently authorized compliance corrections | G7 | T7.16 | UC-50 | S06-C03 | — |
| FR-170 | Verify compliance issue disposition | G7 | T7.16 | UC-50 | S06-C03 | — |
| FR-171 | Accept audited compliance issue transitions | G7 | T7.16 | UC-50 | S06-C03 | — |
| FR-172 | Enforce applicable procedural prerequisites | G4, G7 | T4.8, T4.9, T7.16 | UC-42, UC-43, UC-50 | S06-C03 | — |
| FR-173 | Communicate registered verification findings | G4 | T4.11 | UC-51 | S02-C03, S07-C01 | — |
| FR-174 | Enforce established personal data retention rules | G5 | T5.3 | UC-56 | — | RS-04.3 |
| FR-175 | Execute authorized personal data disposal | G5 | T5.3 | UC-57 | — | RS-04.3 |
| FR-176 | Provide personal data processing information | G5 | T5.3 | UC-58 | — | RS-04.3 |
| FR-177 | Support authorized personal data access requests | G5 | T5.3 | UC-59 | — | RS-04.3 |
| FR-178 | Support authorized personal data correction requests | G5 | T5.3 | UC-59 | — | RS-04.3 |
| FR-179 | Enforce authorized processing restrictions | G5 | T5.3 | UC-59 | — | RS-04.3 |
| FR-180 | Support authorized personal data erasure requests | G5 | T5.3 | UC-59 | — | RS-04.3 |
| FR-181 | Notify the company of proxy appointments and revocations | G2 | T2.7 | UC-60 | — | RS-02.3 |
| FR-182 | Request shareholder identification and holding confirmation | G3 | T3.5 | UC-52 | — | RS-03.1 |
| FR-183 | Validate participation notices against confirmed holdings | G3 | T3.5, T3.6 | UC-52, UC-53 | — | RS-03.1 |
| FR-184 | Manage counting confirmation requests | G4 | T4.5 | UC-61 | — | RS-02.2, RS-03.3 |

## 3. Reverse traceability

Each row lists direct FR targets; indirect and supporting-only mappings are not counted.

### Goal

| ID | Name | Direct FR targets |
|---|---|---|
| G0 | Enable Flexible, Accurate & Compliant AGM Voting | — |
| G1 | Support Flexible Shareholder Voting | FR-009, FR-027, FR-117 |
| G1.1 | Cast & Revise Votes Within Permitted Voting Periods | FR-005, FR-006, FR-007, FR-008, FR-019, FR-020, FR-021, FR-030, FR-110, FR-111, FR-112, FR-113, FR-114, FR-115, FR-116, FR-117, FR-118 |
| G1.2 | Ensure Faithful Execution of Institutional Voting Instructions | FR-016, FR-017, FR-018, FR-029, FR-090, FR-091, FR-092, FR-093, FR-094, FR-095, FR-096 |
| G2 | Enable Real-Time Proxy Delegation | FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, FR-028, FR-029, FR-083, FR-084, FR-085, FR-086, FR-087, FR-088, FR-089, FR-096, FR-097, FR-098, FR-099, FR-100, FR-101, FR-102, FR-181 |
| G3 | Ensure Accurate and Understandable Voting Entitlement | FR-003, FR-004, FR-070, FR-071, FR-072, FR-073, FR-074, FR-075, FR-076, FR-077, FR-078, FR-079, FR-080, FR-081, FR-082, FR-182, FR-183 |
| G4 | Ensure Compliant Tallying & Transparent Voting Results | FR-022, FR-023, FR-024, FR-025, FR-026, FR-036, FR-037, FR-119, FR-120, FR-121, FR-122, FR-123, FR-124, FR-125, FR-126, FR-127, FR-128, FR-129, FR-130, FR-131, FR-132, FR-133, FR-134, FR-135, FR-136, FR-137, FR-138, FR-139, FR-140, FR-141, FR-142, FR-143, FR-144, FR-145, FR-146, FR-147, FR-148, FR-149, FR-161, FR-163, FR-172, FR-173, FR-184 |
| G5 | Ensure Secure Access & Personal Data Protection | FR-001, FR-002, FR-031, FR-032, FR-033, FR-034, FR-035, FR-036, FR-174, FR-175, FR-176, FR-177, FR-178, FR-179, FR-180 |
| G6 | Manage Submitted Proposals for Shareholder Consideration | FR-043, FR-044, FR-045, FR-046, FR-047, FR-048, FR-049, FR-050, FR-051, FR-052, FR-053, FR-054, FR-055 |
| G7 | Enable Controlled and Efficient AGM Administration | FR-006, FR-038, FR-039, FR-040, FR-041, FR-042, FR-056, FR-057, FR-058, FR-059, FR-060, FR-061, FR-062, FR-063, FR-064, FR-065, FR-066, FR-067, FR-068, FR-069, FR-077, FR-079, FR-080, FR-081, FR-082, FR-083, FR-103, FR-104, FR-105, FR-106, FR-107, FR-108, FR-109, FR-150, FR-151, FR-152, FR-153, FR-154, FR-155, FR-156, FR-157, FR-158, FR-159, FR-160, FR-161, FR-162, FR-163, FR-164, FR-165, FR-166, FR-167, FR-168, FR-169, FR-170, FR-171, FR-172 |

### Task

| ID | Name | Direct FR targets |
|---|---|---|
| T1.1a | Submit / Revise Single Ballot | FR-005, FR-006, FR-007, FR-008, FR-030, FR-110, FR-111, FR-112, FR-113, FR-114 |
| T1.1b | Execute Bulk & Split Voting | FR-006, FR-019, FR-020, FR-021, FR-030, FR-115, FR-116, FR-117, FR-118 |
| T1.2 | Confirm Recorded Votes | FR-009, FR-117 |
| T1.3 | Record & Assign Voting Instructions | FR-016, FR-090, FR-091, FR-092, FR-093, FR-094, FR-095, FR-096 |
| T1.4 | Validate Instruction Compliance | FR-017, FR-029, FR-093 |
| T1.5 | Verify Voting Instruction Execution | FR-018, FR-094, FR-095 |
| T1.6 | Provide Institutional Voting Activity Overview | FR-027 |
| T2.1 | Assign Scoped Power of Attorney | FR-010, FR-011, FR-084, FR-086, FR-087, FR-088, FR-096 |
| T2.2 | Validate Delegation Authority | FR-011, FR-013, FR-083, FR-085, FR-087, FR-089 |
| T2.3 | Revoke Delegation & Notify Proxy | FR-012, FR-087, FR-088, FR-089, FR-096 |
| T2.4 | Manage Delegation Scope & Validity | FR-014, FR-015, FR-084, FR-086, FR-088, FR-089, FR-096 |
| T2.5 | Present Received Voting Authorizations | FR-028, FR-029, FR-102 |
| T2.6 | Communicate Authorization and Voting Instruction Changes | FR-096, FR-097, FR-098, FR-099, FR-100, FR-101, FR-102 |
| T2.7 | Notify Company of Proxy Appointments and Revocations | FR-181 |
| T3.1 | Load Shareholding & Ownership Data | FR-077, FR-078 |
| T3.2 | Verify Shareholder Eligibility | FR-004, FR-079, FR-081, FR-082 |
| T3.3 | Compute Share-Class Weighted Votes | FR-003, FR-080, FR-081, FR-082 |
| T3.4 | Present Voting Entitlement & Eligible Resolutions | FR-003, FR-004 |
| T3.5 | Receive and Validate Shareholder Information | FR-070, FR-071, FR-072, FR-073, FR-076, FR-182, FR-183 |
| T3.6 | Reconcile Shareholder Information Discrepancies and Updates | FR-074, FR-075, FR-076, FR-183 |
| T4.1 | Validate Veto Eligibility & Window | FR-119, FR-120, FR-121, FR-122 |
| T4.10 | Independently Verify Voting Records and Calculated Results | FR-134, FR-135, FR-136, FR-137, FR-138, FR-139, FR-143 |
| T4.11 | Manage Verification Findings and Discrepancies | FR-134, FR-141, FR-142, FR-143, FR-173 |
| T4.2 | Apply Veto & Rules in Tally | FR-123, FR-124, FR-125, FR-126, FR-127, FR-128, FR-129, FR-130 |
| T4.3 | Log Immutable Audit Trail | FR-022, FR-023, FR-036, FR-122 |
| T4.4 | Provide Evidence for Verification | FR-128, FR-131, FR-135, FR-136, FR-138, FR-140, FR-161, FR-163 |
| T4.5 | Confirm Counted Votes | FR-026, FR-148, FR-184 |
| T4.6 | Provide Certified Voting Outcomes | FR-025, FR-148, FR-149 |
| T4.7 | Provide Authorized Voting Activity History | FR-024, FR-037 |
| T4.8 | Coordinate Result Verification and Formal Establishment | FR-131, FR-132, FR-133, FR-143, FR-172 |
| T4.9 | Publish Authorized Voting Outcomes | FR-144, FR-145, FR-146, FR-147, FR-148, FR-172 |
| T5.1 | Authenticate Actors | FR-001, FR-031, FR-032 |
| T5.2 | Enforce Access Permissions | FR-002, FR-033, FR-036 |
| T5.3 | Enforce Personal Data Protection Rules | FR-034, FR-035, FR-174, FR-175, FR-176, FR-177, FR-178, FR-179, FR-180 |
| T6.1 | Submit Prepared Proposals and Supporting Documentation | FR-043, FR-046 |
| T6.2 | Present Proposal Submission Status | FR-044, FR-047 |
| T6.3 | Manage Authorized Proposal Versions | FR-045, FR-046, FR-047 |
| T6.4 | Preserve Published Proposal Content Throughout Voting | FR-048 |
| T6.5 | Assess Proposal Compliance and Record Findings | FR-049, FR-050, FR-051, FR-055 |
| T6.6 | Coordinate Proposal Review Feedback and Amendments | FR-052, FR-053, FR-054, FR-055 |
| T7.1 | Establish and Maintain AGM Records and Schedules | FR-038, FR-039 |
| T7.10 | Identify and Record Operational Exceptions | FR-150, FR-151, FR-152, FR-158, FR-159 |
| T7.11 | Investigate and Escalate Operational Exceptions | FR-153, FR-154, FR-155, FR-158, FR-159 |
| T7.12 | Coordinate and Verify Exception Resolution | FR-153, FR-156, FR-157, FR-158, FR-159 |
| T7.13 | Record and Maintain Established Voting Conditions | FR-056, FR-057, FR-058, FR-064 |
| T7.14 | Review Operational Voting Configurations Against Established Conditions | FR-061, FR-062, FR-063, FR-064 |
| T7.15 | Assess Procedural Compliance | FR-161, FR-162, FR-163, FR-164, FR-165, FR-166 |
| T7.16 | Track Compliance Issues and Verify Disposition | FR-161, FR-162, FR-167, FR-168, FR-169, FR-170, FR-171, FR-172 |
| T7.2 | Organize AGM Preparation | FR-040, FR-041 |
| T7.3 | Present AGM Administration Overview | FR-042, FR-109, FR-160 |
| T7.4 | Configure Established Voting Conditions | FR-059, FR-060, FR-064 |
| T7.5 | Publish Authorized Voting Materials | FR-063, FR-065, FR-066, FR-067, FR-068, FR-069 |
| T7.6 | Review and Establish Shareholder Eligibility Information | FR-077, FR-079, FR-080, FR-081, FR-082 |
| T7.7 | Review Representative Authorizations and Authority Conflicts | FR-083 |
| T7.8 | Open Voting Sessions Under Established Conditions | FR-103, FR-104, FR-106, FR-107, FR-109 |
| T7.9 | Close Voting Sessions Under Established Conditions | FR-006, FR-105, FR-106, FR-107, FR-108, FR-109 |

### Use Case

| ID | Name | Direct FR targets |
|---|---|---|
| UC-01 | Cast or Revise Vote | FR-003, FR-004, FR-005, FR-006, FR-007, FR-008, FR-009, FR-013, FR-017, FR-023, FR-030, FR-048, FR-089, FR-106, FR-107, FR-110, FR-111, FR-112, FR-113, FR-114, FR-119, FR-120 |
| UC-02 | Delegate or Revoke Proxy | FR-010, FR-011, FR-012, FR-084, FR-085, FR-086, FR-087, FR-088, FR-089, FR-096, FR-097 |
| UC-03 | View and validate Voting Results | FR-025, FR-026, FR-048, FR-148, FR-149 |
| UC-04 | Authenticate | FR-001, FR-031, FR-032 |
| UC-05 | Calculate voting power | FR-003, FR-080 |
| UC-06 | Validate eligibility | FR-011, FR-013, FR-085 |
| UC-07 | Accept or decline proxy | FR-011, FR-014, FR-086 |
| UC-08 | Exercise veto | FR-119, FR-120, FR-121, FR-122 |
| UC-09 | Switch active proxy | FR-087 |
| UC-10 | Manage meetings and agenda | FR-038, FR-039, FR-041 |
| UC-11 | Independently Verify Voting Results | FR-134, FR-135, FR-136, FR-137, FR-138, FR-139, FR-143 |
| UC-12 | Reconcile Voting Records and Check Audit Evidence | FR-134, FR-135, FR-136, FR-138 |
| UC-13 | View Authorized Voting Results | FR-140 |
| UC-14 | View Voting Entitlement | FR-003, FR-004, FR-079, FR-080 |
| UC-15 | Authorize Protected Access | FR-002, FR-033, FR-036 |
| UC-16 | Modify Proxy Scope & Validity | FR-014, FR-015, FR-084, FR-085, FR-086, FR-088, FR-089, FR-096, FR-097 |
| UC-17 | Manage Institutional Voting Instructions | FR-006, FR-016, FR-017, FR-048, FR-090, FR-091, FR-092, FR-093, FR-094, FR-095, FR-096, FR-097, FR-106, FR-107 |
| UC-18 | Execute Bulk & Split Voting | FR-006, FR-013, FR-017, FR-019, FR-020, FR-021, FR-030, FR-048, FR-089, FR-106, FR-107, FR-115, FR-116, FR-117, FR-118 |
| UC-19 | Validate Voting Instruction Compliance | FR-017, FR-048, FR-093 |
| UC-20 | View Voting Instruction Execution Status | FR-018, FR-095 |
| UC-21 | Record Governance Audit Evidence | FR-022, FR-023, FR-036, FR-097 |
| UC-22 | View & Export Voting Activity History | FR-024, FR-037 |
| UC-23 | View Institutional Voting Activity Overview | FR-027 |
| UC-24 | View Received Voting Authorizations | FR-028, FR-029, FR-102 |
| UC-25 | Submit Prepared Proposal | FR-043, FR-046, FR-048 |
| UC-26 | View Proposal Submission Status | FR-044, FR-047 |
| UC-27 | Amend Submitted Proposal | FR-045, FR-046, FR-048, FR-054 |
| UC-28 | Establish and Maintain AGM Record | FR-038, FR-039 |
| UC-29 | Organize AGM Preparation | FR-040, FR-041 |
| UC-30 | View AGM Administration Overview | FR-042, FR-108, FR-109, FR-160 |
| UC-31 | Configure Voting Conditions | FR-059, FR-060, FR-064 |
| UC-32 | Publish Authorized Voting Materials | FR-048, FR-055, FR-063, FR-064, FR-065, FR-066, FR-067, FR-068, FR-069 |
| UC-33 | Establish Record-Date Snapshot | FR-076, FR-077, FR-078 |
| UC-34 | Establish Shareholder Voting Entitlements | FR-076, FR-079, FR-080, FR-081, FR-082 |
| UC-35 | Review Representative Authorizations | FR-076, FR-083 |
| UC-36 | Open Voting Session | FR-064, FR-103, FR-104, FR-106, FR-107 |
| UC-37 | Close Voting Session | FR-006, FR-105, FR-106, FR-107, FR-108 |
| UC-38 | Register Operational Exception | FR-100, FR-108, FR-150, FR-151, FR-152, FR-158, FR-159 |
| UC-39 | Investigate and Escalate Exception | FR-100, FR-108, FR-153, FR-154, FR-155, FR-158, FR-159 |
| UC-40 | Coordinate and Close Exception | FR-100, FR-108, FR-153, FR-156, FR-157, FR-158, FR-159 |
| UC-41 | Calculate Preliminary Voting Results | FR-122, FR-123, FR-124, FR-125, FR-126, FR-127, FR-128, FR-129, FR-130 |
| UC-42 | Coordinate Result Verification | FR-131, FR-132, FR-133, FR-143, FR-172 |
| UC-43 | Publish Authorized Voting Outcomes | FR-144, FR-145, FR-146, FR-147, FR-148, FR-172 |
| UC-44 | Assess Proposal Compliance | FR-049, FR-050, FR-051, FR-054 |
| UC-45 | Coordinate Proposal Review Feedback and Amendments | FR-052, FR-053, FR-054 |
| UC-46 | Record Established Voting Conditions | FR-056, FR-057, FR-058, FR-064 |
| UC-47 | Review Operational Voting Configuration | FR-061, FR-062, FR-063, FR-064 |
| UC-48 | View Procedural Compliance Overview and Evidence | FR-161, FR-162, FR-163 |
| UC-49 | Assess Procedural Compliance | FR-161, FR-164, FR-165, FR-166 |
| UC-50 | Track Compliance Issue and Verify Disposition | FR-167, FR-168, FR-169, FR-170, FR-171, FR-172 |
| UC-51 | Manage Voting Verification Findings | FR-134, FR-141, FR-142, FR-143, FR-173 |
| UC-52 | Receive and Validate Shareholder Information | FR-070, FR-071, FR-072, FR-073, FR-076, FR-182, FR-183 |
| UC-53 | Reconcile Shareholder Information Discrepancies and Updates | FR-074, FR-075, FR-076, FR-183 |
| UC-54 | Record and Make Authorization Updates Available | FR-096, FR-097, FR-098, FR-099, FR-100 |
| UC-55 | View Authorization and Instruction Notifications | FR-099, FR-101, FR-102 |
| UC-56 | Evaluate Personal Data Retention | FR-174 |
| UC-57 | Execute Authorized Personal Data Disposal | FR-175 |
| UC-58 | View Personal Data Processing Information | FR-176 |
| UC-59 | Handle Authorized Data Subject Requests | FR-177, FR-178, FR-179, FR-180 |
| UC-60 | Notify Company of Proxy Appointments and Revocations | FR-181 |
| UC-61 | Manage Counting Confirmation Requests | FR-184 |

### Stakeholder Concern

| ID | Name | Direct FR targets |
|---|---|---|
| S01-C01 | Accessible Participation | FR-005, FR-110 |
| S01-C02 | Voting Rights | FR-003, FR-004, FR-079, FR-080, FR-110 |
| S01-C03 | Informed Decision-Making | — |
| S01-C04 | Voting Flexibility | FR-005, FR-006, FR-007, FR-008, FR-010, FR-012, FR-084, FR-087, FR-089, FR-110, FR-111, FR-112, FR-113 |
| S01-C05 | Voting Transparency | FR-009, FR-022, FR-023, FR-025, FR-026, FR-114, FR-128, FR-148, FR-149 |
| S01-C06 | Privacy & Security | FR-001, FR-002, FR-026, FR-031, FR-032, FR-033, FR-034, FR-035, FR-036, FR-069, FR-113, FR-134, FR-138, FR-140, FR-148, FR-149, FR-151, FR-153, FR-155, FR-160 |
| S02-C01 | Representation & Delegation | FR-002, FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, FR-033, FR-084, FR-085, FR-086, FR-087, FR-088, FR-089 |
| S02-C02 | Voting Instruction Management | FR-016, FR-017, FR-018, FR-020, FR-090, FR-091, FR-092, FR-093, FR-094, FR-095, FR-116 |
| S02-C03 | Accountability & Traceability | FR-007, FR-018, FR-022, FR-023, FR-024, FR-026, FR-036, FR-037, FR-088, FR-092, FR-095, FR-114, FR-117, FR-118, FR-121, FR-122, FR-129, FR-132, FR-136, FR-139, FR-141, FR-146, FR-147, FR-148, FR-152, FR-154, FR-158, FR-173 |
| S02-C04 | Operational Efficiency | FR-018, FR-019, FR-020, FR-021, FR-027, FR-091, FR-115, FR-116, FR-117, FR-118 |
| S03-C01 | Authorization Awareness | FR-028, FR-086 |
| S03-C02 | Delegated Voting | FR-002, FR-005, FR-011, FR-013, FR-017, FR-019, FR-029, FR-030, FR-033, FR-085, FR-111, FR-112, FR-115, FR-116 |
| S03-C03 | Authorization Updates | FR-096, FR-097, FR-098, FR-099, FR-100, FR-101, FR-102 |
| S04-C01 | Proposal Management | FR-043, FR-044 |
| S04-C02 | Proposal Integrity | FR-017, FR-043, FR-045, FR-046, FR-047, FR-048, FR-066, FR-068, FR-090, FR-092 |
| S05-C01 | AGM Management | FR-038, FR-039, FR-040, FR-041, FR-042 |
| S05-C02 | Voting Preparation | FR-059, FR-060, FR-063, FR-064, FR-065, FR-066, FR-067, FR-068, FR-069, FR-119 |
| S05-C03 | Eligibility & Authorization Management | FR-077, FR-078, FR-079, FR-080, FR-081, FR-082, FR-083 |
| S05-C04 | Voting Process Control | FR-006, FR-103, FR-104, FR-105, FR-106, FR-107, FR-108, FR-109, FR-120 |
| S05-C05 | Operational Exception Management | FR-108, FR-150, FR-151, FR-152, FR-153, FR-154, FR-155, FR-156, FR-157, FR-158, FR-159, FR-160 |
| S05-C06 | Voting Result Management | FR-025, FR-123, FR-124, FR-125, FR-126, FR-127, FR-128, FR-129, FR-130, FR-131, FR-132, FR-133, FR-140, FR-142, FR-143, FR-144, FR-145, FR-146, FR-147, FR-148, FR-156, FR-159 |
| S06-C01 | Proposal Compliance | FR-049, FR-050, FR-051, FR-052, FR-053, FR-054, FR-055, FR-065 |
| S06-C02 | Voting Rule Compliance | FR-056, FR-057, FR-058, FR-059, FR-060, FR-061, FR-062, FR-063, FR-064, FR-065, FR-103, FR-119, FR-120, FR-121, FR-123, FR-124, FR-126, FR-127, FR-133, FR-137 |
| S06-C03 | Procedural Compliance Assessment | FR-144, FR-157, FR-159, FR-161, FR-162, FR-163, FR-164, FR-165, FR-166, FR-167, FR-168, FR-169, FR-170, FR-171, FR-172 |
| S07-C01 | Voting Integrity & Accuracy | FR-122, FR-123, FR-125, FR-126, FR-128, FR-129, FR-130, FR-131, FR-132, FR-133, FR-134, FR-135, FR-136, FR-137, FR-138, FR-139, FR-140, FR-141, FR-142, FR-143, FR-144, FR-157, FR-159, FR-173 |
| S08-C01 | Shareholder Information Exchange | FR-034, FR-070, FR-071, FR-072, FR-073, FR-074, FR-075, FR-076, FR-077, FR-078, FR-082, FR-124, FR-135, FR-156, FR-159 |
| S09-C01 | Product Value & Scope | — |
| S09-C02 | Product Quality & Sustainability | — |
| S10-C01 | Requirements Clarity & Feasibility | — |
| S10-C02 | Software Quality & Technical Sustainability | — |

### Regulatory Requirement

| ID | Name | Direct FR targets |
|---|---|---|
| RS-02.1 | Shareholder Participation and Voting Eligibility | — |
| RS-02.2 | Electronic Voting and Voting Confirmation | FR-184 |
| RS-02.3 | Proxy Appointment, Representation and Revocation | FR-181 |
| RS-03.1 | Shareholder Identification and Voting Entitlement | FR-182, FR-183 |
| RS-03.3 | Voting Receipt and Counting Confirmation | FR-184 |
| RS-04.1 | Lawful Processing and Data Minimization | FR-034, FR-035, FR-036 |
| RS-04.2 | Personal Data Security and Confidentiality | FR-001, FR-002, FR-031, FR-032, FR-033, FR-036 |
| RS-04.3 | Data Retention and Data Subject Rights | FR-174, FR-175, FR-176, FR-177, FR-178, FR-179, FR-180 |

## 4. Quality Goals (`QG1` – `QG15`) to Non-Functional Requirements (`NFR-01` – `NFR-46`) Traceability

The following team-provided mappings associate **15 Quality Goals** with **46 NFRs** (`NFR-01`–`NFR-46`) and identify their originating concerns and sources. These mappings are separate from the canonical FR graph and have not been independently verified against the final NFR specification.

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

## 5. Supporting evidence and coverage qualifications

| FR | Supporting regulatory IDs (not necessarily direct) | Supporting domain IDs |
|---|---|---|
| FR-001 | RS-04.2 | — |
| FR-002 | RS-04.2 | DM-OrganizationalAuthorization, DM-ProxyVersion |
| FR-003 | — | DM-RecordDateSnapshot, DM-VotingEntitlement |
| FR-004 | — | DM-ProxyVersion, DM-Resolution, DM-VotingEntitlement |
| FR-005 | — | DM-Ballot, DM-VoteInstruction |
| FR-006 | — | DM-Deadline, DM-VotingSession |
| FR-007 | — | DM-Ballot, DM-VoteInstruction |
| FR-008 | — | DM-Ballot, DM-VoteInstruction |
| FR-009 | RS-02.2, RS-03.3 | DM-Ballot, DM-VoteInstruction |
| FR-010 | — | DM-OrganizationalAuthorization, DM-Proxy, DM-VotingAllocation |
| FR-011 | — | DM-ProxyVersion |
| FR-012 | — | DM-ProxyVersion |
| FR-013 | — | DM-ProxyVersion, DM-VotingEntitlement |
| FR-014 | — | DM-ProxyVersion |
| FR-015 | — | DM-ProxyVersion |
| FR-016 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-017 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-018 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-019 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-020 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-021 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-022 | — | DM-AuditEntry, DM-AuditTrail, DM-OrganizationalAuthorization, DM-ProxyVersion |
| FR-024 | — | DM-AssignedVotingInstruction, DM-AuditEntry, DM-AuditTrail, DM-OrganizationalAuthorization, DM-ProxyVersion, DM-VoteInstruction |
| FR-025 | — | DM-ResolutionOutcome, DM-ResultPublication |
| FR-026 | RS-02.2, RS-03.3 | DM-VoteCountingRecord, DM-VoteInstruction |
| FR-027 | — | DM-AssignedVotingInstruction, DM-ProxyVersion, DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-028 | — | DM-ProxyVersion, DM-VotingAllocation |
| FR-029 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-030 | — | DM-Ballot, DM-VoteInstruction |
| FR-031 | RS-04.2 | — |
| FR-032 | RS-04.2 | — |
| FR-033 | RS-04.2 | DM-OrganizationalAuthorization, DM-ProxyVersion |
| FR-034 | RS-04.1 | — |
| FR-035 | RS-04.1 | — |
| FR-036 | RS-04.1, RS-04.2 | DM-AuditEntry |
| FR-037 | — | DM-AuditEntry, DM-OrganizationalAuthorization |
| FR-038 | — | DM-AGMAdministrators, DM-AnnualGeneralMeeting, DM-Company, DM-OrganizationalAuthorization |
| FR-039 | — | DM-AnnualGeneralMeeting, DM-Deadline, DM-OrganizationalAuthorization |
| FR-040 | — | DM-AnnualGeneralMeeting, DM-Proposal, DM-ProposalComplianceReview, DM-ProposalVersion, DM-Resolution, DM-SupportingDocument, DM-VotingConfiguration, DM-VotingSession |
| FR-041 | — | DM-AnnualGeneralMeeting, DM-Proposal, DM-ProposalVersion, DM-Resolution |
| FR-042 | — | DM-AnnualGeneralMeeting, DM-Deadline, DM-OperationalException, DM-Proposal, DM-Resolution, DM-ResolutionOutcome, DM-ResultPublication, DM-ResultVerificationRecord, DM-VotingConfiguration, DM-VotingPublication, DM-VotingSession |
| FR-043 | — | DM-AnnualGeneralMeeting, DM-OrganizationalAuthorization, DM-Proposal, DM-ProposalVersion, DM-SupportingDocument |
| FR-044 | — | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument |
| FR-045 | — | DM-OrganizationalAuthorization, DM-Proposal, DM-ProposalVersion, DM-SupportingDocument |
| FR-046 | — | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument |
| FR-047 | — | DM-Proposal, DM-ProposalVersion, DM-SupportingDocument |
| FR-048 | — | DM-AssignedVotingInstruction, DM-ProposalVersion, DM-Resolution, DM-ResolutionOutcome, DM-VoteInstruction, DM-VotingPublication |
| FR-049 | — | DM-OrganizationalAuthorization, DM-ProposalComplianceReview, DM-ProposalVersion, DM-SupportingDocument |
| FR-050 | — | DM-LegalCounsel, DM-ProposalComplianceReview, DM-ProposalVersion |
| FR-051 | — | DM-ProposalComplianceReview, DM-ProposalVersion |
| FR-052 | — | DM-ProposalComplianceReview, DM-ProposalReviewFeedback |
| FR-053 | — | DM-ProposalComplianceReview, DM-ProposalReviewFeedback |
| FR-054 | — | DM-ProposalComplianceReview, DM-ProposalReviewFeedback, DM-ProposalVersion |
| FR-055 | — | DM-ProposalComplianceReview, DM-ProposalVersion, DM-VotingPublication |
| FR-056 | — | DM-AnnualGeneralMeeting, DM-Resolution, DM-VotingConditionSet |
| FR-057 | — | DM-VotingConditionSet |
| FR-058 | — | DM-VotingConditionSet |
| FR-059 | — | DM-Deadline, DM-Resolution, DM-VotingConditionSet, DM-VotingConfiguration |
| FR-060 | — | DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingPublication |
| FR-061 | — | DM-ProxyVersion, DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingEntitlement |
| FR-062 | — | DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingConfigurationReview |
| FR-063 | — | DM-VotingConditionSet, DM-VotingConfigurationReview, DM-VotingPublication |
| FR-064 | — | DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingPublication |
| FR-065 | — | DM-ProposalVersion, DM-SupportingDocument, DM-VotingConditionSet, DM-VotingConfiguration, DM-VotingPublication |
| FR-066 | — | DM-ProposalVersion, DM-SupportingDocument, DM-VotingConfiguration, DM-VotingPublication |
| FR-067 | — | DM-AuditEntry, DM-Resolution, DM-VotingPublication |
| FR-068 | — | DM-AuditEntry, DM-ProposalVersion, DM-Resolution, DM-SupportingDocument, DM-VotingConfiguration, DM-VotingPublication |
| FR-069 | — | DM-Resolution, DM-SupportingDocument, DM-VotingPublication |
| FR-070 | — | DM-AnnualGeneralMeeting, DM-ShareRegistry, DM-ShareholderInformationExchange |
| FR-071 | — | DM-RecordDateSnapshot, DM-ShareholderInformationExchange |
| FR-072 | — | DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation |
| FR-073 | — | DM-AuditEntry, DM-ShareholderInformationExchange |
| FR-074 | — | DM-OperationalException, DM-ProxyVersion, DM-RecordDateSnapshot, DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation, DM-VotingEntitlement |
| FR-075 | — | DM-AuditEntry, DM-ShareholderInformationReconciliation |
| FR-076 | — | DM-ProxyVersion, DM-RecordDateSnapshot, DM-ShareholderInformationExchange, DM-ShareholderInformationReconciliation, DM-VotingEntitlement |
| FR-077 | RS-02.1 | DM-Holding, DM-RecordDateSnapshot, DM-ShareRegistry |
| FR-078 | — | DM-Holding, DM-RecordDateSnapshot, DM-ShareRegistry |
| FR-079 | RS-02.1 | DM-RecordDateSnapshot, DM-VotingConditionSet, DM-VotingEntitlement |
| FR-080 | — | DM-Holding, DM-ShareClass, DM-VotingEntitlement |
| FR-081 | — | DM-AuditEntry, DM-RecordDateSnapshot, DM-VotingEntitlement |
| FR-082 | — | DM-ProxyVersion, DM-RecordDateSnapshot, DM-VotingEntitlement |
| FR-083 | — | DM-ProxyVersion, DM-VotingEntitlement |
| FR-084 | — | DM-Proxy, DM-ProxyVersion |
| FR-085 | — | DM-ProxyVersion, DM-VotingAllocation |
| FR-086 | — | DM-ProxyVersion |
| FR-087 | — | DM-ProxyVersion |
| FR-088 | — | DM-OrganizationalAuthorization, DM-ProxyVersion |
| FR-089 | — | DM-ProxyVersion, DM-VoteInstruction |
| FR-090 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-091 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-092 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-093 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-094 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-095 | — | DM-AssignedVotingInstruction, DM-VoteInstruction, DM-VotingAllocation |
| FR-096 | — | DM-AuthorizationNotification |
| FR-097 | — | DM-AuthorizationNotification |
| FR-098 | — | DM-AuthorizationNotification |
| FR-099 | — | DM-AuthorizationNotification |
| FR-100 | — | DM-AuthorizationNotification |
| FR-101 | — | DM-AuthorizationNotification |
| FR-102 | — | DM-AuthorizationNotification |
| FR-103 | — | DM-VotingConfiguration, DM-VotingPublication, DM-VotingSession |
| FR-104 | — | DM-AuditEntry, DM-VotingSession |
| FR-105 | — | DM-Deadline, DM-VotingSession |
| FR-107 | — | DM-VoteInstruction, DM-VotingSession |
| FR-109 | — | DM-VotingSession |
| FR-110 | — | DM-Ballot, DM-VoteInstruction |
| FR-111 | — | DM-Ballot, DM-VoteInstruction |
| FR-112 | — | DM-Ballot, DM-VoteInstruction |
| FR-113 | — | DM-Ballot, DM-VoteInstruction |
| FR-114 | — | DM-Ballot, DM-VoteInstruction |
| FR-115 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-116 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-117 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-118 | — | DM-VoteInstruction, DM-VotingAllocation, DM-VotingEntitlement |
| FR-119 | — | DM-Resolution, DM-ShareClass, DM-VetoRight |
| FR-120 | — | DM-Deadline, DM-VetoRight, DM-VotingConfiguration |
| FR-121 | — | DM-AuditEntry, DM-Veto |
| FR-122 | — | DM-AuditEntry, DM-Veto, DM-VetoRight |
| FR-123 | — | DM-ResolutionOutcome, DM-Veto, DM-VotingConfiguration |
| FR-124 | — | DM-RecordDateSnapshot, DM-ResolutionOutcome, DM-VotingConfiguration |
| FR-125 | — | DM-VoteInstruction, DM-VotingAllocation |
| FR-126 | — | DM-ShareClass, DM-VotingConfiguration, DM-VotingEntitlement |
| FR-127 | — | DM-ResolutionOutcome, DM-Veto |
| FR-128 | — | DM-ResolutionOutcome, DM-VoteCountingRecord |
| FR-129 | — | DM-AuditEntry, DM-ResolutionOutcome |
| FR-130 | — | DM-ResolutionOutcome |
| FR-131 | — | DM-ResultVerificationRecord, DM-VoteCountingRecord |
| FR-132 | — | DM-ResultVerificationRecord |
| FR-133 | — | DM-ResolutionOutcome, DM-ResultVerificationRecord |
| FR-134 | — | DM-VoteScrutineer |
| FR-135 | — | DM-AuditEntry, DM-VoteCountingRecord |
| FR-136 | — | DM-AuditTrail, DM-VoteInstruction |
| FR-137 | — | DM-ResolutionOutcome, DM-VotingConfiguration |
| FR-138 | — | DM-AuditEntry |
| FR-139 | — | DM-ResultVerificationRecord |
| FR-140 | — | DM-ResolutionOutcome, DM-ResultPublication |
| FR-141 | — | DM-ComplianceIssue, DM-OperationalException, DM-VerificationFinding |
| FR-142 | — | DM-VerificationFinding |
| FR-143 | — | DM-ResultVerificationRecord, DM-VerificationFinding |
| FR-144 | — | DM-ResultPublication, DM-ResultVerificationRecord |
| FR-145 | — | DM-ResultPublication |
| FR-146 | — | DM-AuditEntry, DM-ResultPublication |
| FR-147 | — | DM-ResultPublication |
| FR-148 | RS-02.2, RS-03.3 | — |
| FR-149 | — | DM-ResolutionOutcome, DM-Veto |
| FR-150 | — | DM-OperationalException |
| FR-151 | — | DM-AnnualGeneralMeeting, DM-OperationalException |
| FR-152 | — | DM-AuditEntry, DM-OperationalException |
| FR-153 | — | DM-AuditEntry, DM-OperationalException |
| FR-154 | — | DM-AuditEntry, DM-OperationalException |
| FR-155 | — | DM-AuditEntry, DM-OperationalException |
| FR-156 | — | DM-OperationalException |
| FR-157 | — | DM-OperationalException |
| FR-158 | — | DM-AuditEntry, DM-OperationalException |
| FR-159 | — | DM-ComplianceIssue, DM-OperationalException, DM-VerificationFinding |
| FR-160 | — | DM-OperationalException |
| FR-161 | — | DM-AuditEntry, DM-VotingConditionSet, DM-VotingConfiguration |
| FR-162 | — | DM-ComplianceIssue, DM-ProceduralComplianceAssessment |
| FR-163 | — | DM-ProceduralComplianceAssessment |
| FR-164 | — | DM-ProceduralComplianceAssessment |
| FR-165 | — | DM-AuditEntry, DM-ProceduralComplianceAssessment |
| FR-166 | — | DM-ProceduralComplianceAssessment |
| FR-167 | — | DM-ComplianceIssue, DM-OperationalException |
| FR-168 | — | DM-AuditEntry, DM-ComplianceIssue |
| FR-169 | — | DM-ComplianceIssue |
| FR-170 | — | DM-ComplianceIssue, DM-ProceduralComplianceAssessment |
| FR-171 | — | DM-AuditEntry, DM-ComplianceIssue |
| FR-172 | — | DM-ComplianceIssue, DM-ProceduralComplianceAssessment, DM-ResolutionOutcome |
| FR-173 | — | DM-ComplianceIssue, DM-OperationalException, DM-VerificationFinding |
| FR-174 | RS-04.3 | — |
| FR-175 | RS-04.3 | — |
| FR-176 | RS-04.3 | — |
| FR-177 | RS-04.3 | — |
| FR-178 | RS-04.1, RS-04.3 | — |
| FR-179 | RS-04.3 | — |
| FR-180 | RS-04.3 | — |
| FR-181 | RS-02.3 | DM-AuthorizationNotification, DM-Company |
| FR-182 | RS-03.1 | — |
| FR-183 | RS-03.1 | — |
| FR-184 | RS-02.2, RS-03.3 | — |

G0 is covered indirectly through refinement; S01-C03 is excluded; S09-C01/C02 and S10-C01/C02 are process/quality concerns. RS-02.1 has supporting references in FR-077/079 but no direct DERIVES edge. The ten supporting-only concern references remain in the Volere Originator fields (S01-C06 → FR-174–180; S08-C01 → FR-182–183; S01-C05 → FR-184). Domain references are evidence, not FR-to-domain edges. Detailed scenario and invariant coverage remains incomplete.

## 6. Important revisions and resolved inconsistencies

| Revision | Resolution |
|---|---|
| S01-C03 | Excluded from functional scope; historical identifier retained. |
| FR-013/089 | Circular dependency removed; authority ordering distinguished from validation. |
| T2.6, UC-54/55, DM-AuthorizationNotification | Restored authorization notification architecture. |
| FR-141/173 | Registration separated from communication. |
| T5.3, UC-56–59, FR-174–180 | Privacy retention, disposal, information and data subject requests specified. |
| T2.7, UC-60, FR-181 | Company notification distinguished from representative notification. |
| RS-03.1, UC-52/53, FR-182/183 | Corrected regulatory implications; identification and participation notice behaviour clarified. |
| UC-61, FR-184 | Counting confirmation request handling specified. |