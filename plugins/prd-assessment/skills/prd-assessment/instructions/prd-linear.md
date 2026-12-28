---
name: prd-linear
description: Step 13 of /prd-assessment. Get team from Linear MCP — list_teams, list_users, list_cycles. Use when executing Step 13 of prd-assessment workflow.
---

# PRD Assessment — Step 13: Get Team (Linear)

When running Step 13 of the /prd-assessment pipeline, follow this instruction.

## MCP Server
- **Cursor:** `plugin-linear-linear`
- **Antigravity:** `linear-mcp-server` (calls `mcp_linear-mcp-server_toolname`)

---

## Actions

### 1. Team Selection
- **If `--team` is in the command** — use it.
- **Otherwise** — call the `list_teams` tool (or its equivalent on your MCP server, such as `mcp_linear-mcp-server_list_teams`); arguments are optional.
- Output: “Linear teams: [name1], [name2], … Specify a team name/key (for example, Toprent) or ‘skip’ to estimate without velocity.” Use names from the returned array.

### 2. After the User Picks a Team
- **get_team** (for teamId): call `get_team` (or `mcp_linear-mcp-server_get_team`) with arguments `{query: "Team key"}` to get the team ID (UUID).
- **list_users**: call `list_users` (or `mcp_linear-mcp-server_list_users`) with arguments `{team: "Team key"}` for Change Plan Responsible. The `team` parameter accepts a name or ID.
- **list_cycles**: call `list_cycles` (or `mcp_linear-mcp-server_list_cycles`) with arguments `{teamId: "<uuid>"}`; **teamId is required** (UUID from get_team). Velocity: completedScopeHistory, scopeHistory.

### 3. Optional Tools
- `get_team` — team details
- `list_issues` — per-assignee velocity (optional)
- `list_issue_statuses` — resolve the “Done” state type

### 4. Output
- Team members (`displayName`) → Responsible
- Velocity baseline (points/cycle) → calibrate estimates

### 5. Degraded
- **Linear MCP fails / is not connected** → proceed without team/velocity.
- Estimate = expert only; Responsible = “TBD”.

---

## Before Calling MCP

Check the tool schema (if the mcps folder is available) to use valid arguments.
