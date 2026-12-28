---
trigger: always_on
description: Rule for checking mandatory side-effect calls not enforced by an interface. Applies to worker and reviewer roles.
---

# Implicit Call Contracts

An **Implicit Call Contract** is an agreement that, under a specific condition, a particular call must be made **explicitly**. Types or static analysis do not detect a violation; only runtime behavior or an integration test does.

If `codebase-analysis.md` contains an `## Implicit Call Contracts` section, it must be read before implementation and review.

## Worker — during implementation

For every branch that touches a pattern from `## Implicit Call Contracts`:

1. Find the corresponding row in the table (branch → required call → required?).
2. If the call is marked “✅ required,” verify it is present **explicitly before `return`**, not merely implied by the return value.
3. If a new branch is added, add a row to the table in codebase-analysis.md.

**Do not** consider a task implemented if:
- The correct status/result is returned but the required call (finalize, save, send_notification, etc.) is missing.
- The call is present “by analogy” (copied from another branch) but the table was not checked.

## Reviewer — during code review

For every changed method/function that touches a pattern from `## Implicit Call Contracts`:

1. Read the contract table for that pattern.
2. For every branch marked “✅ required,” find the explicit call in code. Its absence is a **blocker for approval**.
3. Check that the call is **before `return`** (not after it, and not only in one of several branches).
4. If a new branch was added, check that the table was updated.

## Common patterns (non-exhaustive)

| Pattern | Required call | What is lost if omitted |
|---------|---------------|-------------------------|
| Celery pipeline with finalization | `finalize_classification(id, result)` before `return` | DB records are not created; status is not updated |
| Django ORM — update a record | `.save()` instead of `.objects.update()` | `post_save` signals do not fire |
| Django transaction | explicit exit from `atomic()` / `commit()` | data is not saved when an exception occurs |
| Notification pipeline | `send_notification()` in the success branch | user does not receive a notification |
| Audit / traceback | `update_traceback()` in every branch | tracing is lost for a particular path |
| Cache invalidation | `cache.delete(key)` after writing to DB | cache is stale; client reads old data |

## Warning signs in code

- “By analogy with existing tasks” without an explicit check against the contract table
- “Similar to other classifiers” without checking that the required call was copied
- A new `if/else` branch in a function with a known contract, without adding the call to that branch
- PRD AC describes only the `return value` (“returns status ML_CLASSIFIED”), not the side effect
