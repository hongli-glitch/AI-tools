# Jira Fast Fields

Use this file only for exact field ids and endpoint syntax.

## Base URL

- `https://jira.shopee.io`

## Common fields

| Field | Id | Notes |
|---|---|---|
| Financial Risk | `customfield_14501` | option |
| Main Epic to trigger UAT to Local/CB | `customfield_39416` | option |
| FPM Signoff BRD Date | `customfield_49500` | date |
| Estimated PRD Sign Off Date | `customfield_36701` | date |
| Product Manager | `customfield_10306` | user by `name` |
| Project Type | `customfield_12411` | option |
| UAT Type | `customfield_43400` | option |
| PRD Link | `customfield_15707` | string |
| PRD Review End Date | `customfield_11546` | date |
| High Financial Risk | `customfield_43401` | option |
| High Operational Risk | `customfield_46203` | option |
| Cross-team dependency | `customfield_43402` | option |
| Impact to Open API | `customfield_43501` | option |
| Project Size M/L/XL | `customfield_43403` | option |
| 3rd Party Integration | `customfield_43404` | option |
| New Portal/Module/Page | `customfield_43405` | option |
| Epic Link | `customfield_10001` | string |

## Endpoints

- Read issue: `/rest/api/2/issue/{ISSUE_KEY}?fields=...`
- Read transitions: `/rest/api/2/issue/{ISSUE_KEY}/transitions`
- Transition issue: `/rest/api/2/issue/{ISSUE_KEY}/transitions`
- Create issue: `/rest/api/2/issue`
- Set assignee: `/rest/api/2/issue/{ISSUE_KEY}/assignee`

## Defaults

- Project Type = `Feature Project`
- UAT Type = `Recommended UAT`
- Risk/dependency/open-api/size/third-party/new-page = `No`

## Project mapping

- `SPX-Workforce` -> `SPWFM`
- `Asset` -> `SPAMS`
