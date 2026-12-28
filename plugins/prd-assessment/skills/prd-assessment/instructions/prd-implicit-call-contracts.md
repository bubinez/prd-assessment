# Step 4 (5b): Implicit Call Contract Audit

**Goal:** Identify codebase patterns where a particular call is required by convention but **not enforced by the interface** (the type, decorator, or base class does not enforce it). Document the contract explicitly so implementation and review can rely on it.

**Applies when:**
- The feature adds a new component (task, service, method) to a pipeline where an implicit call contract already applies.
- The PRD includes phrases such as “follow existing tasks,” “like the other classifiers,” or “reuse the pattern.” These signal that a pattern exists but may not be documented.
- The feature changes execution branches of an existing component that has mandatory side-effect calls.

---

## What Is an Implicit Call Contract?

An Implicit Call Contract is an agreement that, under a specific condition, **a particular call must be made explicitly**. Static analysis and types do not detect a violation; it is detected only at runtime or through an integration test.

**Pattern examples:**

| Pattern | Required call | What is lost if omitted |
|---------|---------------|-------------------------|
| Celery pipeline with finalization | `finalize_classification(id, result)` before `return` | DB records are not created; status is not updated |
| Django ORM — update a record | `.save()` instead of `.objects.update()` | `post_save` signals do not fire |
| Django transaction | explicit exit from `atomic()` or `commit()` | data is not saved when an exception occurs |
| Notification pipeline | `send_notification()` in the success branch | user does not receive a notification |
| Audit / traceback | `update_classification_traceback()` in every branch | tracing is lost for a particular path |
| Cache invalidation | `cache.delete(key)` after writing to DB | cache is stale; client reads old data |

**Key failure signal:** a developer writes logically correct code (`return result_dict` with the correct status), all unit tests for the return value pass, but the DB side effect is missing because the explicit call was forgotten.

---

## Process

### 1. Find active implicit contracts in the codebase

Grep existing implementations of the pattern:
- Find all equivalents of the new component (for example, other Celery tasks in the pipeline).
- For each one, read the function body and list which calls are made before `return` in each branch.
- Ask: “What would silently break if this call were removed?”

### 2. Create a table for each identified contract

```
| Execution branch | Condition | Required call | Must the call happen? | Expected side effect |
|------------------|-----------|---------------|-----------------------|----------------------|
| final status     | confidence >= threshold | finalize_classification(id, result) | ✅ explicitly before return | VacancyClassifier created, status updated |
| pass onward      | confidence < threshold  | apply_async only | ❌ finalization not needed | — |
| model error      | MLModelNotAvailableError | apply_async only | ❌ finalization not needed | — |
```

### 3. Compare against FRs in the PRD

For every branch with a required call, find the corresponding FR and check:
- Does the AC describe the specific **side effect** (which DB record is created, which field is updated)?
- Or does the AC describe only a high-level outcome (“the task finalizes the vacancy”) that could be implemented without the explicit call?

If the AC is not specific enough, add/clarify an FR: “`X()` is called explicitly before `return`; [record] is created in the DB; [field] is set to [Y].”

### 4. Record in codebase-analysis.md

Add an `## Implicit Call Contracts` section with the table from item 2 and a description of each pattern:

```markdown
## Implicit Call Contracts

### [Pattern name]

**Contract:** [what must be called, under which condition]
**Violation:** [what is lost if the call is omitted]
**Existing implementations:** [files and functions to compare]

| Branch | Condition | Required call | Needed? | Side effect |
|--------|-----------|---------------|---------|-------------|
| ...    | ...       | ...           | ✅/❌   | ...         |
```

---

## Checklist

- [ ] Found every active implicit contract for patterns extended by the feature
- [ ] Created a branch table for each contract
- [ ] FRs in the PRD contain an explicit side-effect assertion for every final branch (not just a return value)
- [ ] Added an `## Implicit Call Contracts` section to codebase-analysis.md
