# GOSPL – Shareholder Governance Platform: Requirements Engineering Deliverables

**Course:** Software Architecture Lab (WS 2026/27) — SA Project Sheet 2  
**Team:** Team Singapore (Sanjay Dutta, Maximilian Munz, Prateek Puranik, Naga-Bhuvana Karri, Yadnee Pawar, Atharva Vivek Dabeer)  
**Specification Standard:** [Volere Requirements Specification Template](https://www.volere.org/templates/) & ISO/IEC 25010 Product Quality Model  
**Submission Date:** 11.12.2026

**Traceability Explorer:** [Visit GOSPL-Traceability-Explorer](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/)

---

## 1. Project Overview

**GOSPL (Governance Shareholder Platform)** is a company-neutral Shareholder Governance Platform designed to overcome the rigid cutoffs, fragmented proxy procedures, multi-class voting-weight complexity, and compliance/verification bottlenecks of traditional Annual General Meetings (AGMs).

Built around four core architectural capabilities introduced in our PIBA—**Identity & Delegation Gateway**, **Dynamic Rules & Weighting Engine**, **Live Ballot Broker**, and **Security & Auditability**—GOSPL enables:
* **Flexible Advance & Live Voting (`G1`):** Single-ballot and institutional bulk/split voting with versioned vote revisions up to authoritative UTC deadlines and immediate electronic recording receipts.
* **Real-Time Scoped Proxy Delegation (`G2`):** Instant assignment, switching (zero-gap), and revocation of Power of Attorney with live representative authorization views, binding institutional instruction checks, and change notifications.
* **Accurate & Understandable Voting Entitlements (`G3`):** Schema-validated intake of external share-registry records (`R3.1`), immutable record-date snapshots, exact integer share-class vote weighting, and clear eligibility explanations.
* **Compliant Tallying, Veto Enforcement & Independent Verification (`G4`):** Deterministic rule and veto evaluation, hash-chained tamper-evident audit trails with pseudonymous GDPR-compliant identity separation, and role-scoped evidence exports for independent `VoteScrutineer` recounts.
* **End-to-End Security, Proposal Integrity & Controlled Administration (`G5`–`G7`):** Least-privilege RBAC with acceptance-time authority re-evaluation, frozen published proposal versions, and separation-of-duties AGM administration.

---

## 2. Deliverable Folder Structure & Contents

This folder follows the structure specified in **SA Project Sheet 2, Task 11**, with `models/` cleanly divided into three dedicated subfolders (`domain-model/`, `goal-model/`, and `use-case-model/`) containing both editable model sources and exported PDFs:

```text
requirements/
├── README.md                                          # Project overview, folder guide & navigation instructions
├── requirements-specification.pdf                     # Consolidated Volere Requirements Specification (PDF)
├── requirements-specification.md                      # Editable Markdown source of the consolidated specification
├── stakeholders/
│   ├── stakeholder-table.md                           # Task 2: Stakeholder register (S01–S10), 1–5 scores, 30 concerns & conflicts
│   ├── stakeholder-matrix.pdf                         # Task 2: Exported 2D Influence × Importance quadrant graph (PDF)
│   └── stakeholder-matrix.svg                         # Task 2: Editable vector source of the 2D stakeholder graph
├── sources/
│   └── requirements-sources.md                        # Task 3: Non-stakeholder sources (SRD II, EU 2018/1212, GDPR, standards)
├── models/
│   ├── domain-model/
│   │   ├── domain-model.md                            # Task 4: Conceptual UML class diagram, invariants & 50 domain classes (DM-*)
│   │   ├── domain-model.drawio                        # Task 4: Editable Draw.io source of the Domain Model
│   │   ├── domain-model.pdf                           # Task 4: Exported PDF of the Conceptual UML Class Diagram
│   │   └── domain-model.png                           # Task 4: Rendered PNG of the Conceptual UML Class Diagram
│   ├── goal-model/
│   │   ├── goal-model.md                              # Task 5: iStar 2.0 Goal Model specification (G0–G7, 55+ tasks, QG1–QG15)
│   │   ├── goal-model.txt                             # Task 5: Editable piStar v2.1.0 JSON source model
│   │   ├── goal-model.pdf                             # Task 5: Exported PDF of the Goal Model diagram
│   │   └── goal-model.png                             # Task 5: Rendered PNG of the Goal Model diagram
│   └── use-case-model/
│       ├── use-case-diagram.md                        # Task 6: System boundary, actor mapping & UML Use Case diagrams
│       ├── extended-use-case-catalog.md               # Task 6: Extended Use Case Catalog (UC-01–UC-61)
│       ├── use-case-overview.svg                      # Task 6: Editable vector source of system-wide UML Use Case diagram
│       ├── use-case-diagram.pdf                       # Task 6: Exported PDF of system-wide UML Use Case diagram
│       ├── use-case-1-voting.{drawio,png,pdf}         # Task 6: Editable source & exports for UC-01 UML diagram
│       ├── use-case-2-proxy.{drawio,png,pdf}          # Task 6: Editable source & exports for UC-02 UML diagram
│       └── use-case-3-results.{drawio,png,pdf}        # Task 6: Editable source & exports for UC-03 UML diagram
├── use-cases/
│   ├── use-case-specification-1.md                    # Task 6: Detailed textual spec for UC-01 (Cast or Revise Vote)
│   ├── use-case-specification-2.md                    # Task 6: Detailed textual spec for UC-02 (Delegate or Revoke Proxy)
│   └── use-case-specification-3.md                    # Task 6: Detailed textual spec for UC-03 (View & Validate Voting Results)
├── requirements/
│   ├── functional.md                                  # Task 7: Volere Functional Requirements catalogue & shells (FR-001–FR-184)
│   └── non-functional.md                              # Task 8: ISO/IEC 25010 justification & Volere NFR snow cards (NFR-01–NFR-46)
├── validation/
│   └── verification-validation-report.md              # Task 9: V&V checks, primary sources, findings (VV-01–VV-10) & assumptions (A1–A19)
├── traceability/
│   └── traceability-matrix.md                         # Task 10: Bidirectional traceability tables & iterative synchronization summary
└── ai-usage/
    └── ai-usage-statement.md                          # Task 1: Schmid et al. AI usage plan, models/tools, verification & privacy attestation
```

---

## 3. Uniform Identifier Conventions

All artifacts use a consistent cross-referencing scheme:

| Prefix | Artifact Scope | Defined In | Explorer Link |
|---|---|---|---|
| `S01` – `S10` / `Sxx-Cyy` | Stakeholders and distinct stakeholder concerns (`30` concerns) | [`stakeholders/stakeholder-table.md`](./stakeholders/stakeholder-table.md) | [Stakeholders](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=stakeholder) / [Stakeholder concerns](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=stakeholder_concern) |
| `SC-01` – `SC-10` | Inter-stakeholder conflicts and trade-off resolutions | [`stakeholders/stakeholder-table.md`](./stakeholders/stakeholder-table.md) | - |
| `RS-01` – `RS-05`, `STD-01` – `STD-03`, `PRJ-01` | Non-stakeholder legal, technical, domain, and project sources | [`sources/requirements-sources.md`](./sources/requirements-sources.md) | [External sources](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=external_source) — RS-02, RS-03 and RS-04 only |
| `G0` – `G7`, `G1.1` – `G1.2`, `T1.1a` – `T7.16`, `R3.1` | Functional goals, sub-goals, operationalizing tasks, and external resource | [`models/goal-model/goal-model.md`](./models/goal-model/goal-model.md) | [Goals and sub-goals](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=goal) / [Tasks](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=task) / [Resources](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=resource) |
| `QG1` – `QG15` | Quality goals (softgoals) mapped to ISO/IEC 25010 | [`models/goal-model/goal-model.md`](./models/goal-model/goal-model.md) & [`requirements/non-functional.md`](./requirements/non-functional.md) | [Quality goals](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=quality_goal) |
| `UC-01` – `UC-03` *(+ `UC-04` – `UC-55`)* | Main detailed UML use cases *(+ extended task decomposition catalog)* | [`models/use-case-model/use-case-diagram.md`](./models/use-case-model/use-case-diagram.md) & [`use-cases/`](./use-cases/) | [Use cases](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=use_case) — current catalog includes UC-01–UC-61 |
| `FR-001` – `FR-030` | Atomic Volere functional requirements | [`requirements/functional.md`](./requirements/functional.md) | [Functional requirements](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/?type=functional_requirement) — current catalog includes FR-001–FR-184 |
| `NFR-01` – `NFR-46` | Atomic Volere non-functional requirements (`26 Must`, `18 Should`, `2 Could`) | [`requirements/non-functional.md`](./requirements/non-functional.md) | - |
| `C-01` – `C-04` / `OC-A` – `OC-G` / `WA-01` – `WA-12` | Mandated constraints, operating contexts, and workload assumptions | [`requirements/non-functional.md`](./requirements/non-functional.md) | - |
| `VV-01` – `VV-10` / `A1` – `A19` / `OD-*` | V&V findings, quarantined working assumptions, and open governance decisions | [`validation/verification-validation-report.md`](./validation/verification-validation-report.md) | - |
---

## 4. Instructions for Navigating & Inspecting the Deliverables

1. **Start with the Consolidated Specification:** Open [`requirements-specification.pdf`](./requirements-specification.pdf) (or [`requirements-specification.md`](./requirements-specification.md)) for an end-to-end Volere synthesis of all tasks.
2. **Drill Down into Full Atomic Requirement Snow Cards:**
   * For complete 17-field Volere functional requirement shells, open [`requirements/functional.md`](./requirements/functional.md).
   * For complete 16-field Volere non-functional snow cards (including Customer Satisfaction/Dissatisfaction scores and full ISO/IEC 25010 / Volere §§10–17 mapping), open [`requirements/non-functional.md`](./requirements/non-functional.md).
3. **Inspect or Edit Graphical Models (`models/`):**
   * **Domain Model (`models/domain-model/`):** Open `domain-model.drawio` in [app.diagrams.net](https://app.diagrams.net/) or the IDE Draw.io extension, and view [`domain-model.png`](./models/domain-model/domain-model.png) or [`domain-model.md`](./models/domain-model/domain-model.md).
   * **Goal Model (`models/goal-model/`):** Open [piStar v2.1.0](https://www.cin.ufpe.br/~jhcp/pistar/tool/), click **File → Load Model**, and select `models/goal-model/goal-model.txt`, or view [`goal-model.pdf`](./models/goal-model/goal-model.pdf).
   * **Use Case Model (`models/use-case-model/`):** View [`use-case-diagram.pdf`](./models/use-case-model/use-case-diagram.pdf) and `use-case-{1,2,3}-*.pdf`, or edit the `.svg` / `.drawio` source files.
4. **Audit Quality, Traceability & AI Governance:**
   * Check [`validation/verification-validation-report.md`](./validation/verification-validation-report.md) for how validated statutory obligations are separated from working assumptions (`A1`–`A19`).
   * Check [`traceability/traceability-matrix.md`](./traceability/traceability-matrix.md) for bidirectional Goal ↔ Use Case ↔ FR ↔ NFR links and iterative synchronization notes.
   * Check [`ai-usage/ai-usage-statement.md`](./ai-usage/ai-usage-statement.md) for the Schmid et al. per-task AI plan, verification steps, and OpenRouter privacy compliance attestation.

## 5. GOSPL Traceability Explorer

The **[GOSPL Traceability Explorer](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/)** is a companion requirements engineering tool that makes the project’s architectural reasoning easier to navigate and review. It connects stakeholder concerns and regulatory requirements with goals, tasks, quality goals, use cases, domain concepts and functional requirements.

Use the Explorer to:

- **Understand architectural decisions:** Follow recorded relationships from a stakeholder concern to the goals, use cases and requirements that address it.
- **Investigate change impact:** Explore forward and backward traceability to identify artifacts potentially affected by a proposed change.
- **Review coverage and gaps:** Use traceability matrices and coverage analysis to identify missing links and areas requiring further investigation.
- **Inspect supporting evidence:** Examine artifact descriptions, lifecycle and review statuses, source provenance and relationship rationale.
- **Support collaborative reviews:** Share direct artifact links and export traceability information for discussion and documentation.

### Available Workspaces

| Workspace | Purpose |
|---|---|
| [Dashboard](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/) | View an overview of the canonical artifact inventory. |
| [Knowledge Graph](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/graph/) | Explore artifact relationships, traceability paths and supporting evidence. |
| [Artifact Explorer](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/artifacts/) | Search and inspect individual artifacts and their provenance. |
| [Traceability Matrix](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/matrix/) | Compare artifact groups through dynamic traceability matrices. |
| [Coverage and Gaps](https://sanjaydutta.github.io/GOSPL-Traceability-Explorer/gaps/) | Identify structural coverage gaps for further review. |

The Explorer presents the project’s current canonical architectural and requirements dataset. **Recorded traceability indicates documented relationships; it does not independently establish requirement satisfaction, implementation correctness or legal compliance.**
