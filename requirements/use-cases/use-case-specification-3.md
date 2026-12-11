# Use Case Specification 3 — UC-03: View and Validate Voting Results (Volere Section 8)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 6 – Detailed Textual Use Case Specification 3 (`use-cases/use-case-specification-3.md`)  
**UML Diagram:** [`../models/use-case-model/use-case-3-results.png`](../models/use-case-model/use-case-3-results.png) (Editable: [`../models/use-case-model/use-case-3-results.drawio`](../models/use-case-model/use-case-3-results.drawio))

![Use-Case-3: View the voting results](../models/use-case-model/use-case-3-results.png)

---

## 1. Use Case Overview & Traceability

| Volere Use Case Field | Specification |
|---|---|
| **Use Case ID & Name** | **UC-03: View and Validate Voting Results** |
| **Primary actor** | Shareholder |
| **Other actors** | Representative, Board of Directors, AGM Administrator |
| **Goal** | See the outcome of each resolution, including weighted totals and veto effects, and how the actor's own votes counted |
| **Trigger** | The actor opens the results of a meeting |
| **Includes** | Authenticate |
| **Linked Goals & Tasks** | `G4` (`T4.2`, `T4.4`–`T4.9`), `G5` (`T5.1`, `T5.2`) |
| **Derived Functional Reqs** | `FR-001`, `FR-002`, `FR-024`, `FR-025`, `FR-026` |
| **Governing NFRs** | `NFR-02`, `NFR-08`, `NFR-15`–`NFR-21`, `NFR-26`, `NFR-29`, `NFR-31`, `NFR-41`, `NFR-43` |

---

## 2. Preconditions
- The actor is a known `Party` who is entitled to see this meeting:
  - a shareholder with a `VotingEntitlement` for the meeting,
  - a representative with a current or past proxy for the meeting,
  - a board member, or
  - an AGM administrator.
- The meeting has results to show (see alternative flow 4a for earlier states).

---

## 3. Postconditions

### Postconditions (success)
- The actor has seen the results permitted for their role.
- No domain data is changed.

### Postconditions (failure)
- No results are shown. The actor sees the reason, such as an authorisation failure or a pending status.

---

## 4. Main Success Scenario
1. The actor opens the results area. The system runs *Authenticate* (include).
2. The system lists the meetings the actor may view.
3. The actor selects a meeting.
4. The system checks the meeting status is Results certified and that the actor's role allows viewing.
5. The system shows, per resolution:
   - the title, type and required majority,
   - the weighted votes for, against and abstaining,
   - a veto indicator,
   - the result (Passed, Rejected or Blocked by veto),
   - the certification time and the certifying scrutineers.
6. For a shareholder, the system also shows their own ballot history, their voting weight and any proxy used. For a representative, it shows the same for the shareholders they represented, within their proxy scope.
7. The actor optionally opens a resolution for detail, such as the veto summary.

---

## 5. Alternative and Exception Flows
- **1a:** Authentication fails. The system denies access.
- **2a:** The actor is entitled to no meeting. The system shows an empty list and an explanation.
- **4a (not yet certified):** The meeting is still open for voting, closed and awaiting validation, or Under review. The system shows only the status. Shareholders, representatives, board members and administrators see no provisional numbers.
- **4b:** The actor's role does not permit viewing this meeting. The system denies access and logs the attempt.
- **5a (veto):** A resolution is Blocked by veto. The system shows that a veto applied and its summary. It does not reveal the filing shareholder's identity to anyone but administrators.
- **6a:** A representative's proxy has been revoked. The representative sees only data from the period of validity.
- **7a:** Retrieval fails. The system shows an error and offers a retry.
