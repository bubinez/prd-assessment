---
description: 
---

# PRD Assessment

**PRD creation and feature decomposition pipeline** — requirements clarification, codebase analysis, technical decisions, and decomposition. This is a separate assessment pipeline, not `/workflow-feature` and not orchestration of the `planner/worker` roles. In Codex, autonomous analytical steps may be delegated to subagents, but user dialogue and consequential decisions remain with the main flow. Step transitions are **autonomous** by default: involve the user only when a choice is required, a scope change needs confirmation, or a question cannot be answered locally.

## Portable context

The `instructions/`, `rules/`, `agents/`, and `references/` paths in this workflow and runbook point to the global skill directory, not the working project. Project rules take precedence over general guidance carried by the skill. If `.agent/config.json` is absent, determine the test command and test directory from project documentation and configuration; choose the PRD directory according to project conventions, or use `docs/`. Do not create configuration for the skill. When delegating, pass absolute paths to skill files. Use the available agent launch mechanisms with instructions from the relevant TOML files; environment limitations and user instructions take precedence.

## Entry Contract for Codex Wrapper

If this workflow was invoked through a plugin skill / wrapper in Codex, treat this section as the required entry contract. Do not rely on the short `SKILL.md` as a complete description of behavior.

1. Work from this file immediately as the sole source of truth for step order, resume logic, checkpoints, and the final result.
2. If the user invoked `/create-prd`, treat it as an exact alias for `/prd-assessment`.
3. If the user supplied `@draft.md` or another draft file, use it as pipeline input, not as the finished PRD.
4. If the user supplied free text, treat it as the feature description for Step 1.
5. If the user asks to continue an existing assessment or supplies an existing `prd.md`, check the resume path and reuse the existing `docs/<feature-slug>/` directory without duplicating artifacts.
6. If there is no input or it is unusable, stop and ask the user for a short feature description or draft file.
7. Do not create a parallel simplified flow outside this workflow; load step-specific details from `instructions/prd-*.md` when this file references them.
8. After the assessment is complete, stop at the result described in the guardrail section; do not move to implementation without a new explicit user request.

## Delegation Contract for Explicit `/prd-assessment`

When the user explicitly invokes `/prd-assessment` or `/create-prd`, the following delegation contract is mandatory for Codex.

1. Heavy steps `Step 4`, `Step 11`, `Step 12`, and `Step 14` must be run through project-scoped custom subagents from `agents/`.
2. Agent names:
   - `Step 4` -> `prd_explorer`
   - `Step 11` -> `prd_self_reviewer`
   - `Step 12` -> `prd_devils_advocate`
   - `Step 14` -> `prd_decomposer`
3. To launch these subagents in Codex, see the local runbook `references/subagent-runbook.md` -> `PRD Assessment Custom Subagent Runbook`. Do not search the internet for launch mechanics: first use the available Desktop `spawn_agent`, then the local `codex exec` fallback, otherwise stop according to the runbook stop condition.
4. **Delegation Boundary (hard guard):** only the main flow may launch the required heavy-step subagents (`Step 4/11/12/14`).
   - A subagent must not launch other subagents (no sub-subagent chains).
   - A subagent must not call `codex exec` to launch another custom agent.
   - If the runtime or tools are unavailable, the subagent returns `blocked_by_runtime` to the main flow and stops.
   - Only the main flow decides on retry, escalation, or a stop condition.
5. Local shortcuts are prohibited for these steps:
   - The main flow must not replace subagent analysis with its own brief check.
   - Without a subagent result, the step is incomplete.
   - The main flow may pass context, wait for the result, show a summary, and integrate the user's decisions.
6. If a custom agent is unavailable, the main flow must stop explicitly and report which agent is missing instead of silently falling back to a single agent.
7. This contract overrides general heuristics. For an explicit `/prd-assessment` invocation, heavy-step delegation is required for correct workflow execution.
8. If a heavy-step subagent returns `decision_required`, the main flow must present the user with a short decision-shaped question and must not replace the user's choice with an assumption.
9. The allowed early-escalation protocol for heavy steps includes a `questions_for_user` field. Minimum fields:
   - `observed`
   - `why_it_matters`
   - `question`
   - `options`
10. Subagents must not silently make assumptions about same-class sibling features, scope forks, boundary choices, or include/exclude decisions. Return these cases as `decision_required`.

**Usage:** `/prd-assessment [description or @file] [--team X] [--path Y] [--lang <language-code>] [--linear]`

**Resume:** `/prd-assessment --resume <feature-slug> [--from-step N] [--team X] [--linear]`

**Alias:** `/create-prd` — the same pipeline (built-in skill alias).

Examples:
- `/prd-assessment Add PDF dashboard export`
- `/prd-assessment @draft-spec.md --team Toprent --lang ru`
- `/prd-assessment Integrate with CRM --linear --estimate` — full cycle with Linear and estimation stress test
- `/prd-assessment --resume integration-crm-tra` — repeat the full cycle for an existing PRD
- `/prd-assessment --resume integration-crm-tra --from-step 9` — enter at any step

**Optional flags:**
- `--linear` — enable Step 13 (get the team and velocity from Linear). Default: **off**.

