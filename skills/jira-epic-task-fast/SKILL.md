---
name: jira-epic-task-fast
description: Use when the user already has an existing Jira epic and wants the fastest path to move the epic forward, create a linked Jira task, optionally reassign the epic or task, and update PRD linkage. Best for repetitive daily execution where POP flow is not needed.
---

# Jira Epic Task Fast

Fast path for existing epics only.

Use this skill when:

- the user already has an epic key
- the user wants to create a linked task quickly
- the user wants to move the epic directly to `Developing`
- the user wants to attach a PRD link
- the user wants to reassign the epic or task

Do not use this skill for POP request handling. Use `jira-epic-update` for POP flows.

## Inputs

Collect or infer these fields:

- epic key
- PRD link
- PM email
  - if missing, read current Product Manager from the epic
- project type
  - default `Feature Project`
- UAT type
  - default `Recommended UAT`
- epic assignee email if reassignment is requested
- task assignee email if reassignment is requested

## Authentication

Require `JIRA_TOKEN`.

If missing, stop and ask the user to provide or export it.

## Fast workflow

Follow this order with as few API calls as possible.

### 1. Read epic once

Read:

- summary
- components
- status
- Product Manager
- PRD link
- assignee

This single read should provide most values needed later.

### 2. Decide whether to move to PRD

If epic is before `PRD`, fetch transitions and move it to `PRD`.

Important:

- if the transition requires PRD-stage fields, send those fields in the same transition call
- do not first send an empty transition and wait for Jira to reject it

PRD-stage defaults:

- Financial Risk = `NA`
- Main Epic to trigger UAT to Local/CB = `Yes`
- FPM Signoff BRD Date = today
- Estimated PRD Sign Off Date = today

### 3. Move to Developing

Fetch transitions only if needed.

Default behavior:

- if the epic is before `PRD`, first move it to `PRD`
- then continue to `Developing` in the same run unless the user explicitly asks to stop at `PRD`

If epic is not yet `Developing`:

- transition to `Developing`
- send all required fields in the same call
- follow the same field bundle used by `jira-epic-update` so the fast path and full path stay aligned

Use:

- PM
- Project Type
- UAT Type
- PRD Link
- PRD Review End Date = today
- Estimated PRD Sign Off Date = today
- High Financial Risk = `No`
- High Operational Risk = `No`
- Cross-team dependency = `No`
- Impact to Open API = `No`
- Project Size M/L/XL = `No`
- 3rd Party Integration = `No`
- New Portal/Module/Page = `No`

If `PRD Link` is missing and Jira requires it for the `Developing` transition:

- stop and ask the user for the PRD link
- do not silently leave the epic at `PRD` unless the user explicitly wants that

Warning:

- Jira transition metadata may report `PRD Link` as not required, but the actual transition can still reject the request with `Field PRD Link is required.`
- if this happens, treat `PRD Link` as effectively required and ask the user for it

### 4. Create linked task

Project mapping:

- component `SPX-Workforce` -> task project `SPWFM`
- component `Asset` -> task project `SPAMS`

Create a `Task` with:

- summary = `[PRD Review] {epic summary trimmed if needed}`
- Epic Link = epic key
- Product Manager = PM
- description containing `PRD Link: {PRD_LINK}`

### 5. Optional reassignment

If the user requests reassignment:

- update epic assignee
- update task assignee

Do not change assignees unless the user asked for it.

### 6. Verify

Confirm:

- epic status
- epic PRD link field
- created task key
- task description contains PRD link
- epic assignee if changed
- task assignee if changed

## Speed rules

- Read the epic once up front instead of re-reading between every step
- Fetch transitions only when a status move is actually required
- Do not ask the user to confirm defaults already defined by this skill
- Prefer one-shot transition payloads with required fields included
- Prefer direct transition to `Developing` as the normal end state for existing-epic execution
- Stop immediately on Jira validation errors and show the exact failing field

## Error handling

- `401`: Jira token invalid or expired
- transition `400`: inspect returned `errors` and retry with the missing required fields only if clearly understood
- if Jira returns `customfield_15707: Field PRD Link is required.`, stop and ask for the PRD link instead of retrying blindly
- task creation `400`: verify task project, epic link field, and PM field format

## References

Read only when exact field ids or endpoint templates are needed:

- [references/jira-fast-fields.md](references/jira-fast-fields.md)
