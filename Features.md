# Features

ENV-GUARD (`compose-env-guard`) provides a focused set of static analysis capabilities designed for local developer workflows and automated CI/CD pipelines.

---

## 🔍 Core Capabilities (v0.1.0)

### 1. AST Node-Tree Compose Parsing
Unlike standard YAML loaders that parse files into native Python dictionaries—discarding duplicate keys, anchors, and source line numbers—ENV-GUARD uses `yaml.compose`.
- Retains exact file line numbers for every service, environment mapping, and interpolation token.
- Detects duplicate keys within YAML mappings (which Python dictionaries silently overwrite).
- Safely processes YAML anchors and aliases without executing arbitrary constructor functions.

### 2. Precise Interpolation Tokenizer
Docker Compose supports complex string interpolation rules, including default values, mandatory assertions, and escape sequences:
- `$VAR` and `${VAR}` (standard substitution)
- `${VAR:-fallback}` (default if unset or empty)
- `${VAR-fallback}` (default only if unset)
- `${VAR:?error_message}` (mandatory variable assertion)
- `$$VAR` (literal `$` escape; correctly ignored by the scanner)
ENV-GUARD implements a custom 150-line state-machine tokenizer that isolates variable names while documenting unsupported semantics and possible false positives.

### 3. Built-In Rule Engine (CEG001–CEG008)
Eight distinct validation rules audit configuration consistency:
- **CEG001:** Undocumented interpolation reference in Compose file (Warning).
- **CEG002:** Duplicate variable declaration in environment template (Warning).
- **CEG003:** Required `env_file` missing on disk (Error).
- **CEG004:** Documented template variable unused by Compose services (Info).
- **CEG005:** Syntax or YAML parser failure (Error/Warning/Info).
- **CEG006:** Service contract violation in `.composeguard.yaml` (Error/Warning).
- **CEG007:** Unverified environment file due to privacy policy (Info).
- **CEG008:** Malformed variable name or invalid environment structure (Warning/Error).

### 4. Flexible CLI (`composeguard`)
- **Configurable Failure Thresholds:** Set `--fail-on error`, `--fail-on warning`, or `--fail-on info` to match your repository's tolerance.
- **Multiple Output Formats:** Formatted terminal output with Rich color, versioned JSON (`--format json`), and Markdown tables (`--format markdown`).
- **Target Selection:** Specify custom Compose files (`--compose`) or custom template names (`--env-example`).

### 5. Platform support
Python >=3.11 is required. CI configures Python 3.11–3.13 on Ubuntu and composite-action smoke tests on Ubuntu and Windows. Configuration alone does not establish a passing run.

### 6. Zero-Privilege Docker Image
- Ships with an official non-root `Dockerfile` running as UID 10001 (`composeguard`).
- Container root filesystem is mounted `read_only: true`.
- Requires no Docker socket access, no network access, and no elevated Linux capabilities.

### 7. Composite GitHub Action
- Pre-built `action.yml` ready to drop into GitHub Actions workflows.
- Automatically publishes formatted Markdown reports directly to `$GITHUB_STEP_SUMMARY`.
- Fails pull requests when findings meet or exceed the designated threshold.

### 8. Optional Local HTTP API
- FastAPI service enabling programmatic scans from external local tools.
- Receives file contents, writes them to a private temporary directory, then deletes that directory after scanning; clients cannot supply host filesystem paths.
- No authentication, Host allow-list or Origin enforcement exists in v0.1.0. Keep the service local; browser hardening is future work.

---

## 🔮 Future & Proposed Features

The following features represent active design proposals on the roadmap:

### Local Web Dashboard (Planned v0.2.0)
- Browser-based visual scanner interface running directly from `composeguard serve`.
- Drag-and-drop file dropzone and project folder pickers.
- Interactive filtering by severity, dynamic rule search, and one-click JSON/Markdown downloads.
- Zero-Node.js architecture: built with semantic HTML, CSS tokens, and vanilla ES6 JavaScript.

### Env Safe: Encrypted Vault Subsystem (Exploratory v0.3.0+)
- Cryptographically secure environment variable vault (`.composeguard.vault`).
- Authenticated Encryption with Associated Data (AES-256-GCM / ChaCha20-Poly1305) with Argon2id key derivation.
- Elimination of plaintext disk `.env` files via direct Docker Compose secrets mapping and memory pipes.
- *Note: In accordance with our security commitments, secret-handling endpoints are isolated and deferred until threat-modeling and cryptographic review are complete.*
