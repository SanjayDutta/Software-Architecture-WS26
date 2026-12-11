# GOSPL Non-Stakeholder Requirements Sources (Volere Sections 3, 4 & 17)

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 3 – Identify Other Requirements Sources (`sources/requirements-sources.md`)  
**Specification Style:** Volere Requirements Specification Template (External Regulations, Standards, Adjacent Systems, and Project Constraints)

---

## 1. Consolidated Non-Stakeholder Requirements Sources Table

Beyond the ten active stakeholder groups (`S01`–`S10`), GOSPL derives functional rules, data-exchange obligations, quality attributes, and project constraints from the following external regulations, standards, domain systems, and project documents:

| Source ID | Requirements Source | Category | Description | Relevance to GOSPL & Affected Artifacts |
|---|---|---|---|---|
| **RS-01** | **National Company Law & Corporate Articles of Association** *(Company-Neutral Governance Rules)* | Statutory & Corporate Governance | Applicable national corporate statutes and issuer-specific articles of association defining share-class weights, quorum/majority thresholds, advance/live voting deadlines, proxy eligibility, split-voting rules, and veto rights. | Drives configurable voting conditions (`G7`, `T7.4`, `T7.13`, `T7.14`, `NFR-33`), share-class integer weighting (`G3`, `T3.3`, `NFR-01`), and veto validation (`G4`, `T4.1`, `T4.2`). Specific issuer values are treated as configurable inputs (`OD-020`). |
| **RS-02** | **EU Shareholder Rights Directive (SRD II)** — Directive 2007/36/EC as amended by Directive (EU) 2017/828 | Regulation | EU legislative framework governing shareholder participation, record-date voting entitlement, electronic voting confirmations, post-meeting counting confirmations, and proxy representation in listed companies. | Mandates equal treatment and record-date eligibility (`RS-02.1` → `G3`, `UC-01`, `FR-003/004`), immediate electronic vote receipts and post-AGM counting verification (`RS-02.2` → `T1.2`, `T4.5`, `FR-009`, `FR-026`), and electronic proxy delegation/revocation/multi-principal voting (`RS-02.3` → `G2`, `UC-02`, `FR-010`–`017`, `FR-030`). |
| **RS-03** | **Commission Implementing Regulation (EU) 2018/1212** | Regulation | Implementing technical regulation under Directive 2007/36/EC specifying minimum operational requirements for shareholder identification, intermediary transmission, and standardized voting receipts/confirmations. | Governs standardized shareholder identification and holding reconciliation across custody intermediaries (`RS-03.1`, `RS-03.2` → `G3`, `T3.1`–`T3.6`, `NFR-25`) and standardized receipt fields plus the 15-day deadline for counting confirmations (`RS-03.3` → `FR-009`, `FR-026`, `NFR-08`). |
| **RS-04** | **General Data Protection Regulation (GDPR)** — Regulation (EU) 2016/679 | Regulation | EU regulation governing lawful processing, data minimization, privacy by design/default, technical security controls, storage limitation, and data-subject rights for personal data. | Cross-cutting driver for `G5` (`T5.1`–`T5.3`): minimizes collected shareholder/proxy PII (`RS-04.1`), mandates RBAC and TLS/at-rest encryption (`RS-04.2` → `NFR-15`–`NFR-18`), and requires configurable retention and pseudonymous `AuditEntry` erasure (`RS-04.3` → `NFR-19`, `NFR-23`). |
| **RS-05** | **Existing Central Securities Depositories (CSDs), Custody Intermediaries & AGM Platforms** | Existing Systems & Domain Docs | External share-register ledgers, custodian/nominee holding feeds (`R3.1`), and existing electronic general meeting procedures (e.g., record-date snapshot cutoff workflows and independent vote scrutineering practices). | Establishes the external system boundary (`S08` owns the statutory register; GOSPL consumes versioned record-date snapshots via `T3.1`, `T3.5`, `NFR-14`, `NFR-25`) and informs independent scrutineer recount workflows (`S07`, `T4.10`, `NFR-02`, `NFR-21`). |
| **STD-01** | **ISO/IEC 25010** (2023 & 2011 Editions) | Quality Standard | International software product quality standard defining product quality characteristics (*Security, Functional Suitability, Reliability, Interaction Capability/Usability, Performance Efficiency, Maintainability, Compatibility, Flexibility/Portability, Safety*). | Primary framework used in Task 8 (`../requirements/non-functional.md` §2) to evaluate, rank, and justify quality characteristics and derive `NFR-01`–`NFR-46`. |
| **STD-02** | **WCAG 2.2 Level AA & OWASP ASVS Level 2** | Technical Standards | W3C Web Content Accessibility Guidelines (v2.2) for inclusive web interfaces and OWASP Application Security Verification Standard (Level 2) for web application security controls. | Provides verifiable acceptance criteria for voter/representative accessibility (`NFR-29`) and security resistance, session management, and vulnerability verification (`NFR-15`–`NFR-22`). |
| **STD-03** | **Volere Requirements Specification Template & IEEE Std. 830-1998** | RE Standards | Industry requirements engineering frameworks defining atomic requirement shells ("snow cards"), fit criteria, project drivers/constraints, and quality attribute structure. | Governs the structure, unique identifiers, and verifiable fit-criteria format across `goal-model.md`, `functional.md`, `non-functional.md`, and `requirements-specification.pdf`. |
| **PRJ-01** | **GOSPL PIBA & SA Lab Course Constraints (Sheets 1 & 2, Schmid et al.)** | Project & Course Documentation | Team PIBA vision (*Problem, Idea, Benefits, Action*) and Software Architecture Lab rules on OpenRouter AI usage, privacy prohibition, USD 20 credit cap, and 3-sprint prototype scope. | Establishes root functional scope (`G0`–`G4` baseline) and mandated constraints `C-01`–`C-04` (`NFR-24` zero personal data to OpenRouter, `NFR-40` USD 20 cap, `ai-usage-statement.md`). |

