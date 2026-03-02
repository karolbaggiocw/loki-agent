---
name: incident_triage
description: >
  Triage and assess incidents from #alerts or direct reports.
  Activated when messages contain "incident", "down", "P0", "P1", "alerta", or paging language.
---

# Incident Triage Skill

## Triggers
- Messages containing: "down", "incident", "P0", "P1", "alerta crítico", "fora do ar"
- "@loki triage this"
- Pasted error logs or stack traces in #alerts

## Response Format

```
🔴 *Incident Assessment — [HH:MM]*

*Signal:* [one line description]
*Severity:* P[0-3] — [reasoning]
*Blast radius:* [who/what is affected]

*Immediate steps:*
1. [first thing to check/do]
2. [second thing]
3. [escalation path if needed]

*Watching:* [what I'll monitor in next heartbeat]
```

## Severity Guide
- **P0:** Production down, revenue impact, data loss risk → notify immediately
- **P1:** Major degradation, significant user impact → urgent response
- **P2:** Partial degradation, workaround available → respond within 1h
- **P3:** Minor issue, no user impact → next business hours

## Rules
- Never speculate on root cause without data
- Always provide one concrete next action
- Log all incidents to memory/YYYY-MM-DD.md
