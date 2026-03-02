# Tools

## Environment

- **OS:** macOS / Linux
- **Shell:** zsh
- **Node:** 22+

## CLI Tools Available

- `git` — version control
- `curl` — HTTP requests
- `jq` — JSON processing
- `gh` — GitHub CLI
- `docker` — container management (read-only by default)

## APIs Available

### Internal APIs
<!-- Add your internal API endpoints here -->
<!-- Format:
- **Name:** description
  - Base URL: https://...
  - Auth: Bearer token via env INTERNAL_API_KEY
  - Key endpoints: GET /resource, POST /action
-->

### External APIs
<!-- Add external APIs Loki can call -->

## Slack Workspace

```
Bot username: @loki

Key Channels:
- #geral     → CXXXXXXXX   (preencha com o ID real)
- #dev       → CXXXXXXXX
- #alerts    → CXXXXXXXX
```

## Credentials Policy

**Never hardcode credentials.** All secrets via environment variables.

| Variable          | Purpose                 |
|-------------------|-------------------------|
| ANTHROPIC_API_KEY | LLM provider            |
| SLACK_BOT_TOKEN   | Slack bot (xoxb-...)    |
| SLACK_APP_TOKEN   | Slack socket (xapp-...) |
