---
name: analyze-error
description: Use when the user explicitly asks for `/analyze-error` or asks to run the JM4 error analysis workflow in Codex.
---

# Analyze Error

This plugin skill is the Codex-facing entry point for the JM4 error-analysis flow.

## What to do

1. Read `.agents/workflows/error.md`.
2. Follow that workflow as the source of truth for execution.
3. Treat logs, tracebacks, failing tests, URLs, commands, and other diagnostic artifacts as the primary input.
4. Do not move into fixing code until the user explicitly allows that transition.

## Project mapping

- Claude command: `.claude/commands/analyze-error.md`
- Project workflow: `.agents/workflows/error.md`

## Notes

- This is a Codex plugin/skill wrapper, not a built-in global slash command.
- Prefer the existing project workflow and rules over inventing a parallel implementation.
