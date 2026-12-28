---
name: prd-form-prd
description: Step 2 of /prd-assessment. Form Business PRD — assemble content according to structure and create/edit prd.md in place. Use when executing Step 2 of the prd-assessment workflow.
---

# PRD Assessment — Step 2: Form Business PRD

When running Step 2 of the /prd-assessment pipeline, follow this instruction.

## Input

User answers from Step 1.

---

## Actions

### 1. Create the Directory

- Path: the directory from `.agent/config.json` → `documentation.paths.prdAssessment`; if not configured, use the project's established documentation directory or `docs/`. Append `<feature-slug>/`, where the feature slug uses Latin letters and hyphens.
- Extract the feature slug from the description (Latin letters, hyphens).
- **Duplicate Guard:** check whether `docs/<feature-slug>/` already exists for this feature. If it does, **do not create a second directory**; tell the user and continue in the existing directory.
- Create `docs/<feature-slug>/` if it does not exist.

### 2. PRD Structure (§6 cursor-prd-rules)

Use one file, `prd.md`. It contains:

1. **Introduction/Overview** — feature, problem, goal
2. **Goals** — specific, measurable objectives
3. **User Stories** — narratives (As a … I want … so that …)
4. **Functional Requirements** — numbered, explicit; put technical decisions from Step 9 here in place
   - If there are more than 7 FRs, **group them by topic**.
   - Allowed block types: `Core Flow`, `State & Contracts`, `Integrations`, `UI/UX`, `Security`, `Observability`, `Migration / Compatibility`.
   - Keep FR numbering global inside blocks (`FR-1`, `FR-2`, ...), with a block subheading before each group.
   - FRs must describe **behavior and contracts**, not long architecture explanations.
5. **Acceptance Criteria** — *required section*; criteria linked to FR groups or key scenarios.
   - Include at least one acceptance criterion for each logical FR block.
   - Format: numbered `AC-N` with an explicitly testable statement.
6. **Architecture & Contracts** — *required unified architecture block*.
   - Concentrate all architecture narrative here: boundaries, runtime flow, source of truth, contracts, ownership, convergence, execution surface, canonical docs.
   - Do not scatter architecture explanations across Technical Considerations, Database Changes, Testing, and Open Questions.
   - Other sections may refer to this block but must not duplicate its narrative.
7. **Design Considerations** — mockups, UI/UX (optional)
7a. **Diagrams** — architecture/flow diagrams (see §3d below)
8. **Technical Considerations** — *optional*; only cross-platform decisions unrelated to an FR and not duplicating the architecture block (max 1–3 lines). If all decisions fit in FR and `Architecture & Contracts`, do not create the section or leave it empty.
8a. **Database Changes** — *required section*; describes all DB schema changes: new tables/columns, deleted fields, index changes, migrations. If the feature does not affect the database, state that explicitly in the selected assessment language. Fill this finally in Step 10 based on Step 4 analysis and Step 9 decisions. In Step 2, leave a placeholder.
    For tasks with **backfill or data migration**, specify:
    - expected row volume (order of magnitude);
    - method: database-side `INSERT INTO ... SELECT` / `UPDATE ... FROM` (preferred for >50k rows) vs Python ORM iteration (allowed for <50k rows);
    - operation order: bulk UPDATE/INSERT must run **before** creating triggers, CHECK constraints, and FKs — otherwise each changed row invokes a trigger, multiplying migration time by an order of magnitude at 1M+ rows.
9. **Testing & Documentation Strategy** — *required section*; strategy, verification matrix, docs updates
10. **Success Metrics** — how to measure success
11. **Open Questions** — remaining unknowns
12. **Change Plan** — placeholder; filled in Step 14

**Target audience:** junior developer. Unambiguous, minimal jargon.

### 3. Edit in Place

- **Create:** use Write when creating `prd.md` for the first time.
- **Update:** use StrReplace for later edits.
- **Prohibited:** `draft-prd.md`, `prd-v2.md`, `prd-final.md`, copies. Store working files in `<assessment-dir>/<feature-slug>/` with clear names reflecting their contents. Main names: `prd.md`, `codebase-analysis.md`, `<feature-slug>-plan.md`, `<feature-slug>-tasks.md`.

### 3a. Guard Rails — Language

Write the entire PRD **in the selected assessment language**. Exceptions are technical terms with no equivalent, JSON, REST API, OAuth2, and variable names.

**Check before writing:**
- ☐ All section headings use the selected language
- ☐ All Goals, FR, User Stories, and Non-Goals use the selected language
- ☐ Table and diagram descriptions use the selected language

If any text is in another natural language, translate it to the selected language.

> Full language checklist: Step 11, `prd-self-review.md §7f`.

### 3b. Guard Rails — Process Artifacts

Before writing any text to `prd.md`, ensure that it contains no traces of the internal process:

- MBQ answers (format `MBQ-N answer: X`) — include only the final conclusion in the PRD.
- Pipeline step references in headings, such as “(from Business Clarification)” or “(from Step 5)” — remove the parenthetical text.
- References by number to closed OQs, such as “OQ-1 and OQ-3 are closed” — do not include them in the PRD.
- Reasoning process such as “analysis below” or “reuse decision” — include only the conclusion.
- a/b/c options from the Step 1/5 dialogue — include only the selected decision.
- Do not leave `[PLACEHOLDER]`, `[TBD]`, or Completeness markers in the file.
- **Appendix / Note / Notes** that point to a future step (“will be determined in Step 5,” “defined in codebase-analysis”) are **PROHIBITED**. If a decision is still unknown, record an explicit OQ with an owner and deadline, or put the decision in place immediately.
- Do not write phrases such as “Based on the analysis, the following decisions were made”; put decisions directly in FR or TC without introductory wording.
- OQs marked “optional” or “details for Step 9” are prohibited; either make a clear decision or remove them.
- **Unconfirmed baseline stated as fact** is prohibited. If current code/documentation behavior has not been confirmed in Step 4, do not state it as an existing fact; describe the target state (“target behavior after implementation”) or state the problem neutrally.