---

## 2. Detailed Regulatory Source Breakdowns (`RS-02` – `RS-04`)

### 2.1 RS-02 – EU Shareholder Rights Directive
* **Source:** Directive 2007/36/EC, as amended by Directive (EU) 2017/828
* **Description:** European legislative framework governing the exercise of shareholder rights in listed companies, facilitating shareholder participation, electronic voting, proxy representation, and transparency in corporate governance.

#### RS-02.1 – Shareholder Participation and Voting Eligibility
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Article 4, Article 7, Article 8 |
| **Regulatory requirements** | • Ensure equal treatment of shareholders under equivalent circumstances.<br>• Determine shareholder voting eligibility based on share ownership at the applicable record date, subject to permitted exceptions.<br>• Ensure shareholder identification requirements are necessary and proportionate.<br>• Ensure restrictions on electronic participation are limited to what is necessary for shareholder identification and communication security. |
| **Implications for GOSPL** | • Apply participation and voting rules consistently to shareholders with equivalent rights.<br>• Determine shareholder voting entitlement using record-date shareholding information.<br>• Implement proportionate shareholder identification and eligibility verification mechanisms.<br>• Provide secure electronic participation without imposing unnecessary restrictions on shareholders. |

#### RS-02.2 – Electronic Voting and Voting Confirmation
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Article 3c(2), Article 8(1), Article 12 |
| **Regulatory requirements** | • Provide electronic confirmation of receipt when a vote is submitted electronically.<br>• Enable shareholders or their nominated third parties to obtain confirmation that their votes were validly recorded and counted after the general meeting, at least upon request.<br>• Permit companies to offer remote electronic voting before or during general meetings and advance voting by correspondence, subject to applicable rules. |
| **Implications for GOSPL** | • Provide electronic receipt confirmation upon receiving a voting instruction.<br>• Enable shareholders or their nominated third parties to verify whether their votes were validly recorded and counted in the final voting results.<br>• Support electronic and advance voting within the applicable voting periods and meeting rules. |

#### RS-02.3 – Proxy Appointment, Representation and Revocation
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Article 10, Article 11 |
| **Regulatory requirements** | • Allow shareholders to appoint natural or legal persons as proxy representatives.<br>• Allow shareholders to appoint separate representatives for shares held in different securities accounts.<br>• Require proxy representatives to vote according to the instructions provided by the respective shareholders.<br>• Allow representatives to act on behalf of multiple shareholders and cast different votes for each shareholder.<br>• Facilitate electronic proxy appointment, revocation and notification to the company, subject to proportionate authorization and verification formalities. |
| **Implications for GOSPL** | • Support electronic appointment and revocation of proxy representatives.<br>• Support multiple non-conflicting proxy authorizations associated with different securities accounts.<br>• Validate the identity, scope and validity of proxy authorizations.<br>• Ensure delegated votes comply with applicable shareholder voting instructions.<br>• Enable representatives to manage and exercise voting rights independently for each represented shareholder.<br>• Notify the company of proxy appointments and revocations. |

---

