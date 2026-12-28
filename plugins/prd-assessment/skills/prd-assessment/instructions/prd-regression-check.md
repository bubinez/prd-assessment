---
name: prd-regression-check
description: Step 8 of /prd-assessment. Refactoring Regression Check — compare old and new paths to preserve required side-effects and contracts.
---

# PRD Assessment — Step 8: Refactoring Regression Check

When running Step 8 of the /prd-assessment pipeline, follow this instruction.

## Goal

Prevent the new path from implementing only the “main idea” while losing fields, side effects, signals, calls, cache invalidation, or previously required side effects.

---

## Input

- `prd.md`
- `codebase-analysis.md`
- `Execution Surface Matrix`

---

## When This Step Is Required

- Feature Classification = `architecture`
- The PRD describes replacing an old mechanism with a new one
- Logic is moved between modules / processes / tasks
- An inline path is replaced with a task/service/wrapper path
- A shared helper / shared task gets new routing / urgency split

---

## Process

1. Find the old path.
2. Find the proposed/new path.
3. Build a diff of:
   - fields;
   - side effects;
   - callbacks;
   - queue/worker routing;
   - logging / audit;
   - docs / test expectations.
4. Classify each loss as:
   - intentional;
   - accidental;
   - unknown.
5. Turn every accidental / unknown loss into:
   - an FR;
   - a regression test;
   - or an OQ with an owner and deadline.

---

## Output

Save this section in `codebase-analysis.md`:

```markdown
## Refactoring Regression Diff

| Surface | Old path | New path | Loss? | Intentional? | What must be added |
|---------|----------|----------|-------|--------------|--------------------|
```

---

## Transition

After completing Step 8, proceed to Step 9.
