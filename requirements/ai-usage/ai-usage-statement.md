# GOSPL AI Usage Plan & Verification Statement

**Project:** GOSPL – Shareholder Governance Platform  
**Deliverable:** Task 1 & Task 11 – AI Usage Statement (`ai-usage/ai-usage-statement.md`)  
**Course:** Software Architecture Lab (WS 2026/27) — Team Singapore  
**Methodological Basis:** Schmid et al. (2025), *Large Language Models for Requirements Engineering: A Systematic Literature Review* (`arXiv:2505.16697`, Sheet 1 Task 3)  
**Governing Project Constraints:** Sheet 1 Task 1 · Sheet 2 Task 1 · `C-01` (`NFR-24`: Zero Personal Data to OpenRouter) · `C-02` (`NFR-40`: USD 20 OpenRouter Budget Cap)

---

## 1. Methodological Decision Framework (Grounded in Schmid et al.)

Before beginning Requirements Engineering for GOSPL, the team reviewed **Schmid et al. (2025)** (analyzed in Sheet 1, Task 3) to decide systematically **where LLM assistance improves quality/productivity** and **where human engineering judgment and primary-source verification are mandatory**:

| RE Activity Dimension | Findings from Schmid et al. (2025) | Team Policy Applied to GOSPL |
|---|---|---|
| **Template Structuring & Requirement Drafting** | LLMs perform strongly at transforming informal domain notes into structured templates (e.g., Volere shells, IEEE 830 sections) and suggesting measurable acceptance phrasing. | **Use AI (High Value):** Used LLMs to format Volere atomic requirement shells (`FR-001`–`FR-184`, `NFR-01`–`NFR-46`) and structure consolidated Markdown tables. |
| **Elicitation Brainstorming & Quality Sub-Characteristics** | Effective at surfacing candidate stakeholder concerns, edge-case exception flows, and ISO/IEC 25010 quality sub-characteristics that teams might initially overlook. | **Use AI with Human Filtering:** Used LLMs to brainstorm candidate stakeholder conflicts (`S01`–`S10`) and ISO/IEC 25010 fit criteria; human analysts filtered out out-of-scope features (`OD-001`). |
| **Legal, Regulatory & Quantitative Correctness** | High risk of hallucinated legal citations, conflated statutory rules, or plausible-sounding but unvalidated numerical SLAs/thresholds. | **Human Primary-Source Verification Mandatory:** Every EU directive/regulation article (`RS-02`–`RS-04`) was checked directly against EUR-Lex texts; all unmeasured numerical targets (`WA-01`–`WA-12`) are explicitly isolated as team assumptions (`A1`–`A19`). |
| **Graphical Modeling & Formal Semantics** | LLMs struggle with spatial layout and strict metamodel constraints (e.g., UML multiplicities, iStar 2.0 refinement rules) without tool validation. | **Tool-Validated Hybrid Workflow:** Conceptual UML diagrams (`domain-model.drawio`, `use-case-*.drawio`) were authored and checked in Draw.io; iStar 2.0 JSON (`goal-model.txt`) was loaded and visually verified in **piStar v2.1.0**. |
| **Cross-Artifact Synchronization & Traceability** | Multi-document drift is a primary weakness when prompts operate on single artifacts in isolation. | **Scripted & Human Cross-Checking:** Used deterministic ID checks and manual walkthroughs (Tasks 9 & 10) to audit bidirectional links across Goals, Use Cases, FRs, and NFRs. |

---

## 2. Per-Task AI Usage Plan, Models & Verification Protocol (Tasks 2 – 11)

