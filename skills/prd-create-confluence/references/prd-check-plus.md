# PRD Check Plus

Run this after drafting and before writing back.

## User and business check

- Who is the target user
- What task is the user ultimately trying to finish
- What is the current operation path
- Which steps are high-frequency
- What is painful in the current path
- What scenario subtypes exist
- What business problem is being solved
- Does Background clearly describe pain points and scenarios in English

If any answer is unclear, patch the Background or Goal section.

## Solution check

- Is the solution built from the business problem rather than jumping straight to UI
- Are feature points listed explicitly
- Are entities and responsibilities separated clearly
- Can engineering identify the main mechanism from the PRD alone
- Does demand detail explain both UI and function behavior

## Historical logic check

- Were historical PRDs or docs searched first
- Does this PRD reuse old logic
- If yes, is the reused logic explicitly referenced
- If old logic is bypassed or replaced, are downstream side effects explained
- Are merge, recreate, reservation, release, or quantity side effects covered when relevant

## Jira and source-reference check

- Has the PRD been created first before Jira task backfill
- Is the Jira item in document information the new task instead of the template placeholder
- Does the epic PRD link field point to the created PRD
- Does the generated Jira task description contain the PRD link
- If the user requested epic reassignment, was the epic assignee updated correctly
- If BRD link is absent but POP link exists, is the POP link written into the source-reference area

## State machine check

Apply when the feature has statuses, approval, lifecycle, or cross-entity transitions.

- Is there a state machine or transition table
- Are trigger conditions clear
- Are terminal states clear
- Are parent-child entity impacts clear
- Are cancellation, expiry, and no-op cases covered

## Permission check

Apply when different roles, terminals, or menus are involved.

- Is the permission path clear
- Is the role-owner clear
- Is menu visibility vs operation permission differentiated
- Is no-permission behavior clear
- Is data permission or scope restriction needed

## Interaction and UX check

- Is entry point clear
- Is success feedback clear
- Is failure feedback clear
- Is empty state clear
- Can users tell different failure reasons apart

## QA and implementation check

- Can QA derive measurable cases
- Are concurrency or race risks called out
- Are min and max boundaries covered
- Are special statuses and exception paths covered
- Are non-functional requirements needed

## Severity hints for self-fix

Patch the PRD before writing if any of these are missing:

- core user task
- current path
- feature list
- historical logic dependency
- state machine for status-heavy logic
- permission points for role-heavy logic
- boundary or exception cases that block QA
