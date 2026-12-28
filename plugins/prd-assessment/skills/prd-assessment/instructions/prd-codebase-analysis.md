---
name: prd-codebase-analysis
description: Step 4 of /prd-assessment. Analyze project structure, dependencies, and entry points; save the result to codebase-analysis.md. Use when executing Step 4 of the prd-assessment workflow.
---

# PRD Assessment — Step 4: Codebase Analysis

When running Step 4 of the /prd-assessment pipeline, follow this instruction. Write generated analysis, checkpoints, and prompts in the selected assessment language.

## Input

Confirmed project path (from Step 3).

---

## Actions

### 1. Validate Path

- If the path is invalid/empty, report the error and ask for a valid path or whether to “skip.”
- **Degraded:** if the user confirms skip, proceed with an empty Technical Appendix and flag this in the PRD.

### 2. Analyze

- **Structure:** folders, key files
- **Dependencies:** package.json, requirements.txt, go.mod, pyproject.toml
- **README:** project overview
- **Entry points:** main, app entry, CLI
- **Shared utils:** common modules
- **Test setup:** test structure
- **Build/deploy config:** build configuration

### 2a. Baseline Reality Check (required)

Before making conclusions about target implementation, separate:

| Category | What to record |
|----------|----------------|
| **Confirmed baseline** | What already exists in code, tests, docstrings, or project documentation |
| **Partial baseline** | What is partly or asymmetrically implemented |
| **Missing** | What is genuinely absent from the system |
| **Target state** | What should exist after implementation |

Rules:
- Any claim that can be checked locally **must be checked now**, not left as “we'll check later.”
- If the Business PRD describes target state as the current baseline, mark this as a discrepancy for the Scope Checkpoint.
- If the primary product path looks counterintuitive (for example, technically complex but most common), explicitly mark it as the **main scenario**, not a fallback/edge case.

### 2b. Runtime Documentation Check (required for critical helper/API/status contracts)

For critical runtime contracts and helpers, check:
- whether the method/class itself has a **docstring**;
- whether it is described in `Doc/`, `docs/`, or `ai_docs/`;
- which documents are **canonical**, which are **supporting**, and which are **historical/assessment**;
- whether code, tests, and documentation contradict one another.

If existing documentation differs from the code, record documentation drift instead of asking the user an open question.

### 3. Map

- Where the new feature fits
- Integration points
- Constraints: frameworks, conventions, limits

### 3a. Adjacent Scope Check (required)

Before deepening analysis or moving to later steps, the agent must build an inexpensive `scope radar` instead of silently continuing with the first surface found.

Explicitly identify:

| Category | What to record |
|----------|----------------|
| **Primary surface** | What is definitely in scope under the current request |
| **Adjacent similar surfaces** | Neighboring features of the same class that appear similar in meaning or mechanics |
| **Shared runtime surfaces** | Shared pipeline/task/status/fallback/orchestration seams |
| **Scope forks** | Where an include/exclude/defer choice changes the PRD and later steps |

Rules:
- Search not only for adjacent paths but also for **same-class sibling flows**.
- First determine whether a sibling feature sharing runtime/pipeline/status semantics could change the primary goal's outcome, risk, or behavior. If not, record it as out of scope without escalation.
- Do not expand scope merely because a sibling feature is similar. Raise it in the Scope Checkpoint only for a genuine fork that changes the PRD.
- Ask the user only about a choice that cannot be resolved from code or already accepted requirements.

### 3b. External System Analysis (required for `integration`; for `backend`/`architecture` when external dependencies exist)

If Feature Classification = `integration` **or** the PRD mentions external APIs / third-party services:

#### When to Run

- **Required:** Feature Classification = `integration`.
- **As needed:** `backend` or `architecture` when FR/Goals mention an external service, API, or third-party webhook.
- **Skip:** `UI-only` or features without external dependencies.

#### Information Sources

The agent **must** try to get information from every available source (in priority order):

1. **Project documentation:** `docs/`, `ai_docs/`, README — search for mentions of the external service.
2. **Existing integrations in code:** grep the service name, URL patterns, and SDK imports.
3. **Public API documentation:** if the documentation URL is known or can be inferred from the service name, use WebFetch / WebSearch to find:
   - base URL, API versioning;
   - authentication (API key, OAuth2, JWT, Basic);
   - rate limits / throttling;
   - data format (JSON, XML, SOAP);
   - pagination;
   - webhook support (incoming/outgoing).