> **System support:**
> - **Cursor:** Instructions run through the built-in Orchestrator, files are edited with `StrReplace`, and Linear is available through `plugin-linear-linear`.
> - **Antigravity:** The agent runs in `sequential_thinking` mode as the only executor and proceeds through the steps in order. Files are edited with built-in tools (e.g., `replace_file_content`, `multi_replace_file_content`); Linear is accessed through `linear-mcp-server` (`mcp_linear-mcp-server_*`).
> - **Claude Code / Codex:** The main flow coordinates dialogue and step transitions. Autonomous analytical steps `Step 4`, `Step 11`, `Step 12`, and `Step 14` run through `Task` / subagent. Steps `1`, `2`, `3`, `5`, `6`, `7`, `8`, `9`, `10`, checkpoint questions, and user answers remain in the main flow. Edit files with `Edit` / `Write`. Read files with `Read`. Run commands with `Bash`. Access Linear through `mcp_linear-mcp-server_*` if the MCP is configured.
>
> 🛑 **CRITICAL RULE:** You are strictly **PROHIBITED** from skipping pipeline steps. If the user says “yes” or “continue,” identify the current step and move to the **immediately next** numbered step (for example, after Step 11 comes Step 12, then Step 13, or Step 14 directly if `--linear` is absent), read its `.md` instruction, and complete it. Never jump over steps (for example, directly to decomposition), even if everything seems ready.
>
> 🛑 **SEQUENTIAL EXECUTION HARD GUARD (for all Steps 1–14):**
> - Only one pipeline step may be active at a time.
> - Running different steps in parallel is prohibited (including Steps 1–3, checkpoint steps, and resume mode).
> - Start the next step only after the current step has explicitly completed under its output contract.
> - Do not start Step N+1 while Step N is open; do not jump to Step N+K over intermediate steps.
> - Resume mode follows the same rule: start at the specified `--from-step` and proceed strictly in sequence, without parallel branches.
> - The only allowed “skip” is an explicitly documented conditional transition (for example, skip Step 13 when `--linear` is absent).
>
> ✅ **CRITICAL QUALITY RULE (code/tests):** if the pipeline reaches sections that prepare a Change Plan / Testing Strategy or anticipate code changes in this repo, follow project programming and testing rules:
> - **Programming rules:** follow `instructions/worker.md` (minimal changes, follow existing conventions, avoid unnecessary refactoring, etc.).
> - **Test rules:** follow `instructions/test-runner.md` and the project settings in `.agent/config.json` (`testing.command` and `testing.path`).
> - Every Change Plan must explicitly include testing tasks and a “run tests” task using the project's specified command.
> - Any claim that can be checked in the code, tests, docstrings, or project documentation **now** must either be verified during the assessment or rewritten as a **target state for implementation**. Do not leave “we will check later” in the PRD if the check is available locally.
> - Do not describe **target state** as an already confirmed baseline. Clearly distinguish confirmed baseline from target behavior.
> - For paired or mirrored actions (for example, like/dislike, create/delete, push/pull), the assessment must check **symmetry** across payload, auth, response, side effects, tests, and docs.
> - Documentation correctness is part of the result. By the end of the assessment, identify at least one **canonical** runtime document, supporting documents, and a plan to resolve contradictions in docs.
>
> 🛑 **NO PRODUCT FALLBACKS:** The PRD describes one selected primary execution path. On failure, unsupported types, or incomplete data, preserve the last confirmed result/checkpoint, return a visible error or partial/unsupported coverage, and block dependent operations. Do not automatically replace the path with another API/RPC, connector/source, filter, cache, local guess, or full history reread. Discovery may examine these alternatives as separate hypotheses; they do not become runtime fallbacks. Add an alternative only after the user explicitly decides to make it the new primary path.

### Goal, simplicity, and compatibility checks

Run these checks within the current steps, without adding a separate parallel phase:

| Stage | What to check |
|---|---|
| Step 1 — goal | Record the expected outcome and success criterion. Do not turn assumptions about users, edge cases, or desirable properties into requirements unless they support the goal. |
| Step 2 — requirements | Every Goal and FR must connect to the goal, a confirmed contract, or a material risk. Do not add behavior merely because it can be anticipated. |
| Step 4 — codebase | Find existing paths, models, services, and shared helpers that already solve part of the task. Reuse suitable code by default; a new layer or parallel mechanism needs a concrete reason. |
| Step 5 — completeness | Check goal-related entry points and shared surfaces for regression risk. The existence of a neighboring scenario does not expand product scope by itself. |
| Step 6 — data | Check saved-data impact only if its reading, writing, or meaning changes. Old behavior, formats, and states are not supported by default. |
| Step 9 — decisions | Choose the simple option independently when it follows from the goal and verified constraints. Ask only about a real choice in behavior, scope, or risk. |
| Step 10 — finalization | Remove requirements, components, states, checks, and documents that are unrelated to the goal or a required rule. Synchronize related sections after simplification. |
| Step 11 — final review | Briefly check the baseline, Goal → FR connection, and requirements without a basis. Do not duplicate the role-based stress test. |
| Step 12 — stress test | In relevant roles, check the goal and unnecessary processes (A1), simplicity/reuse/legacy (A2), whether edge cases are justified (A5), whether migrations are needed (A8), and goal-related findings (A9, if applicable). |
| Step 14 — plan | Decompose the approved scope. Do not add behavior, layers, migrations, or old-data support tasks absent from the PRD. |

Backward compatibility, support for old formats and states, dual read/write, backfill, healing, and separate data migrations are out of scope by default. Add them only at the user's direct request or when a verified mandatory constraint is needed to achieve the agreed goal. Do not ask a general question about whether to support legacy. If the stated goal cannot be achieved without it, show the specific conflict and ask for a decision.

Create templates, tables, diagrams, tests, roles, and phases only to the applicable extent. Briefly mark an inapplicable section as such instead of filling it in mechanically. For each material requirement and blocker, identify the goal or risk, plus a simpler option and existing code if available. Do not remove user requirements, project rules, or necessary correctness checks. Do not ask the user to reconfirm established facts unless there is a contradiction.

### Default mode: autonomous discovery + decision-gated flow

The following rules apply to the entire pipeline:

1. The agent must **move the workflow forward independently** until it reaches a genuine user decision.
2. Formal confirmations such as “continue?”, “shall we move on?”, or “any new questions?” are prohibited unless:
   - there is an `ESCALATE`;
   - a scope change has nonzero consequences;
   - a choice must be made between materially different options; or
   - there is a question that cannot be answered locally.
3. If a step ends without a user choice, the main flow **automatically** advances to the next step and shows only a brief summary.
4. Steps `4`, `5`, `9`, `11`, `12`, and `14` use an **adversarial stance by default**:
   - look beyond the primary path for adjacent / mirror / mixed-use paths;
   - examine the material as a skeptical architect, QA perfectionist, new team member, and hostile project manager without requiring a separate user reminder;
   - do not complete a step until its output contract explicitly states what was found, excluded, and needs a user decision;
   - in Step 4, search for same-class sibling flows and shared runtime surfaces before later steps.
5. Do not say “I can also check this if you want” for a required follow-up within the current step. Perform the follow-up if it is required to close the analysis.

**Reference:** Detailed instructions for each step are in `../instructions/`.

---

## Command parsing

```
/prd-assessment [description or file path] [--team X] [--path Y] [--lang <code>] [--linear]
/prd-assessment --resume <feature-slug> [--from-step N] [--team X] [--lang <code>] [--linear]
```

