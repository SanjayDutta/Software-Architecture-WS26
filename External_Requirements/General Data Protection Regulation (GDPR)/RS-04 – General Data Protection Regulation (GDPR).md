# RS-04 – General Data Protection Regulation (GDPR)

**Source:** Regulation (EU) 2016/679 – General Data Protection Regulation

**Description:** European regulatory framework governing the processing and protection of personal data, establishing obligations for data controllers and processors and protecting the rights of individuals whose personal data is processed.

Unlike RS-02 and RS-03, which primarily concern shareholder rights and voting procedures, RS-04 introduces cross-cutting requirements affecting how GOSPL collects, processes, stores, transmits and deletes personal data.

Within GOSPL, personal data may include shareholder identities, contact information, individual shareholdings, proxy authorizations, voting instructions linked to identifiable individuals and user activity records.

## RS-04.1 – Lawful Processing and Data Minimization

| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5, 6 and 25. |
| **Regulatory requirements** | • Process personal data on a valid legal basis and for specified legitimate purposes.<br>• Limit personal data collection and processing to what is necessary for those purposes.<br>• Maintain accurate personal data.<br>• Incorporate data protection into system design and default settings |
| **Implications for GOSPL** | • Collect only the personal information necessary for shareholder identification, eligibility verification, proxy management and voting.<br>• Restrict the processing of shareholder information to authorized and legitimate purposes.<br>• Support the correction and synchronization of inaccurate shareholder information.<br>• Apply privacy-preserving default settings when collecting, processing and displaying personal data. |

## RS-04.2 – Personal Data Security and Confidentiality

| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5(1)(f), 25 and 32 |
| **Regulatory requirements** | • Protect personal data against unauthorized disclosure, modification, destruction and access.<br>• Implement technical and organizational security measures proportionate to processing risks.<br>• Maintain confidentiality, integrity, availability and resilience of data processing systems.<br>• Support timely recovery of personal data following incidents and regularly evaluate security measures. |
| **Implications for GOSPL** | • Implement authentication and role-based access control to restrict access to shareholder information, voting records and proxy authorizations.<br>• Protect personal data during storage and transmission through appropriate encryption mechanisms.<br>• Restrict access to individual voting instructions to authorized parties.<br>• Support secure backup and recovery of personal data.<br>• Support regular security testing and evaluation of implemented protection mechanisms. |

## RS-04.3 – Data Retention and Data Subject Rights

| Field | Description |
| :--- | :--- |
| **Relevant articles** | Articles 5(1)(e), 12–18. |
| **Regulatory requirements** | • Retain identifiable personal data only for as long as necessary for its lawful processing purposes.<br>• Inform individuals about the processing of their personal data.<br>• Facilitate applicable rights to access, correct, erase and restrict processing of personal data.<br>• Recognize exceptions to erasure where continued retention is legally justified. |
| **Implications for GOSPL** | • Support configurable data retention policies for shareholder information, voting records and proxy authorizations.<br>• Provide individuals with information about how their personal data is processed.<br>• Support authorized requests for access to and correction of personal data.<br>• Support secure deletion or anonymization of personal data when continued retention is no longer justified.<br>• Preserve legally required voting and audit records while restricting unnecessary access to personal information. |

## Traceability to existing project artifacts

| Requirement source ID | Stakeholders | Goals | Use cases |
| :--- | :--- | :--- | :--- |
| RS-04.1 | S01, S02, S06, S08, S10 | G3, QG4, QG7 | UC-01, UC-02, UC-03 |
| RS-04.2 | S01, S02, S03, S05, S06, S07, S08, S10 | QG5, QG7 | UC-01, UC-02, UC-03 |
| RS-04.3 | S01, S02, S05, S06, S08, S10 | QG4, QG7 | Cross-cutting; not explicitly covered |