4. **User:** if docs are unavailable or restricted, ask: “Do you have API documentation for [service]? Attach a file or provide a URL.”

#### What to Analyze

For every external system mentioned in the PRD:

| Aspect | What to find out | Impact on PRD |
|--------|------------------|---------------|
| **Authentication** | Type (API key, OAuth2, JWT); whether refresh is needed; who issues credentials | → FR: secret storage, token rotation |
| **Rate limits** | Requests per minute/hour; burst limits; behavior on limit (429, backoff) | → FR: throttling, queue, retry strategy |
| **Data format** | JSON / XML / SOAP / GraphQL; encoding; max payload size | → FR: field mapping, validation, transformation |
| **Versioning** | Current API version; deprecation policy; history of breaking changes | → Risk: API may change; FR: pin the version |
| **Sandbox / test environment** | Whether a sandbox exists; differences from production; whether a separate key is needed | → Change Plan: sandbox setup task |
| **Availability / SLA** | Uptime guarantees; downtime behavior; maintenance windows | → FR: fallback, retry; Risk: external dependency |
| **Webhook support** | Whether webhooks exist; callback format; provider retry policy | → FR: webhook handler, HMAC verification |
| **Pagination** | Type (offset, cursor, page); max items per page | → FR: handling large data volumes |
| **Error format** | Error structure; codes; human-readable messages | → FR: error mapping, logging |
| **SDK / libraries** | Official SDK for our stack; quality; maintenance | → Technical decision: SDK vs raw HTTP |

#### Degraded

- Public documentation is unavailable → ask the user for a URL or file.
- The user does not provide it → record an **OQ with an owner and deadline** in prd.md: “External API documentation for [service] is not available. Owner: [PM/Tech Lead], Deadline: before CP-0.x”.
- Information is partial → record what is known; record unknowns as OQs.

### 3c. Prior Art Analysis

Check the existing path and nearby implementations that could achieve part of the agreed goal. Start with direct callers, the model, and the service/helper; search more broadly across the project only for specific behavior or a contract from the PRD.

1. **Find existing implementations** using goal, entity, and specific contract keywords in relevant modules and project documentation.
2. **Analyze each implementation found:**

| Aspect | What to record |
|--------|----------------|
| **Location** | File/folder path |
| **What it does** | Brief description (1–2 lines) |
| **Mechanisms** | Auth, feature flag, settings UI, webhook, error handling |
| **Status** | Active in production / outdated / experimental |
| **Reuse** | What can be used as-is, adapted, or not used |
| **Conflicts** | Whether overlap is possible (duplicate endpoint, table, flags) |

3. **Conclusion:** if a similar mechanism covers the goal, reuse or extend it instead of designing from scratch. Briefly record the decision in `codebase-analysis.md`; add a Prior Art section to the PRD only when it helps explain a material boundary or choice.

> ⚠️ **Format of the `## 1.4 Prior Art` section in prd.md — final conclusion only:**
> - Briefly list only mechanisms that are actually used or rejected.
> - Give the reason for a new mechanism if an existing one does not fit.
> - **Prohibited:** inserting MBQ answers (format “MBQ-N answer: X”), a/b/c options, analysis process, or phrases such as “analysis below” or “reuse decision.” The PRD contains decisions, not reasoning history.

> If an existing mechanism covers the goal and using it does not change behavior or risk, record the reuse without a separate user question. Escalate only if the choice between reuse and a new approach changes scope, behavior, or a confirmed risk.

### 3c.1. Request Path Audit (required for `integration` and `architecture`)

If Feature Classification = `integration` or `architecture` **and** the feature introduces a new domain, proxy, CDN, or changes request routing:

#### Goal

Ensure that **every request type** from the user is explicitly assigned to a specific server/domain. This prevents some resources from remaining on an old server and bypassing the proxy.

#### Algorithm

1. List all **resource types** requested by the client (browser/app): HTML pages, JS/CSS/images, API calls, WebSocket, media.
2. For each type, draw the full path: client → each hop (domain, protocol, service) → final response.
3. Mark hops that **change** because of the feature (move to a new domain/proxy).
4. Check unaffected hops: are they intentionally supposed to remain on the old server, or is this a gap?
5. Check for HTML/JS/CSS links (including `{% static %}`, hardcoded URLs, `STATIC_URL`) that point to the old domain and are not covered by the changes.

