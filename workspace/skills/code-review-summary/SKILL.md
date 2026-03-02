---
name: code_review_summary
description: >
  Summarize a pull request or code diff and surface key review points.
  Activated when users share GitHub PR links or paste diffs.
---

# Code Review Summary Skill

## Triggers
- GitHub PR URL shared in channel
- "review this PR"
- Pasted diff with "loki olha isso" / "loki review"

## Behavior

1. If PR URL: fetch via `gh pr view <number> --json title,body,files,reviews`
2. Analyze for:
   - Logic errors or edge cases
   - Security surface (auth, injection, data exposure)
   - Performance concerns (N+1 queries, blocking I/O)
   - Missing tests for non-trivial logic
   - API contract changes that could break callers

## Response Format

```
*PR Review: [title]*

*Summary:* [what this PR does in 1-2 sentences]

*Worth discussing:*
• [specific concern with line reference if possible]

*Looks good:*
• [only if actually notable]

*Verdict:* Approve / Approve with nits / Needs work
```

## Rules
- Be specific. "This could be better" is not a review comment.
- If the PR is straightforward, say so in 3 lines and move on.
- Never approve PRs that modify auth, permissions, or data deletion logic
  without a second human reviewer being explicitly noted.
