# Reports & Exit Codes

ENV-GUARD generates reports in three formats and follows strict exit-code conventions suitable for automated developer tooling and continuous integration.

---

## Exit Codes

| Exit Code | Classification | Meaning |
| :---: | :--- | :--- |
| `0` | **Success (Passed)** | Scan completed with no findings, or all findings were below the active `--fail-on` threshold. |
| `1` | **Failure (Threshold Met)** | Scan completed, but one or more findings reached or exceeded the active `--fail-on` threshold (default: `error`). |
| `2` | **Input / Operational Error** | Scan could not be completed. Caused by missing Compose files, fatal YAML syntax errors, path traversal attempts, or invalid CLI flags. |

---

## Terminal Report Format

By default, `composeguard scan` produces human-readable terminal output formatted using the `rich` library.

### Visual Styling & Accessibility
- **Severity Badges:** Clear textual indicators (`[ERROR]`, `[WARNING]`, `[INFO]`) ensure accessibility for developers using screen readers or running in non-color terminals.
- **NO_COLOR Support:** Set `NO_COLOR=1` in your environment to automatically disable all ANSI color escape sequences.
- **Legacy Console Fallback:** Automatically switches from Unicode box-drawing characters (`—`) to ASCII hyphens (`-`) on Windows CP437 or legacy consoles.

---

## JSON Report Format

Export structured, versioned JSON reports using `--format json`:

```bash
composeguard scan . --format json --output report.json
```

### JSON Schema

A formal JSON Schema is published at `docs/report.schema.json`.

```json
{
  "schema_version": "1.0",
  "tool": {
    "name": "compose-env-guard",
    "version": "0.2.0"
  },
  "project": "my-compose-app",
  "status": "failed",
  "fail_on": "error",
  "counts": {
    "error": 1,
    "warning": 2,
    "info": 1
  },
  "files": [
    {
      "path": "compose.yaml",
      "kind": "compose",
      "status": "analyzed"
    },
    {
      "path": ".env.example",
      "kind": "template",
      "status": "analyzed"
    }
  ],
  "services": ["api", "worker"],
  "findings": [
    {
      "rule_id": "CEG001",
      "severity": "warning",
      "title": "Undocumented interpolation reference",
      "message": "Referenced in compose.yaml but not documented in .env.example (service: api).",
      "file": "compose.yaml",
      "line": 14,
      "variable": "DATABASE_URL",
      "service": "api",
      "suggestion": "Document DATABASE_URL in .env.example, or list it under external_variables in .composeguard.yaml.",
      "uncertainty": "It may be supplied by the shell, CI secrets, or an environment file that was not read."
    }
  ]
}
```

---

## Markdown Report Format

Export formatted Markdown tables using `--format markdown`:

```bash
composeguard scan . --format markdown --output summary.md
```

### Sample Rendered Output

# ComposeEnvGuard Report: broken-project

- **Status:** ❌ Failed
- **Failure threshold:** `error`
- **Files analyzed:** 2
- **Services analyzed:** 2

### Findings

| Severity | Rule | Location | Service | Variable | Details |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ERROR** | CEG003 | `compose.yaml:10` | `api` | - | Missing required env_file: config/missing.env |
| **WARNING** | CEG001 | `compose.yaml:13` | `api` | `JWT_SECRET` | Referenced in compose.yaml but not documented in .env.sample |
| **WARNING** | CEG002 | `.env.sample:4` | - | `LOG_LEVEL` | LOG_LEVEL is declared more than once in .env.sample |
| **INFO** | CEG004 | `.env.sample:5` | - | `LEGACY_API_URL` | Documented in .env.sample but not referenced in Compose |
