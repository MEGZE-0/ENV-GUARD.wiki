# CLI Reference

The command-line interface `composeguard` is the primary entrypoint for running ENV-GUARD scans, querying rules, inspecting versions, and starting the local API.

---

## Synopsis

```text
composeguard [COMMAND] [OPTIONS]
```

### Top-Level Commands

| Command | Description |
| :--- | :--- |
| `scan [PATH]` | Scan a Docker Compose project directory (default is current directory `.`). |
| `rules` | Display the catalog of built-in validation rules and their detection criteria. |
| `serve` | Start the optional local HTTP API and web interface. |
| `version` | Display the installed package version. |
| `--help` | Show global usage information and options. |

---

## `composeguard scan`

Audits a Docker Compose project for environment variable inconsistencies.

### Usage
```bash
composeguard scan [PATH] [OPTIONS]
```

### Arguments
- `PATH` *(optional)*: Path to the target project directory. If omitted, defaults to the current working directory (`.`).

### Options

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `--format`, `-f` | Choice: `terminal`, `json`, `markdown` | `terminal` | Report output format. Case-insensitive. |
| `--output`, `-o` | Path | `None` (stdout) | Destination file path to write the formatted report. |
| `--fail-on` | Choice: `error`, `warning`, `info`, `never` | `error` | Failure threshold. Scan exits with code `1` if any finding reaches or exceeds this severity. |
| `--env-example` | String | Auto-detected | Specific environment template filename relative to project root (e.g., `.env.sample`). |
| `--compose` | String *(repeatable)* | Auto-detected | Specific Compose file(s) to analyze. Repeat flag to include multiple files: `--compose compose.yaml --compose compose.override.yaml`. |
| `--config` | Path | `.composeguard.yaml` | Path to optional project configuration file. |
| `--include-env-file` | String *(repeatable)* | None | Explicitly permit reading variable *names* from a private env file (e.g. `.env.local`). Values are discarded immediately. |

### Exit Codes
- `0`: Scan completed successfully; findings (if any) are below the `--fail-on` threshold.
- `1`: Scan completed, but one or more findings met or exceeded the `--fail-on` threshold.
- `2`: Input or configuration error (invalid YAML, non-existent directory, path traversal attempt, or unsupported syntax).

### Examples

```bash
# Basic scan of the current directory
composeguard scan

# Fail on warnings as well as errors
composeguard scan . --fail-on warning

# Output JSON report to a file
composeguard scan ./services/api --format json --output api-report.json

# Specify custom Compose overrides and templates
composeguard scan . \
  --compose compose.yaml \
  --compose compose.prod.yaml \
  --env-example .env.production.example

# Verify variable names declared in a local .env file
composeguard scan . --include-env-file .env.local
```

---

## `composeguard rules`

Displays the rule catalog implemented in the current release.

### Usage
```bash
composeguard rules [OPTIONS]
```

### Options
- `--format`, `-f`: `terminal` (default) or `json`.

### Example
```bash
composeguard rules --format json
```

---

## `composeguard serve`

Runs the local HTTP API and interactive Web Dashboard. Requires the `api` extra (`pip install ".[api]"`).

### Usage
```bash
composeguard serve [OPTIONS]
```

### Options
- `--host`: Interface to bind. Default: `127.0.0.1`.
- `--port`: TCP port number. Default: `8000`.
- `--open / --no-open`: Automatically open the web dashboard in your default browser. Default: `--no-open`.

### Description
Starts the local Uvicorn server hosting the FastAPI backend and the interactive Single-Page Application (SPA) Web Dashboard. Navigating to `http://127.0.0.1:8000/` opens the dashboard for drag-and-drop scanning and inspection.

### Example
```bash
composeguard serve --open
```

---

## `composeguard version`

Displays the version of the installed package.

```bash
composeguard version
# Output: composeguard 0.2.0
```