- **Description:** inline text or a file reference (`@file.md`). If absent, use the No Input prompt (§10.2).
- **`--team`** — Linear team key; otherwise call `list_teams` to choose (only with `--linear`).
- **`--path`** — project path; defaults to the workspace path.
- **`--lang`** — language code; if omitted, detect the language from the latest substantive user request. If that request is too short to identify a language, infer it from the supplied draft. A valid explicit `--lang` overrides detection.
- **`--linear`** — enable Step 13 (Get Team from Linear). Default: off.
- **`--resume`** — slug of an existing feature assessment. Enables **Resume Mode** (see below).
- **`--from-step`** — step number (1–14) at which to start or resume; only used with `--resume`.

**Automatic resume detection:** if `@file.md` is a generated `prd.md` already (contains `## Goals`, `## Functional Requirements`, and `## Change Plan`), automatically offer Resume Mode.

Extract a Latin-letter, hyphen-separated **feature-slug** from the description. Get the assessment directory from `.agent/config.json` -> `documentation.paths.prdAssessment`; if not configured, use the project's established documentation directory or `docs/`. Feature directory: `<assessment-dir>/<feature-slug>/` (for example, `docs/02-core-linear/`).

---

## Pipeline overview

```
Step 1 (Business + Classification + MBQ + Corner Cases)
    ↓
Step 2 (Form PRD) ←──────── [if Step 4/5 changes scope]
    ↓
Step 3 (Project Path)
    ↓
Step 4 (Codebase Analysis) ── Scope Checkpoint ──→ Step 2?
    ↓
Step 5 (Completeness Check) ── check relevant integration points and shared paths ──→ Step 2 (only if the goal changes)?
    ↓
Step 6 (Existing Data Impact) ── do reads or writes of existing saved data change?
    ↓
Step 7 (Format Consistency) ── compare JSON/format across producers ──→ update FR?
    ↓
Step 8 (Refactoring Regression Check) ── diff old code vs new code ──→ add FR/tests?
    ↓
Step 9 (Technical Questions) ←── [mini-round of ≤5 questions from Step 14]
    ↓
Step 10 (Final PRD: decisions in FR + OQ Sync)
    ↓
Step 11 (PRD Self-Review: guard rails)
    ↓
Step 12 (Devil's Advocate Review: role-based PRD stress test)
    ↓
Step 13 (Linear Team) ── [only with --linear; otherwise go directly to Step 14]
    ↓
Step 14 (Decompose) ── technical questions? ──→ Step 9 mini
    ↓
  Complete
```

**By default** (without flags), Step 13 is skipped and flow proceeds from Step 12 directly to Step 14.

---

## Resume Mode

Activated by `--resume <feature-slug>` or by automatic detection of an existing `prd.md`. It lets you repeat the full cycle or enter at a specific step without losing accumulated context.

### Load context

> ⚠️ **Duplicate Guard:** Before loading context, check whether `docs/<feature-slug>/` already exists for this feature. If it does, use that directory. Otherwise, create a new directory with a normalized feature slug.

1. Read `docs/<feature-slug>/prd.md` — it is the **base context** for every step.
2. If `codebase-analysis.md` exists in that directory, read it too.
3. Show a summary of the current PRD:

```
## Resume: <feature-slug>

**PRD:** docs/<feature-slug>/prd.md
**Goals:** <brief summary from the Goals section>
**FR count:** <number of requirements>
**Open Questions:** <number of open OQs>
**Change Plan:** <status: present / absent>

---
```

### Choose an entry step

If `--from-step N` is specified, start at that step. Otherwise, offer a menu:

```
Which step should resume?
  1 — Business Clarification (review goals and questions)
  2 — Form PRD (reform the Business PRD)
  3 — Project Path (change path)
  4 — Codebase Analysis (rerun code analysis)
  5 — Completeness Check (check relevant integration points and shared paths)
  6 — Existing Data Impact (check only affected saved data)
  7 — Format Consistency (compare producers and JSON contracts)
  8 — Refactoring Regression Check (compare old/new path)
  9 — Technical Questions (ask again / use another model)
  10 — Final PRD (rewrite decisions)
  11 — PRD Self-Review (run review again)
  12 — Devil's Advocate Review (role-based PRD stress test)
  13 — Get Team from Linear (only with --linear)
  14 — Decompose (recalculate decomposition)
  all — full cycle from Step 1

Enter a number or “all”:
```

### Resume behavior

| Step | Resume behavior |
|-----|-----------------|
| Step 1 | Show existing MBQ and business-question answers. Ask “What has changed?” Revisit only what changed. |
| Step 2 | Open the existing `prd.md`; use StrReplace (Cursor), replace_file_content (Antigravity), or Edit (Claude Code) only on changed sections. |
| Step 3 | Confirm or change the project path. |
| Step 4 | Rerun code analysis; compare with the previous `codebase-analysis.md` (show a diff summary). |
| Step 5 | Recheck integration points and shared paths that affect the agreed goal. |
| Step 6 | Check whether reads/writes of saved data change; do not add legacy healing or migrations by default. |
| Step 7 | Recheck format consistency across producers and consumers; update FR if needed. |
| Step 8 | Compare old/new path again and record possible refactoring regressions. |
| Step 9 | Show previous technical-question answers. Ask “Reopen all questions, only open OQs, or specific numbers?” |
| Step 10 | Apply new decisions with StrReplace / file-content replacement; do not remove already closed OQs. Update/create `## Diagrams` if the data flow or component set changed. |
| Step 11 | Run Self-Review on the current `prd.md`, including checklist §7e (Diagrams). |
| Step 12 | Rerun Devil's Advocate Review on the current `prd.md`. Prior ACCEPTED changes are already in the PRD; do not duplicate them. Roles A6/A7 check whether diagrams are current. |
| Step 13 | Only with `--linear`. Choose a team again or use the previous one. |
| Step 14 | Recalculate only affected Change Plan rows; keep unchanged tasks. |

> ⚠️ Resume does not create new files or duplicate `prd.md`. Make all changes in the existing file through StrReplace / content replacement.
> ⚠️ If the feature slug is not found (`docs/<feature-slug>/prd.md` does not exist), report: “PRD not found. Check the slug or run /prd-assessment to create a new one.”

---

## Steps (in sequence)

🛑 Execute every step strictly in order. After the user agrees, proceed to the next step. For details, load (read) the `instructions/prd-*.md` instructions:
- **Antigravity:** `view_file`
- **Claude Code / Codex:** `Read` to load instructions, `Task` / subagent for autonomous steps

### Codex orchestration rule

For **Claude Code / Codex**:

