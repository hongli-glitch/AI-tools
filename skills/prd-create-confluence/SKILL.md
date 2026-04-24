name: prd-create-confluence
description: Use when the user wants to generate a PRD from business context, BRD notes, POP notes, meeting notes, or rough requirements, especially when they also provide a Confluence directory or page link and want the PRD created under that directory using a standard template. Supports creating the PRD page first, then creating a Jira task from the related epic flow, transitioning the epic when needed, and writing the task link back into the PRD document information. Includes built-in PRD quality checks covering pain points, user journey, feature list, state machine, permission points, historical logic, edge cases, and implementation risks.
---

# PRD Create for Confluence

Create a structured English PRD from rough context, create it in Confluence, then complete Jira linkage and PRD self-check.

## Use this skill when

- the user asks to create a PRD
- the user gives business context and wants a PRD draft
- the user gives POP context and wants a PRD generated from it
- the user gives a parent directory as a Confluence link or page
- the user wants the PRD to follow a known template
- the user wants the PRD created directly under a Confluence directory

## Inputs

Expect these inputs when available:

- business context, BRD notes, meeting notes, screenshots, or rough ideas
- BRD link if available
- POP link if available
- epic key if available
- epic assignee email if the user wants the epic reassigned
- PRD title or working title
- parent directory
  - this may be a Confluence page link
  - this may be a page id
  - this may be a directory title under a known space

If one critical item is missing, make a reasonable inference first and only ask if the risk is material.

If the user asks to update epic assignee and does not give a different target, use the explicitly requested assignee for that run.

## Default source-link rule

For the PRD body:

- if the user provides a BRD link, put the BRD link in the PRD
- if the user does not provide a BRD link but provides a POP link, use the POP link in the BRD field or source-reference position
- do not leave the source reference blank when one of the above links exists

## References to load

Always read these references before drafting:

- [template-outline.md](references/template-outline.md)
- [prd-check-plus.md](references/prd-check-plus.md)

If the task is in supply chain WFM or Asset Management, also read:

- [/Users/hong.li/.codex/skills/prd-review-wfm-asset/SKILL.md](/Users/hong.li/.codex/skills/prd-review-wfm-asset/SKILL.md)

If the user also expects Jira task and epic handling, read:

- [/Users/hong.li/.codex/skills/jira-epic-update/SKILL.md](/Users/hong.li/.codex/skills/jira-epic-update/SKILL.md)
- [/Users/hong.li/.codex/skills/jira-epic-task-fast/SKILL.md](/Users/hong.li/.codex/skills/jira-epic-task-fast/SKILL.md)

## Workflow

Follow this order.

### 1. Resolve the parent directory

If the user gives a Confluence link:

- extract `pageId` when present
- otherwise resolve the page by title or URL through Confluence search/read
- identify the target parent page and space key

If the user gives a plain page id:

- read that page to get parent metadata

If the user gives only a directory title:

- search Confluence to find the most likely target page
- if multiple likely matches remain, ask one concise clarifying question

### 2. Understand the requirement before writing

Do not jump into template filling. First infer:

- who the target users are
- what task they are ultimately trying to complete
- what their original operation path is
- which steps are high-frequency
- where the current pain points are
- what scenario variants exist
- what business problem must be solved

Summarize the above in working notes, then draft the PRD.

### 2.5 Language rule

Write the PRD in English by default unless the user explicitly asks for Chinese.

### 3. Search historical logic first

Before finalizing solution details, search historical Confluence documents using the module name and feature keywords.

Look specifically for:

- old PRDs
- state transitions
- permission paths
- formula or quantity logic
- historical merge, recreate, reservation, or release logic

Do not flag something as missing if it is clearly reused from historical logic and not contradicted by the new requirement.

### 4. Draft the PRD in template order

Use the template structure from `template-outline.md`.

Write content in product language:

- clear problem framing
- explicit user path
- structured feature list
- solution built from business problem, not random UI first
- UI and interaction explained only after the business logic is clear

Mandatory writing focus:

- `Background` must describe user pain points and scenarios
- `需求详情` must describe the requirement solution, UI, and function behavior
- if a module has status-driven logic, add a state machine or transition table
- if a module has role differences, add permission points or permission notes

When information is missing:

- write a concrete draft if the inference is low-risk
- otherwise add `[TODO: ...]`

### 5. Mandatory content checks while drafting

The PRD must cover these when applicable:

- background and goal
- historical documents and reused logic
- feature list
- user flow or process flow
- state machine when statuses exist
- permission points when roles differ
- boundary and exception cases
- non-functional requirements
- go-live and rollback considerations

### 6. Run PRD self-check before write-back

Apply the checklist in `prd-check-plus.md`.

At minimum verify:

- the user task is explicit
- the original path is reconstructable
- the pain point is concrete
- feature rules match the stated problem
- status-driven logic has a state machine or equivalent transition table
- role differences have permission points
- historical logic conflicts are called out
- QA can derive acceptance cases

If major gaps remain, patch the PRD first. Do not write an obviously incomplete draft unless the user explicitly wants a rough skeleton only.

### 7. Create the PRD page

Prefer creating the page directly under the target parent directory.

If a write-capable Confluence MCP tool exists, use it.

If no create tool exists but network access is available, use the Confluence REST API to create a child page under the resolved parent:

- use the target parent as `ancestors`
- preserve the template section order
- store the final body in Confluence storage format

### 8. Create task and update epic

After the PRD page is created:

- if the user already has an epic key and POP flow is not needed, prefer `jira-epic-task-fast`
- use `jira-epic-update` only when POP flow is needed, or when the task clearly requires the full workflow
- pass the PRD link into that epic workflow
- let `jira-epic-update` handle:
  - required epic field updates
  - epic status transition when needed
  - Jira task creation
- if the user asked to change epic assignee, update the epic assignee as part of this Jira flow
- use the task generated from that epic workflow as the Jira item shown in `文档信息/Information`
- if the template contains an old or placeholder Jira item, replace it instead of appending duplicates

Do not manually create a fallback Jira task first when one of the Jira skills applies. The intended sequence is:

1. create PRD
2. call `jira-epic-task-fast` for existing epic fast path, or `jira-epic-update` for POP/full path
3. if requested, update epic assignee
4. get the generated task key or task link
5. write that task back into `文档信息/Information`

When creating the Jira task through that flow:

- make sure the task description contains the PRD link
- make sure the epic PRD link field is also filled with the same PRD link

### 9. Final verification

After creation:

- read the page back
- verify title, parent directory, and key sections
- verify the Jira item in document information is the new task link, not the template placeholder
- verify the epic PRD link field points to the created PRD
- verify the generated task description contains the PRD link
- confirm that the created PRD matches the template structure

## Writing rules

- Favor structured sections, lists, and tables over long paragraphs
- Keep the language direct and implementation-safe
- Use bilingual section titles only if the template uses them
- Do not output generic PM filler
- When a feature introduces statuses, permissions, or historical behavior changes, make them explicit
- Use Mermaid only when the destination supports it; otherwise use structured text or tables
- In `Background`, explain the user pain point, scenario, original operation path, and business impact
- In `需求详情`, explain the requirement solution, UI behavior, and function behavior
- Keep the final wording in English even if the source notes are mixed Chinese and English

## Output expectations

When the skill is used successfully, the result should be:

- a new PRD page created under the requested Confluence directory
- content aligned to the template
- content written in English
- obvious gaps either filled or marked with `[TODO]`
- a Jira task created from the epic workflow when requested
- the Jira task should come from the `jira-epic-update` skill flow when an epic key is available
- the task link written back into `文档信息/Information`
- a brief confirmation stating what page was created and what major assumptions were made
