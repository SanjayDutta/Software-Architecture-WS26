# GOSPL Use-Case-Models (Task 6)



## UC-01: Cast or Revise Vote

![Use-Case-1: Cast or revise a vote](./use-case-1-voting.png)

| | |
|---|---|
| **Primary actor** | Shareholder (individual or institutional) |
| **Secondary actor** | Representative, acting under an active proxy |
| **Goal** | Record or change voting instructions on resolutions before the voting deadline |
| **Trigger** | The actor opens the ballot of an open meeting |
| **Includes** | Authenticate, Calculate voting power |
| **Extended by** | Exercise veto, at the extension point "after choices selected" |

### Preconditions
- The meeting is open for voting and the voting `Deadline` has not passed.
- The record-date entitlement snapshot exists.
- The resolutions to vote on are on the agenda.
- No active `Proxy` covers the resolutions the shareholder votes on directly.

### Postconditions (success)
- A new `VoteInstruction` version is stored in the `Ballot`. The earlier version is superseded but kept.
- A `AuditEntry` is appended.
- The actor sees a confirmation with a version reference.

### Postconditions (failure)
- The ballot is unchanged and the rejected attempt is logged.

### Main success scenario
1. The actor opens the ballot. The system runs *Authenticate* (include).
2. The system runs *Calculate voting power* (include) and shows the agenda with the actor's `VotingEntitlement` and the current ballot status.
3. The actor chooses For, Against or Abstain on one or more resolutions.
4. The actor submits.
5. The system checks that the deadline is open, the entitlement is valid and no proxy conflict exists.
6. The system creates a new `VoteInstruction` version per changed resolution and updates the `Ballot`.
7. The system appends the `AuditEntry`.
8. The system confirms the submission.

### Alternative and exception flows
- **1a:** Authentication fails or the party is not verified. The system denies access.
- **2a:** The entitlement is zero or missing. The system rejects the action, explains why and logs it.
- **2b:** The entitlement cannot be calculated. The system blocks voting and offers a retry.
- **3a (revision):** A ballot already exists. The system shows the current choices and the actor changes them. Step 6 supersedes the old version.
- **3b (veto):** The resolution is vetoable and the shareholder's share class carries a `VetoRight`. The system offers *Exercise veto* (extend). The veto is checked against its own deadline and the right scope.
- **4a:** The actor cancels. Nothing is saved.
- **5a:** The deadline has passed. The system rejects the submission, makes the ballot read-only and logs the attempt.
- **5b:** An active proxy covers the resolution. The system blocks the direct vote and points the shareholder to *Delegate or revoke proxy*.
- **5c:** The session has expired. The system re-authenticates and preserves the unsaved choices.
- **7a:** The audit write fails. The system rolls back step 6, so no vote is accepted without an audit entry.

---

## UC-02: Delegate or Revoke Proxy

![Use-Case-2: Delegate or revoke proxy](./use-case-2-proxy.png)

| | |
|---|---|
| **Primary actor** | Shareholder |
| **Secondary actor** | Representative |
| **Goal** | Assign or withdraw voting authority to a representative in real time |
| **Trigger** | The shareholder chooses "Delegate" or "Revoke" for a meeting |
| **Includes** | Authenticate, Validate eligibility |
| **Extended by** | Switch active proxy, at the extension point "after eligibility validated"; Accept or decline proxy, when a delegation is proposed |

### Preconditions
- The shareholder holds a `VotingEntitlement` for the meeting.
- Company rules permit proxies for this meeting and share class.
- The chosen representative is a `Party` known to the system.

### Postconditions (success)
- **Delegation:** a `Proxy` with scope and validity period links the shareholder, representative and meeting, and its status is Active.
- **Revocation:** the proxy status is Revoked, effective immediately, and the representative can no longer submit instructions.
- In both cases the other party is notified and an `AuditEntry` is appended.

### Postconditions (failure)
- No proxy change occurs and the shareholder keeps full voting rights.

