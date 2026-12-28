---
name: prd-technical-questions
description: Step 9 of /prd-assessment. Technical questions with Business reference binding; a/b/c options; Tier 1 first. Use when executing Step 9 of the prd-assessment workflow.
---

# PRD Assessment — Step 9: Technical Questions

When running Step 9 of the /prd-assessment pipeline, follow this instruction.

## Binding Rule (§5.1)

**Every technical question MUST cite:** a Goal ID, AC, or User Story. Do not ask a question without a reference.

## Reject Rule (§5.6)

Do not ask generic technical questions (“REST vs GraphQL,” “which ORM”) without a direct connection to a specific AC/Goal.

## Verify-First Rule

If the answer can be found in code, tests, docstrings, or project documentation, **do not** ask the user. Instead, record `covered by [file/module/doc]` or include the fact in codebase context.

## Decision-Gated Rule

Step 9 pauses for the user only for **real decisions**, not for a ceremonial transition.

Rules:
- if Verify-first closes all decisions locally, ask the user no questions and automatically hand off to Step 10;
- if a user decision is still needed, present all questions in one batch (`Decision Packet`), not as a series of micro-pauses;
- formal questions such as “ready?”, “shall we continue?”, or “any more questions?” are prohibited.

---

## Input

- Business PRD (`prd.md`)
- Codebase analysis (`codebase-analysis.md`)

---

## Actions

### 1. Coverage Check

Before output, for every critical AC check whether there is a technical decision:
- **If not** → “AC-X: no decisions needed, covered by [file/module].”
- Show this before the question block.

### 1a. Source of Truth / Convergence Check (required when applicable)

If the feature changes a status, relationship, or other state that exists in more than one subsystem:
- identify the **source of truth**;
- identify who triggers side effects;
- identify how **convergence** is achieved after temporary desynchronization;
- ask the user only about what could not be confirmed locally.

### 1b. Payload / Response Contract Check (required for UI/API flows)

If the feature includes a frontend ↔ backend or service ↔ service contract:
- record the exact **request envelope**;
- record the **success/error response**;
- record how `id` is propagated after the create path;
- record who is responsible for validation / whitelist / ownership checks.

If any item remains ambiguous, it is a Tier 1 question.

### 1c. Symmetry Check (required for paired actions)

If the feature contains mirrored actions (`like/dislike`, `add/remove`, `publish/unpublish`, etc.):
- compare payload, auth, response, side effects, tests, and docs;
- classify each asymmetry as intentional / existing behavior / goal-relevant gap;
- record intentional asymmetries explicitly in the PRD;
- existing behavior alone does not create a compatibility requirement; a goal-relevant gap becomes a Tier 1 question only if it cannot be resolved from code or an explicit goal.

### 2. Output Format (§5.2)

| # | Business reference | Technical question | Codebase context |
|---|--------------------|-------------------|------------------|
| 1 | AC-3 (Export PDF) | Use existing pdf-utils or add a library? | lib/pdf-utils.ts exists |
| 2 | User Story 1 (Dashboard <5s) | Cache strategy for Linear API? | No caching in linear-api.js |

- Give each question options (a, b, c) with reasoning.
- **Answer:** 1a, 2b, etc. Ask in batches of up to 10.

### 2a. Decision Packet

If user questions are genuinely needed, present them as one package:
- brief `Completeness` summary;
- list of decisions that cannot be confirmed locally;
- `a/b/c` options with a recommendation;
- explicit note that the workflow continues automatically after the answers.

### 3. Prioritization (Tier)

- **Tier 1:** scope/AC-blocking — first; max 5–7 per batch.
  - **Main Scenario — required question** if `codebase-analysis.md` shows that the most common product path is counterintuitive or was previously misdescribed as a fallback/edge case. Explicitly record the main scenario.
  - **Payload/response contract — required question** if the request envelope, success/error response, or ID propagation is not explicitly established yet.
  - **Source of truth / convergence — required question** if it could not be proven locally which system is primary and how external state converges after a temporary failure.
- **Tier 2:** UX, performance, integrations.
  - **Performance — required question** if approved FRs include backfill or a bulk migration and analysis confirms large volume: clarify the method, operation order, and acceptable downtime. Do not introduce backfill as a consequence of a new lookup or table.
  - **Inclusion invariant** — ask only if a registry is part of the approved goal and the filter cannot be derived from code or the data contract. Do not turn table creation into a requirement to load old records.
- **Tier 3:** Infrastructure (optional).

If there are more questions, ask the next batch after receiving answers.

### 4. Completeness Block

Before questions:

```
## Completeness — Step 9: Technical Questions

| Dimension | Current | Target | Gap |
|-----------|---------|--------|-----|
| Technical questions | X% | 100% | [what remains] |

**Remaining:** [1–2 sentences]

---
```

### 5. Output: Chat, Not PRD

- **Show questions in chat** (dialog mode); the user sees and answers them there.
- **Do not add** a “8.1 Technical Questions” section to `prd.md` or create any other dialogue artifacts.
- In Step 10, put decisions from the answers **in the existing PRD sections where they belong**, not in a new section.

### 6. Cleanup Check (required before Step 10)

After receiving all answers and before moving to Step 10:

1. Open `prd.md`.
2. Find and **remove** the “8.1 Technical Questions” section, “Step 5” used as a heading, and tables with the `# | Business reference | Technical question` format.
3. Check whether a “Technical Considerations” block with a separate decision table (`| Decision | Details |`) exists at the end of the file. If so, distribute each row into the relevant FR/User Story and remove the table.

> Rule: `prd.md` is a specification, not a session log. Each decision belongs inside the requirement it relates to.

### 7. Integrate Decisions in Place

Every technical decision from Step 5 **must be added to the FR or section it concerns**:

- Storage structure decision → clarify the specific FR (for example: “FR-2: TRA performs an upsert using the `client_external_ids` table (clientId, source, externalId)”).
- Authentication decision → clarify the FR about configuration/security.
- API format decision → include it in the FR about the endpoint.
- A decision unrelated to any FR (cross-platform, infrastructure) → only in this case, put it in **Technical Considerations** (briefly, 1–3 lines).

**Prohibited:** creating Technical Considerations as a dump of all decisions.

### 8. Transition

- If questions were asked, after receiving answers run Cleanup Check (§6), integrate decisions (§7), and automatically proceed to Step 10.
- If no user questions were asked, run Cleanup Check (§6), integrate decisions (§7), and automatically proceed to Step 10.

---

## Intellectual Opponent

Check the logic of technical decisions. If an option conflicts with an AC, explain that in the reasoning.

## Simplicity Check Before Questions

For every material architecture decision and blocker, check a simpler option and reuse. Use facts confirmed by the user only to the extent they are established; separately check only unknowns needed for implementation or required by project rules. Make unambiguous decisions independently; ask only about a real choice in behavior or risk.
