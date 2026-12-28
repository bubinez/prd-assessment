---
name: prd-existing-data-impact
description: Step 6 of /prd-assessment. Check how the approved change affects data already stored by the application.
---

# PRD Assessment — Step 6: Existing Data Impact

Check only how the approved feature affects data that has already been saved. This step is not for a general search for old records, data repair, or planning support for previous versions.

## When to run

- If the feature does not change the reading, writing, or meaning of saved data, record “Existing data impact: none” in codebase-analysis.md and finish the step.
- If it does change them, investigate only the affected model/format and actual read/write locations.

Do not require a production query, exact count, or separate SQL unless it affects the decision. Use a local read-only query only when it is available and useful for the approved goal.

## Compatibility rule

Old formats and states, backward compatibility, dual read/write, backfill, healing, batch repair, and data migration are out of scope by default. Do not add them because they “might be useful,” and do not ask the user whether legacy support is needed.

Add old-data support only at the user's direct request or when a verified mandatory constraint is needed to achieve the agreed goal. The fact that new logic will stop reading an old record is not enough to require fixing it. Escalate only when there is a specific conflict with an explicit goal or constraint; state the affected path and consequence.

## Result

Add a short Existing Data Impact section to codebase-analysis.md:

- none, if saved data is unaffected; or
- a table: Data | Current semantics | Target semantics | Required change for the affected population.

Do not propose healing, backfill, or data migration without the basis described above. Change FR and the Change Plan only when directly needed for the goal or a verified constraint.

## Transition

Finish Step 6 after recording the result. Do not create a user question just to choose whether to support legacy; proceed to Step 7.
