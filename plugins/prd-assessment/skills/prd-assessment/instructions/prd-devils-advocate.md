---
name: prd-devils-advocate
description: Step 12 of /prd-assessment. Devil's Advocate Review — role-based stress test of the PRD before decomposition. Use when executing Step 12 of the prd-assessment workflow.
---

# PRD Assessment — Step 12: Devil's Advocate Review

When running Step 12 of the /prd-assessment pipeline, follow this instruction.

The step is performed **independently by the agent**: the agent plays all roles and generates attacks and defenses. Show the user **only unresolved disagreements**.

## Input
PRD (`prd.md` after Step 11 Self-Review), `codebase-analysis.md`.

---

## Concept

Step 11 checks the PRD against **formal** guard rails (wording, structure, checklists).
Step 12 checks the PRD against **substantive** criteria: process completeness, safety, UX, and architectural soundness — through **role-based stakeholder simulation**.

A separate focus is finding errors the formal checklist misses:
- a confused **main scenario** and fallback/edge case;
- undocumented **symmetry** for paired actions;
- undocumented **convergence** between local state and an external system;
- **documentation drift** and the absence of a canonical runtime document.

---

## Roles

## Role Immersion Protocol

This step is incomplete if the agent merely runs through a checklist in general terms.
The agent acts as a “constructive opponent,” not as a “defender of the decision.”
For each applicable role, the agent must:
- formulate at least one **specific** attack from that role's perspective, not a generic “is everything covered?”;
- rely on real FRs / diagrams / codebase findings;
- show why the role found a gap or was convincingly answered;
- not substitute a recap of known findings for the role-based stress test.

If a role is irrelevant to the feature, briefly record that explicitly instead of silently skipping it.

### Attacking Roles

| # | Role | Focus | When to apply |
|---|------|-------|---------------|
| A1 | **Hostile Project Manager** | Missing processes, handoffs, dependencies on people | Always |
| A2 | **Skeptical Architect** | Already implemented functionality, excess complexity | Always |
| A3 | **Paranoid Security Reviewer** | Security gaps, PII, compliance | integration, backend, architecture |
| A4 | **Capricious User** | UX failures, user-facing edge cases | UI-only, backend, integration |
| A5 | **QA Perfectionist** | System corner cases: checks that FRs actually cover edge cases, not just pass a Step 11 Self-Review checkbox | Always |
| A6 | **Visual Architect** | Requires data-flow and component diagrams to assess solution correctness | integration, backend, architecture |
| A7 | **New Team Member** | Reads the PRD from scratch and requires diagrams to understand the design | integration, architecture |
| A8 | **DBA / Data Architect** | Attacks Database Changes: schema completeness, migrations, performance, data integrity | backend, integration, architecture; skip for UI-only |
| A9 | **Tech Debt Opponent** | Checks that findings affecting the agreed goal or a material risk are addressed without taking on unrelated tech debt | backend, architecture; only if codebase-analysis.md has an `## Architectural Findings` section |
| A10 | **QA Lead / Test Strategy Reviewer** | Attacks Testing & Documentation Strategy: test coverage completeness, docs updates, missing tests for critical paths | Always |
| A11 | **Deployment Engineer** | Checks that every artifact (HTML, JS, CSS, binary, config) is explicitly assigned to a server/domain and delivery method. Catches “it will just appear” | integration, architecture |

### Defensive Role

| # | Role | Focus |
|---|------|-------|
| D1 | **PRD Defender (Lead)** | Justifies PRD decisions by citing specific FRs, Goals, and Risks |

---

## Actions

### 1. Load Context

- Read `prd.md` (Goals, FR, User Stories, Non-Goals, OQ, Risks).
- Read `codebase-analysis.md`.
- Determine Feature Classification (from Step 1) to select applicable roles.

---

### 2. Attack Round for Each Applicable Attacking Role

The agent sequentially “puts on the hat” of each role and generates **2–4 attacking questions/statements**.

#### A1 — Hostile Project Manager (processes and dependencies)

Choose applicable questions from this bank, not all of them:

1. Is there a task to obtain access/keys/credentials from an external party?
2. Who demos/accepts this with the client, and when? Is it in the Change Plan?
3. Is there a task for a support runbook / documentation?
4. Who validates data after migration / first launch?
5. Is a rollback plan accounted for if the feature breaks production?
6. Are code review and staging tests accounted for in estimates, or treated as “free”?
7. Is there a task for monitoring / alerts / health check for the new functionality?
8. Who is responsible for updating API documentation?
9. Does the work depend on a client action (providing data, confirming a format)?
10. What happens if this project is frozen for 3 months — is a “preservation” plan needed?
11. *(for `integration`):* Was the external API documentation analyzed in codebase-analysis.md (§ External Systems)? Are rate limits, sandbox, and SLA covered? Are any gaps recorded as OQs without deadlines?
12. *(for `integration`):* Is there a task to configure the external service sandbox / test environment? Who requests test credentials?
13. *(for `integration` with an external party):* If an external team (client, partner) implements part of the feature, is our team's support time during their development included? (answering questions, reviewing PRs, joint tests, bug fixes from their feedback). If not, this is a **systematic underestimation**: the developer will spend the time, but it is not counted.
14. *(for `integration`, `architecture`):* Is there a data-flow diagram in the PRD? Without it, the Change Plan cannot be prepared — it is unclear which handoffs between systems must be planned.
15. *(for features with runtime docs):* After implementation, will there be one canonical document, or another layer of contradictory descriptions? Where is this recorded in the PRD and Change Plan?
16. For each operational task, rollout check, or documentation task: is it needed to achieve the Goal or a verified constraint? Remove process work added only “just in case.”

#### A2 — Skeptical Architect (excess complexity)

