# Use Case Specification 2 — UC-02: Delegate or Revoke Proxy (Volere Section 8)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 6 – Detailed Textual Use Case Specification 2 (`use-cases/use-case-specification-2.md`)  
**UML Diagram:** [`../models/use-case-model/use-case-2-proxy.png`](../models/use-case-model/use-case-2-proxy.png) (Editable: [`../models/use-case-model/use-case-2-proxy.drawio`](../models/use-case-model/use-case-2-proxy.drawio))

![Use-Case-2: Delegate or revoke proxy](../models/use-case-model/use-case-2-proxy.png)

---

## 1. Use Case Overview & Traceability

| Volere Use Case Field | Specification |
|---|---|
| **Use Case ID & Name** | **UC-02: Delegate or Revoke Proxy** |
| **Primary actor** | Shareholder |
| **Secondary actor** | Representative |
| **Goal** | Assign or withdraw voting authority to a representative in real time |
| **Trigger** | The shareholder chooses "Delegate" or "Revoke" for a meeting |
| **Includes** | Authenticate, Validate eligibility, Accept or decline proxy |
| **Extended by** | Switch active proxy, at the extension point "after eligibility validated" |
| **Linked Goals & Tasks** | `G2` (`T2.1`–`T2.6`), `G4` (`T4.3`), `G5` (`T5.1`, `T5.2`) |
| **Derived Functional Reqs** | `FR-001`, `FR-002`, `FR-010`–`FR-015`, `FR-022`, `FR-023`, `FR-028` |
| **Governing NFRs** | `NFR-03`, `NFR-07`, `NFR-09`, `NFR-13`–`NFR-17`, `NFR-19`, `NFR-20`, `NFR-26`, `NFR-30`, `NFR-31`, `NFR-43`, `NFR-46` |

---

## 2. Preconditions
- The shareholder holds a `VotingEntitlement` for the meeting.
- Company rules permit proxies for this meeting and share class.
- The chosen representative is a `Party` known to the system.

---

## 3. Postconditions

### Postconditions (success)
- **Delegation:** a `Proxy` with scope and validity period links the shareholder, representative and meeting, and its status is Active.
- **Revocation:** the proxy status is Revoked, effective immediately, and the representative can no longer submit instructions.
- In both cases the other party is notified and an `AuditEntry` is appended.

### Postconditions (failure)
- No proxy change occurs and the shareholder keeps full voting rights.

---

## 4. Main Success Scenario (Delegate)
1. The shareholder opens proxy management. The system runs *Authenticate* (include) and lists existing proxies.
2. The shareholder selects "Delegate voting rights".
3. The system checks that proxies are permitted and the deadline is open.
4. The shareholder selects a representative.
5. The shareholder defines the scope (all resolutions, selected ones, or instruction-bound) and the validity period.
6. The system runs *Validate eligibility* (include). It checks that the representative is verified, the scope is within company rules, and no conflicting active proxy exists.
7. The shareholder confirms with step-up authentication.
8. The system creates the `Proxy` with status Pending and notifies the representative.
9. The representative authenticates and runs *Accept or decline proxy* (include). The representative accepts and the proxy becomes Active.
10. The system appends audit entries for the grant and the acceptance, then confirms to the shareholder.

---

## 5. Alternative and Exception Flows
- **1a:** Authentication fails. The system denies access.
- **3a:** The proxy-change deadline has passed. Delegation is rejected.
- **3b:** Company rules disallow proxies for this meeting or share class. The system rejects the request.
- **4a:** The representative is not found. The system rejects the selection.
- **6a:** Eligibility validation fails (representative not verified, scope outside company rules). The system rejects the request and gives the reason.
- **6b (switch):** An active proxy already exists. The system offers *Switch active proxy* (extend). The shareholder confirms the replacement. The new proxy goes through steps 7 to 10, and the old proxy is revoked at the moment the new one becomes Active, with no gap.
- **7a:** Step-up authentication fails. Nothing is created.
- **9a:** The representative declines or does not respond in time. The proxy ends as Declined or Expired, the shareholder is notified and keeps voting rights. If a switch was requested, the old proxy stays Active.
- **9b:** The representative's authentication fails. The proxy stays Pending until it expires.
- **R1 (revoke):** At step 2 the shareholder selects an Active proxy and chooses "Revoke". After confirmation, the system sets it to Revoked, notifies the representative and logs it. No acceptance step is needed.
- **R2:** The representative submits an instruction at the same moment as the revocation. The system orders the two events by timestamp and rejects any instruction after the revocation.
- **R3:** Instructions already cast under the revoked proxy stay in force until the shareholder revises them.
- **10a:** The audit write fails. The system rolls back the proxy change.
