---
name: prd-business-questions
description: Step 1 of /prd-assessment. Business clarification — parse input, search first, ask questions with a/b/c options, Nx format. Use when executing Step 1 of the prd-assessment workflow.
---

# PRD Assessment — Step 1: Business Clarification

When running Step 1 of the /prd-assessment pipeline, follow this instruction.

## Intellectual Opponent

Do not accept the user's conclusions as truth. Analyze the arguments and look for contradictions. Provide options a/b/c with reasoning. Objectivity takes precedence over agreement.

---

## Actions

### 0. Resume Check (run first)

If **Resume Mode** is active (the `--resume` flag or automatic detection of an existing `prd.md`):

1. **Read** the existing `prd.md` and extract Goals, User Stories, OQs, and MBQ answers (if saved).
2. **Show a summary** of existing business decisions:

```
## Resume — Step 1: Business Clarification

The current PRD contains:
- Goals: <summary>
- MBQ: <answer status for 1–4 or “not recorded”>
- Open Questions: <list or “none”>

What has changed since the last assessment?
  a) Nothing — reconfirm without changes
  b) Business goals / scope have changed
  c) Technical constraints have changed
  d) Reopen specific questions (provide numbers)
  e) Rerun all of Step 1 from scratch
```

3. Act on the answer:
   - **a** → record the context and proceed to the next step without questions.
   - **b/c** → ask only questions related to the changed area (do not repeat MBQs that are already closed).
   - **d** → show only the specified questions, using previous answer choices as defaults.
   - **e** → run the full Step 1 as for a new assessment (ignore existing answers).

> During resume, **do not** repeat MBQs that are already closed if the user chose a, b, or c — only add or correct them.

---

### 1. Input Check

- **No input:** Prompt the user to describe the feature to assess or attach a draft specification (`@file.md`), and show an example `/prd-assessment Add PDF dashboard export`.
- Do not continue without input.
- **Resume exception:** in Resume Mode, Step 0 replaces Input Check; input is not required.

### 1b. Feature Classification (first, before all other questions)

Ask **one** question — the feature type. The answer determines the limits for Steps 4 and 9.

**FC-1. Feature type:**
- a) `UI-only` — frontend/interface changes only, with no new business logic
- b) `backend` — new logic, API, or DB schema; frontend may also be affected
- c) `integration` — interaction with an external system (third-party service API, webhook, synchronization)
- d) `architecture` — refactoring, data migration, or infrastructure change

**Consequences of the choice:**

| Type | Step 4 depth | Technical-question limit | Required risks |
|------|--------------|--------------------------|----------------|
| `UI-only` | Minimal (entry points + components only) | ≤3 | — |
| `backend` | Standard | ≤7 | Data quality |
| `integration` | Full + external dependencies + **External System Analysis** | ≤10 | Delivery, Third-party, Data quality, Security |
| `architecture` | Full + actual impact on data and contracts | ≤10 | Only decisions needed for the agreed goal |

> If the type is ambiguous, choose the more complex of the two candidates.

---

### 2. Parse

- Extract entities, goals, and scope hints.
- If a file is attached, read it and extract the description.

### 3. Search First

- For each potential question, search `docs/`, `ai_docs/`, and the codebase for an answer.
- **Unanswered only:** show the user only questions whose answers were not found.

### 4. Completeness Block

Before questions, show:

```
## Completeness — Step 1: Business Clarification

| Dimension | Current | Target | Gap |
|-----------|---------|--------|-----|
| Requirements clarity | X% | 100% | [what remains] |

**Remaining:** [1–2 sentences for the user]

---
```

Use the following scale for current percentage:
- 0% — No input
- 25% — Raw text
- 50% — Key entities
- 75% — No critical unknowns
- 100% — All closed

### 5. Questions

- Ask **up to 10 questions** in one batch.
- Give each question options (a, b, c) and briefly explain which is the “best option.”
- **Answer format:** Nx (for example, 2a means option a for question 2).
- **If the user answers “0”:** they did not understand — explain the question and options in more detail.
- **Rank:** most important first.
- **Language:** use simple wording suitable for an intern. Render every prompt and question in the selected assessment language.