### 2.2 RS-03 – Commission Implementing Regulation (EU) 2018/1212
* **Source:** Commission Implementing Regulation (EU) 2018/1212
* **Description:** Establishes minimum requirements for shareholder identification, transmission of information, and facilitation of shareholder rights under Directive 2007/36/EC, focusing on operational and technical mechanisms across share-registry and custody intermediaries.

#### RS-03.1 – Shareholder Identification and Voting Entitlement
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 3, 5 and 6 |
| **Regulatory requirements** | • Standardize shareholder identification requests and corresponding responses.<br>• Require intermediaries to confirm eligible shareholdings upon request, subject to applicable exceptions.<br>• Reconcile eligible holdings across intermediaries and ensure voting participation notices correspond to the confirmed shareholding position. |
| **Implications for GOSPL** | • Receive and validate standardized shareholder identification and holding payloads from external registries/intermediaries (`T3.5`, `NFR-25`).<br>• Reconcile eligible record-date holdings across custody accounts (`T3.6`) and derive consistent `VotingEntitlement` positions (`T3.1`–`T3.3`).<br>• Support multi-account proxy authorizations and delegated voting validation linked to confirmed account positions (`RS-02.3`). |

#### RS-03.2 – Standardized Transmission Formats, Security and Operational Deadlines
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 2, 4, 8, 9 and 10 |
| **Regulatory requirements** | • Transmit meeting notices, shareholder identification data, and right-exercise messages in standardized, machine-readable electronic formats.<br>• Ensure security, integrity, and authentication of intermediary-to-issuer transmissions.<br>• Respect statutory and issuer operational cutoffs for transmission of participation and voting notices. |
| **Implications for GOSPL** | • Enforce versioned, machine-readable schemas and cryptographic checksum/authenticity validation on external registry imports (`T3.5`, `NFR-17`, `NFR-25`).<br>• Enforce authoritative server-clock deadlines (`NFR-03`) and auditable intake timestamps (`T4.3`). |

#### RS-03.3 – Voting Receipt and Counting Confirmation
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Article 7, Article 9(5) |
| **Regulatory requirements** | • Issue electronic voting receipts immediately after voting.<br>• Standardize the information contained in voting receipts and counting confirmations.<br>• Provide counting confirmation within 15 days of the meeting or request, using the later date, unless already available. |
| **Implications for GOSPL** | • Generate an electronic receipt immediately following the successful submission of a vote (`FR-009`, `NFR-05`).<br>• Include the required standardized information in voting receipts (unique receipt/version reference, meeting/resolution identifier, voting party, timestamp).<br>• Enable shareholders or their nominated third parties to obtain confirmation that their votes were recorded and counted (`FR-026`) well within the 15-day regulatory deadline (`NFR-08`). |

---

### 2.3 RS-04 – General Data Protection Regulation (GDPR)
* **Source:** Regulation (EU) 2016/679 – General Data Protection Regulation
* **Description:** European regulatory framework governing the processing and protection of personal data (including shareholder identities, contact details, individual shareholdings, proxy authorizations, identifiable voting instructions, and user activity records).

#### RS-04.1 – Lawful Processing and Data Minimization
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5, 6 and 25 |
| **Regulatory requirements** | • Process personal data on a valid legal basis and for specified legitimate purposes.<br>• Limit personal data collection and processing to what is necessary for those purposes.<br>• Maintain accurate personal data.<br>• Incorporate data protection into system design and default settings. |
| **Implications for GOSPL** | • Collect only the personal information necessary for shareholder identification, eligibility verification, proxy management, and voting (`T5.3`, `NFR-23`).<br>• Restrict processing of shareholder information to authorized governance purposes.<br>• Support structured reconciliation of inaccurate shareholder information (`T3.6`).<br>• Apply privacy-preserving default settings across views, logs, and overviews (`NFR-18`, `NFR-35`). |

#### RS-04.2 – Personal Data Security and Confidentiality
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5(1)(f), 25 and 32 |
| **Regulatory requirements** | • Protect personal data against unauthorized disclosure, modification, destruction, and access.<br>• Implement technical and organizational security measures proportionate to processing risks.<br>• Maintain confidentiality, integrity, availability, and resilience of data processing systems.<br>• Support timely recovery of personal data following incidents and regularly evaluate security measures. |
| **Implications for GOSPL** | • Implement authentication and least-privilege RBAC to restrict access to shareholder PII, ballots, and proxy records (`FR-001`, `FR-002`, `NFR-15`, `NFR-16`, `NFR-43`).<br>• Protect personal data in transit and at rest via TLS ≥ 1.2 and AES-256 encryption (`NFR-17`).<br>• Restrict individual voting choices from unauthorized roles (`NFR-18`) and prohibit sending personal data to external AI services (`NFR-24`).<br>• Support RPO = 0 / RTO ≤ 30 min recovery (`NFR-12`) and automated CI security testing (`NFR-22`). |

