# Codex Skills for PRD and Jira Workflow

This repository contains a sanitized, shareable copy of several local Codex skills used for PRD creation, PRD review, and Jira epic workflow execution.

No personal tokens are included in this repository.
All credentials must be provided through local environment variables on each user's machine.

## Included Skills

### 1. `jira-epic-update`

Purpose:
- Handle the full Jira epic workflow for Shopee WFM or Asset requests
- Support both POP-based flow and existing-epic flow
- Fill required Jira fields, move epic status, and create linked tasks

Strengths:
- Covers the full workflow instead of only one Jira action
- Handles PRD-stage and Developing-stage field requirements
- Useful when the request starts from POP or needs more complete process coverage

How to trigger:
- Ask to update an epic
- Ask to create an epic from POP
- Say `epic修改`
- Ask to fill epic fields, move epic status, or create a related Jira task

Path:
- [skills/jira-epic-update/SKILL.md](skills/jira-epic-update/SKILL.md)

### 2. `jira-epic-task-fast`

Purpose:
- Handle the fastest path for an already existing Jira epic
- Move the epic forward, usually to `Developing`
- Optionally reassign the epic or task
- Create a linked Jira task quickly

Strengths:
- Fewer API calls than the full epic skill
- Best for repeated daily execution when the epic already exists
- Uses the same Developing transition field bundle as the full epic skill

How to trigger:
- Provide an existing epic key
- Ask to move an epic status quickly
- Ask to update Product Manager, assignee, or create a linked task for an existing epic

Path:
- [skills/jira-epic-task-fast/SKILL.md](skills/jira-epic-task-fast/SKILL.md)

### 3. `prd-create-confluence`

Purpose:
- Generate a structured PRD from rough context, POP notes, BRD notes, or meeting notes
- Create the PRD under a target Confluence directory
- Optionally connect the PRD to Jira workflow and write the generated task link back into the PRD

Strengths:
- Works from incomplete business context
- Enforces a reusable PRD structure
- Includes built-in quality checks for pain points, user path, permissions, historical logic, edge cases, and state machine coverage
- Supports BRD link and POP link fallback behavior

How to trigger:
- Ask to create a PRD
- Provide business context plus a Confluence directory
- Provide POP context and ask to generate a PRD

Path:
- [skills/prd-create-confluence/SKILL.md](skills/prd-create-confluence/SKILL.md)

### 4. `prd-review-wfm-asset`

Purpose:
- Review PRDs for SPX WFM, WMS WFM, and Asset Management scenarios
- Validate interaction logic, historical logic consistency, permission scope, and boundary cases

Strengths:
- Forces historical document lookup before review
- Reviews the PRD from technical, interaction, testing, and business perspectives
- Produces a structured issue list instead of generic feedback

How to trigger:
- Ask to review a PRD
- Ask to review a WFM or Asset requirement
- Ask for boundary case review, permission review, or historical logic conflict analysis

Path:
- [skills/prd-review-wfm-asset/SKILL.md](skills/prd-review-wfm-asset/SKILL.md)

## Repository Structure

```text
skills/
  jira-epic-update/
  jira-epic-task-fast/
  prd-create-confluence/
  prd-review-wfm-asset/
```

## Authentication

This repository intentionally does not store any private tokens.

Expected local environment variables may include:
- `JIRA_TOKEN`
- `POP_COOKIE`
- `CONFLUENCE_TOKEN`

Use a local shell profile or `.env` loader on your own machine. Do not commit secrets.

## Local Installation

Copy the desired skill folders into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/jira-epic-update ~/.codex/skills/
cp -R skills/jira-epic-task-fast ~/.codex/skills/
cp -R skills/prd-create-confluence ~/.codex/skills/
cp -R skills/prd-review-wfm-asset ~/.codex/skills/
```

## Safety Notes

- Do not paste personal tokens into any tracked file.
- Do not commit cookies, OAuth credentials, or generated token files.
- If you adapt these skills for your own workflow, keep credentials in environment variables only.
