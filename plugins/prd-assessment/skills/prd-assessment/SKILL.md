---
name: prd-assessment
description: >
  Creates a PRD and decomposes a feature by clarifying requirements,
  analyzing the codebase, and preparing a change plan. Use when the user asks
  to create a PRD, decompose a feature, turn a draft feature spec into a PRD,
  break a feature into implementation tasks, invokes /prd-assessment or
  /create-prd, or attaches a draft spec for decomposition. Do NOT use for
  simple brainstorming, isolated code review, one-off implementation
  questions, or generic architecture advice without a PRD or decomposition
  request.
---

# PRD Assessment

When the user asks to **create a PRD**, **decompose a feature**, or **clarify a feature specification**, run the `/prd-assessment` pipeline and proceed through it in order.

This skill is a thin router. The complete behavior, step order, resume logic, checkpoints, and result are defined in [prd-assessment.md](workflows/prd-assessment.md). If this skill and the workflow differ, follow the workflow.

## Language

The skill and its supporting instructions are written in English. For each assessment, use the language of the user's latest substantive request for all communication and assessment documents. If the request is too short to identify a language, infer it from the supplied draft. An explicit `--lang` option overrides detection. Ask one brief question only when the language remains ambiguous. Keep the selected language across the PRD, analysis, plans, questions, summaries, and status updates; preserve code identifiers and proper names. If a resumed assessment continues in a different language, update the assessment documents being edited to that language.

## Triggers

- `/prd-assessment [description]`
- `/create-prd [description]` — the same pipeline, not a direct draft
- “Decompose this feature …”
- “Create a PRD for …”
- “Break this feature into tasks …”
- A draft feature specification is attached with a request to decompose it

## Do not use

- For open-ended brainstorming without a PRD or decomposition request
- For a focused code review
- For a one-off implementation or architecture question without PRD preparation
- For general product discussions that do not require a final artifact

## How to work

- Follow [prd-assessment.md](workflows/prd-assessment.md) in this skill directory.
- When the user invokes `/create-prd`, use the same pipeline as `/prd-assessment`.
- Treat an attached draft specification as pipeline input, not as a finished PRD.
- **No product fallbacks:** if the selected primary path is unavailable, fails, or does not cover the data, the PRD must describe a visible error or partial/unsupported result and block dependent operations while preserving the last confirmed state. Do not add automatic substitution with another API, source, connector, filter, or a full reread. Alternatives may be investigated separately, but must not be included as automatic fallbacks.
- If the user explicitly invokes `/prd-assessment` or `/create-prd`, run the subagent-backed pipeline:
  - `Step 4` through `prd_explorer`
  - `Step 11` through `prd_self_reviewer`
  - `Step 12` through `prd_devils_advocate`
  - `Step 14` through `prd_decomposer`
- Do not treat these steps as complete without a result from the corresponding subagent.

## Result

The workflow file, not this skill, defines the final result.