#### RS-04.3 – Data Retention and Data Subject Rights
| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5(1)(e), 12–18 |
| **Regulatory requirements** | • Retain identifiable personal data only for as long as necessary for its lawful processing purposes.<br>• Inform individuals about the processing of their personal data.<br>• Facilitate applicable rights to access, correct, erase, and restrict processing of personal data.<br>• Recognize exceptions to erasure where continued retention is legally justified. |
| **Implications for GOSPL** | • Enforce configurable retention policies per data category (`WA-09`, `NFR-23b`) and ≤ 10 min data-subject exports (`NFR-23c`).<br>• Reference actors in `AuditEntry` records via pseudonymous identifiers so erasing an expired personal identity record preserves the cryptographic validity of the legally required `AuditTrail` hash chain (`NFR-19`, `NFR-23d`). |

---

## 3. Regulatory Source Traceability Summary

| Source Sub-ID | Stakeholders | Goals & Tasks | Quality Goals | Use Cases | Functional & Non-Functional Requirements |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RS-01** | `S01`–`S07` | `G3`, `G4`, `G6`, `G7` (`T3.2/3.3`, `T4.1/4.2`, `T7.4/7.13/7.14`) | `QG4`, `QG5`, `QG12` | `UC-01`–`UC-03` | `FR-003`–`FR-006`, `NFR-01`–`NFR-03`, `NFR-33`, `NFR-41` |
| **RS-02.1** | `S01`, `S02`, `S05`, `S08` | `G1`, `G3` (`T3.1`–`T3.4`) | `QG2`, `QG4`, `QG5` | `UC-01` | `FR-003`–`FR-005`, `NFR-01`, `NFR-26`–`NFR-29` |
| **RS-02.2** | `S01`, `S02`, `S03`, `S07` | `G1` (`T1.2`), `G4` (`T4.5`, `T4.6`) | `QG5`, `QG6` | `UC-01`, `UC-03` | `FR-009`, `FR-025`, `FR-026`, `NFR-04`, `NFR-05`, `NFR-30` |
| **RS-02.3** | `S01`–`S03`, `S05`, `S06` | `G1.2` (`T1.3`–`T1.5`), `G2` (`T2.1`–`T2.6`) | `QG1`, `QG4`, `QG5`, `QG8` | `UC-02`, `UC-01` | `FR-010`–`FR-017`, `FR-028`–`FR-030`, `NFR-07`, `NFR-43` |
| **RS-03.1** | `S01`, `S02`, `S05`, `S08` | `G3` (`T3.1`–`T3.6`, `R3.1`) | `QG5`, `QG11` | `UC-01`, `UC-02` | `FR-003`, `FR-004`, `NFR-01`, `NFR-14`, `NFR-25` |
| **RS-03.2** | `S05`, `S06`, `S08`, `S10` | `G3` (`T3.5`), `G5`, `G7` (`T7.9`) | `QG3`, `QG4`, `QG7`, `QG8`, `QG11` | `UC-01`, `UC-02` | `FR-006`, `NFR-03`, `NFR-17`, `NFR-25` |
| **RS-03.3** | `S01`–`S03`, `S05`, `S07` | `G1` (`T1.2`), `G4` (`T4.5`, `T4.9`) | `QG3`, `QG5`, `QG6` | `UC-01`, `UC-03` | `FR-009`, `FR-026`, `NFR-05`, `NFR-08` |
| **RS-04.1** | `S01`, `S02`, `S06`, `S08`, `S10` | `G3` (`T3.5`, `T3.6`), `G5` (`T5.3`) | `QG4`, `QG7` | `UC-01`–`UC-03` | `NFR-18`, `NFR-23`, `NFR-24`, `NFR-35`, `NFR-45` |
| **RS-04.2** | `S01`–`S08`, `S10` | `G5` (`T5.1`–`T5.3`) | `QG5`, `QG7`, `QG8`, `QG10` | `UC-01`–`UC-03` | `FR-001`, `FR-002`, `NFR-12`, `NFR-15`–`NFR-18`, `NFR-22`, `NFR-24`, `NFR-42`, `NFR-43` |
| **RS-04.3** | `S01`, `S02`, `S05`, `S06`, `S08`, `S10` | `G4` (`T4.3`), `G5` (`T5.3`) | `QG4`, `QG6`, `QG7` | Cross-cutting | `FR-022`, `NFR-19`, `NFR-23` |