| Task | AI Decision | Tools & Models Used | Concrete Purpose | How Outputs Were Verified by the Team |
|---|---|---|---|---|
| **Task 2:** Identify & Analyze Stakeholders | **Yes — Assisted** | Team OpenRouter LLM access (frontier reasoning/chat models via OpenCode / web chat) + SVG/Excel matrix plotting | Brainstorming distinct vs. inherited concerns across `S01`–`S10`, structuring candidate capabilities, drafting reciprocal stakeholder conflict tables, and plotting the 2D Influence × Importance quadrant graph. | Reviewed every stakeholder profile (`S01`–`S10`) for role separation (e.g., ensuring `S05` Admins and `S10` Developers receive no automatic ballot access); marked unconsulted ratings as `Assumed – pending validation` (`A18`). |
| **Task 3:** Identify Other Requirements Sources | **Limited — Human-Led, AI-Formatted** | EUR-Lex primary texts + LLM formatting assistance | Structuring regulatory requirement/implication tables for SRD II (`RS-02`), Implementing Regulation (EU) 2018/1212 (`RS-03`), and GDPR (`RS-04`). | Cross-checked cited article numbers (e.g., SRD II Art. 3c, 4, 7, 8, 10–12; Reg. 2018/1212 Art. 2–10; GDPR Art. 5, 6, 12–18, 25, 32) directly against official EU legislative texts; logged draft discrepancies in Task 9 V&V. |
| **Task 4:** Develop the Domain Model | **Minimal — Human-Led** | **Draw.io (Diagrams.net)** (manual modeling) + LLM glossary phrasing review | Checking concise, uniform wording across the 50 conceptual domain classes and glossary definitions (`models/domain-model/domain-model.md`). | Verified class attributes, associations, generalizations (`Party` → `Shareholder` / `Representative`), and domain invariants manually in Draw.io against `UC-01`–`UC-03` and the PIBA. |
| **Task 5:** Derive the Goal Model | **Yes — Hybrid with piStar Tool** | **piStar v2.1.0** + LLM assistance (OpenRouter / Antigravity IDE assistant using Gemini high-reasoning models) | Expanding Round 2 iStar 2.0 node/link definitions (`G0`–`G7`, `T1.1a`–`T7.16`, `QG1`–`QG15`), badge positioning in `goal-model.txt`, and drafting Volere goal/task fit criteria in `models/goal-model/goal-model.md`. | Loaded `goal-model.txt` directly into piStar v2.1.0 to verify valid iStar 2.0 metamodel syntax (zero orphan nodes, valid `AND`/`OR`/`NeededBy`/`Contribution` links) and audited every task against `S01`–`S10` concerns (`goal-model.md` §6). |
| **Task 6:** Develop the Use Case Model | **Limited — Human-Led Modeling** | **Draw.io** + LLM review of alternative/exception flows | Brainstorming failure and edge-case flows (e.g., `UC-01 7a` audit-write rollback, `UC-02 6b` gap-free proxy switch, `UC-02 R2` concurrent revoke race, `UC-03 4a/5a` secrecy rules). | Manually authored UML diagrams in Draw.io and stepped through every precondition, postcondition, and numbered flow to ensure exact alignment with Domain Model terms. |
| **Task 7:** Derive Functional Requirements | **Yes — Assisted** | ChatGPT 6.2 + Team OpenRouter LLM access | Transforming canonical use-case/task mappings into 30 structured Volere atomic requirement shells (`FR-001`–`FR-184`) with explicit fit criteria. | Audited each FR shell for atomicity (`"The system shall..."`), testability of its fit criterion, and explicit `Review-derived` vs. `Canonical snapshot` status tags; flagged deferred `G4/G6/G7` FR coverage in Task 9 V&V. |
| **Task 8:** Derive Non-Functional Requirements | **Yes — Assisted** | Team OpenRouter LLM access | Structuring ISO/IEC 25010 relevance assessment and drafting 46 Volere NFR snow cards (`NFR-01`–`NFR-46`) with measurable fit criteria, operating contexts (`OC-A`–`OC-G`), and verification approaches. | Team reviewed every threshold (`WA-01`–`WA-12`), explicitly separated team estimates into Assumptions `A1`–`A19` so no synthetic SLA is mistaken for validated fact, and verified conflict resolutions (§7 of `non-functional.md`). |
| **Task 9:** Verify & Validate Requirements | **Yes — Assisted Audit + Human Judgment** | Antigravity IDE assistant (Gemini) + Python verification scripts + manual team review | Running automated cross-reference/ID completeness checks, scanning for terminology drift, and compiling the structured V&V findings log (`verification-validation-report.md`). | Human verification of every flagged issue (`VV-01`–`VV-10`), confirming honest distinction between primary-source validated rules and unvalidated working assumptions. |
| **Task 10:** Iterate & Synchronize Artifacts | **Yes — Assisted** | Antigravity IDE assistant (Gemini) + Python cross-check scripts | Generating and cross-checking the bidirectional traceability tables (`G0`–`G7` ↔ `UC` ↔ `FR` ↔ `NFR`) and documenting Round 1 → Round 2 synchronization revisions. | Verified 100% ID existence across `goal-model.md`, `use-case-specification-*.md`, `functional.md`, and `non-functional.md` via scripted regex/ID audits. |
| **Task 11:** Organize & Submit Deliverables | **Yes — Assisted Packaging** | Antigravity IDE assistant (Gemini) + LibreOffice / Ghostscript headless PDF export | Consolidating `requirements-specification.md`, normalizing headers to the Volere Template across all deliverable folders, and exporting PDFs. | Inspected final directory tree against Page 3 of Sheet 2, verified all relative image/file links resolve, and checked rendered PDF page counts and layout. |

---

## 3. Data Privacy, Confidentiality & Budget Compliance Attestation

1. **Zero Personal Data Sent to OpenRouter (`C-01` / `NFR-24`):**
   * In strict compliance with **Sheet 1, Task 1** and **Sheet 2, Task 1**, **no personal data** (such as real shareholder names, holdings, personal identifiers, or transcripts/recordings from external individuals) was ever input into OpenRouter, OpenCode, or any external LLM tool.
   * All stakeholder expectations (`S01`–`S10`), scenarios (`UC-01`–`UC-03`), and quantitative workload parameters (`WA-01`–`WA-12`) were authored by the team using conceptual roles and synthetic values.
   * Furthermore, this course rule is codified directly into the product specification as a mandatory security requirement (**`NFR-24`: No personal data to external AI services**, Priority: `Must`).
2. **Budget Governance (`C-02` / `NFR-40`):**
   * Team AI usage during Requirements Engineering stayed well within the allocated **USD 20 OpenRouter team credit**, and any optional product-side AI document explanation capability (`S01-C03`, `NFR-39`, `NFR-40`) is strictly bounded by a hard USD 20 API key cap and isolated as `Could` so core voting never depends on external AI availability.
3. **Team Ownership & Accountability:**
   * Every requirement, model element, threshold, and design trade-off in this submission has been reviewed and adopted by Team Singapore; the team takes full ownership of explaining and justifying every artifact independent of whether AI assisted in drafting its prose.
