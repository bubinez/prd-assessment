---
name: docs
description: Documentation generation. Use when creating README files, docstrings, API docs, or onboarding materials.
---

# Docs

Documentation standards and templates.

## Docstrings / JSDoc

```
/**
 * Brief description.
 * @param {Type} name - description
 * @returns {Type} description
 * @example
 * fn(arg) // => result
 */
```

## README sections

- **Installation** — how to install and run
- **Usage** — primary scenarios
- **API** — link to detailed documentation or a brief overview

## Where to document according to the workflow

| Workflow | Scope documenter | Paths |
|----------|------------------|-------|
| **scaffold, implement** | docstrings, README section, API description | Locally in code and project. Do not create `ai_docs/`. |
| **feature** | Plan, final report | Plan → `ai_docs/develop/plans`, report → `ai_docs/develop/reports` (from config.json). |

For artifacts created during PRD assessment, use the language selected for that assessment, including documentation updates and the PRD itself. Preserve code identifiers, API names, and proper names.

## Final report (workflow-feature)

- What was implemented (list of components/modules)
- Structure (where things are)
- How to use it (examples)
- What to test (key scenarios)
