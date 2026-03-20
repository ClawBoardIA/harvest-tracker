---
name: harvest-tracker
description: Log and query time entries on Harvest. Use when the user asks to log time, check hours, view time entries, or track work on projects.
metadata: {"openclaw": {"emoji": "⏱️", "requires": {"env": ["HARVEST_ACCESS_TOKEN", "HARVEST_ACCOUNT_ID"]}, "primaryEnv": "HARVEST_ACCESS_TOKEN"}}
---

# Harvest Time Tracker

Track time on Harvest via the Harvest API v2.

## Setup

Configure your Harvest credentials and project mapping in your environment:

```
HARVEST_ACCESS_TOKEN=your_token
HARVEST_ACCOUNT_ID=your_account_id
```

Create a `harvest-config.json` file in your workspace with your project/task mapping:

```json
{
  "project_id": YOUR_PROJECT_ID,
  "tasks": {
    "task-alias": {
      "task_id": YOUR_TASK_ID,
      "name": "Task Display Name",
      "rounding": "half-day",
      "half_day_hours": 4,
      "full_day_hours": 8
    }
  }
}
```

## Authentication

Use these headers for all API calls:
```
Authorization: Bearer $HARVEST_ACCESS_TOKEN
Harvest-Account-Id: $HARVEST_ACCOUNT_ID
User-Agent: OpenClaw-Harvest
Content-Type: application/json
```

Base URL: `https://api.harvestapp.com/api/v2`

## Shortcuts

| Input | Hours |
|---|---|
| `0.5j` or `demi` | half_day_hours from config (default 4h) |
| `1j` or `jour` | full_day_hours from config (default 8h) |
| `hier` | Yesterday's date |
| `lundi`...`vendredi` | Last occurrence of that weekday |

## Commands

### Log time

When the user says "log X hours on Y" or "ajoute Xh sur Y":

1. Read `harvest-config.json` to resolve the task alias to project_id and task_id
2. Apply rounding rules if configured for the task
3. POST the time entry:

```bash
curl -s -X POST "https://api.harvestapp.com/api/v2/time_entries" \
  -H "Authorization: Bearer $HARVEST_ACCESS_TOKEN" \
  -H "Harvest-Account-Id: $HARVEST_ACCOUNT_ID" \
  -H "User-Agent: OpenClaw-Harvest" \
  -H "Content-Type: application/json" \
  -d '{
    "project_id": <project_id>,
    "task_id": <task_id>,
    "spent_date": "<YYYY-MM-DD>",
    "hours": <hours>,
    "notes": "<notes or empty>"
  }'
```

### Rounding rules

If a task has `"rounding": "half-day"`, round up to the nearest half-day:
- 1-4h → half_day_hours (default 4h)
- 5-8h → full_day_hours (default 8h)

### Query time entries for a period

```bash
curl -s "https://api.harvestapp.com/api/v2/time_entries?project_id=<project_id>&from=<YYYY-MM-DD>&to=<YYYY-MM-DD>" \
  -H "Authorization: Bearer $HARVEST_ACCESS_TOKEN" \
  -H "Harvest-Account-Id: $HARVEST_ACCOUNT_ID" \
  -H "User-Agent: OpenClaw-Harvest"
```

### Query by task

Add `&task_id=<task_id>` to filter by task.

### Get monthly summary

Query all entries for the month and sum hours by task. Present as a clean summary table.

### Delete a time entry

```bash
curl -s -X DELETE "https://api.harvestapp.com/api/v2/time_entries/<entry_id>" \
  -H "Authorization: Bearer $HARVEST_ACCESS_TOKEN" \
  -H "Harvest-Account-Id: $HARVEST_ACCOUNT_ID" \
  -H "User-Agent: OpenClaw-Harvest"
```

## Response format

After logging, confirm with:
- Task name
- Hours logged (and if rounded, show original → rounded)
- Date
- Notes (if any)

After querying, present a clean summary table.

## Examples

- "Log 8h on my-task today" → Read config, POST hours on the matching task, date today
- "Add 1j on project-x yesterday" → POST full_day_hours, date yesterday
- "How much did I log this month?" → GET all entries for current month, group by task, display table
- "Show me last week's time entries" → GET entries for last Monday-Friday
