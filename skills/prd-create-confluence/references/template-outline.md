# Template Outline

Use this page as the structural baseline:

- Template page: `3105852286`
- Strong example page: `2630790187`

## Required top-level sections

Keep this section order unless the user explicitly asks to simplify it.

1. `文档信息/Information`
2. `修改记录/Modification Record`
3. `目录/Catalog`
4. `需求背景/Background`
5. `目标/Goal`
6. `设计稿`
7. `整体设计`
8. `需求详情`
9. `异常场景汇总`
10. `风险点评估`
11. `非功能性要求/Non-functional Requirements`
12. `上线方案/Go-live Proposal`
13. `回滚及应急方案/Fall-back and contingency proposal`
14. `敏感字段隐藏指南/Sensitive information mocking guide`
15. `附录/Appendix`
16. `待办事项/To-do list`
17. `SPX Review Feedback链接`

## What good PRDs do well

Use the good PRD as a quality reference, not a copy source.

- Background is concrete and tied to real operations
- Goal is specific, not just “improve experience”
- Historical documents are linked early
- Overall design explains entity relationships and rule direction before UI detail
- Demand detail is broken into modules or subfeatures
- Tables are used for permission, scenarios, logic, and rule lists
- Market toggles, role differences, and boundary cases are explicitly called out

## Section guidance

### Background

Must explain:

- current user path
- current pain point
- business impact
- scenario variants
- historical document links
- user pain points and scenarios in clear English

### Goal

Include:

- primary business goal
- secondary efficiency or experience goal

### Overall Design

Prefer:

- entity relationships
- business flow
- state machine
- permission model
- feature decomposition

### Demand Detail

Prefer module-based structure:

- entry point
- containers or terminals
- target users
- expected behavior
- logic tables
- edge cases
- solution design
- UI behavior
- function behavior

## Document information rule

The `文档信息/Information` section should contain the Jira task produced by the actual epic workflow, not a stale template task.

If the template already contains a Jira item:

- replace the old task
- do not keep both old and new items unless the user explicitly wants multiple Jira links

## BRD and POP rule

For the source reference area in the PRD:

- use the BRD link if the user provides one
- if there is no BRD link but there is a POP link, write the POP link there instead

### Exception Summary

Collect the failure and corner cases in one place when they affect implementation or QA.

### Risk Assessment

Call out:

- historical logic reuse risk
- silent regression risk
- permission risk
- downstream dependency risk

## Create behavior

When creating a new page under a parent directory:

- use the parent page as ancestor
- preserve the above structure even if some sections only contain TODOs
- never omit state machine, permission, or historical logic just because the initial context is thin; add TODOs instead
