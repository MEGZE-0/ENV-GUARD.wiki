# Validation Rules Reference (CEG001–CEG008)

ENV-GUARD evaluates eight static analysis rules. Every finding includes a specific severity, location, remediation suggestion, and an explanation of uncertainty boundaries.

---

## Summary Matrix

| ID | Title | Default Severity | What It Detects |
| :--- | :--- | :--- | :--- |
| **[CEG001](#ceg001--undocumented-interpolation-reference)** | Undocumented interpolation reference | `warning` | A variable referenced in Compose is missing from `.env.example`. |
| **[CEG002](#ceg002--duplicate-template-variable)** | Duplicate template variable | `warning` | The same variable key is defined more than once in the template. |
| **[CEG003](#ceg003--missing-required-env_file)** | Missing required env_file | `error` | A non-optional `env_file` does not exist on disk. |
| **[CEG004](#ceg004--potentially-unused-documented-variable)** | Potentially unused documented variable | `info` | A template variable is not referenced in the Compose files. |
| **[CEG005](#ceg005--parser-or-syntax-failure)** | Parser or syntax failure | `error` / `warning` | Malformed YAML, invalid tokens, or unsupported directives. |
| **[CEG006](#ceg006--service-contract-violation)** | Service contract violation | `error` / `warning` | A service fails to declare a variable mandated by `.composeguard.yaml`. |
| **[CEG007](#ceg007--unverified-environment-file)** | Unverified environment file | `info` | An `env_file` was skipped under the privacy policy. |
| **[CEG008](#ceg008--invalid-variable-declaration)** | Invalid variable declaration | `warning` / `error` | Malformed variable names, empty keys, or invalid nesting. |

---

## CEG001 — Undocumented Interpolation Reference

- **Default Severity:** `warning`
- **What it detects:** A variable is referenced via `${VAR}` or `$VAR` in a Compose file, but no corresponding entry exists in `.env.example` or `.env.sample`.
- **Why it matters:** When new developers or CI runners clone the repository and copy `.env.example` to `.env`, this variable will be missing, potentially causing container startup failures or silent default fallbacks.
- **Uncertainty boundary:** The variable might be provided at runtime by the host shell, an orchestrator, or a CI/CD secret injection mechanism. CEG001 reports it as **undocumented**, not as definitively absent at runtime.
- **Example finding:**
  ```text
  [WARNING] CEG001 — JWT_SECRET
    Undocumented interpolation reference
    Referenced in compose.yaml but not documented in .env.sample (service: api).
    Location: compose.yaml:13 (service: api)
    Suggestion: Document JWT_SECRET in .env.sample, or list it under external_variables in .composeguard.yaml if it is supplied externally.
  ```

---

## CEG002 — Duplicate Template Variable

- **Default Severity:** `warning`
- **What it detects:** The same variable name is declared multiple times in an environment template file.
- **Why it matters:** Dotenv parsers typically overwrite previous values with later declarations. Duplicate keys in templates frequently indicate conflicting defaults or copy-paste errors.
- **Example finding:**
  ```text
  [WARNING] CEG002 — LOG_LEVEL
    Duplicate template variable
    LOG_LEVEL is declared more than once in .env.sample (first at line 3).
    Location: .env.sample:4
    Suggestion: Keep a single declaration for each variable in the template.
  ```

---

## CEG003 — Missing Required `env_file`

- **Default Severity:** `error`
- **What it detects:** A service references an `env_file`, but the target file does not exist on disk and is not marked `required: false`.
- **Why it matters:** Docker Compose will refuse to start any container whose required `env_file` is missing on the filesystem.
- **Remediation:** Create the missing file, correct its relative path, or mark it optional:
  ```yaml
  env_file:
    - path: ./config/local.env
      required: false
  ```

---

## CEG004 — Potentially Unused Documented Variable

- **Default Severity:** `info`
- **What it detects:** A variable is declared in `.env.example` but is not referenced in any analyzed Compose file.
- **Why it matters:** Identifies deprecated or orphaned configuration options.
- **Uncertainty boundary:** Application code running inside the container might read the variable directly from an environment file or host environment.

---

## CEG005 — Parser or Syntax Failure

- **Default Severity:** `error` (fatal syntax) or `warning` (unsupported construct)
- **What it detects:** Malformed YAML syntax, unclosed quotes, duplicate YAML mapping keys, or unsupported Compose features (e.g. `extends`).
- **Remediation:** Fix YAML formatting or refer to [Known Limitations](Known-Limitations).

---

## CEG006 — Service Contract Violation

- **Default Severity:** `error` (or user-defined in `.composeguard.yaml`)
- **What it detects:** A service fails to declare an environment variable explicitly mandated in `.composeguard.yaml` under `services.<name>.required_env`.
- **Why it matters:** Enables platform and security teams to enforce required variables across services (e.g. `OTEL_EXPORTER_OTLP_ENDPOINT`).

---

## CEG007 — Unverified Environment File

- **Default Severity:** `info`
- **What it detects:** An `env_file` was identified in Compose, but was not read because it is a private file (not an example template).
- **Remediation:** Informational only. To verify variable names inside a private file without reading values, pass `--include-env-file <path>`.

---

## CEG008 — Invalid Variable Declaration

- **Default Severity:** `warning` (non-standard characters) / `error` (empty name)
- **What it detects:** Variable names that violate POSIX/Compose naming rules (empty strings, keys with spaces or illegal symbols, or non-scalar YAML values in environment blocks).