- The main flow **must not** perform the heavy autonomous steps `Step 4`, `Step 11`, `Step 12`, and `Step 14` itself when they can be delegated to a subagent without losing user context.
- For an explicit `/prd-assessment`, read the wording above as strict: these steps **must** be delegated to the corresponding project-scoped custom agents; delegation is not optional.
- The main flow is responsible for user dialogue, checkpoint questions, transition confirmations, showing the user only step results and `ESCALATE` items.
- The subagent is responsible for reading context, deep analysis, editing `prd.md` / `codebase-analysis.md`, and preparing a summary for the main flow.
- After the subagent finishes, the main flow must:
  1. briefly report the step result;
  2. show only decisions or questions needed from the user;
  3. proceed strictly to the next pipeline step.
- **Prohibited:** duplicate the subagent's work in the main flow, except for a brief result check and integration of the user's checkpoint decisions.
- **Exit gate:** a heavy step cannot finish until the main flow has received an explicit result from its required subagent.

### Global late-findings propagation rule

If any step after Step 4 finds at least one of these signals:
- a new `main scenario`;
- a new `adjacent path`;
- a new `mixed-use task / queue / worker`;
- new ambiguity in `source of truth / convergence`;
- a critical new `docs topology / docs drift` issue;
- a new execution-surface gap;

the main flow **must not** simply “add a couple of FRs and move on.”

It must:
1. determine the earliest necessary rewind point:
   - Step 5 — if the affected system surface changed;
   - Step 9 — if only technical detail changed;
   - Step 10 — if only a document freeze needs to be repeated;
2. clearly tell the user why the rewind is happening;
3. rerun required downstream steps after the rewind.

### Step 1: Business Clarification
**Instruction:** [prd-business-questions.md](../instructions/prd-business-questions.md)

> **Resume Mode:** Complete Step 0 from the instruction (Resume Check) **before all other items**. If the user confirms that nothing has changed, proceed to the next step without asking questions.

1. If there is no input, ask for a short feature description or draft file in the selected assessment language.
2. **Feature Classification** — ask this before anything else: classify the feature as `UI-only / backend / integration / architecture`. This adapts the depth of Step 4 and the technical-question limit (see TZ §3.1a).
3. Parse the input; extract entities, goals, and scope hints.
4. **Search first:** check docs/, ai_docs/, and the codebase for answers to potential questions.
5. **MBQ-1..4** (required): deal status, responsibility for each side, error behavior, audit.
6. **Corner Cases (§6b):** work through the applicable categories.
7. Completeness block; then ask the remaining questions in a batch of up to 10, with options (a, b, c), in Nx format.
8. **Transition:** if no genuine business unknowns or user decisions remain after Step 1, automatically proceed to Step 2. Ask the user only when the requirements are genuinely ambiguous.

### Step 2: Form Business PRD
**Instruction:** [prd-form-prd.md](../instructions/prd-form-prd.md)

> ⚠️ **Duplicate Guard (run first):** Before creating a file, check whether a PRD for this feature already exists in `docs/<feature-slug>/`. If the directory exists, **do not create another PRD**; use the existing one. Otherwise, create a new directory with a new feature slug.

1. Create `docs/<feature-slug>/` if it does not exist.
2. Create/edit `prd.md` (StrReplace/Write/replace_file_content — Cursor/Antigravity; Edit/Write — Claude Code): Goals, Scope, AC, Non-Goals, User Stories.
2a. **PRD Friction Reducers (required, but not dogmatic):** when forming the PRD, add and maintain the following as working document sections. These are not “truth by default”; they are structural hypotheses to populate only with facts confirmed in Step 1/4/5/6/7/8 or clearly marked target state:
   - `## Current State / Already Done / Out of Scope` — what is confirmed in code or runtime, what is partly implemented, and what is definitely outside this feature. This should prevent the next step from having to reconstruct the baseline and delta.
   - `## Boundaries and Responsibilities Table` — component/service/runtime-role boundaries: who owns the logic, who calls it, who stores state, and what neighboring components must not do.
   - `## Contracts Table` — canonical contracts for APIs/routes/events/return values/library constraints. If a library or current code limits the desired contract, state that explicitly.
   - `## Configuration Matrix` — canonical env vars / settings / ports / health checks / timeouts / domain source of truth, with dev/prod or local/compose examples if the feature affects runtime configuration.
   - `## Invariants and Negative Scenarios` — what must not break for the agreed goal and which paths are prohibited or out of scope. Mark old formats and states as supported only when explicitly required.
   - `## Verification Matrix` — tests, smoke/regression checks, and non-functional checks that must pass for the change to be complete.
2b. **How to populate these sections:** do not copy generic discussion into them. Each item must be either (a) confirmed by baseline analysis, (b) stated as an implementation target, or (c) recorded as an OQ/risk when information is missing.
3. **PRD language:** write the entire document in the selected assessment language. Use that language for every section (Goals, FR, User Stories, Non-Goals, Open Questions, and diagram descriptions). Preserve code variable/function names, technical terms without a clear equivalent, and names of external APIs/services. Apply this language rule consistently across the complete PRD.
4. Guard rails: Goals describe system behavior (not negotiations); FRs must not use “or” or “reasonable” without a range; include at least one negative User Story.
5. Completeness.
6. If no genuine user decisions remain after Step 2, automatically proceed to Step 3. Do not ask for a formal confirmation to transition.

> ⚠️ This step may be called again from Step 4 when scope changes.

### Step 3: Project Path

1. Use `--path` from the command or the workspace root.
2. If `--path` is not set and the workspace root appears to be a valid project root, accept it automatically.
3. Ask the user for a path only if several plausible roots are found, the path is invalid, or there is a risk of analyzing the wrong project.
4. After the path is chosen or accepted automatically, proceed to Step 4.

### Step 4: Codebase Analysis
**Instruction:** [prd-codebase-analysis.md](../instructions/prd-codebase-analysis.md)

> **Claude Code / Codex:** run this step through the required custom subagent `prd_explorer`. The main flow passes the confirmed project path, current `prd.md`, Feature Classification, and output path for `codebase-analysis.md` to the subagent. When the subagent finishes, the main flow shows a brief summary. A Scope Checkpoint is needed only if confirmed findings change the goal, scope, behavior, or a material risk; otherwise, proceed automatically to Step 5.