### Main success scenario (delegate)
1. The shareholder opens proxy management. The system runs *Authenticate* (include) and lists existing proxies.
2. The shareholder selects "Delegate voting rights".
3. The system checks that proxies are permitted and the deadline is open.
4. The shareholder selects a representative.
5. The shareholder defines the scope (all resolutions, selected ones, or instruction-bound) and the validity period.
6. The system runs *Validate eligibility* (include). It checks that the representative is verified, the scope is within company rules, and no conflicting active proxy exists.
7. The shareholder confirms with step-up authentication.
8. The system creates the `Proxy` with status Pending and notifies the representative.
9. The representative authenticates and runs *Accept or decline proxy* (extend). The representative accepts and the proxy becomes Active.
10. The system appends audit entries for the grant and the acceptance, then confirms to the shareholder.

### Alternative and exception flows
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
- **R3:** Instructions already cast under the revoked proxy stay in force until the shareholder revises them (A4).
- **10a:** The audit write fails. The system rolls back the proxy change.

---

## UC-03: View and validate Voting Results

![Use-Case-3: View the voting results](./use-case-3-results.png)

| | |
|---|---|
| **Primary actor** | Shareholder (viewing); Voting Scrutineer (validation) |
| **Other actors** | Representative, Board of Directors, AGM Administrator |
| **Goal** | See the outcome of each resolution, including weighted totals and veto effects, and how the actor's own votes counted; validate voting results before certification |
| **Trigger** | The actor opens the results of a meeting, or the Voting Scrutineer starts result validation after voting closes |
| **Includes** | Authenticate (View results and Validate voting result); Check audit trail (Validate voting result) |

### Preconditions
- The actor is a known `Party` who is entitled to see this meeting:
  - a shareholder with a `VotingEntitlement` for the meeting,
  - a representative with a current or past proxy for the meeting,
  - a board member, or
  - an AGM administrator.
- The meeting has results to show (see alternative flow 4a for earlier states).
- For validation, the voting period has closed and the Voting Scrutineer is authorized to validate the voting result.
- The accepted voting instructions and relevant audit trail are available for validation.

### Postconditions (success)
- The actor has seen the results permitted for their role.
- The Voting Scrutineer has validated the voting result and the result is certified according to the applicable meeting rules.
- The validation and certification event is recorded in the audit trail.
- No other domain data is changed.

### Postconditions (failure)
- No results are shown. The actor sees the reason, such as an authorisation failure or a pending status.
- If validation fails, the result remains uncertified and is not presented as a final result.

### Main success scenario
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

### Validation scenario (Voting Scrutineer)
1. The Voting Scrutineer opens the result-validation function. The system runs *Authenticate* (include).
2. The system runs *Check audit trail* (include) and makes the relevant voting evidence available.
3. The Voting Scrutineer checks the accepted voting instructions and the evidence used for counting.
4. The system calculates the weighted totals using the applicable voting entitlements and required majority.
5. The Voting Scrutineer reviews and validates the voting result.
6. The system records the validation and certification event in the audit trail.
7. The system makes the certified result available to authorized actors through *View results*.

### Alternative and exception flows
- **1a:** Authentication fails. The system denies access.
- **2a:** The actor is entitled to no meeting. The system shows an empty list and an explanation.
- **4a (not yet certified):** The meeting is still open for voting, closed and awaiting validation, or Under review. The system shows only the status. Shareholders, representatives, board members and administrators see no provisional numbers.
- **4b:** The actor's role does not permit viewing this meeting. The system denies access and logs the attempt.
- **5a (veto):** A resolution is Blocked by veto. The system shows that a veto applied and its summary. It does not reveal the filing shareholder's identity to anyone but administrators.
- **6a:** A representative's proxy has been revoked. The representative sees only data from the period of validity.
- **7a:** Retrieval fails. The system shows an error and offers a retry.
- **V1:** Authentication of the Voting Scrutineer fails. The system denies access to result validation.
- **V2:** The audit trail is unavailable or inconsistent. The system does not certify the result and marks it as Under review.
- **V3:** The voting evidence or calculated totals cannot be verified. The result remains uncertified until the issue is resolved.
- **V4:** The Voting Scrutineer rejects the result. The system records the reason and does not present the result as certified.

---

