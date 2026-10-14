---
name: get-started
description: Connect to a Tiora QA workspace and run the core test-management workflow through MCP tools.
---

# Get started with Tiora

Tiora is a QA test management workspace. After OAuth in Cursor, this plugin is bound to one Workspace. Use Hybrid MCP tools without inventing a Workspace id.

## First connection

1. Confirm the grant with `connection` and note the Workspace name, Projects, and scopes.
2. If multiple Projects exist, prefer `projectPrefix` when creating artifacts.
3. Prefer Artifact Keys (for example `PAY-T12`, `PAY-R3`, `PAY-D7`) when referring to existing items.

## Core workflows

### Search

Use `search` with a short query to find Tests, Test Runs, and Defects. Summarize keys and titles; do not invent results.

### Create or revise a test case

Use `save_test_case` with a clear Objective and discrete steps. Prefer multiple `content.steps` entries over one numbered instruction blob. Use `create_test_cases` for batch authoring.

### Run tests and record results

1. Create a run with `create_test_run` when needed (or from a Run Recipe via `recipeKey` / `recipeSlug`).
2. Read progress with `get_test_run` or `list_test_runs`.
3. For automation-style loops, use `claim_next_execution` then `record_result` (`PASSED`, `FAILED`, `BLOCKED`, or `SKIPPED`).

### File defects from failures

Use `file_defect` from a failed execution when possible. Keep the actual result. Use `update_defect`, `get_defect`, or `retest` for follow-up.

## Boundaries

- Do not claim access outside the connected Workspace.
- Do not transfer money, delete the Workspace, or change billing.
- If a tool returns an auth or permission error, ask the user to reconnect from Tiora Settings → Connectors.