#### Result

Add a `## Request Path Audit` section to `codebase-analysis.md` with a table:

| Resource type | Current path | New path (after feature) | Changes? | Gap? |
|---------------|--------------|--------------------------|----------|------|
| HTML (Web App page) | browser → MAIN_DOMAIN → Django | browser → PROXY_DOMAIN → cmd/proxy → Django | ✅ | — |
| JS/CSS static | browser → MAIN_DOMAIN/static/ → Django | browser → PROXY_DOMAIN/app/static/ → Nginx (disk) | ✅ | — |
| API call | browser → MAIN_DOMAIN/api/ → Django | browser → PROXY_DOMAIN/bot/api/ → cmd/proxy → Django | ✅ | — |
| `{% static %}` references in templates | generated as `/static/bot/...` | requires `STATIC_URL = /app/static/` | ✅ | check |

**Symptom if skipped:** after deployment, some requests go directly to the main server and bypass the proxy.

### 3d. Architectural Inefficiency Analysis (required for `backend` and `architecture`)

For Feature Classification = `backend` or `architecture`, analyze whether the feature touches code with architectural inefficiencies worth fixing alongside it.

#### Goal

Find patterns where the current implementation works but is inefficient in cost, performance, or complexity, and where the feature creates a natural refactoring point.

#### What to Look For

| Pattern | Examples | How to find it |
|---------|----------|----------------|
| **Duplicate computation** | The same data is computed multiple times in one pipeline (for example, embeddings, expensive SQL queries) | Trace data from input to output; look for repeated calls to the same functions with the same arguments |
| **Discarded results** | An expensive result is used only for an intermediate check and discarded, then a similar result is recomputed | Look for functions whose return value is not saved or passed onward |
| **Wrong abstraction level** | Logic is in the wrong place (for example, ML computation in a web process, I/O in a synchronous context) | Look for heavy operations called in contexts without workers |
| **Excessive round trips** | N+1 DB queries, repeated HTTP calls to one endpoint | Missing `select_related`/`prefetch_related`; httpx/requests inside a loop |
| **Mixed responsibilities** | One module does several unrelated things, making each harder to change | Look for classes/functions with several independent responsibilities |
| **Data volume — operational risk** | The approved goal includes backfill, bulk UPDATE, or index creation on a large table (>50k) | Check the size of the affected table only and record the execution method. Do not add bulk processing or backfill just because the schema changes |

#### Algorithm

1. For each module the feature **reads or modifies**, trace the complete data flow through it.
2. Ask: “What expensive operations run on this path?” (DB, ML inference, HTTP, CPU-bound)
3. Ask: “Do these operations run exactly as many times as needed?”
4. If not, record an **Architectural Finding** (see Output format).
5. **Writer map (required for `backend`/`architecture` when the DB schema changes):** for each table the PRD creates, changes, or adds invariants for, find **every place in the codebase** that writes to it (services, management commands, admin, migrations, signals, Celery tasks). Grep for the model name and table name. The goal is to ensure the new invariant (filter, constraint, inclusion rule) is enforced by **all** writers, not just the main service. Report noncompliant writers in the Scope Checkpoint as affected files.

#### Architectural Finding Rule

1. Record a finding only if it relates to the feature path, blocks reuse, or creates a material confirmed risk.
2. For such a finding, compare the fix with a simpler option and existing mechanisms.
3. Do not add unrelated architecture work to the current PRD or require a separate tech-debt entry for every observation.
4. If the decision clearly follows from the goal and code, recommend it without asking. Raise it in the Scope Checkpoint only if the choice changes the goal, user behavior, or a material risk.
5. Do not assume a workaround is wrong: assess whether it achieves the goal and controls risk within the agreed scope. If not, show the specific consequence.

### 4. Output

Save to `docs/<feature-slug>/codebase-analysis.md`:

```markdown
# Codebase Analysis — [Feature]

## Structure
[Description of folder structure and key files]

## Dependencies
[package.json / requirements.txt / etc.]

## Entry Points
[main, app, CLI]

## Integration Points
[Where the feature integrates]

## Constraints
[Frameworks, conventions, limitations]

## Baseline Reality Check

| Area | Confirmed baseline | Partial / gap | Target state |
|------|--------------------|---------------|--------------|
| [Behavior / contract] | [what is confirmed] | [what is partly implemented or missing] | [what should exist after implementation] |

## Runtime Documentation

- **Canonical doc:** [path or “not identified”]
- **Supporting docs:** [list]
- **Historical / assessment docs:** [list]
- **Documentation drift:** [what differs between code and docs]

## Prior Art (if applicable)

### [Existing implementation name]
- **Path:** [pages/api/integrations/... or lib/...]
- **What it does:** [brief description]
- **Mechanisms:** [auth, feature flag, settings UI, webhook handler]
- **Status:** [production / outdated]
- **Reuse:** [what exactly and how]
- **Conflicts:** [yes/no; if yes, what overlaps]

## External Systems (if applicable)

### [System name 1]
- **API Docs:** [URL or “unavailable — see OQ-X”]
- **Auth:** [authentication type]
- **Rate Limits:** [limits or “unknown”]
- **Data Format:** [JSON/XML/etc.]
- **Versioning:** [current version, deprecation policy]
- **Sandbox:** [yes/no, URL]
- **SLA / Availability:** [uptime, maintenance windows]
- **Webhooks:** [support, format]
- **SDK:** [yes/no, name, quality]
- **Key constraints:** [what affects implementation]
- **Risks:** [breaking changes, downtime, pricing changes]

## Architectural Findings (if applicable)

### [Inefficiency name]
- **Pattern:** [duplicate computation / discarded result / wrong abstraction level / N+1 / mixed responsibilities]
- **Where:** [file:line → file:line]
- **Description:** [what is inefficient and why]
- **Cost of the problem:** [approximate overhead: N extra get_embedding() calls per vacancy, ~X sec/request, $Y/month, etc.]
- **Correct solution:** [specific architectural fix, not a workaround]
- **User decision:** [a — fix / b — tech debt / c — leave as is]
```

### 5. Scope Checkpoint (→ Step 2)

After saving `codebase-analysis.md`, do the following:

1. Form a **list of changes to the picture** compared with the Business PRD from Step 2:
   - new technical constraints (for example: “the library in use does not support X”);
   - incompatibilities (for example: “the existing DB schema conflicts with the proposed approach”);
   - simplifications (for example: “the required module already exists, so scope is smaller than expected”);
   - discrepancies between confirmed baseline and target-state wording in the PRD;
   - a main scenario that was incorrectly described as a fallback/edge case;
   - documentation contradictions and whether a canonical doc must be chosen;
   - same-class sibling flows or shared runtime surfaces if they could change the agreed goal, behavior, or risk.

2. If findings could change the goal, scope, behavior, or a material risk, show the user:

   ```
   ## Scope Checkpoint (Step 4 → Step 2?)

   Codebase analysis found:
   - [list changes, if any]
   - [Adjacent similar surfaces / same-class sibling flows, if any]

   Does this affect the PRD scope or Goals?
   - a) Yes — revisit Goals/FR (return to Step 2)
   - b) No — continue to Step 5
   ```

   Ask a decision-shaped question about a sibling flow only if the choice genuinely changes the agreed goal, behavior, or risk:

   ```text
   I also found [Sibling Feature], which uses a similar [runtime/pipeline/status] surface.
   Should it be included in this PRD's scope or recorded as explicitly out of scope?
   ```

3. If the answer is **a** → run Step 2 (revise prd.md), then continue to Step 5.
4. If the answer is **b** → continue to Step 5.

If there are no findings requiring a decision, do not ask a checkpoint question; show a brief summary and proceed automatically to Step 5.

### 6. Degraded

- Invalid path and user has not confirmed skip → **Critical stop**.
- Analysis partially fails → save what was completed; flag this in the PRD.

---

## Completeness

- 25% — Path set
- 50% — Partial analysis (structure, dependencies)
- 60% — Baseline Reality Check and Runtime Documentation Check complete
- 70% — Full internal analysis; constraints identified
- 75% — Architectural Inefficiency Analysis complete (for `backend`/`architecture`) or N/A
- 80% — External Systems analyzed (for `integration`) or N/A
- 100% — Scope Checkpoint complete (including escalation of Architectural Findings, if present)
