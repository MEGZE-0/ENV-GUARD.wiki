# 5-Minute Quick Start Tutorial

This tutorial guides you through installing ENV-GUARD, exploring its command line interface, scanning sample projects, and interpreting its findings.

---

## Step 1: Clone and Set Up

Open your terminal or PowerShell console:

```bash
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD

# Create a virtual environment
python -m venv .venv

# Activate it:
# On Linux/macOS:
source .venv/bin/activate
# On Windows PowerShell:
.\.venv\Scripts\Activate.ps1

# Install the tool
python -m pip install .
```

Verify that the CLI is accessible:
```bash
composeguard version
# Output: composeguard 0.2.0
```

---

## Step 2: Explore Available Commands

Run the help command:
```bash
composeguard --help
```
You will see four primary commands:
- `scan`: Audits a Docker Compose project directory.
- `rules`: Lists all implemented validation rules and their detection logic.
- `serve`: Launches the local HTTP API and interactive Web Dashboard.
- `version`: Displays the installed version string.

To inspect the built-in rule catalog:
```bash
composeguard rules
```

---

## Step 3: Scan a Healthy Compose Stack

Run `composeguard scan` against the included healthy example:
```bash
composeguard scan examples/healthy-project
```

Output:
```text
ComposeEnvGuard

Project: healthy-project
Files analyzed: 2
Services analyzed: 2

Results:

Final status: Passed
```

Why did this pass?
1. Every variable referenced in `compose.yaml` (such as `${DATABASE_URL}` and `${JWT_SECRET}`) is documented in `.env.example`.
2. Fallback values like `${LOG_LEVEL:-info}` provide safe defaults.
3. The referenced `env_file: ./config/api.local.env` is explicitly marked `required: false`.
4. The scan completes with exit code `0`.

---

## Step 4: Scan a Broken Compose Stack

Now scan the broken example designed to trigger multiple rules:
```bash
composeguard scan examples/broken-project
```

Output:
```text
ComposeEnvGuard

Project: broken-project
Files analyzed: 2
Services analyzed: 2

Results:

[WARNING] CEG001 — JWT_SECRET
  Undocumented interpolation reference
  Referenced in compose.yaml but not documented in .env.sample (service: api).
  Location: compose.yaml:13 (service: api)
  Suggestion: Document JWT_SECRET in .env.sample, or list it under external_variables in .composeguard.yaml if it is supplied externally.
  Uncertainty: It may be supplied by the shell, CI secrets, or an environment file that was not read; this does not prove it is missing at runtime.

[WARNING] CEG002 — LOG_LEVEL
  Duplicate template variable
  LOG_LEVEL is declared more than once in .env.sample (first at line 3).
  Location: .env.sample:4
  Suggestion: Keep a single declaration for each variable in the template.

[ERROR] CEG003 — config/missing.env
  Missing required env_file
  The api service references a required environment file that does not exist: config/missing.env.
  Location: compose.yaml:10 (service: api)
  Suggestion: Create the expected file, correct its path, or mark it 'required: false' when it is optional.

[INFO] CEG004 — LEGACY_API_URL
  Potentially unused documented variable
  Documented in .env.sample but not referenced in the analyzed Compose files.
  Location: .env.sample:5
  Suggestion: Check whether the application still needs this variable and remove it from the template if not.
  Uncertainty: Application code may still read it directly.

Summary:
Errors: 1
Warnings: 2
Information: 1

Final status: Failed
```

Notice the structure of each finding:
- **Location:** Exact file and line number.
- **Suggestion:** Clear guidance on how to fix the issue.
- **Uncertainty Caveat:** Honest explanation of what static analysis cannot verify (e.g., shell injection or code-level reads).

---

## Step 5: Exporting Reports

Generate machine-readable JSON:
```bash
composeguard scan examples/broken-project --format json --output report.json
```

Generate a Markdown summary (ideal for GitHub Pull Requests):
```bash
composeguard scan examples/broken-project --format markdown --output report.md
```

---

## Step 6: Understanding Exit Codes

Check the process exit code:
```bash
# On Linux / macOS:
echo $?

# On Windows PowerShell:
echo $LASTEXITCODE
```
- `0`: Scan passed (no findings meeting or exceeding the `--fail-on` threshold).
- `1`: Scan failed (one or more findings met the threshold).
- `2`: Input or configuration error (invalid YAML, missing compose file, or unreadable path).

---

## Step 7: Launch the Web Dashboard

To inspect Docker Compose files visually in your browser with real-time severity filters, instant search, and export options:

```bash
# Ensure API dependencies are installed
pip install ".[api]"

# Start the dashboard and open it in your browser
composeguard serve --open
```

The Web Dashboard opens at `http://127.0.0.1:8000/`. You can drag-and-drop a `compose.yaml` and `.env.example` directly into the dropzone, or click the **Load Demo** buttons to test the scanner interactively.

