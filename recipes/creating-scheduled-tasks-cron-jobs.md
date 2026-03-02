---
title: Creating scheduled tasks (cron jobs)
when: When you need to create a recurring or one-time scheduled task that executes a prompt at specified intervals
---

## Overview
Scheduled tasks are created using the `agent-xbe-scheduled-tasks` resource. They execute AI prompts on a schedule (cron or one-time) within agent sessions.

## Required Information
Before creating a scheduled task, you need:
1. The user ID who will run the task (get via `xbe auth whoami --json`)
2. The owner type and ID (User, Broker, Customer, Trucker, MaterialSupplier, or Developer)
3. The prompt to execute
4. The schedule (cron expression or one-time timestamp)
5. The session mode strategy

## Basic Command Pattern
```bash
xbe do agent-xbe-scheduled-tasks create \
  --owner "<owner-type>|<owner-id>" \
  --user <user-id> \
  --prompt "<prompt-text>" \
  --schedule '<schedule-json>' \
  --session-mode <session-mode> \
  --json
```

## Schedule JSON Format

### Cron Schedule (recurring)
```json
{
  "type": "cron",
  "cron": "<cron-expression>",
  "timezone": "<timezone>"
}
```

Cron expression uses 5 fields: `minute hour day-of-month month day-of-week`

Examples:
- `"0 9 * * 1"` - 9am every Monday
- `"0 9 * * 1-5"` - 9am weekdays
- `"0 */2 * * *"` - Every 2 hours

### One-Time Schedule
```json
{
  "type": "once",
  "at": "<iso-8601-timestamp>"
}
```

## Session Modes
- `create_once_then_reuse` - Creates a session on first run, reuses it for subsequent runs (recommended for most cases)
- `new_session_per_run` - Creates a fresh session for each execution
- `existing_session` - Uses a specific existing session (requires `--agent-xbe-session <session-id>`)

## Complete Example: Weekly Report
```bash
# Get current user ID
USER_ID=$(xbe auth whoami --json | jq -r '.id')

# Create weekly scheduled task
xbe do agent-xbe-scheduled-tasks create \
  --owner "User|${USER_ID}" \
  --user ${USER_ID} \
  --prompt "Generate weekly report" \
  --schedule '{"type":"cron","cron":"0 9 * * 1","timezone":"America/Los_Angeles"}' \
  --session-mode create_once_then_reuse \
  --json
```

## Optional Flags
- `--is-read-only-mode-enabled` - Run in read-only mode (true/false)
- `--disabled-at` - Disable the task at a specific time (ISO 8601)
- `--agent-xbe-session` - Specific session ID (required when session-mode=existing_session)

## Response
The command returns the created task with:
- `id` - The scheduled task ID
- `next_run_at` - When the task will next execute
- `schedule` - The schedule configuration
- `session_mode` - The session strategy

## Discovery Commands
```bash
# View help for scheduled tasks
xbe do agent-xbe-scheduled-tasks --help

# View create command details
xbe do agent-xbe-scheduled-tasks create --help

# List existing scheduled tasks (if view command exists)
xbe view agent-xbe-scheduled-tasks --json
```
