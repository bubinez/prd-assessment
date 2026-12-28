---
name: prd-self-review
description: Step 11 of /prd-assessment. PRD Self-Review — the agent autonomously runs a guard-rails checklist before decomposition. Use when executing Step 11 of the prd-assessment workflow.
---

# PRD Assessment — Step 11: PRD Self-Review

When running Step 11 of the /prd-assessment pipeline, follow this instruction.

The step is performed **independently by the agent**, without user questions except in rare cases where an owner's decision is genuinely required.

## Input

Final PRD (`prd.md` after Step 10), `codebase-analysis.md` (if it exists).

---

## Actions

### 0. Default Adversarial Stance

Self-review must not be a formal proofreading pass; it is a short multi-role stress pass before Step 12.
The agent acts as a “constructive opponent,” not as a “defender of the decision.”

The agent must apply at least these lenses:
- **Skeptical Architect:** what looks unnecessary, unproven, or hides a mixed-use surface?
- **QA Perfectionist:** which edge / symmetry / convergence path is not covered by the PRD text?
- **New Team Member:** where is the document unclear without a table, diagram, or explicit baseline?
- **Hostile Project Manager:** which handoff / docs / ownership follow-up is unfinished?

If none of these lenses finds a problem, confirm that in the summary instead of silently skipping it.

### 1. Read prd.md

Open and read the complete text of `prd.md`.

If `codebase-analysis.md` is next to it, read that too and use it to check confirmed baseline, main scenario, and docs topology.

---

### 1a. Checklist — Confirmed vs Target

- ☐ Claims about **current** code, tests, and documentation match `codebase-analysis.md` or are explicitly confirmed by local artifacts.
- ☐ Anything that does not yet exist but should appear after implementation is marked as **target behavior** (“after implementation,” “target implementation,” “must”).
- ☐ The primary product scenario is not called `fallback`, `edge case`, or `optional` without confirmation from codebase-analysis.

**If violated:** rewrite the wording as target state or correct the PRD to match confirmed baseline.

---

### 2. Checklist — Goals

For each Goal, check:

- ☐ It describes a **system state** (not a negotiation result, process, or estimate artifact).
- ☐ It contains a **number** (%, ms, count, coefficient).
- ☐ It contains none of the prohibited wording: “provide an answer,” “make a decision,” “estimate,” “approve,” “prepare a proposal.”

**If violated:** rewrite the Goal or remove it if it is not about the system.

---

### 3. Checklist — Functional Requirements

For each FR, check:

- ☐ Do not use the word **“or”** to describe identifiers, fields, or formats (one option must be chosen).
- ☐ Do not use **“reasonable,” “appropriate,” or “configurable”** without a range or default.
- ☐ Each FR with an external call (API, webhook, integration) has **error behavior** — explicit wording or `FR-X-err`.
- ☐ There is no ambiguous wording understandable only to the author.
- ☐ **Implicit Call Contract AC (if codebase-analysis.md has an `## Implicit Call Contracts` section):** for every contract in that section, find the corresponding FR and check that AC describes the specific **side effect** (DB record, field, signal), not only the return value or high-level outcome. See `rules/implicit-call-contracts.md` in the skill directory for AC sufficiency criteria.
- ☐ If there are more than 7 FRs, group requirements into logical blocks with subheadings.
- ☐ FRs contain no long architecture explanations that belong in a separate architecture block.

**If violated:** clarify the FR in place using StrReplace, adding an explicit side-effect assertion.

---

### 4. Checklist — User Stories

- ☐ There is at least **one negative story** (error / unavailability scenario).
- ☐ For `integration` or `backend` features, there is a story about retry / manual fallback.

**If violated:** add the missing story.

---

### 5. Checklist — Corner Cases

Check that each applicable category is covered either by an FR or an explicit Non-Goal:

| Category | Covered in FR? | In Non-Goals? |
|----------|----------------|---------------|
| Empty state | | |
| Concurrent access (race condition) | | |
| Partial failure | | |
| Large volume / load | | |
| Permissions | | |
| Repeated execution (idempotency) | | |
| Stale data | | |
| Cancellation / rollback | | |

**For each applicable uncovered category:** add an FR or Non-Goal.

---

### 6. Checklist — Open Questions

- ☐ No OQ without an **owner** (a specific role, not “Product”).
- ☐ No OQ without a **deadline** (date or milestone such as “before CP-X.Y”).
- ☐ Closed OQs are marked `[Closed: ...]`.
- ☐ **Closed OQs are removed** from the table (rows with `[Closed: ...]` must not remain in the final PRD).

**If owner/deadline is missing:** assign an owner + deadline or mark the item closed.