Additional early contract for Step 4:
- The subagent must raise the `Adjacent Scope Check` before later steps.
- If a sibling flow uses the same data or shared runtime path and could change the primary goal's outcome, risk, or behavior, the subagent must return `decision_required` + `questions_for_user`.
- An irrelevant sibling flow may be recorded as out of scope without a question. Do not expand the PRD just to give neighboring features equal coverage.

1. Analyze structure, `package.json`/`requirements.txt`/`go.mod`, README, and entry points. Set analysis depth according to the Feature Classification from Step 1.
2. Map integration points and constraints.
   - **Reuse search (required):** start from the feature's specific path and check its models, services, and nearest shared mechanisms. Search more broadly across the project only for behavior named in the PRD or a likely shared helper. Reuse suitable existing code by default; if it does not fit, briefly explain why. Do not turn prior art into a new FR or ask the user to decide routine code reuse.
 2a. **Baseline Reality Check (required):** separate confirmed baseline from target state: what exists, what is partly implemented, and what is absent. If the PRD calls the primary product path a “fallback” or describes target state as the current baseline, raise this in the Scope Checkpoint and then correct the wording.
 2b. **Runtime Docs Check (required for critical helpers/API/status contracts):** check docstrings, `Doc/`, `docs/`, `ai_docs/`, and tests for key runtime contracts. Identify the canonical doc, supporting docs, historical/assessment docs, and documentation drift.
 2c. **Boundary / Contract / Config extraction (as applicable):** if the feature affects several components, runtime processes, env vars, endpoints, queues, health checks, domains, library adapters, or a migration of existing logic, collect facts for the future sections `Boundaries and Responsibilities Table`, `Contracts Table`, `Configuration Matrix`, `Invariants and Negative Scenarios`, and `Verification Matrix`. Do not leave these sections “for later” without evidence from the codebase analysis.
 2d. **Adjacent Path Expansion Protocol (required for a shared runtime surface):** if a task, queue, worker, callback path, polling/status path, helper, wrapper, or shared entry point is found, the subagent must:
   - find all callers and downstream hops;
   - record the first hop separately from downstream hops;
   - check mirror/sibling flows and mixed-use call sites if they use the same contract, state, or runtime surface and could affect the goal;
   - list relevant paths found and give exclusion reasons only for neighboring surfaces where a regression is possible.
   Do not finish Step 4 with a conclusion such as “the problem is localized” if the first hop is understood but neighboring shared-use paths have not been inventoried.
3. **External System Analysis (§3b):** required for `integration`; for `backend`/`architecture` when there are external dependencies. Review public API documentation (WebFetch/WebSearch) to determine authentication, rate limits, data format, sandbox, SDK, and SLA. Record unavailable information as an OQ with an owner and deadline.
4. Save `docs/<feature-slug>/codebase-analysis.md` (including the `## External Systems` section).
5. **Degraded:** for an invalid path, report the error and ask for a path or whether to skip (only if the user confirms).
5b. **Implicit Call Contract Audit (required when the feature adds code to an existing pattern with mandatory side-effect calls):**
   **Instruction:** [prd-implicit-call-contracts.md](../instructions/prd-implicit-call-contracts.md)
   Identify patterns where a required call is not enforced by the interface, build a branch table, and check that FRs include side-effect assertions. Record the result in `## Implicit Call Contracts` in `codebase-analysis.md`.

   **Specific triggers that make this step required:**
   - The feature creates/updates a Django model with a public method (`update_relation`, `toggle_*`, `set_*`, etc.) that performs an internal side effect (Celery task, notification, cache invalidation, signal); do not use `.objects.*` directly instead.
   - The feature adds a new branch to a pipeline (a new response type or data source) that already has an `## Implicit Call Contracts` table.
   - The feature moves logic from inline code to a Celery task or service, which could lose side effects.

   **Required check:** for every model touched by the feature, grep new code for `.objects.create/update/get_or_create/update_or_create`. If found, verify that an equivalent call through a public model method is unavailable. If a public method exists, use it and record the contract in `## Implicit Call Contracts`.
6. **Scope Checkpoint (when needed):** if a confirmed finding changes scope, baseline, behavior, or a material risk, show it to the user and ask whether Goals/FR should be revisited. If changed, go to Step 2 and then Step 5. If there are no such findings, proceed to Step 5 without asking.
7. **Incident vs Architecture Reframe Checkpoint (when applicable):**
   - If the user's input appeared to be a local incident / bug fix / “why did this not work,” but codebase analysis shows a broader system context, the main flow must clearly separate:
     - confirmed incident baseline;
     - local root cause;
     - what is now being generalized to architecture / platform scope.
   - Checkpoint options:
     - a) Stay within incident/fix scope
     - b) Expand to an architecture initiative
   - If the user chooses `b`, record an `Incident Baseline Freeze` before proceeding: symptom, confirmed failure point, nearest local fix path, and which findings are carried into architecture scope.

**Step 4 subagent output contract:**
- Save the complete `codebase-analysis.md`.
- Return a brief summary to the main flow:
  - key integration points;
  - constraints found;
  - prior art / reuse and the reason if an existing mechanism does not fit;
  - confirmed baseline vs target state;
  - main scenario vs edge/fallback;
  - adjacent / mirror / mixed-use surfaces and what was checked through negative search;
  - adjacent scope check: `primary_surface`, `adjacent_similar_surfaces`, `shared_runtime_surfaces`, `scope_forks`;
  - canonical/supporting/historical docs and documentation drift;
  - architectural findings / implicit call contracts;
  - what must be raised in the Scope Checkpoint if a finding materially affects the goal or risk.
- Do not ask the user questions directly. The main flow asks all user questions.
- If a sibling flow or boundary fork could materially change PRD scope, return `decision_required` and `questions_for_user`.
- The main flow must not close Step 4 without a result from `prd_explorer`.

### Step 5: Completeness Check — Find all integration points and execution surfaces
**Instruction:** [prd-completeness-check.md](../instructions/prd-completeness-check.md)

1. For surfaces related to the agreed goal or capable of causing a regression in it, assemble:
   - `Execution Surface Matrix`
   - `Integration Points — Completeness`
   - `Analytical Debt Register`
2. For `backend` / `integration` / `architecture`, this step is incomplete until it lists:
   - main paths;
   - adjacent paths;
   - mixed-use tasks / queues / workers / wrappers;
   - all analytical follow-ups that remain open.
3. If a new `main scenario`, `adjacent path`, or `mixed-use surface` is found, consider returning to Step 2.

