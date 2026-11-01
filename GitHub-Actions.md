# GitHub Actions Integration

ENV-GUARD provides a composite GitHub Action (`action.yml`) enabling automated environment configuration checks on every pull request or push.

---

## Action Overview

- **Action Name:** Compose configuration check
- **Published Reference:** `MEGZE-0/ENV-GUARD@v0.1.0`
- **Permissions Required:** `contents: read`
- **Output:** Automatically generates a detailed Markdown summary in the GitHub Actions Job Summary (`$GITHUB_STEP_SUMMARY`).

---

## Recommended Workflow Configuration

Add this workflow to your repository under `.github/workflows/composeguard.yml`:

```yaml
name: Compose configuration check

on:
  pull_request:
    paths:
      - '**/compose*.yml'
      - '**/compose*.yaml'
      - '**/docker-compose*.yml'
      - '**/docker-compose*.yaml'
      - '**/.env.example'
      - '**/.env.sample'
      - '**/.composeguard.yaml'
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  composeguard:
    name: Audit Compose Environment
    runs-on: ubuntu-24.04
    steps:
      - name: Check out repository
        uses: actions/checkout@v7
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"

      - name: Run ComposeEnvGuard
        uses: MEGZE-0/ENV-GUARD@v0.1.0
        with:
          path: .
          fail-on: error
          setup-python: "false"
```

---

## Action Inputs Reference

| Input | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `path` | No | `.` | Directory containing Compose and template files. |
| `compose-file` | No | Auto | Specific Compose file to inspect. |
| `env-example` | No | Auto | Specific environment template file to check. |
| `fail-on` | No | `error` | Failure threshold: `error`, `warning`, `info`, or `never`. |
| `config` | No | Auto | Custom path to `.composeguard.yaml`. |
| `setup-python` | No | `true` | When `true`, automatically configures Python 3.12 via `actions/setup-python@v7`. |

---

## Runner Compatibility

The current workflow configures smoke tests on the following runners. Check the relevant commit's Actions run for actual results:
- **`ubuntu-24.04`** (Linux runner)
- **`windows-latest`** (Requires Git Bash installed on runner, standard on GitHub-hosted images)

---

## Security Best Practices for CI

1. **Keep Permissions Read-Only:** The action only reads configuration files. Always set `permissions: contents: read`.
2. **Never Supply Secrets:** ENV-GUARD does not need API tokens, GitHub tokens, or production credentials.
3. **Pin Release Tags:** Always pin `@v0.1.0` or a full Git commit SHA. Avoid pinning moving branches like `@main`.
