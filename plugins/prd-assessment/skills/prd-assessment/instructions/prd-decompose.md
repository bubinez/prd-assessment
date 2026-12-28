---
name: prd-decompose
description: Step 14 of /prd-assessment. Decompose into phases/tasks, fill the Change Plan table, and edit prd.md in place. Use when executing Step 14 of the prd-assessment workflow.
---

# PRD Assessment — Step 14: Decompose

When running Step 14 of the /prd-assessment pipeline, follow this instruction.

**Reference:** [prd-change-plan-template.md](prd-change-plan-template.md)

---

## Input

- Final PRD (`prd.md`)
- Team (`list_users`) — for Responsible
- Codebase analysis

---

## Actions

### 1. Define Phases

- **0:** Preparation (baseline, screenshots, smoke tests)
- **1:** Core (main feature implementation)
- **2:** Integration (API, UI wiring)
- **3:** Tests (unit, e2e)
- Add others as needed.

Required checks when splitting work into phases:
- If the feature changes the UI, API, or an important runtime contract, **Phase 0** must include a baseline-capture task (screenshots, smoke checks, recording current behavior).
- If the feature changes runtime docs or the source-of-truth contract, **Phase 3** must include tasks for docs audit, canonical doc update, and contradiction cleanup.

### 1c. Integration Support Phase — required for Feature Classification = `integration` with an external party

If the feature is an `integration` and at least one implementation side is handled by an **external team** (client, partner, another department):

1. Add a separate **Phase S: Integration Support** after the main phases.
2. Required minimum tasks:

| ID | Task | When to include |
|----|------|----------------|
| CP-S.1 | Integration support: answer the external team's questions and review their implementation | Always with an external party |
| CP-S.2 | Joint E2E testing — test together with the external team (both sides) | Always for joint acceptance |
| CP-S.3 | Bug-fix buffer: fix defects the external team finds in our API | Always with an external party |

3. **When it runs:** Phase S starts when the external team begins its part (depends on CP-1.x or similar tasks in our Core phase).
4. **Responsible:** the same developer who implemented the Core part.
5. **Depends:** every Phase S task depends on the last task in our Core phase.

### 1b. Design Tasks — required when UI work is present

If Feature Classification is `UI-only` **or** the feature includes frontend components (any type with UI):

1. Add design tasks to **Phase 0** (Preparation), before all development tasks.
2. Required minimum design tasks:

| ID | Task | When to include |
|----|------|----------------|
| CP-0.x | Wireframes / UX flow | Always with UI |
| CP-0.x | UI mockups / high-fidelity design | If no approved design exists |
| CP-0.x | Design review & approval | Always with UI |

3. **Responsible:** Designer (or “TBD” if there is none on the team).
4. All UI development tasks (Phase 1+) **must depend** on completion of design tasks — specify `Depends: CP-0.x`.
5. If mockups are already ready (mentioned in the PRD / Design Considerations), include only the “Design review & approval” task.

### 2. Break into Tasks

- Assign IDs: `CP-{phase}.{n}` (for example, CP-0.1, CP-1.2).
- Depends: comma-separated CP IDs; `—` if none.
- **Decomposition rule:** if a task is too broad, decompose it into subtasks.
- **Backfill task rule:** if a task includes backfill or migration of existing rows, clarify in the task description: (a) expected row volume (from codebase-analysis.md or the PRD); (b) method: `INSERT ... SELECT` / `UPDATE ... FROM` on the database side vs Python ORM iteration. For more than 50k rows, do not use ORM iteration without justification. For more than 500k rows, add a separate subtask to check migration operation order (triggers, indexes, and CHECK constraints are created AFTER bulk operations).
- **Migration operation order rule:** if a task includes both (a) creating a trigger/constraint and (b) a bulk UPDATE/INSERT on the same table, explicitly state the order in the task description: bulk operations happen BEFORE triggers and constraints are created.
- **Docs end-state rule:** if the PRD changes an API/UI flow, source of truth, or important helper contract, the plan must include at least three distinct tasks, not just “update docs”: (1) docs audit; (2) update canonical doc; (3) contradiction cleanup for supporting/historical docs.
- **Symmetry rule:** if the feature contains paired actions, tasks must show that both sides of the contract are updated consistently (backend, frontend, tests, docs), not just “one button/one endpoint.”
- **Traceability rule:** every row in the Execution Surface Matrix that requires a change must have at least one Change Plan task. If a matrix row has no task, the step is incomplete.

### 3. Change Plan Table Structure

**Phase rows:** Phase N, ID `—`, Task = phase goal (bold).

**Task rows:** Phase, ID `CP-{phase}.{n}`, Task, Responsible, Depends.

### 3b. OQ Blocking Check

Check every Open Question in `prd.md`:

1. For each task, is there an OQ whose answer is required to implement it?
2. If yes:
   - add `[BLOCKED: OQ-X]` to the `Depends` column.

### 4. Responsible

- Use `displayName` from `list_users(team)`.
- If there is no team, use “TBD”.

### 5. Edit in Place

- Use **StrReplace** to write the Change Plan table into the same `prd.md`.
- **Prohibited:** `prd-v2.md`, copies.

### 6. Language

- Write the PRD, Change Plan, and final message **entirely in the selected assessment language**. Preserve filenames, code, variables, functions, external APIs, and technical terms without a clear equivalent. The `--lang` flag overrides language detection.

### 7. Mini-loop Decision Rule (→ Step 9 / if needed → Step 5)

After filling the Change Plan, the subagent **decides on the mini-loop itself**; it does not ask the user a formal question.

It must return one of four statuses:
- `step9_mini_required`
- `step5_rewind_required`
- `local_close`
- `decision_required`

**For `step9_mini_required`:**
1. Run Step 9 as a mini-round: **Tier 1 only**, **≤5 questions**.
2. Get the answers.
3. Put decisions in the relevant FRs in place (StrReplace in prd.md).
4. Return here and review the tasks.
5. If the mini-round reveals more unknowns, repeat at most **one** additional time (maximum 2 mini-rounds total).

**For `step5_rewind_required`:**
1. Return to Step 5.
2. Update the `Execution Surface Matrix` and `Analytical Debt Register`.
3. Then rerun Steps 9 → 10 → 11 if the system surface or contract freeze changed.
4. Return to decomposition afterward.

**For `local_close`:** proceed to the final message.

**For `decision_required`:**
1. Do not ask the user directly from the subagent.
2. Return `questions_for_user` to the main flow:
   - `observed`
   - `why_it_matters`
   - `question`
   - `options`
3. Use this status only for a genuine scope/boundary fork, not for facts that can be checked locally.

A formal question to the user such as “are there new questions?” is prohibited. Involve the user only when answers to the Step 9 mini-packet are genuinely needed.

### 8. Final Message

In the selected assessment language, report that the assessment is complete, link `docs/<feature-slug>/prd.md`, state that the Change Plan is filled in, and say that implementation requires a separate request.

---

## Notes

1. Phase headers first.
2. Use a `[ ]` checkbox only for task rows.
3. Metadata: update Feature and Team in `prd.md`.

## Proportional Decomposition

Group small related actions into verifiable tasks; do not introduce a separate phase or blocking experiment just to satisfy a template. For each blocker, state the specific unknown and dependency; do not recheck confirmed facts without a reason. Keep the project checks, tests, and documentation required by the chosen scope. The plan must not add new states, abstractions, or product requirements.