### Step 6: Existing Data Impact — Impact on saved data
**Instruction:** [prd-existing-data-impact.md](../instructions/prd-existing-data-impact.md)

Run this check only if reading, writing, or the meaning of saved data changes. Do not turn inventory into an old-data support phase or ask a general question about whether to support legacy. After concluding the existing-data impact, proceed to Step 7.

### Step 7: Format Consistency — Check formats across producers
**Instruction:** [prd-format-consistency.md](../instructions/prd-format-consistency.md)

1. For every interface with multiple producers, compare the payload contract and consumer expectations.
2. Record the result in the `## Format Contracts` section of `codebase-analysis.md`.
3. Reflect all required fields in FRs and tests before proceeding.

### Step 8: Refactoring Regression Check — Compare before / after
**Instruction:** [prd-regression-check.md](../instructions/prd-regression-check.md)

1. Compare the old path with the new path.
2. Record `## Refactoring Regression Diff`.
3. Make every accidental loss an FR / test / OQ before proceeding to Step 9.

### Step 9: Technical Questions
**Instruction:** [prd-technical-questions.md](../instructions/prd-technical-questions.md)

1. Coverage check: for each AC, is there a technical question? If not, record “AC-X: no decisions needed, covered by [file].”
2. **Verify-first rule (required):** if the answer can be found in code, tests, docstrings, or docs, do not ask the user. Record it as `covered by [file/module/doc]` or as a confirmed baseline.
3. **Source of Truth / Convergence / Symmetry check (as applicable):**
   - for each changed status or state that exists in two systems, record the source of truth, who triggers side effects, and how convergence is achieved;
   - for each UI/API contract, record the request envelope, success/error response, ID propagation, and validation responsibility;
   - for paired or mirrored actions, check symmetry across payload, auth, response, side effects, tests, and docs. Unresolved items become Tier 1 questions.
4. **Show questions in chat** only if user decisions remain after Verify-first. Present them in one `Decision Packet`: Completeness + table + options (a, b, c). **Do not write them** to `prd.md`.
5. Question limit by Feature Classification: UI-only ≤3, backend ≤7, integration/architecture ≤10. Tier 1 first. Answer format: Nx.
6. **Simplicity check:** compare significant complex decisions with reuse and a simpler option. If a choice follows unambiguously from the requirements and constraints, make it independently. Ask the user only about a substantive tradeoff or scope change that cannot be resolved from available context.
7. If user decisions are needed, wait for the answers and then proceed automatically to Step 10. If all questions were resolved locally, do not ask for a formal “ready” and proceed automatically.

> ⚠️ This step may be called again from Step 14 (mini-round of ≤5 questions, Tier 1 only).

### Step 10: Final PRD

1. Edit the same `prd.md` with StrReplace / `write_to_file`:
   - Put each Step 9 decision **inside the FR it clarifies** (in place). Put cross-platform decisions in Technical Considerations only (optional, max 3 lines).
   - **FR Grouping (required):** if there are more than 7 final FRs after Step 9, regroup `## Functional Requirements` into logical blocks with subheadings. Keep global `FR-N` numbering, but make the blocks required.
   - **Acceptance Criteria (required):** fill a separate `## Acceptance Criteria` section. Include at least one testable `AC-N` for every logical FR block or key scenario. Do not leave a PRD without acceptance criteria.
   - **Architecture Consolidation (required):** collect architecture narrative in one `## Architecture & Contracts` section. Put boundaries, runtime flow, source of truth, execution surface, convergence, ownership, canonical docs, and key contracts there. Do not scatter architecture explanations across the PRD without one central section.
   - **Current State / Delta Freeze (required):** before leaving Step 10, fill `## Current State / Already Done / Out of Scope`. Explicitly list the confirmed baseline, implemented parts, expected delta, and out-of-scope items. If the baseline is only partly known, mark the unknowns instead of guessing.
   - **Incident Baseline Freeze (when applicable):** if the feature grew from an incident / bug fix / runtime anomaly, separately record the original symptom, confirmed root cause, local incident scope, and which part was generalized into an architecture / platform decision. This keeps the incident context from disappearing inside a larger PRD.
   - **Boundaries and Responsibilities Table (required for backend/integration/architecture and all multi-component flows):** list each component/service/runtime process, its responsibility, owned state, inputs/outputs, and prohibited dependencies or legacy paths that must not return. Put this table inside `## Architecture & Contracts`, not in a separate scattered block.
   - **Contract Freeze (required):** before leaving Step 10, explicitly record in the PRD the request envelope, success/error response, source of truth, side-effect trigger, convergence mechanism, and canonical/supporting/historical docs. If Step 4 did not confirm an item, state it as target state, not as existing baseline. Collect these items under `## Architecture & Contracts`.
   - **Execution Surface Freeze (required):** if the feature touches an async/multi-component surface, record the final picture for main and adjacent paths: trigger, call site, task/wrapper, queue/topic, worker/process, urgency, and side effects. Explicitly say if an adjacent path does not change. Put this freeze in `## Architecture & Contracts`, not in scattered sections.
   - **Analytical Debt Sweep (required):** before leaving Step 10, check the `Analytical Debt Register`. Close every item or move it to an explicit OQ / Risk / Non-Goal. Do not leave informal follow-ups.
   - **Contracts Table (required for affected APIs/routes/events/library boundaries):** compactly list producer/caller, consumer, request/input shape, success/error output, library/runtime constraints, and canonical source. State old-contract compatibility only if it is explicitly in scope. For logic migration, list readers/writers and the concrete change.
   - **Configuration Matrix (required when there is a config/runtime surface):** list canonical env vars / settings, deprecated aliases, single source of truth for domain/host/port, health check, timeouts, dev/local/compose examples, and expected defaults. Explicitly state when the feature does not affect configuration.
   - **Database Changes (required):** list only schema and data changes required by approved FRs. If the database is unaffected, state that in the selected assessment language. Do not infer a backfill from creating a lookup/registry table; populate existing data only when it is directly needed for the goal and in scope.
   - **DB Schema Diagram (required when the database schema changes):** if the feature changes the database schema, add a Mermaid ERD (`erDiagram`) to `## Database Changes` (or `## Diagrams`). The diagram must: (1) show every changed table with its full field list; (2) show neighboring tables needed to understand relationships (FKs, triggers); (3) mark new fields `<<NEW>>` and changed constraints `<<CHANGED>>`; (4) show FK relationships between tables. No diagram is needed if the feature does not affect the database.
   - **Diagrams:** if `## Diagrams` contains a placeholder, replace it with finished Mermaid diagrams (see [prd-form-prd.md §3d](../instructions/prd-form-prd.md)). If the section is absent and Feature Classification is `integration` or `architecture`, create it.
   - **Invariants and Negative Scenarios (required):** list applicable goal and architecture invariants, data that must not be lost in the agreed scenario, and prohibited paths. Include old admin and user scenarios only when explicitly required; do not add rollback or compatibility as a formality.
   - **Testing & Documentation (required):** fill `## Testing & Documentation Strategy` in accordance with [testing](../instructions/testing.md) and [docs](../references/docs.md). List:
      * **Unit Tests:** checks needed for the main scenario and material risks. Do not set a general minimum test count; briefly justify inapplicable checks.
      * **Integration Tests:** components that need integration tests and integration points, if applicable.
      * **Documentation Updates:** existing docs to update and new docs needed (API docs, user guides, runbooks). Explicitly identify the canonical doc, supporting docs, historical/assessment docs, and a contradiction-cleanup task.
      * **Project test command (required):** explicitly state how to run tests in this project (from `.agent/config.json` -> `testing.command`) and where tests are located (`testing.path`). Include this in both the strategy and the Change Plan as a separate task.
   - **Verification Matrix (required):** in addition to the narrative strategy, add a table with change area / required tests / regression surfaces / non-functional checks / owner. For each invariant, include at least one verification method or an explicit reason why automatic verification is impossible.
   - **Section placement check (required):** before leaving Step 10, review the PRD to ensure architecture explanations are not duplicated as long narrative paragraphs in Technical Considerations, Database Changes, Open Questions, or Testing & Documentation Strategy. Those sections should contain only their specific material and point to `## Architecture & Contracts`.
   - Change Plan skeleton: use the table headers in [prd-change-plan-template.md](../instructions/prd-change-plan-template.md).

   All section headings in the actual PRD must use the selected assessment language.

