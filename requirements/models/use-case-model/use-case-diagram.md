# GOSPL UML Use Case Diagrams & System Boundary (Volere Sections 7 & 8)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 6 – Develop the Use Case Model (`models/use-case-model/use-case-diagram.md`)  
**Specification Style:** Volere Requirements Specification Template (Sections 7 & 8: Scope of the Work & Product Boundary)  
**Detailed Textual Use Case Specifications:**
* [`../../use-cases/use-case-specification-1.md`](../../use-cases/use-case-specification-1.md) — `UC-01`: Cast or Revise Vote
* [`../../use-cases/use-case-specification-2.md`](../../use-cases/use-case-specification-2.md) — `UC-02`: Delegate or Revoke Proxy
* [`../../use-cases/use-case-specification-3.md`](../../use-cases/use-case-specification-3.md) — `UC-03`: View and Validate Voting Results

**Editable & Exported Diagram Files:**
* System Overview: [`use-case-overview.svg`](./use-case-overview.svg) · [`use-case-diagram.pdf`](./use-case-diagram.pdf)
* UC-01 Voting: [`use-case-1-voting.drawio`](./use-case-1-voting.drawio) · [`use-case-1-voting.png`](./use-case-1-voting.png) · [`use-case-1-voting.pdf`](./use-case-1-voting.pdf)
* UC-02 Proxy: [`use-case-2-proxy.drawio`](./use-case-2-proxy.drawio) · [`use-case-2-proxy.png`](./use-case-2-proxy.png) · [`use-case-2-proxy.pdf`](./use-case-2-proxy.pdf)
* UC-03 Results: [`use-case-3-results.drawio`](./use-case-3-results.drawio) · [`use-case-3-results.png`](./use-case-3-results.png) · [`use-case-3-results.pdf`](./use-case-3-results.pdf)

---

## 1. Agreed System Boundary & Actor Mapping

All interactive voting, proxy management, entitlement calculation, audit logging, and result viewing capabilities reside inside the **`GOSPL Shareholder Governance Platform`** boundary. Statutory share-register administration (`S08`), internal investor/Board decision-making, automated legal interpretation (`S06`), self-certification of results (`S07`), and physical AGM venue logistics remain outside the system boundary.

| UML Actor | Mapped Stakeholders | Domain Model Entity | Primary Interactions with GOSPL |
|---|---|---|---|
| **Shareholder** | `S01` Individual Shareholders, `S02` Institutional Shareholders | `Shareholder` (`IndividualShareholder`, `InstitutionalShareholder`) | Casts/revises single or bulk/split votes (`UC-01`), exercises eligible vetoes (`UC-01 3b`), grants/modifies/revokes proxies (`UC-02`), assigns institutional instructions, and inspects certified results and counting evidence (`UC-03`). |
| **Representative** | `S03` Proxy Representatives | `Representative` | Accepts/declines proxy grants (`UC-02`), inspects delegated authority and instructions, casts/revises votes within active proxy scope (`UC-01`), and inspects permitted results (`UC-03`). |
| **Board of Directors** | `S04` Board of Directors | `BoardOfDirectors` | Submits prepared proposals/supporting documents (`G6`) and views certified resolution outcomes (`UC-03`). |
| **AGM Administrator & Legal/Compliance** | `S05` AGM Administrators, `S06` Legal Counsel & Compliance Officers | `AGMAdministrators`, `LegalCounsel` | Configures schedules and human-established voting conditions, reviews compliance, coordinates snapshot loading, opens/closes sessions, handles exceptions (`G6`, `G7`), and views/publishes certified results (`UC-03`). |
| **Vote Scrutineer** | `S07` Voting Scrutineers | `VoteScrutineer` | Independently verifies voting records, recounts tallies from exported evidence packages, and records verification findings prior to result certification (`G4`, `UC-03`). |
| **Share Registry** *(External System)* | `S08` Share Registry & Custody Providers | `ShareRegistry` (`R3.1`) | Supplies external authoritative record-date shareholding and custody records for validated snapshot import (`G3`). |

---

## 2. System-Wide UML Use Case Overview Diagram

![GOSPL System-Wide UML Use Case Overview](./use-case-overview.svg)

---

## 3. Detailed UML Use Case Sub-Diagrams (`UC-01` – `UC-03`)

### 3.1 UC-01: Cast or Revise Vote
![Use-Case-1: Cast or revise a vote](./use-case-1-voting.png)

### 3.2 UC-02: Delegate or Revoke Proxy
![Use-Case-2: Delegate or revoke proxy](./use-case-2-proxy.png)

### 3.3 UC-03: View and Validate Voting Results
![Use-Case-3: View the voting results](./use-case-3-results.png)
