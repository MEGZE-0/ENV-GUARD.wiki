# Security & Privacy Architecture

ENV-GUARD was built from inception around a strict **privacy-by-design** standard. This document outlines the architectural guarantees, boundary enforcements, and threat models governing the tool.

---

## Core Privacy Guarantees

### 1. Zero Secret Ingestion
- Real `.env` files (e.g. `.env`, `.env.production`) often contain database passwords, API tokens, and private keys. By default, **ENV-GUARD refuses to read private environment files**.
- The scanner only inspects template files (`.env.example`, `.env.sample`).
- When `--include-env-file` is explicitly invoked by an operator, the parser extracts **only variable names and line numbers**. Values are stripped immediately in memory and never retained.

### 2. Zero Value Leakage
- Variable values are **never** printed in terminal output, JSON reports, or Markdown files.
- Error messages use fixed string templates and sanitized variable names. If an invalid or unprintable name is encountered, it is replaced with `<invalid name>`.
- Automated regression tests (`tests/test_secret_leakage.py`) continuously verify that high-entropy sentinel tokens never leak into scan outputs.

### 3. Fully Offline & Telemetry-Free
- ENV-GUARD performs **zero network requests** during scans.
- No analytics, telemetry, crash pings, or user tracking exist in the codebase.
- Operates securely in air-gapped environments.

---

## Filesystem Boundaries & Traversal Prevention

The security layer (`security.py`) enforces strict filesystem sandbox rules:
1. **Root Confinement:** All analyzed paths must resolve strictly within the canonical project root directory.
2. **Directory Traversal Defense:** Path components like `../` attempting to escape the project boundary trigger `CEG005` errors and are immediately blocked.
3. **Symlink Boundary Checks:** Symlinks pointing outside the project root are rejected and never followed.
4. **File Size Limits:**
   - Compose YAML files: max 1 MiB (`1,048,576 bytes`).
   - Env files: max 256 KiB (`262,144 bytes`).
   - Configuration files: max 64 KiB (`65,536 bytes`).
   - Maximum Compose files per scan: 10.

---

## Safe YAML Parsing

Many security vulnerabilities in Python YAML tools stem from calling `yaml.load()` without specifying a safe loader, allowing arbitrary Python object instantiation and remote code execution.
- ENV-GUARD strictly uses `yaml.SafeLoader` and `yaml.compose`.
- Custom tags and executable constructors are rejected.

---

## Vulnerability Reporting

If you discover a security vulnerability or boundary bypass in ENV-GUARD:
- **Do NOT open a public GitHub issue.**
- Submit reports privately through [GitHub Security Advisories](https://github.com/MEGZE-0/ENV-GUARD/security/advisories/new).
- The maintainer will investigate and prepare a security patch.
