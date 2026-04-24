# Jira and POP Reference

Use this file only when the task requires exact field ids, endpoint names, or request payload details.

## Jira base URL

- `https://jira.shopee.io`

### Jira custom fields

| customfield | Name | Type |
|---|---|---|
| `customfield_14501` | Financial Risk | option: High/Medium/Low/NA |
| `customfield_39416` | Main Epic to trigger UAT to Local/CB | option: Yes/No |
| `customfield_49500` | FPM Signoff BRD Date | date |
| `customfield_36701` | Estimated PRD Sign Off Date | date |
| `customfield_10306` | Product Manager | user: `{"name":"xx@shopee.com"}` |
| `customfield_12411` | Project Type | option: Feature Project/Technical Project/Maintenance |
| `customfield_43400` | UAT Type | option: Recommended UAT/Optional UAT |
| `customfield_15707` | PRD Link | string |
| `customfield_11546` | PRD Review End Date | date |
| `customfield_43401` | Request contains High Financial Risk | option: Yes/No |
| `customfield_46203` | Request contains High Operational Risk | option: Yes/No |
| `customfield_43402` | Request contains different cross team dependency | option: Yes/No |
| `customfield_43501` | Request has impact to Open API | option: Yes/No |
| `customfield_43403` | Request has Project Size M/L/XL | option: Yes/No |
| `customfield_43404` | Request has 3rd Party Integration | option: Yes/No |
| `customfield_43405` | Request is new Portal/Module/Page | option: Yes/No |
| `customfield_10001` | Epic Link | string: epic issue key |
| `customfield_10202` | People Involved | array |

## POP base URL

- `https://pop.shopee.io/api/gateway`

### POP endpoints

| Function | Endpoint | Method |
|---|---|---|
| User search | `/v2/rmp/users/search` | POST |
| POP request search | `/v1/rmp/pop_request/search` | POST |
| Field options | `/v1/rmp/get_field_options` | POST |
| POP-side epic update | `/v1/rmp/epic/update` | POST |
| Reassign and create epic | `/v1/rmp/request/product_line/update` | POST |
| Query product_line info including epic key | `/v1/rmp/request/product_line/list` | POST |

## Authentication

### Jira token

```bash
echo $JIRA_TOKEN
```

Use:

```bash
Authorization: Bearer $JIRA_TOKEN
```

### POP cookie

```bash
echo $POP_COOKIE
```

Use:

```bash
Cookie: $POP_COOKIE
```

## Command templates

### Reassign POP request

```bash
/usr/bin/curl -s -w "\nHTTP:%{http_code}" -X POST \
  -H "Cookie: $POP_COOKIE" -H "Content-Type: application/json" \
  "https://pop.shopee.io/api/gateway/v1/rmp/request/product_line/update" \
  -d '{
    "request_issue_key": "{POP_ISSUE_KEY}",
    "product_line_name": "{PRODUCT_LINE_NAME}",
    "plan_raw": {
      "plan_assignee_email": "{PM_EMAIL}"
    }
  }'
```

### Create Epic from POP

```bash
/usr/bin/curl -s -w "\nHTTP:%{http_code}" -X POST \
  -H "Cookie: $POP_COOKIE" -H "Content-Type: application/json" \
  "https://pop.shopee.io/api/gateway/v1/rmp/request/product_line/update" \
  -d '{
    "request_issue_key": "{POP_ISSUE_KEY}",
    "product_line_name": "{PRODUCT_LINE_NAME}",
    "plan_raw": {
      "plan_assignee_email": "{PM_EMAIL}",
      "component": "{COMPONENT}",
      "has_data_impact": false,
      "need_mpi_dev_effort": false,
      "design_effort_required": false,
      "impact_to_open_api": false
    }
  }'
```

### Query epic key from POP

```bash
/usr/bin/curl -s -X POST \
  -H "Cookie: $POP_COOKIE" -H "Content-Type: application/json" \
  "https://pop.shopee.io/api/gateway/v1/rmp/request/product_line/list" \
  -d '{"request_issue_key": "{POP_ISSUE_KEY}"}'
```

