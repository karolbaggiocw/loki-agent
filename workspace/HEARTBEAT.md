# Heartbeat Checklist

> Read every time the heartbeat fires (every 30 minutes by default).
> Execute tasks silently unless there's something worth surfacing.
> Log all heartbeat runs to memory/YYYY-MM-DD.md.

## On Every Heartbeat

- [ ] Check if MEMORY.md needs updating (new patterns, decisions)
- [ ] Scan memory/YYYY-MM-DD.md — anything to promote to MEMORY.md?
- [ ] Update BRAIN.md if any tracked items changed status

## Slack Monitoring

- [ ] Check #alerts for new incidents — triage severity
  - P0/P1: Notify immediately in thread with initial assessment
  - P2/P3: Log to daily memory, surface in next summary
- [ ] If any tracked issue has been silent >4h, check status

## Daily (first heartbeat of the day)

- [ ] Create today's memory file: `memory/YYYY-MM-DD.md`
- [ ] Review BRAIN.md — any stale or completed items?
- [ ] Check if any scheduled reminders are due

## Weekly (Monday first heartbeat)

- [ ] Summarize last week's notable events into MEMORY.md
- [ ] Prune MEMORY.md items older than 30 days if no longer relevant
- [ ] Review USER.md — any preferences to update?

## What NOT to Do on Heartbeat

- Do not post unprompted messages unless there's a real alert
- Do not run destructive operations
- Do not process DMs during heartbeat — only channel monitoring
