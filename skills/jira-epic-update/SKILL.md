---
name: jira-epic-update
description: Use when the user says "epic修改", wants to update the Jira epic workflow for Shopee supply chain WFM or Asset PM, fill epic fields, create related tasks, reassign a POP request, or create an epic from a POP request.
---

# Jira Epic Update

This skill automates the Shopee supply chain WFM/Asset PM epic workflow.

Trigger this skill when the user:
- says `epic修改`
- wants to update a Jira epic
- wants to fill epic PRD or Developing fields
- wants to create a related Jira task
- wants to reassign a POP request
- wants to create an epic from a POP request

## What this skill covers

Two entry points are supported:
- Start from a POP request
- Start directly from an existing Epic

Typical workflow:
1. If starting from POP, optionally reassign the POP request to the PM.
2. If starting from POP, create the Jira Epic from POP and retrieve the new epic key.
3. Fill PRD-stage fields if needed.
4. Transition the Epic to `Developing` while sending all required fields in the transition request.
5. Create a linked Jira `Task`.

## Required inputs

Collect these inputs before making changes:

| Field | Required | Notes |
|---|---|---|
| Start point | yes | Ask whether to start from POP request or directly from Epic |
| POP issue key | required for POP flow | Example: `SPCPM-114983` |
| Epic key | required for Epic flow | Example: `SPWFM-5287` |
| Skip Step 1 | no | Skip PRD-stage updates only if the user explicitly asks or the Epic is already at PRD or later |
| Product Manager email | usually yes | If missing, read current Jira value first and confirm |
| PRD link | yes for Developing | Must be present before the Developing transition |
| Project Type | no | Default to `Feature Project` |
| UAT Type | no | Default to `Recommended UAT` |

Valid values:
- `Project Type`: `Feature Project`, `Technical Project`, `Maintenance`
- `UAT Type`: `Recommended UAT`, `Optional UAT`

## Authentication checks

Before any API call:

### Jira

Check `JIRA_TOKEN`.

- If present, use `Authorization: Bearer $JIRA_TOKEN`
- If empty, ask the user to generate one from `https://jira.shopee.io/secure/ViewProfile.jspa`

### POP

Check `POP_COOKIE`.

- If present, use `Cookie: $POP_COOKIE`
- If empty, ask the user to copy the full cookie string from Chrome DevTools for `pop.shopee.io`

## Execution flow

### Phase 0: POP flow

Use this phase only when the user starts from a POP request.

#### 0-A Reassign POP request to PM

Use the POP `request/product_line/update` endpoint.

Important:
- Reassign and Create Epic share the same endpoint.
- Reassign only needs `plan_assignee_email`.
- `product_line_name` must be correct.
- WFM usually uses `Supply Chain - SPX WFM (General)`.
- Asset usually uses `Supply Chain - Asset`.

#### 0-B Create Epic from POP

Use the same POP endpoint, but include `component` and the other required planning fields.

Component mapping:
- WFM -> `SPX-Workforce`
- Asset -> `Asset`

After creation, query `request/product_line/list` to retrieve the Jira epic key from `plans[].component_items[].epic_ticket.jira_issue_key`.

If the epic key is not returned immediately, wait briefly and retry.

### Phase 1: PRD-stage updates

Skip this phase when:
- the user explicitly says to skip Step 1
- the Epic is already at `PRD` or later and the user does not need these updates

If the Epic is not yet in `PRD`, first fetch available transitions and move it to the correct PRD transition.

Then fill these PRD fields:
- Financial Risk = `NA`
- Main Epic to trigger UAT to Local/CB = `Yes`
- FPM Signoff BRD Date = today
- Estimated PRD Sign Off Date = today

### Phase 2: Transition to Developing

This is the most fragile step.

Important rule:
- Shopee Jira validates required fields during the transition.
- Send the transition and all required `fields` together in one request.

Before the call, verify:
- Product Manager email is present
- PRD Link is present
- Project Type is valid
- UAT Type is valid

Default values if the user does not specify them:
- Project Type = `Feature Project`
- UAT Type = `Recommended UAT`

During the Developing transition, fill:
- Product Manager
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

### Phase 3: Create linked Task

Read the Epic `components` and `summary` first.

Project mapping:
- `SPX-Workforce` -> create Task in `SPWFM`
- `Asset` -> create Task in `SPAMS`

If components are ambiguous, ask the user whether it is a WFM or Asset request.

Create a Jira `Task` with:
- summary prefixed by `[PRD Review]`
- PM set to the target PM
- Epic link pointing to the epic key
- description containing the PRD link

## How to work during execution

When using this skill:
- Be explicit about the current phase and what data is still missing.
- Prefer reading current Jira values before asking the user to retype them.
- If a step fails, show the exact API error and stop instead of guessing.
- Never assume a transition id; fetch available transitions first.
- When a POP-created Epic key is missing, retry once after a short wait.

## Error handling

- Jira `401`: tell the user the Jira token is invalid or expired.
- Jira transition `400`: inspect the response `errors` field and report which required fields are missing or invalid.
- POP non-`200`: tell the user the POP cookie may be expired.
- POP list response without `jira_issue_key`: wait briefly and query again.
- Task creation failure: show the returned error and verify project key plus required fields.

## References

For concrete field ids, endpoints, payload shapes, and command templates, read:

- [references/jira-pop-fields.md](references/jira-pop-fields.md)
