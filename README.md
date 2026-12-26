# `dryrail-labs/replay-action`

Deterministic Trace-to-CI gate for MCP agents. Executes `dryrail replay run` against `.dryrail-case.json` cassettes, uploads SARIF v2.1.0 findings to GitHub Code Scanning, and posts an idempotent Plan Diff summary comment on Pull Requests.

## Quick Usage

```yaml
name: DryRail Agent CI Gate

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  pull-requests: write
  security-events: write

jobs:
  dryrail-replay:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dryrail-labs/replay-action@v0.3.0
        with:
          paths: tests/cassettes
```

## Optional Live Gateway Staging

Provide `gateway-url` and `gateway-token` (via repository secrets) to stage cassette writes inside an ephemeral shadow branch on DryRail Gateway and enforce `expectedPlanHash` verification:

```yaml
- uses: dryrail-labs/replay-action@v0.3.0
  with:
    paths: tests/cassettes
    gateway-url: ${{ vars.DRYRAIL_GATEWAY_URL }}
    gateway-token: ${{ secrets.DRYRAIL_GATEWAY_TOKEN }}
    fail-on-mock-miss: "true"
```