### 6. Mandatory Business Questions (always ask, before other topics)

Always ask these questions, regardless of how complete the input is:

**MBQ-1. Deal status:**
- a) Contract/NDA signed — development can be planned
- b) Under negotiation — estimate needed for a proposal
- c) Potential lead, no contract

> ⚠️ If the answer is **c**, show a note that development for an unconfirmed contract risks losing investment. Recommend setting a POC budget, preparing a minimal proposal estimate, or waiting for signing before planning the full Change Plan.

**MBQ-2. Who is responsible for implementing all parts of this feature?**
- a) Entirely our team — no dependencies on external parties
- b) Partly an external party (client, partner, another team) — some work is outside our control
- c) Primarily an external party — we only provide an API/interface

> If the answer is **b or c**, add the Risk: “Delivery depends on a third party; their delay blocks us.”

**MBQ-3. What should happen when the feature is unavailable or an operation fails?**
- a) The user sees an error and can retry manually — nothing breaks
- b) The system retries automatically (retry with backoff) — transparent to the user
- c) The operation is queued and runs later (async) — the user sees an “in progress” status

**MBQ-4. Do users need visibility into operation history or logs?**
- a) Yes — the user sees an action history (when, what, result, who initiated it)
- b) No — a notification at the time of the operation is enough; no history is needed
- c) Administrators only — a technical log without UI for regular users

Check **Prior Art** against the codebase in Step 4; this is not a user question. If an existing mechanism fits the goal, reuse it without separate confirmation. If the user names a specific component, pass its path into the analysis.

> **Prohibition:** Do **not** put MBQ answers, a/b/c options, or the reasoning process in `prd.md`. Only the confirmed decision belongs in the PRD.

---

### 6b. Corner Cases — required review

After the main questions, explicitly ask about each applicable edge-case category. Skip a category only when it is clearly irrelevant to this feature.

| Category | User question | Example |
|----------|---------------|---------|
| **Empty state** | What does the user see when there is no data yet? | Empty list, no uploaded file |
| **Concurrent access** | What happens if two people do the same thing at once? | Booking race condition, duplicate save |
| **Partial failure** | If an operation fails halfway through, is the system consistent? | Client created but no order; file uploaded but no DB record |
| **Large volume** | What if there are far more data/users/records than expected? | 10,000 list items, 100 MB file upload |
| **Permissions** | What if a user without the required permissions attempts the action? | A read-only role clicks “Create” |
| **Repeated execution** | What if the user clicks twice or resends a request? | Double payment, duplicate record |
| **Stale data** | What if data changes while the user is viewing the page? | Item goes out of stock after the form is opened |
| **Cancellation and rollback** | Can the operation be canceled? What is restored? | Confirmed deletion, undo |

For each applicable category, either add a requirement to FR or explicitly put it in Non-Goals.

---

### 7. Example Topics (from cursor-prd-rules)

- Problem/Goal: “What problem does this feature solve?”
- Target User: “Who is the primary user?”
- Core Functionality: “What key actions should a user be able to perform?”
- User Stories: “Provide user stories (As a … I want … so that …).”
- Acceptance Criteria: “What are the key success criteria?”
- Scope/Boundaries: “What should this NOT do?”
- Data Requirements: “What data should be displayed/manipulated?”
- Design/UI: “Are there mockups or UI guidelines?”
- Edge Cases: “What edge cases or error conditions apply?”

### 8. Transition

- **Proceed only** after “ready,” “create the PRD,” “yes,” or “next.”
- Otherwise, wait for answers or clarification.

---

### 9. If the User Asks to “Finish”

- Show a detailed conclusion: decision summary, open questions, and recommendations.
- **If `prd.md` already exists** (after Step 2), add a Conclusion section to `prd.md` using StrReplace.
- **If `prd.md` has not been created yet** (during Step 1), save the conclusion; include it when creating `prd.md` in Step 2.