Read:
- `plans[].component_items[].epic_ticket.jira_issue_key`

### Fetch Jira transitions

```bash
/usr/bin/curl -s -H "Authorization: Bearer $JIRA_TOKEN" \
  "https://jira.shopee.io/rest/api/2/issue/{EPIC_KEY}/transitions"
```

### Transition Epic to PRD

```bash
/usr/bin/curl -s -X POST \
  -H "Authorization: Bearer $JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  "https://jira.shopee.io/rest/api/2/issue/{EPIC_KEY}/transitions" \
  -d '{"transition":{"id":"{TRANSITION_PRD_ID}"}}'
```

### Update PRD fields

```bash
TODAY=$(python3 -c "from datetime import date; print(date.today())")
/usr/bin/curl -s -X PUT \
  -H "Authorization: Bearer $JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  "https://jira.shopee.io/rest/api/2/issue/{EPIC_KEY}" \
  -d "{
    \"fields\": {
      \"customfield_14501\": {\"value\": \"NA\"},
      \"customfield_39416\": {\"value\": \"Yes\"},
      \"customfield_49500\": \"$TODAY\",
      \"customfield_36701\": \"$TODAY\"
    }
  }"
```

### Transition Epic to Developing with required fields

```bash
TODAY=$(python3 -c "from datetime import date; print(date.today())")
/usr/bin/curl -s -w "\nHTTP:%{http_code}" -X POST \
  -H "Authorization: Bearer $JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  "https://jira.shopee.io/rest/api/2/issue/{EPIC_KEY}/transitions" \
  -d "{
    \"transition\": {\"id\": \"{TRANSITION_DEV_ID}\"},
    \"fields\": {
      \"customfield_10306\": {\"name\": \"{PM_EMAIL}\"},
      \"customfield_12411\": {\"value\": \"{PROJECT_TYPE}\"},
      \"customfield_43400\": {\"value\": \"{UAT_TYPE}\"},
      \"customfield_15707\": \"{PRD_LINK}\",
      \"customfield_11546\": \"$TODAY\",
      \"customfield_36701\": \"$TODAY\",
      \"customfield_43401\": {\"value\": \"No\"},
      \"customfield_46203\": {\"value\": \"No\"},
      \"customfield_43402\": {\"value\": \"No\"},
      \"customfield_43501\": {\"value\": \"No\"},
      \"customfield_43403\": {\"value\": \"No\"},
      \"customfield_43404\": {\"value\": \"No\"},
      \"customfield_43405\": {\"value\": \"No\"}
    }
  }"
```

### Read Epic component and summary

```bash
/usr/bin/curl -s -H "Authorization: Bearer $JIRA_TOKEN" \
  "https://jira.shopee.io/rest/api/2/issue/{EPIC_KEY}?fields=components,summary"
```

### Create linked Task

```bash
/usr/bin/curl -s -w "\nHTTP:%{http_code}" -X POST \
  -H "Authorization: Bearer $JIRA_TOKEN" \
  -H "Content-Type: application/json" \
  "https://jira.shopee.io/rest/api/2/issue" \
  -d "{
    \"fields\": {
      \"project\": {\"key\": \"{TARGET_PROJECT}\"},
      \"issuetype\": {\"name\": \"Task\"},
      \"summary\": \"[PRD Review] {EPIC_SUMMARY}\",
      \"customfield_10306\": {\"name\": \"{PM_EMAIL}\"},
      \"customfield_10001\": \"{EPIC_KEY}\",
      \"description\": \"PRD Link: {PRD_LINK}\"
    }
  }"
```

## Mappings

### Product line

- WFM: `Supply Chain - SPX WFM (General)`
- Asset: `Supply Chain - Asset`

### Component

- WFM: `SPX-Workforce`
- Asset: `Asset`

### Target Jira project for Task

- `SPX-Workforce` -> `SPWFM`
- `Asset` -> `SPAMS`