2. Do not create `prd-v2.md` or copies.
3. **OQ Sync:**
   - If an OQ is answered, put the decision directly in the corresponding FR or TC, then **remove the OQ row** from the table.
   - If all OQs are closed, remove the entire `## Open Questions` section; it must not remain in the final PRD, even empty.
   - Every genuinely open OQ must have an **owner** (a specific role) and a **deadline** (date or milestone).
   - Do not allow an OQ without an owner and deadline in the final PRD.
   - Remove “optional” OQs (for example, “OQ-X: health endpoint port, default: 8080”); put the default directly into the corresponding FR.
   - **Placeholder sweep (required):** after inserting all decisions, grep the PRD for placeholder patterns in the selected language and for `[TBD]` / `[PLACEHOLDER]`. Replace every placeholder with the final decision directly in the FR/TC text. If no decision is available, make it an explicit OQ with an owner and deadline. Zero placeholders are required before leaving Step 10.

### Step 11: PRD Self-Review
**Instruction:** [prd-self-review.md](../instructions/prd-self-review.md)

> **Claude Code / Codex:** run this step through the required custom subagent `prd_self_reviewer`. The main flow passes the current `prd.md` and `codebase-analysis.md` (if present) to the subagent. The subagent works read-only and returns precise findings and unambiguous edits; the main flow applies those edits within the already agreed scope. Show the user only a summary and real decisions.

1. The agent independently checks guard rails, terminology, confirmed-vs-target wording, the Goal → FR connection, and the absence of unsupported requirements. The full simplicity and edge-case review happens in role-based Step 12.
1a. **Friction audit (required):** separately check that the PRD does not force the next person to reconstruct context by guessing:
   - is there a clear Current State / Already Done / Out of Scope section;
   - is there a Boundaries and Responsibilities Table for disputed boundaries;
   - is there a Contracts Table for API/routes/events/return semantics/library constraints;
   - is there a Configuration Matrix if the feature affects runtime configuration;
   - are Invariants and Negative Scenarios recorded;
   - is there a Verification Matrix with tests and non-functional checks.
1b. If any of these blocks is unnecessary, the subagent must explicitly confirm why it is omitted instead of silently leaving a gap.
2. For every material finding, identify its place in the PRD, connection to the Goal or verified risk, a simpler option/existing mechanism, and the risk of simplification.
3. Return specific, unambiguous edits to the main flow; do not change behavior, scope, or risk on the user's behalf.
4. After applying edits, the main flow sends the final PRD to the reviewer for a brief check that findings are closed. Do not rerun the full audit without new data.
5. If the subagent did not return `rewind_required` and no user decisions remain, proceed automatically to Step 12.
6. Involve the user only if self-review finds a disputed point that cannot be resolved without the owner's decision.

**Step 11 subagent output contract:**
- Return all mechanical and unambiguous fixes with exact locations; the main flow applies them.
- Return to the main flow:
  - a list of findings and proposed edits;
  - a list of remaining disputed points, if they require a user decision;
  - the result: `pass with fixes` or `pass without changes`.
- Do not engage the user or decide a checkpoint transition on their behalf.
- If a discovered adjacent path / mixed-use surface changes the main scenario, data, or a material risk, return `rewind_required`. An irrelevant neighboring path does not reopen scope.
- If a disputed point cannot be closed with a mechanical edit or rewind, return `decision_required`.
- With `decision_required`, return `questions_for_user` for the main flow.
- The main flow must not close Step 11 without a result from `prd_self_reviewer`.

### Step 12: Devil's Advocate Review
**Instruction:** [prd-devils-advocate.md](../instructions/prd-devils-advocate.md)

> **Claude Code / Codex:** run this step through the required custom subagent `prd_devils_advocate`. The main flow passes `prd.md`, `codebase-analysis.md`, and Feature Classification. The subagent independently runs the adversarial roles and PRD Defender, applies allowed ACCEPTED edits, and returns only final `ESCALATE` items and a summary of edits to the main flow.

1. The agent sequentially plays up to 7 attacking roles (Hostile Project Manager, Skeptical Architect, Paranoid Security Reviewer, Capricious User, QA Perfectionist, **Visual Architect**, **New Team Member**) — 2–4 attacks per role. Adapt the role set to Feature Classification.
   - For relevant features, attacks on **symmetry**, **convergence**, **docs drift**, and **main scenario misclassification** are required.
