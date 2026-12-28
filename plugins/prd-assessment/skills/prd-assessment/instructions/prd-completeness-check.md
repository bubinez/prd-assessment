---
name: prd-completeness-check
description: Step 5 of /prd-assessment. Completeness Check — inventory all integration points, adjacent flows, execution surfaces, and unresolved analytical gaps before moving to technical questions.
---

# PRD Assessment — Step 5: Completeness Check

When running Step 5 of the /prd-assessment pipeline, follow this instruction.

## Goal

Prevent the PRD from starting to “freeze” before neighboring paths, mixed-use tasks, queues, workers, callback scenarios, or background calls emerge one at a time too late.

Step 5 checks completeness only for the agreed goal: relevant shared paths, formats, and possible regressions. A neighboring scenario does not become a new requirement by itself.

---

## Input

- Current `prd.md`
- Current `codebase-analysis.md`
- Feature Classification

---

## Required Step Artifacts

### 1. Execution Surface Matrix

For each main path and every adjacent user-facing or runtime-significant path, assemble a table:

| Trigger | Scenario | Call site / entry point | Task / wrapper | Queue / topic / route | Worker / process | Urgency | Side effects | Docs / tests owner |
|---------|----------|-------------------------|----------------|-----------------------|------------------|---------|--------------|--------------------|

Rules:
- Cover not only the “main happy path,” but also adjacent flows that use the same runtime surface.
- If the same task can be called both urgently and in the background, use **two separate rows**.
- If a queue/worker/process is not confirmed locally, mark it as a gap instead of guessing.
- For `integration` / `architecture`, absence of this matrix means the step is incomplete.

### 2. Analytical Debt Register

Collect every unresolved analytical follow-up in a separate table:

| ID | Follow-up / unknown | Why it matters | Blocks this step? | Must close by step | How it will be resolved |
|----|---------------------|----------------|-------------------|--------------------|-------------------------|

Rules:
- Informal follow-ups such as “I can look at it later if you want” are prohibited.
- Every found follow-up must become one of:
  - a blocker for the current step;
  - an explicit input to the next step;
  - or a deliberate `OQ` / `Risk`.

### 3. Integration Points — Completeness

For every external interface / queue / API / callback surface:
- find all producers;
- find all consumers;
- find every data transformation along the path;
- find all adjacent flows that use the same task / queue / helper / wrapper.

Record the result in the `## Integration Points — Completeness` section of `codebase-analysis.md`.

### 4. Adjacent Flow Audit

Required for `backend`, `integration`, and `architecture` when the feature touches:
- queues;
- Celery / background jobs;
- callbacks / bot flows;
- mixed-use helpers;
- shared tasks / wrappers;
- source-of-truth state in multiple places.

Answer:
- Which adjacent scenarios use the same runtime surface?
- Which of them do users perceive as UX-critical?
- Which use “the same mechanism, but with different urgency”?
- What currently **looks incorrectly out of scope** even though it depends on the same tasks / queues / workers?

### 5. Negative Search Ledger

The step is not complete until the agent shows not only what was found but also what was **specifically searched for and not found**.

Minimum format:

| What was checked | How it was checked | What was expected | Result |
|------------------|-------------------|-------------------|--------|

Examples:
- mirror flow for the same task;
- sibling callback/update path;
- agent/onboarding/preview call site;
- a separate first hop before a dedicated worker;
- an alternative writer/consumer of the same state.

---

## Process

### 1. Inventory First

For every interface / queue / callback / endpoint:
- grep writers;
- grep readers;
- grep wrapper/task names;
- grep queue / route / topic / endpoint strings;
- record all call sites found.

### 1a. First-Hop Rule

If a user-facing or UX-critical chain has multiple hops:
- explicitly separate the **first hop** from downstream hops;
- a dedicated queue/worker only on a downstream hop does **not** count as sufficient isolation;
- do not close the step until it is confirmed where starvation could happen before entering the dedicated contour.

### 1b. Mixed-Use Search

For every found task / helper / wrapper / endpoint that participates in the agreed goal or uses the same data/state, check whether it is used for different product intents:
- `interactive`
- `background`
- `periodic`
- `agent`
- `preview`
- `healing / sync` (only when directly in the goal or affecting the same data)

If so, use separate rows in the `Execution Surface Matrix` instead of one general description.

### 1c. Mirror / Sibling Audit

If a specific path is found, the agent must check:
- mirror action (`prepare/send`, `like/dislike`, `create/delete`, `preview/auto`);
- sibling path using the same queue / worker / helper;
- polling / callback / status-update path around the same scenario.

No findings are acceptable, but record that result in the `Negative Search Ledger`.

### 2. Surface Grouping

Group rows by shared runtime surface, not only by “task type”:
- shared queue;
- shared worker;
- shared helper;
- shared callback/update path;
- shared configuration source of truth.

### 3. Urgency Split

If one mechanism serves different product intents within the feature scope:
- interactive / UX-critical;
- background / periodic;
- migration / healing (only if migration or repair is directly in scope);

record the distinction explicitly.

### 4. Completeness Gate

Before completing the step, the agent must explicitly answer:
- are all main paths listed?
- are all adjacent paths listed?
- is there a mixed-use task / helper / queue?
- are there unresolved analytical follow-ups?
- are first hop and downstream hops listed for each multi-hop chain?
- is the `Negative Search Ledger` provided for adjacent and mirror paths?

If any answer is “not sure,” do not consider the step complete without recording the issue in the `Analytical Debt Register`.

---

## Output

Save in `codebase-analysis.md`:

```markdown
## Execution Surface Matrix
[table]

## Integration Points — Completeness
[producer/consumer graph, adjacent flows, mixed-use surfaces]

## Negative Search Ledger
[what was checked and excluded]

## Analytical Debt Register
[table]
```

---

## Scope / Rewind Checkpoint

After the step, show a checkpoint **only if** a decision about expanding scope is genuinely needed. If the picture is complete and there are no new scope-level decisions, proceed automatically to Step 6.

```markdown
## Completeness Checkpoint (Step 5)

The completeness check found:
- [new adjacent flows / mixed-use surfaces / analytical debts]

This requires:
- a) Return to Step 2 and expand / rewrite Goals / FR
- b) Continue to Step 6 because the picture is sufficiently complete
```

Rule:
- new `main scenario`;
- new `adjacent path`;
- new `mixed-use task`;
- new runtime source-of-truth conflict

= automatic candidate for returning to Step 2.

---

## Guard Rails

- Do not consider the step complete only because “the main scenario is understood.”
- Do not hide adjacent scenarios as “out of scope” if they use the same runtime surface.
- Do not ask the user questions that can be checked locally with grep/read.
- If the feature touches a shared async surface but `Execution Surface Matrix` is not filled in, proceeding to Step 6 is prohibited.
- If a dedicated worker is found only at a downstream hop and the first hop was not checked separately, the step is incomplete.
- If `Negative Search Ledger` is absent, the step is incomplete.

## Completeness Without Scope Expansion

Inventory neighboring paths to find impact and regressions, not to automatically add features. Evaluate every proposed handling based on its concrete likelihood and consequence; if there is no material impact, record it as inapplicable or as a limitation instead of creating a new FR, blocker, or subsystem. Follow the user's explicit scope and project rules.
