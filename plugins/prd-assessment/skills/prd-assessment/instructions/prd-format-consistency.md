---
name: prd-format-consistency
description: Step 7 of /prd-assessment. Format Consistency — compare producer payloads and consumer expectations across shared interfaces.
---

# PRD Assessment — Step 7: Format Consistency

When running Step 7 of the /prd-assessment pipeline, follow this instruction.

## Goal

Catch format drift between multiple producers of one interface and establish a unified contract before finalizing the PRD.

---

## Input

- `codebase-analysis.md` after Step 5/6
- `Execution Surface Matrix`
- `Integration Points — Completeness`

---

## Process

For each interface with multiple producers or a shared consumer:

1. Read each producer's serialization code.
2. List fields, types, and whether each is required/optional.
3. Compare them with consumer expectations.
4. Check for:
   - missing mandatory fields;
   - producer-specific optional fields;
   - silent drops;
   - incompatible naming/typing conventions.
5. Record a unified mandatory contract and parser-specific extensions.

---

## Output

Save this section in `codebase-analysis.md`:

```markdown
## Format Contracts

| Interface | Producer | Mandatory fields | Optional fields | Consumer expectation | Gap? |
|-----------|----------|------------------|-----------------|---------------------|------|
```

If there are discrepancies:
- update FR;
- add test requirements for each producer's format.

---

## Transition

After completing Step 7, proceed to Step 8.