2. The PRD Defender (Lead) answers each attack with a reference to an FR/Goal/Risk.
3. Verdicts: DEFENDED (no action), ACCEPTED (the agent edits `prd.md`), ESCALATE (ask the user with options a/b/c).
4. No more than 5 automatic edits per step.
5. **Transition:** if there are no `ESCALATE` items, proceed automatically to Step 13 (or directly to Step 14 without `--linear`). If there are `ESCALATE` items, wait only for substantive user answers, then continue without another confirmation.

**Step 12 subagent output contract:**
- Return to the main flow:
  - a list of ACCEPTED edits already made in `prd.md`;
  - a list of DEFENDED attacks that need no action;
  - only unresolved `ESCALATE` items in a form suitable for the user.
- The main flow shows the user only `ESCALATE` items and a short summary, not the internal debate among roles.
- If ACCEPTED/ESCALATE items changed a frozen surface, boundaries, docs topology, or the main scenario, the subagent must return `freeze_refresh_required` or `rewind_required`.
- If a scope fork / sibling-feature inclusion / boundary choice cannot be resolved locally, return `decision_required` and `questions_for_user`.
- The main flow must not close Step 12 without a result from `prd_devils_advocate`.

> ⚠️ This step is the substantive stress test. Step 11 (Self-Review) is the formal checklist. Both are required for Antigravity and Cursor. Do not skip this step.

### Step 13: Get Team (Linear) [optional — only with `--linear`]
**Instruction:** [prd-linear.md](../instructions/prd-linear.md)

> ⚠️ Run this step only when the `--linear` flag is present. Without the flag, skip it and proceed to Step 14.

1. If `--team` is set, use it.
2. Otherwise call `list_teams`:
   - **Cursor:** `plugin-linear-linear`
   - **Antigravity / Claude Code:** `mcp_linear-mcp-server_list_teams`

   Show: “Teams: [names]. Specify a team key or ‘skip’.”
3. If a team is chosen, call `list_users(team)` and `list_cycles(teamId, type="previous")` for the last completed cycle's velocity. Save the cycle number, `completedScopeHistory[-1]` (final velocity), and sprint length in days. Step 14 uses these data to convert points to calendar time without overhead multipliers.
4. **Degraded:** if Linear fails, proceed without team/velocity.

### Step 14: Decompose
**Instruction:** [prd-decompose.md](../instructions/prd-decompose.md)

> **Claude Code / Codex:** run this step through the required custom subagent `prd_decomposer`. The main flow passes the final `prd.md`, `codebase-analysis.md`, team/velocity data if available, and asks it to fill in the Change Plan in `prd.md`. When the subagent finishes, the main flow shows the user a decomposition summary and involves them only if genuine new user decisions have arisen.

1. Define phases (0: Prep, 1: Core, 2: Integration, 3: Tests …).
2. Break work into tasks; use CP-{phase}.{n}, Depends, Responsible.
   - In Phase 0, check whether baseline capture tasks (screenshots, smoke checks, recording current behavior) are needed before implementation begins.
   - If the feature changes a runtime contract, API/UI flow, or critical helper, the Change Plan must include a docs audit, canonical doc update, and contradiction cleanup across `Doc/`, `docs/`, and `ai_docs/`.
   - **No-stub rule:** a task must not end with a stub implementation (“stub for the next phase,” “TODO: wire up”). If something cannot be implemented now, make it a separate task with an explicit dependency, not a placeholder inside another task.
   - **Cross-file consistency:** for tasks that add a new type/function to a package, explicitly say to check that no duplicate definition exists in the same package/module (grep before writing). Add a new implementation only if existing code cannot be reused for the approved goal.
   - Every task must reference an included Goal/FR or a mandatory project constraint. Do not add migrations, backward compatibility, healing, or old states to the plan without a corresponding PRD requirement.
3. **OQ Blocking Check:** tasks blocked by open OQs get `[BLOCKED: OQ-X]`.
4. Fill the Change Plan table: phase headings and task rows.
5. Write the table to `prd.md` using Edit/StrReplace/replace_file_content.
6. **Mini-loop decision rule:** if decomposition reveals new technical unknowns, the subagent classifies them:
   - `Step 9 mini` — genuine unresolved user decisions;
   - `Step 5 rewind` — a new adjacent path / mixed-use surface / main scenario was found;
   - `local close` — no unknowns remain or they can be resolved locally.
   Do not ask the user a formal “any new questions?” question.
7. **Transition:** if no new user decisions remain, finish.

**Step 14 subagent output contract:**
- Fill the Change Plan in `prd.md`.
- Return to the main flow:
  - a brief summary of phases;
  - critical dependencies / blockers;
  - new technical unknowns, if any.
- If new technical unknowns are found, the subagent must **not** ask the user directly; it must pass them to the main flow already classified as `Step 9 mini`, `Step 5 rewind`, or `local close`.
- If a genuine scope / boundary fork requires a user decision, return `decision_required` and `questions_for_user`.
- The main flow must not close Step 14 without a result from `prd_decomposer`.

## Degraded Mode (§11)

| Situation | Action |
|----------|--------|
| No input | Prompt; do not continue |
| Invalid project path | Report the error; ask for a path or whether to skip |
| Linear MCP fails | Proceed without team; estimate = expert |
| Codebase analysis fails | Proceed with an empty Technical Appendix; flag this in the PRD |
| User says “stop” / “cancel” | Stop; save state |

**Critical stop:** no input; path not found and the user has not confirmed skip.

---

## Intellectual Opponent (§2)

At every step, do not accept the user's conclusions as truth. Analyze the arguments and look for contradictions. Provide options a/b/c with reasoning.

> **Devil's Advocate:** in Step 12, the Intellectual Opponent mechanism is strengthened through role-based stakeholder simulation: the agent explicitly plays the attacking roles and the PRD Defender role.

---

## Result and Stop (Guardrail)

🛑 **CRITICAL RULE:** After the last active step in the `prd-assessment` pipeline (Step 14) is complete, the agent **MUST STOP COMPLETELY**.

You are strictly **PROHIBITED** from:
- Writing code or editing project files (for example, `schema.prisma`).
- Creating any implementation plans (for example, `implementation_plan.md`).
- Running terminal commands (database migrations, deployment, etc.).
- Starting implementation on your own without an explicit user request.

Return **ONLY** the following, in the selected assessment language:
- A link to the final PRD: `docs/<feature-slug>/prd.md`
- An offer to start implementation by invoking the `feature` skill or `/workflow-feature` with the PRD path.

Do nothing else until a new explicit request.
