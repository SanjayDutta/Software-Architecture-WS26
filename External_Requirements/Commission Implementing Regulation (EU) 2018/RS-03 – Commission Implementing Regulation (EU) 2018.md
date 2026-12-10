# RS-03 – Commission Implementing Regulation (EU) 2018/1212

**Source:** Commission Implementing Regulation (EU) 2018/1212

**Description:** Establishes minimum requirements for shareholder identification, transmission of information and facilitation of shareholder rights under Directive 2007/36/EC.

Unlike RS-02, which primarily establishes shareholder rights, RS-03 focuses on the operational and technical mechanisms through which those rights are facilitated, particularly when intermediaries such as share registry and custody providers are involved.

## RS-03.1 - Shareholder Identification and Voting Entitlement

| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 3, 5 and 6 |
| **Regulatory requirements** | • Standardize shareholder identification requests and corresponding responses.<br>• Require intermediaries to confirm eligible shareholdings upon request, subject to applicable exceptions.<br>• Reconcile eligible holdings across intermediaries and ensure voting participation notices correspond to the confirmed shareholding position. |
| **Implications for GOSPL** | • Support electronic appointment and revocation of proxy representatives.<br>• Support multiple non-conflicting proxy authorizations associated with different securities accounts.<br>• Validate the identity, scope and validity of proxy authorizations.<br>• Ensure delegated votes comply with applicable shareholder voting instructions.<br>• Enable representatives to manage and exercise voting rights independently for each represented shareholder.<br>• Notify the company of proxy appointments and revocations. |

## RS-03.3 – Voting Receipt and Counting Confirmation

| Field | Description |
| :--- | :--- |
| **Relevant articles** | Article 7, Article 9(5) |
| **Regulatory requirements** | • Issue electronic voting receipts immediately after voting.<br>• Standardize the information contained in voting receipts and counting confirmations.<br>• Provide counting confirmation within 15 days of the meeting or request, using the later date, unless already available. |
| **Implications for GOSPL** | • Generate an electronic receipt immediately following the successful submission of a vote.<br>• Include the required standardized information in voting receipts, such as a unique receipt identifier, meeting identifier and voting party information.<br>• Enable shareholders or their nominated third parties to obtain confirmation that their votes were recorded and counted.<br>• Ensure that counting confirmations are made available within the prescribed regulatory deadline. |

## Traceability to existing project artifacts

| Requirement source ID | Stakeholders | Goals | Use cases |
| :--- | :--- | :--- | :--- |
| RS-03.1 | S01, S02, S05, S08 | G3, T3.1, T3.2, T3.3, QG5 | UC-01, UC-02 |
| RS-03.2 | S05, S06, S08, S10 | G3, QG3, QG4, QG7 | UC-01, UC-02 |
| RS-03.3 | S01, S02, S03, S05, S07 | G1, T1.2, QG3, QG5, QG6 | UC-01, UC-03 |