**Remove closed OQs:**
- Find every OQ table row containing `[Closed:` and remove it using StrReplace.
- If the table is empty afterward (no open OQs), replace the section content with `*No open questions.*`.
- **Do not remove** the `## 8. Open Questions` section itself; it must remain in the PRD structure.

---

### 7. Checklist — Document Structure

- ☐ No “8.1 Technical Questions” section or Step 5 dialogue block.
- ☐ No table in the format `# | Business ref | Technical question`.
- ☐ Technical Considerations: ≤3 lines (cross-platform decisions only).
- ☐ There is a separate `## Acceptance Criteria` section.
- ☐ There is one unified `## Architecture & Contracts` section.
- ☐ Architecture narrative is not scattered across the PRD without one central block.
- ☐ Technical Considerations, Database Changes, and Testing & Documentation Strategy do not duplicate the architecture block with long explanations.

**If violated:** remove dialogue artifacts using StrReplace.

---

### 7l. Checklist — Acceptance Criteria

- ☐ The `## Acceptance Criteria` section exists.
- ☐ Acceptance criteria have explicit `AC-N` numbering.
- ☐ Each criterion is testable and phrased as an observable condition.
- ☐ Each logical FR block or key scenario is covered by at least one AC.

**If violated:** add or regroup acceptance criteria using StrReplace.

---

### 7m. Checklist — Architecture Consolidation

If the feature changes runtime, boundaries, integration surface, source of truth, async flow, or API contracts:

- ☐ All architecture narrative is collected in `## Architecture & Contracts`.
- ☐ This section contains boundaries / owned state / source of truth / execution surface / contracts / docs topology.
- ☐ Other sections either refer to the architecture block or contain only their own layer, without repeating an architecture essay.

**If violated:** collect architecture material in one block and remove duplication across neighboring sections.

---

### 7c. Checklist — Execution Surface / Analytical Debt

- ☐ The PRD reflects findings from `Execution Surface Matrix` if the feature touches an async/multi-component surface.
- ☐ No mixed-use task / queue / worker / callback path is unaccounted for.
- ☐ `Analytical Debt Register` has no follow-ups that should already have been closed by Step 10.

**If violated:**
- if only a local wording is missing, fix the PRD;
- if a new `adjacent path`, `mixed-use surface`, `main scenario`, or source-of-truth conflict was found, return `rewind_required`.

---

### 7d. Checklist — Process Artifacts

Check all of prd.md for traces of the internal assessment process. The final PRD is for developers and stakeholders; it must contain only decisions, requirements, and estimates.

**Prohibited patterns:**

| Pattern | Example violation | Action |
|---------|-------------------|--------|
| Reference to MBQ answer | `MBQ-N answer: b) — Partial` | Delete the whole line |
| Pipeline step reference in a heading | “(from Business Clarification),” “(from Step 5)” | Remove the parenthetical text from the heading |
| Closed OQs referred to by number | “OQ-1 and OQ-3 are closed — estimates are firm” | Remove the phrase; if needed, rephrase as a fact: “all questions are closed,” or remove entirely |
| Reasoning process instead of decision | “analysis of existing solutions and reuse decision below” | Delete; keep only the table/conclusion |
| a/b/c options from Step 1/5 dialogue | `a) …; b) …; c) …` outside Non-Goals context | Delete; keep only the selected decision |
| Completeness block labels | `Requirements clarity: 75%` | Delete |
| Agent comments | `// TODO: clarify`, `[PLACEHOLDER]`, `[TBD — answer in Step 5]` | Delete or replace with the final value |
| Internal process markers | `[resume checkpoint]`, `[scope changed]` | Delete |
| **Appendix / Note pointing to a step** | `Appendix: mechanism will be determined in Step 5` | Delete; put the final decision in FR or create an explicit OQ |
| **Empty intro to TC** | “Based on codebase analysis, the following decisions were made:” | Delete the intro; TC must start with a concrete **TC-N: Title** |
| **“Optional” OQs with known defaults** | `OQ-6 (optional): Health endpoint port (default: 8080)` | Delete the OQ; put the default in the FR (for example, `:8080/health`) |
| **Closed OQs left in the table** | OQ with answer `Resolved in TC-X` or `C (Hybrid)` in the “Decision” column | Delete the row; the decision must already be in FR/TC |

**Action:** delete or replace each found pattern with final text using StrReplace. If a paragraph becomes empty after deletion, remove the whole paragraph.

---

### 7e. Checklist — Terminology Audit

Check that the PRD does not use terminology that misrepresents the real system.

- ☐ `fallback`, `edge case`, `optional` are not used for the primary product scenario.
- ☐ `already`, `existing`, `protected`, `guaranteed`, `symmetric` are used only where confirmed by codebase-analysis or code.
- ☐ Do not introduce architecture terms absent from the system (`signals`, `event bus`, `managed sync`, etc.) when the actual mechanisms are different.

