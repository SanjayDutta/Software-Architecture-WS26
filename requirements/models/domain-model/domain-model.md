# GOSPL Conceptual Domain Model & Glossary (Volere Section 5)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 4 – Develop the Domain Model (`models/domain-model/domain-model.md`)  
**Specification Style:** Volere Requirements Specification Template (Section 5: Naming Conventions, Definitions & Conceptual Data Model)  
**Editable Source File:** [`domain-model.drawio`](./domain-model.drawio)  
**Exported Diagram Files:** [`domain-model.png`](./domain-model.png) · [`domain-model.pdf`](./domain-model.pdf)

---

## 1. Conceptual UML Class Diagram

![Conceptual UML Class Diagram of Domain Model](./domain-model.png)

---

## 2. Domain Architecture & Key Business Invariants

The conceptual domain model structures GOSPL's problem space into four cohesive clusters whose terminology is enforced uniformly across all use cases (`UC-01`–`UC-03`), functional requirements (`FR-001`–`FR-030`), and non-functional requirements (`NFR-01`–`NFR-46`):

1. **Corporate Issuance & Ownership (`Company`, `BoardOfDirectors`, `ShareClass`, `ShareRegistry`, `Holding`, `VetoRight`):**
   * *Invariant:* `ShareRegistry` is an external authoritative source of truth (`R3.1`); GOSPL imports immutable record-date `Holding` snapshots (`T3.1`, `NFR-14`, `NFR-25`) and never mutates statutory share registers.
   * *Invariant:* Each `ShareClass` carries a positive integer votes-per-share weight (`WA-03`, `NFR-01`) and optional `VetoRight` scope.
2. **Actors & Delegated Authority (`Party`, `Shareholder`, `IndividualShareholder`, `InstitutionalShareholder`, `Representative`, `Proxy`, `VotingEntitlement`):**
   * *Invariant:* `VotingEntitlement` equals $\sum(\text{Holding.shares} \times \text{ShareClass.votesPerShare})$ at the meeting's record date using exact integer arithmetic (`NFR-01`).
   * *Invariant:* At most one active `Proxy` may govern a given `(Shareholder, Resolution/Allocation)` scope at any instant; proxy switches transition atomically with zero gap or overlap (`UC-02 6b`, `NFR-07`).
3. **AGM Lifecycle, Ballots & Veto (`AnnualGeneralMeeting`, `AGMAdministrators`, `LegalCounsel`, `Resolution`, `Deadline`, `Ballot`, `VoteInstruction`, `Veto`):**
   * *Invariant:* Every `VoteInstruction` update creates a new immutable version in the shareholder's `Ballot`, superseding but preserving prior versions (`UC-01`, `FR-007`).
   * *Invariant:* No `VoteInstruction`, `Proxy` mutation, or `Veto` is accepted after its authoritative server-clock `Deadline` (`FR-006`, `NFR-03`).
4. **Scrutiny, Tally & Tamper-Evident Audit (`VoteScrutineer`, `ResolutionOutcome`, `AuditEntry`, `AuditTrail`):**
   * *Invariant:* Every state-changing governance mutation must commit atomically with its `AuditEntry` (`UC-01 7a`, `UC-02 10a`, `FR-023`, `NFR-13`).
   * *Invariant:* `AuditEntry` records form an append-only hash chain using pseudonymous `Party` references (`NFR-19`, `NFR-23`), enabling deterministic independent recounts of every `ResolutionOutcome` (`NFR-02`).

---

## 3. Domain Glossary (`25` Core Concepts)

| Concept | Definition |
|---|---|
| **Company** | The issuer that convenes shareholder meetings and issues share classes. |
| **BoardOfDirectors** | The governing body of the company. It calls the AGM and puts resolutions on the agenda. |
| **ShareClass** | A category of shares (e.g. A, B, preferred) with its own number of votes per share and associated rights. |
| **ShareRegistry** | The authoritative record of who owns how many shares of which class. It is the source of truth for the record-date snapshot. |
| **Holding** | The ownership record for a quantity of shares of one class held by a shareholder as of a given date. |
| **Party** | A verified person or legal entity that participates in the system (abstract). |
| **Shareholder** | A party that owns shares and holds voting rights (abstract). It is either individual or institutional. |
| **IndividualShareholder** | A natural person who owns shares. |
| **InstitutionalShareholder** | A legal entity (e.g. fund, bank, pension fund) that owns shares. |
| **Representative** | A party authorised to act on a shareholder's behalf through a proxy. |
| **LegalCounsel** | A lawyer, law firm or the law department of the company advising the company and checking resolutions for legal compliance. |
| **AnnualGeneralMeeting** | The AGM, with a date, a record date, a status, an agenda and deadlines. |
| **AGMAdministrators** | A company staff member or service provider who organises the meeting: setting up the agenda, deadlines and participant access. |
| **Resolution** | An agenda item put to a vote, with its type, required majority and whether it can be vetoed. |
| **Deadline** | A cut-off time for voting, proxy changes or veto filing. |
| **VotingEntitlement** | The number of votes a shareholder may cast at a meeting, derived from holdings and share-class weights at the record date. |
| **Proxy** | A revocable delegation of a shareholder's voting rights to a representative for a meeting, with a scope and validity period. |
| **Ballot** | A shareholder's collection of voting instructions for one meeting. |
| **VoteInstruction** | A versioned choice (For, Against or Abstain) on one resolution, cast by the shareholder or by a proxy holder. |
| **VoteScrutineer** | Designated individuals who verify the validity of votes and proxies, counts them and certifies the result of a resolution. |
| **VetoRight** | A right carried by a share class that allows blocking certain resolutions. |
| **Veto** | The exercise of a veto right against one resolution. |
| **ResolutionOutcome** | The weighted tally and final result of a resolution, including whether it was blocked by a veto. |
| **AuditEntry** | A single immutable, hash-chained log record of a vote, proxy or veto event. |
| **AuditTrail** | The complete, ordered and tamper-evident collection of audit entries for a meeting, used as evidence for legal compliance. |