> Full list of patterns and actions: Step 11, `prd-self-review.md §7d`.

### 3c. Guard Rails — Goals

Before writing Goals to `prd.md`, check each Goal:

- ☐ The Goal describes a **measurable system state** (not a process, negotiation outcome, or estimate result).
- ☐ The metric contains a **number** (%, ms, count, coefficient).
- ☐ Prohibited wording in a Goal includes: “provide an answer,” “make a decision,” “estimate,” “approve,” “prepare a proposal.”

If a Goal violates any item, rewrite or remove it.

---

### 3ca. Guard Rails — FR Grouping / Acceptance / Architecture Block

Before writing the PRD structure, check:

- ☐ If there are more than 7 FRs, `Functional Requirements` is split into logical blocks with subheadings.
- ☐ The `Acceptance Criteria` section exists and covers every key FR block.
- ☐ `Architecture & Contracts` exists as a unified block.
- ☐ Architecture explanations are not scattered as narrative text across distant sections without a central section.

Rules:
- `Functional Requirements` contains requirements and contracts, not a long architecture essay.
- `Acceptance Criteria` must be testable and linked to FRs or key scenarios.
- `Architecture & Contracts` is the primary place to describe boundaries, runtime flow, source of truth, handoffs, ownership, and docs topology.
- `Technical Considerations` and `Database Changes` must not repeat architecture in full paragraphs; include only decisions specific to their layer.

If the structure is wrong, fix it in Step 2 instead of postponing it until Step 11.

---

### 3d. Guard Rails — Diagrams — Generation Rules

Create `## Diagrams` **always** for `integration` and `architecture`; for `backend`, when there are external dependencies or a nontrivial data flow; for `UI-only`, do not create it.

Use **Mermaid** for all diagrams (```mermaid ... ```). Put them directly in `prd.md` under `## Diagrams`.

#### Required Set by Feature Type

| Feature Type | Diagram | Format |
|--------------|---------|--------|
| integration | **Data Flow (sequence)** — initiator, call order, retry/fallback | sequenceDiagram |
| integration | **Component Overview** — service boundaries, queues, dependency directions | graph LR |
| integration | **Field Mapping** — field mapping between systems (if ≥5 fields) | Markdown table |
| backend | **Data Flow** — data through the service where external calls exist | sequenceDiagram |
| architecture | **Component Overview** — new components, dependencies, boundaries | graph LR |
| architecture | **Deployment/Infrastructure** — if infrastructure changes | graph TD |

#### Diagram Guard Rails

- The diagram must cover the **happy path + primary error path** (not only the successful scenario).
- Sequence-diagram participants must be real components from `codebase-analysis.md`, not abstractions.
- In `graph LR/TD`, label arrows (protocol/event), not just `A --> B`.
- Field Mapping table: three columns — `Source Field`, `Target Field`, `Transform` (empty if there is no transformation).
- If unknown data prevents a diagram, create an OQ: “Diagram X needs clarification of [what]. Owner: [role]. Deadline: [date/milestone].”

#### Placeholder When Data Is Missing

If there is not enough data for a diagram (Step 4 is not complete yet or Step 5 answers are missing), create the section with a comment:

```markdown
## Diagrams

> ⚠️ Diagrams will be added in Step 10 after technical decisions are available.
```

Return to diagrams in **Step 10** and replace the placeholder with finished diagrams using StrReplace.

---

### 3c. Guard Rails — Functional Requirements

Before writing each FR to `prd.md`, check:

- ☐ Do not use the word “or” to describe identifiers, fields, or formats — choose one option explicitly.
- ☐ Do not use “reasonable,” “appropriate,” or “configurable” without a value range or default.
- ☐ Every FR describing an external call (API, webhook, integration) has a **paired** error behavior: `FR-X-err` or explicit wording “on error — ...”.
- ☐ Wording is unambiguous for a junior developer.

If an FR violates any item, clarify it before writing.

---

### 4. Completeness

Show a Completeness block:
- Dimension: PRD draft
- 50% — Goals, Scope
- 75% — + User Stories, AC
- 100% — + Non-Goals, Success Metrics

### 5. User Stories — Required Scenarios

When forming User Stories, make sure they include:
- At least **one negative story**: “As an operator, if an operation does not complete, I want to see a clear error message.”
- For integration features: a story about **retry** or manual fallback.

### 6. Transition Prompt

Ask: “Ready to form the final PRD? Say ‘yes’ or ‘ready’ to move to Step 3 (project path), or clarify your answers.”

Before transition, show the user a mini-checklist:
- ☐ All Goals describe system behavior (not negotiations)
- ☐ All FRs avoid “or” and “reasonable” without a range
- ☐ There is at least one negative User Story

---

## Intellectual Opponent

Check for contradictions between answers. If something is unclear, ask in the transition prompt.

## Proportional MVP

For each added FR, state, algorithm, and acceptance criterion, establish a connection to a user goal, confirmed contract, or material risk. Do not turn an assumption into mandatory behavior: choose a simple solution within the agreed scope, reuse existing mechanisms, and do not complicate the response with metadata or states without concrete value. Do not remove requirements that project rules make mandatory.
