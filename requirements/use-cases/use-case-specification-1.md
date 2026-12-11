# Use Case Specification 1 — UC-01: Cast or Revise Vote (Volere Section 8)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 6 – Detailed Textual Use Case Specification 1 (`use-cases/use-case-specification-1.md`)  
**UML Diagram:** [`../models/use-case-model/use-case-1-voting.png`](../models/use-case-model/use-case-1-voting.png) (Editable: [`../models/use-case-model/use-case-1-voting.drawio`](../models/use-case-model/use-case-1-voting.drawio))

![Use-Case-1: Cast or revise a vote](../models/use-case-model/use-case-1-voting.png)

---

## 1. Use Case Overview & Traceability

| Volere Use Case Field | Specification |
|---|---|
| **Use Case ID & Name** | **UC-01: Cast or Revise Vote** |
| **Primary actor** | Shareholder (individual or institutional) |
| **Secondary actor** | Representative, acting under an active proxy |
| **Goal** | Record or change voting instructions on resolutions before the voting deadline |
| **Trigger** | The actor opens the ballot of an open meeting |
| **Includes** | Authenticate, Calculate voting power |
| **Extended by** | Exercise veto, at the extension point "after choices selected" |
| **Linked Goals & Tasks** | `G1`, `G1.1` (`T1.1a`, `T1.1b`), `T1.2`, `G3` (`T3.2`–`T3.4`), `G4` (`T4.1`, `T4.3`), `G5` (`T5.1`, `T5.2`) |
| **Derived Functional Reqs** | `FR-001`–`FR-009`, `FR-013`, `FR-017`, `FR-019`–`FR-023`, `FR-030` |
| **Governing NFRs** | `NFR-01`, `NFR-03`–`NFR-06`, `NFR-09`–`NFR-18`, `NFR-20`, `NFR-26`–`NFR-32`, `NFR-41`, `NFR-43`, `NFR-46` |

---

## 2. Preconditions
- The meeting is open for voting and the voting `Deadline` has not passed.
- The record-date entitlement snapshot exists.
- The resolutions to vote on are on the agenda.
- No active `Proxy` covers the resolutions the shareholder votes on directly.

---

## 3. Postconditions

### Postconditions (success)
- A new `VoteInstruction` version is stored in the `Ballot`. The earlier version is superseded but kept.
- An `AuditEntry` is appended.
- The actor sees a confirmation with a version reference.

### Postconditions (failure)
- The ballot is unchanged and the rejected attempt is logged.

---

## 4. Main Success Scenario
1. The actor opens the ballot. The system runs *Authenticate* (include).
2. The system runs *Calculate voting power* (include) and shows the agenda with the actor's `VotingEntitlement` and the current ballot status.
3. The actor chooses For, Against or Abstain on one or more resolutions.
4. The actor submits.
5. The system checks that the deadline is open, the entitlement is valid and no proxy conflict exists.
6. The system creates a new `VoteInstruction` version per changed resolution and updates the `Ballot`.
7. The system appends the `AuditEntry`.
8. The system confirms the submission.

---

## 5. Alternative and Exception Flows
- **1a:** Authentication fails or the party is not verified. The system denies access.
- **2a:** The entitlement is zero or missing. The system rejects the action, explains why and logs it.
- **2b:** The entitlement cannot be calculated. The system blocks voting and offers a retry.
- **3a (revision):** A ballot already exists. The system shows the current choices and the actor changes them. Step 6 supersedes the old version.
- **3b (veto):** The resolution is vetoable and the shareholder's share class carries a `VetoRight`. The system offers *Exercise veto* (extend). The veto is checked against its own deadline and the right scope.
- **4a:** The actor cancels. Nothing is saved.
- **5a:** The deadline has passed. The system rejects the submission, makes the ballot read-only and logs the attempt.
- **5b:** An active proxy covers the resolution. The system blocks the direct vote and points the shareholder to *Delegate or revoke proxy* (`UC-02`).
- **5c:** The session has expired. The system re-authenticates and preserves the unsaved choices.
- **7a:** The audit write fails. The system rolls back step 6, so no vote is accepted without an audit entry.