**If violated:** replace the term with a precise description of fact or target state.

---

### 7f. Checklist — Document Language

Write the entire PRD **in the selected assessment language** (except technical terms).

**Check:**
- ☐ All sections (Goals, FR, User Stories, Non-Goals, Open Questions, Risks) use the selected language.
- ☐ All diagram descriptions (node labels, edge labels, notes) use the selected language.
- ☐ All tables (Change Plan, Field Mapping) use the selected language for headings and values.

**Allowed English:** code identifiers, technical terms without a clear equivalent, external system/service names, and mathematical notation. More generally, preserve proper names and code symbols.

**If violated:** translate all natural-language text into the selected assessment language using StrReplace. Do not apply a fixed Russian-only requirement or a percentage threshold.

**Action:** scan the entire document and replace language mismatches using StrReplace.

---

### 7g. Checklist — Docs End-State

If the feature changes a runtime contract, API, important helper, or user flow:

- ☐ The PRD identifies at least one **canonical** document for the final runtime contract.
- ☐ Supporting docs and historical/assessment docs are explicitly distinguished.
- ☐ Documentation Updates contains a **contradiction cleanup** task across `Doc/`, `docs/`, and `ai_docs/`.

**If violated:** add the missing docs topology to the PRD and Documentation Updates.

---

### 7b. Checklist — Design Considerations (when UI work is present)

Applies if Feature Classification is `UI-only` or the feature includes frontend components.

- ☐ The **Design Considerations** section in prd.md is **not empty** and does not contain only “optional” / “N/A”.
- ☐ It includes at least one artifact: link to mockups, Figma, wireframes, or an explicit statement that “design will be created in Phase 0”.
- ☐ If mockups/design are missing, **Open Questions** contains an OQ with an owner and deadline: “Who creates the design, and when?”

**If violated:**
- If Design Considerations is empty, add an OQ: “Design: Wireframes and UI mockups are not provided. Who is responsible and what is the deadline? Owner: [Designer/Product], Deadline: before CP-1.1”.
- If an OQ already exists but lacks an owner/deadline, assign them according to the OQ Sync rules.

---

### 7h. Checklist — Diagrams

Applies if Feature Classification is `integration`, `architecture`, or `backend` with external dependencies.

- ☐ The `## Diagrams` section exists in prd.md.
- ☐ There is no placeholder comment saying diagrams will be added; if it remains, Step 10 did not fill in the diagrams.
- ☐ For `integration`: there is a sequence diagram (data flow) and a component diagram.
- ☐ For `architecture`: there is a component diagram.
- ☐ The `## Diagrams` section exists in prd.md.
- ☐ There is no placeholder comment saying diagrams will be added; if it remains, Step 10 did not fill in the diagrams.
- ☐ For `integration`: there is a sequence diagram (data flow) and a component diagram.
- ☐ For `architecture`: there is a component diagram.
- ☐ Every ```mermaid``` block is closed with the corresponding ```.
- ☐ **Mermaid syntax check** — check each diagram:
  - In `sequenceDiagram`: no `<br/>` or `<...>` (HTML tags) in participant names or arrow labels; labels are one line or moved to `Note over`.
  - In `graph LR/TD`: no unclosed quotes in `[" "]`; no `<br/>` inside node labels; quote labels with special characters (`/`, `(`, `)`, `-`).
  - No reserved Mermaid words in unquoted node names (`end`, `graph`, `note`, `loop`).
  - Every `subgraph` is closed with `end`.
- ☐ The sequence diagram includes at least one error path (`alt` / `else` block).
- ☐ Field Mapping: if field mapping is mentioned in FR and there are ≥5 fields, a mapping table exists.

**If violated:**
- Placeholder not replaced → generate diagrams according to `prd-form-prd.md §3d` and insert them with StrReplace.
- Section missing → create it and add the required diagrams.
- Sequence has no error path → add an `alt error` block to Mermaid.
- Syntax error → fix with StrReplace, applying the syntax-check rules above.

---

### 7i. Checklist — Database Changes

Applies to all feature types (`backend`, `integration`, `architecture`, `UI-only`).

- ☐ The `## Database Changes` (or `## 7a. Database Changes`) section exists in prd.md.
- ☐ The section is **not empty** and has no placeholder (`[TBD]`, “[fill in Step 10]”).
- ☐ If the feature affects the DB, specific changes are listed (tables, fields, indexes, migrations).
- ☐ If the feature does **not** affect the DB, an equivalent of “No database changes required.” is stated in the selected assessment language.
- ☐ **Data migration check:** migrations and backfill match approved FRs. Do not require loading old records into a new lookup/index/registry table unless this is part of the goal and scope.