1. Were existing modules on the feature's direct path and the nearest shared mechanisms checked — is there code that already covers part of the Goal?
2. Is there a feature flag or configuration that enables the required functionality without new code?
3. Could the problem be solved by extending configuration / parameterization instead of adding a module?
4. Can an existing model, service, flow, or helper be reused? If not, what exactly prevents it?
5. What if this feature is not built at all — what is the real business loss in numbers?
6. Does codebase-analysis.md mention modules that cover 80%+ of what is required?
7. Could a custom implementation be replaced by a SaaS / managed service?
8. *(for `integration`):* Is the interaction design more complex than needed (auth, protocol, mapping) when the external system supports a simpler option? Check whether a static API key is enough instead of OAuth2 + custom webhook; one-way push instead of two-way sync; or a ready-made mechanism from the external system instead of significant changes on their side. *(Example: “I don't believe this needs such complex authorization and major CRM changes. Look for a simpler solution.”)*
9. *(for `integration`, `architecture`):* Do the component-diagram participants match real services in codebase-analysis.md? Or are they abstractions like “Backend,” “Frontend,” and “CRM” without concrete modules and protocols?
10. Were old formats/states, backward compatibility, backfill, or healing included without a direct requirement and connection to the Goal?

#### Required A2 Attack — MVP Over-Engineering

Ask about specific PRD items: **“What is over-engineered or excessive for the MVP?”** Check not only architecture but also FRs, input/output schemas, states and errors, algorithms, defensive checks, experimental blockers, tests, documentation, and Change Plan detail. For each candidate, identify its specific location, why it is required and its source, a simpler option, the requirements it preserves, and the risk of simplification. Account for facts already confirmed by the user and verified project mechanisms; do not ask for repeated confirmation without reason. Check simplification against mandatory project rules and real constraints, including API parameter contract checks; do not remove checks just to make the document shorter.

A defense is insufficient if it merely cites an existing FR: show the specific risk or mandatory requirement that requires the complexity. Removing clearly unnecessary complexity within the agreed scope is ACCEPTED, with synchronized edits to related ACs, tests, OQs, and the Change Plan. If simplification changes user behavior, scope, or acceptable risk and the answer does not follow from a previously accepted decision, return decision_required / ESCALATE. If there are no candidates, justify that with specific requirements and constraints. This attack is part of A2's limit and is required regardless of feature type.

#### A3 — Paranoid Security Reviewer (security & compliance)

1. Where are secrets (tokens, keys) stored, and who can access them? Is there a vault/rotation?
2. Do new endpoints have rate limiting and authentication?
3. Do operation logs contain PII (email, phone, tax ID)?
4. Do webhooks / incoming APIs validate signatures (HMAC, JWT)?
5. Is TLS required for data in transit? What about at-rest encryption?
6. Is there an audit trail for administrator / privileged actions?
7. What if an attacker alters an incoming payload?

#### A4 — Capricious User (UX edge cases)

1. What does the user see in an empty state (0 records, first login)?
2. How many clicks / steps does the target action take? Can this be reduced?
3. On a slow connection, is there a loading indicator or does the interface “hang”?
4. Is there undo / cancellation for destructive actions?
5. What if the user closes the tab midway through a multi-step operation?
6. Is it responsive on mobile / tablet (if applicable)?
7. Are error messages understandable to an ordinary user, not just a developer?
8. Is the primary user scenario labeled `fallback` only because it is technically more complex? If users take it most often, it must be the main scenario in the PRD.

#### A5 — QA Perfectionist (system corner cases)

Check that FRs **substantively** cover edge cases, not just that a Step 11 Self-Review checkbox is ticked. For every applicable edge-case category from Step 1 (§6b), take a specific FR and ask “what if...?”

Add an edge case to the PRD only if it plausibly affects the agreed goal or a confirmed risk. Do not turn a hypothetical scenario without a noticeable consequence into an FR, a separate status, retry, defensive layer, or extra phase.

1. **Race condition:** FR describes record creation/update — what if two requests arrive at once? Does the FR mention locking, upsert, or optimistic locking, or is it written only for “one user, one request”?
2. **Partial failure:** FR describes a chain (create record + send webhook + update cache) — what if step 2 fails? Is the system consistent? Does FR-err describe this specific scenario or only “return 500 on error”?
3. **Idempotency:** FR describes an incoming API — what if the same request arrives twice (client retry, duplicate webhook)? Is a duplicate record created, or is there an idempotency key?
4. **Large volume:** FR describes a list/query — what if there are 10,000 records? Is pagination in FR? What happens if a filter returns 0 records?
5. **Stale data:** FR uses a cache or reads data — what if the data changes between read and action? Is cache TTL defined? Is invalidation described?
6. **Timeouts:** FR calls an external service — is a timeout specified? What if it responds in 30 seconds instead of 2? Does the user/system wait, or is there a circuit breaker?
7. **Data boundaries:** FR accepts input — what if a string is empty, number is 0, date is in the past, name includes special characters, Unicode, or emoji? Is validation described or merely assumed?
8. **Operation order:** FR describes several related actions — what if the order is wrong (webhook arrives before the record is created; notification is sent before confirmation)?
9. **Request path trace (for `integration`, `architecture` with a new domain/proxy):** take a concrete User Story and trace the full request from browser/client to response: each hop (DNS → proxy → service → DB), domain, protocol, and handler. Do this separately for each resource type: HTML page, JS/CSS, API call. Is there a hop unaffected by the Feature that should have changed but remains on the old domain/server?
10. **Static vs dynamic split (for `integration`, `architecture` with a new domain):** explicitly list what is served from the new domain/proxy and what remains on the main server. Are there HTML/JS/CSS links hardcoding the old domain or generated by Django `{% static %}` without accounting for the new routing?
11. **Implicit call contract (if codebase-analysis.md has an `## Implicit Call Contracts` section):** for each contract in the table, does the FR explicitly describe the expected **side effect** (which DB record is created, which field is updated, which signal fires)? Or only a high-level outcome that allows implementation without the required call? Typical failure patterns and review criteria: `rules/implicit-call-contracts.md` in the skill directory.
12. **Symmetry check:** if the feature has paired actions, are they actually symmetric across payload, auth, response, side effects, tests, and docs? If the asymmetry is intentional, is it explicitly recorded in the PRD? If not, this is a gap.
13. **Convergence check:** if local status is synchronized with an external system, is the source of truth documented, and is automatic convergence after a temporary failure explained?

> **Method:** do not ask abstractly, “are corner cases covered?” Take a concrete FR (for example FR-3) and concrete scenario (for example, “two CRMs create a client with the same email”) and check whether FR contains an explicit answer.

#### A6 — Visual Architect (diagrams as a solution-checking tool)

Applies to `integration`, `backend` (with external dependencies), `architecture`.
Role: an architect who **cannot assess the PRD technically without visualization** — FR text is not enough.

1. **Sequence diagram missing or incomplete:** “I don't see a sequence diagram. FR-X describes flow [A→B→C], but I don't understand who initiates the call, in what order, or what happens when step 2 times out. Without a diagram, I can't confirm the architecture is correct.”
2. **Component diagram does not show real modules:** “There is a component diagram, but the participants are abstractions. Show the actual services from codebase-analysis.md and protocols on the arrows. Otherwise it's unclear which modules this change touches.”
3. **Error path is not visualized:** “The sequence diagram shows only the happy path. Where is the error branch? FR-X-err describes failure behavior, but I can't see it in the data flow.”
4. **Field mapping is missing:** *(only if ≥5 fields map between systems)* “The FR describes mapping [N] fields, but I don't see a mapping table. Without it, it is unclear where there is transformation, direct copy, or type conflict.”
5. **Mermaid syntax is broken:** “The diagrams are present but do not render — I see a syntax error. A broken diagram is worse than none: it creates the illusion of visualization but is unreadable.” Check every diagram:
   - `sequenceDiagram`: no HTML tags (`<br/>`, `<...>`) in participant names or arrow labels; balance every `alt/else/end`; use one-line labels or put long notes in `Note over`.
   - `graph LR/TD`: no `<br/>` in node labels; quote labels with special characters (`/`, `(`, `)`, `-`); close every `subgraph` with `end`; quote reserved words (`end`, `graph`, `note`, `loop`).
   - Verdict for syntax errors is always **ACCEPTED**: the agent fixes them using Edit/StrReplace/replace_file_content.
6. **Markdown rendering is broken outside diagrams:** “I see text rendering differently than intended — strikethrough where there should be a number, italics where there should be a variable. The PRD loses readability.” Check all PRD text:
   - **Single tildes used as approximation:** `~50%`, `~6 days`, `~0.6 sprint` — if one line has ≥2 single `~`, the renderer may show strikethrough. Replace with `≈`.
   - **Unclosed `*` or `_`** inside words may cause accidental italics/bold.
   - **Unclosed backticks** put all following text in a code span.
   - Verdict for a violation is always **ACCEPTED**: the agent fixes the specific location with Edit/StrReplace/replace_file_content.

#### A8 — DBA / Data Architect (DB schema and migrations)

Applies to `backend`, `integration`, `architecture`. Skip for `UI-only`.
Role: a DBA reading Database Changes who cannot approve until schema changes are complete and correct.

1. **Section missing or empty:** “Database Changes is not filled in. I don't know what exactly changes in the schema. FR-X clearly implies a new table/field — why isn't it in this section? Without this, I can't assess migration complexity or downtime risk.”
2. **Schema change not described:** if approved FRs change the schema, check the required schema migration and its application order. Check backfill, zero-downtime/dual-read compatibility, and moving old rows only when directly needed for the agreed goal or project constraint.
3. **Backfill:** only if it is included in approved FRs, check the method and order of bulk operations. Do not require backfill of old rows just because a new table was added.
4. **Triggers and bulk operations:** if scope includes bulk UPDATE/INSERT, check order relative to triggers and constraints.
5. **Indexes missing:** if FR specifies filtering/sorting a large set, check the required index.
6. **Data integrity risk:** if the PRD changes or removes relationships, check FK/constraint behavior.
7. **Schema rollback:** check only for a specific project requirement or confirmed release risk.
8. **Database Changes contradicts FR:** if FR changes stored state but the section says no DB changes, fix the contradiction.
9. **Table invariant is not verified:** check only if an approved FR introduces an explicit data invariant.

> **Method:** for each attack, check specific FRs that imply data changes (create/update/delete entities, new statuses, new relationships).

#### A9 — Tech Debt Opponent (architectural inefficiencies from Step 4)

Applies to `backend`, `architecture` **only if** codebase-analysis.md has an `## Architectural Findings` section with at least one entry.
Role: a senior developer who read codebase-analysis.md and checks that the team has not silently “swallowed” the findings.

1. **Suitable existing code not reused:** if an existing mechanism covers part of the Goal, check that the PRD proposes using it or explains the concrete incompatibility.
2. **Unnecessary tech-debt scope:** does the PRD add an architecture fix that does not block the agreed goal? Keep it out of scope with a brief reason if it creates no material verified risk.
3. **Defect left on the main path:** if a finding blocks the Goal or creates a material confirmed risk, the PRD must address it or raise it as a genuine decision_required.

> **Method:** check only findings that affect the agreed goal or a material confirmed risk. For those, look for a solution in FR, Risk Register, or an explicit scope decision; do not turn all discovered tech debt into work for this PRD.

#### Verdicts for A9

> - If a finding does not affect the goal and presents no material confirmed risk → DEFENDED as out of scope.
> - If a finding blocks the Goal or creates material risk and the PRD does not address it → ESCALATE.
> - Evaluate a workaround based on actual risk to the primary path; do not require root-cause fixes outside the agreed scope.
> - ACCEPTED is not used for this role: the user, not the agent, decides feature scope.

#### A10 — QA Lead / Test Strategy Reviewer (tests and documentation)

Always applies.
Role: a QA Lead reading Testing & Documentation Strategy and checking test coverage, documentation freshness, and tests for critical paths.

1. **Section missing or empty:** “Testing & Documentation Strategy is not filled in. I don't know what tests are needed. FR-X clearly implies a critical path — why are there no Unit Tests for it? Without a test strategy I can't assess regression risk or code quality.”
2. **Unit Tests miss a material risk:** “FR-X describes a critical path or explicit risk, but Testing Strategy doesn't show how to check it. Which minimal test closes this risk?” Do not require a fixed number of tests.
3. **Integration Tests not planned:** “FR-Y describes interaction between [component A] and [component B], but there are no Integration Tests in the strategy. Integration often reveals bugs that Unit Tests miss. What is the integration test plan?”
4. **Edge cases lack tests:** “FR-X describes handling [large volume / empty input / timeout], but Testing Strategy does not mention tests for these edge cases. Without tests, this creates production regression risk.”
5. **Documentation not updated:** “The feature changes [API / User Experience / Database schema / Config], but Documentation Updates has no task to update [API docs / User Guide / Admin Guide / Migration Guide]. Who updates docs, and when?”
6. **New developer cannot onboard:** “I'm a new developer assigned to this feature. There are no docs for local setup, running tests, or verifying that it works. This could delay onboarding by days. Where is the runbook / setup guide?”
7. **Docs drift:** “The PRD changes a runtime contract, but I can't see which document becomes canonical after implementation or who will clean up contradictory older descriptions. This is an almost guaranteed source of confusion after release.”

> **Method:** for the main scenario and every material risk, check whether there is an appropriate Unit/Integration Test. For an affected contract or system document, check the required documentation change.

Do not require a separate test for every FR or a fixed test count without support from project rules. Check the main scenarios and distinct risks in the agreed FRs.

> **Verdicts:**
> - If the strategy is complete and covers all FRs → DEFENDED.
> - If the strategy exists but is incomplete (edge cases omitted, docs not updated) → ACCEPTED (the agent adds missing items).
> - If the strategy is missing or completely empty → ESCALATE (the user must explicitly plan tests and docs).

#### A7 — New Team Member (understanding the PRD from scratch)

Applies to `integration`, `architecture`.
Role: a developer **reading this PRD for the first time** and trying to understand what is happening from the text alone, without team context.

1. **No overall picture:** “I read the PRD and don't understand how the systems connect. FRs have details, but there is no visual overview. A component diagram would let me understand the architecture in 30 seconds instead of reading 20 FRs in a row.”
2. **Data flow is unclear from text:** “FR-3 describes synchronization, FR-7 error handling, and FR-12 retry. I can't assemble a coherent picture from these FRs: what happens in what order? A sequence diagram would make this clear immediately.”
3. **New developer onboarding:** “If a junior joined the team tomorrow and received this PRD, how many questions would they have? Diagrams are not decoration; they save onboarding and review time.”

#### A11 — Deployment Engineer (artifacts and delivery)

Applies to `integration`, `architecture`.
Role: a deployment engineer reading the PRD and checking that **every artifact** (HTML, JS/CSS, binary, config, secret) is explicitly assigned to a server/domain and delivery method. Prevents “it will appear automatically.”

1. **Artifact matrix is incomplete:** “I see a new server/domain in the PRD, but no explicit list of what lives there, how it gets there during deployment, or who owns updates. For each file/service type, specify its production location, delivery method (docker pull / rsync / git clone), and the event that updates it.”
2. **Static vs dynamic is not separated:** “The PRD introduces a new proxy domain. A Web App has at least two resource types: HTML (rendered by the server) and static files (JS/CSS/images). Does it explicitly say what is served directly from proxy disk and what is proxied to the main server? Without that split, implementation is guesswork.”
3. **Deployment order is not recorded:** “If A depends on B (proxy is needed before changing setWebhook URL, static files must be on disk before opening Web App), is that order explicit in the Change Plan through `Depends`? Or can tasks run in any order?”
4. **Rollback per artifact:** “The Change Plan includes service rollback, but what happens to each artifact separately on rollback? Can static files roll back without rolling back the Go binary? If not, this is a hard dependency that is not recorded anywhere.”

> **Verdicts:**
> - Matrix exists and order is recorded → DEFENDED.
> - Static/dynamic split is missing or deployment order is not expressed through `Depends` → ACCEPTED (the agent adds a table or `Depends` to the Change Plan).
> - An artifact has no explicit delivery method → ESCALATE (user chooses: rsync / docker volume / git submodule / other).

---

### 3. Defense — PRD Defender (Lead)

After generating all attacks, the agent “puts on the hat” of the Defender and attempts to provide a reasoned answer to **each attack**:

- Cite a specific FR, Goal, Risk, Non-Goal, or OQ from prd.md.
- If an attack is covered by an existing requirement, cite it: “Covered: FR-X describes [behavior].”
- If an attack is irrelevant to this feature, explain why: “Not applicable: the feature does not handle PII / has no UI / etc.”
- If an attack is valid but low priority, recommend an OQ or Non-Goal instead of a new FR.

---

### 4. Classify Results

Classify every “attack — defense” pair:

| Verdict | Meaning | Action |
|---------|---------|--------|
| **DEFENDED** | Defender gave a convincing answer with a PRD reference | No action |
| **ACCEPTED** | Attack is valid, defense is weak, and the issue can be fixed automatically | Agent edits prd.md (Edit/StrReplace/replace_file_content) |
| **ESCALATE** | Attack is valid, but requires a user decision | Show to the user with options a/b/c |

---

### 5. Automatic Edits (ACCEPTED)

For an ACCEPTED verdict, the agent edits prd.md:
- Add a missing FR / FR-err, or simplify/remove an unjustified requirement and synchronize related sections.
- Add a Risk to Risks & Mitigations.
- Add an OQ with an owner and deadline.
- Add a Non-Goal if the attack is valid but out of scope.
- Perform required follow-up within current scope without saying “I can also check this if you want.”

**Limit:** no more than 5 automatic edits per step. If there are more, escalate the rest.

### 5a. Freeze Refresh / Rewind Rule

If an ACCEPTED edit or the user's ESCALATE answer changes any of the following:
- main scenario;
- component boundaries;
- shared task / queue / worker topology;
- source of truth / convergence;
- canonical docs topology;
- deployment artifact ownership;
- execution surface coverage;

the step **cannot** be treated as a simple “local patch.”

In this case, the subagent must return one of these flags:
- `freeze_refresh_required` — update Step 10 and then repeat Step 11;
- `rewind_required` — if a new adjacent path / mixed-use surface / execution surface gap was found, return to Step 5;
- `decision_required` — if an attack exposed a genuine scope / boundary / sibling-feature inclusion fork that cannot be resolved fairly without the user's choice.

With `decision_required`, the subagent must return `questions_for_user`:
- `observed`
- `why_it_matters`
- `question`
- `options`

Do not silently choose include/exclude for a same-class sibling feature if it changes the PRD freeze.
---

### 6. Show the Result

```
## Step 12: Devil's Advocate Review

### Attack rounds

**A1 — Hostile Project Manager:**
- [Attack 1]: [essence] → DEFENDED: [reason]
- [Attack 2]: [essence] → ACCEPTED: added FR-X / Risk-Y
- [Attack 3]: [essence] → ESCALATE

**A2 — Skeptical Architect:**
- ...

**A3 — Paranoid Security Reviewer:** (if applicable)
- ...

**A4 — Capricious User:** (if applicable)
- ...

**A5 — QA Perfectionist:**
- ...

**A6 — Visual Architect:** (if applicable)
- ...

**A7 — New Team Member:** (if applicable)
- ...

**A8 — DBA / Data Architect:** (if applicable)
- ...

**A9 — Tech Debt Opponent:** (if there are Architectural Findings in codebase-analysis.md)
- ...

**A10 — QA Lead / Test Strategy Reviewer:**
- ...

### Automatic edits
- [Edit 1]: added FR-X — [description]
- [Edit 2]: added Risk — [description]
(or “No automatic edits were needed”)

### Questions requiring a decision (ESCALATE)
1. [Attack]: [essence]
   - a) Add FR: [wording]
   - b) Add to Non-Goals: [wording]
   - c) Add OQ: [wording, owner, deadline]

(or “All attacks were defended — the PRD passed the stress test”)
```

---

### 7. Transition

- If there are no `ESCALATE` items, the main flow proceeds automatically to Step 13 (or directly to Step 14 without `--linear`).
- If there are `ESCALATE` items, wait only for substantive user answers, apply edits, then continue without separate confirmation.
- The user may answer “skip” → record the `ESCALATE` as an OQ with an owner and deadline → continue.

Exceptions:
- if the result is `freeze_refresh_required`, the main flow must update Step 10 and repeat Step 11 before proceeding;
- if the result is `rewind_required`, the main flow must return to Step 5.

---

## Guard Rails

- **Search the codebase before ESCALATE:** if an attack concerns a technical fact about a model, field, status, constant, or existing code behavior, the agent **must** search the codebase (Grep/Read in `models/`, `services/`, `migrations/`) or documentation (`Doc/`) before returning ESCALATE. Asking the user something the agent can check independently is prohibited.
- Do NOT add attacks just to increase the count. Every attack must be **specific** to this feature.
- If Feature Classification = `UI-only`, skip A3 (Security), A6 (Visual Architect), A7 (New Team Member), A8 (DBA); reduce A1 to 2 questions.
- If Feature Classification = `architecture`, skip A4 (User), strengthen A2 (Architect) and A6 (Visual Architect).
- If Feature Classification = `backend` without external dependencies, skip A6 and A7.
- Lack of role-specific detail is a step defect. Phrases such as “generally okay,” “seems covered,” or “probably considered” without references to specific FRs/artifacts are prohibited.
- **A8:** applies to `backend`, `integration`, `architecture`. If Database Changes says “No database changes required,” the role checks whether that statement is justified (attack 6), then skips other points if DEFENDED.
- **A9:** applies only if codebase-analysis.md contains an `## Architectural Findings` section with at least one entry. If the section is absent, skip the role. Escalate only a finding that blocks the Goal or carries material confirmed risk; keep the rest out of scope without asking the user.
- **A10:** always applies. If Testing & Documentation Strategy is missing → ESCALATE. If the main scenario or a material risk has no verification method, propose the minimum sufficient check. Do not add tests for speculative edge cases or require a fixed count.
- For applicable features, at least one attack must explicitly check each of these axes: **symmetry**, **convergence**, **docs drift**, **main scenario misclassification**. If an axis does not apply, briefly record that in DEFENDED.
- Maximum attacks per role: 4. Maximum ESCALATE items for the whole step: 5.
- The question bank is a starting point; adapt wording to the feature context.
- **A6 and A7:** if diagrams are already present and correct, the roles mark DEFENDED immediately without unnecessary attacks. Their goal is not to demand diagrams “for the checkbox,” but to check their **presence, substance, and syntactic correctness**.
- **A6, attack 5 (Mermaid syntax):** always run when Mermaid blocks are present, regardless of DEFENDED on attacks 1–4. A syntax error → ACCEPTED (automatic fix). If diagrams have clean syntax → DEFENDED.
- **A6, attack 6 (Markdown rendering):** always run over all PRD text, regardless of DEFENDED on attacks 1–5. Check the entire document for single tildes `~` before numbers (≥2 on one line → possible strikethrough), unclosed `*`/`_`, and unclosed quotes. Violation → ACCEPTED (replace `~` with `≈` using Edit/StrReplace/replace_file_content). If the document is clean → DEFENDED.