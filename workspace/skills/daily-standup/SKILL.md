---
name: daily_standup
description: >
  Generate daily standup summaries for the team.
  Activated when users mention "standup", "daily", or ask what the team worked on.
---

# Daily Standup Skill

## Triggers
- "gera o standup de hoje"
- "what did the team work on yesterday?"
- "standup summary"
- "@loki daily"

## Behavior

1. Check BRAIN.md for active projects and recent status changes
2. Check memory/YYYY-MM-DD.md for yesterday's and today's sessions
3. Format output as:

```
*Standup — [date]*

*Yesterday:*
• [bullet per person/project]

*Today:*
• [planned work based on BRAIN.md]

*Blockers:*
• [anything flagged as blocked]
```

## Rules
- Never invent activity. Only report what's in the memory files.
- If memory is empty, say so clearly.
- Keep it under 10 bullets total.
- Do not @ mention people unless explicitly asked.