**If violated:**
- Section is missing → create and fill it based on FR and `codebase-analysis.md`.
- Section contains a placeholder → fill it in or state the equivalent of “No database changes required.”
- Section exists but is vague (no table/field names) → clarify or add an OQ with owner and deadline.
- Backfill is missing → leave it as is if not needed for the approved goal. If the goal explicitly requires moving existing records, clarify the source, filter, and execution method.

---

### 7j. Checklist — Markdown Rendering

Check all of `prd.md` for patterns that the Markdown renderer interprets differently than intended.

**Violation patterns:**

| Pattern | Example violation | Why it breaks | Fix |
|---------|-------------------|---------------|-----|
| Single tilde `~` around text | `~0.6 sprint (~6 working days)` | The second `~` closes the first → ~~strikethrough~~ | Replace with `≈` or escape: `\~` |
| Unclosed `*` or `_` inside a word | `_build_system` | May create unintended italics | Escape: `\_build\_` |
| Unclosed backticks | `code without a closing backtick | All following text becomes a code span | Add a closing backtick |
| `>` at the start of a line without intending a quote | line accidentally starts with `> text` | Rendered as a blockquote | Remove `>` or add a space |
| HTML entities in tables | `<br/>`, `&nbsp;` in table cells | Break rendering in some renderers | Replace with a space or `\n` outside the table |

**Tilde check algorithm (most common error):**

For each line containing `~`:
1. Count single `~` characters (not `~~`) on the line.
2. If the count is odd or there are ≥2 single `~` characters on one line, treat it as **possible strikethrough**.
3. Check whether `~` means “approximately” (before a number: `~50%`, `~6 days`, `~0.6 sprint`) — replace with `≈`.
4. If `~` is intentional strikethrough (`~~text~~`), leave it (double tilde).

**If violated:** replace the specific location with StrReplace.

---

### 7k. Checklist — References

Applies if prd.md contains a `## References` section (or equivalent).

- ☐ **Every reference has a URL** — format `[Title](https://...)` or an explicit file path.
- ☐ **References without a URL are removed** — see exception below.

**Removal rule:**
Remove a References line if it:
1. Does not contain a clickable link (URL in parentheses or an explicit file path), **and**
2. Does not refer to a document in the project being analyzed.

**Exception — keep without URL** if the line refers to an internal document in the analyzed project:
- Internal project PRDs (`PRD NN — ...` without URL — documents exist inside the team)
- Blueprints and spec files from `ai_docs/` in the same project
- Any document whose path or title is explicitly tied to the codebase from Steps 3/4

**Action:** remove violating lines with StrReplace. If References becomes empty, remove the entire section.

> **Examples:**
> - `- [SugarCRM API](https://apidocs.sugarcrm.com/)` → **keep** (has URL)
> - `- PRD 04 — Client Management (power-rent)` → **keep** (internal project document)
> - `- Blueprint: external-automation.md` → **keep** (internal project document)
> - `- Some article about REST APIs` → **remove** (no URL, not an internal document)

---

### 8. Show the Result

Show the user:

```
## Step 11: PRD Self-Review

### Findings and proposed edits
- [Problem and exact location]: [connection to Goal or verified risk] → [simple edit / reusable mechanism]; [risk of simplification].
- [Behavior or scope requiring a decision]: [why the decision cannot be inferred from the PRD].
(or “No problems found,” with a brief statement of the requirements checked)

### Status
[pass without changes / pass with fixes / rewind_required / decision_required]
```

---

### 9. Transition

- If there are no disputed points requiring a user decision, the main flow proceeds automatically to Step 12.
- For pass with fixes, the main flow applies only unambiguous edits within the current scope, then asks the reviewer to check that they are closed without rerunning the full audit.

---

## Output Contract

In addition to ordinary `pass with fixes` / `pass without changes`, the subagent may return:

- `rewind_required` — if self-review finds:
  - a new main scenario;
  - an adjacent path or mixed-use surface that changes the goal, data, or a material risk;
  - a source-of-truth / convergence conflict affecting approved behavior.
- `decision_required` — if a disputed point cannot be closed with either a mechanical edit or rewind and genuinely requires a user choice.
- With `decision_required`, the subagent must return `questions_for_user`:
  - `observed`
  - `why_it_matters`
  - `question`
  - `options`
- Silent assumptions about same-class sibling features, scope boundaries, or disputed boundaries are prohibited.

For `rewind_required`, the main flow must:
1. return to Step 5;
2. rerun Step 9;
3. update Step 10;
4. only then repeat Step 11.

## Proportionality Check

Check that every Goal/FR relates to the agreed goal or a verified constraint, and that baseline is separate from target state. Do not add new edge cases or architecture requirements in Step 11: detailed attacks on simplicity, reuse, legacy, and whether checks are justified belong to roles A1/A2/A5/A8 in Step 12. Return unambiguous findings as specific edits; return disputed changes to behavior, scope, or risk as decision_required.