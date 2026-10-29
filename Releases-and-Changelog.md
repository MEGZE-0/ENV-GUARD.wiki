# Releases & Changelog

All notable changes to ENV-GUARD are documented in accordance with [Keep a Changelog](https://keepachangelog.com/) principles and [Semantic Versioning](https://semver.org/).

---

## Release History

### [v0.2.0] — Web Dashboard & Security Hardening (2026-10)
- **Tag:** [`v0.2.0`](https://github.com/MEGZE-0/ENV-GUARD/releases)
- **Highlights:**
  - **Interactive Local Web Dashboard:** Launched via `composeguard serve --open` or navigating to `http://127.0.0.1:8000/`.
  - **Zero-Node.js Frontend Architecture:** Pure semantic HTML5, CSS custom properties with Dark/Light theme toggle, and vanilla ES6 JavaScript. No Node.js runtime, npm build steps, or external bundlers required.
  - **Drag-and-Drop & Folder Scanning:** In-browser dropzones and folder pickers allowing instant file inspection without persistent server storage.
  - **Dynamic Diagnostics:** Real-time severity filters (Error, Warning, Info) and instantaneous text search across rule codes, descriptions, and file locations.
  - **Service & Finding Overviews:** Detailed service summaries, analyzed file badges, and collapsible finding cards with actionable remediation guidance.
  - **Client-Side Report Exports:** One-click downloads of scan results in standardized JSON or GitHub-flavored Markdown.
  - **Preloaded Demo Presets:** Built-in "Healthy Project" and "Broken Project" presets for immediate testing via `/api/v1/scan/demo`.
  - **API Security Middleware:** Added strict DNS rebinding defense (`Host` header validation) and cross-origin CSRF filtering (`Origin` and `Sec-Fetch-Site` verification) returning `403 Forbidden` on unauthorized requests.
  - **SPDX License Headers:** Standardized SPDX-License-Identifier tags across all Python source modules.
  - **Citation Metadata:** Added academic citation metadata via `CITATION.cff`.
  - **Env Safe Architecture:** Published complete cryptographic architecture and threat model for future encrypted environment vaults (`docs/architecture/env-safe.md`).

### [v0.1.0] — Initial Public Preview (2026-10)
- **Tag:** [`v0.1.0`](https://github.com/MEGZE-0/ENV-GUARD/releases/tag/v0.1.0)
- **Git Commit:** `0535442` (release tag) / `d51e498`
- **Highlights:**
  - Initial public release of ENV-GUARD (`compose-env-guard`).
  - Command-line interface `composeguard` with `scan`, `rules`, `serve`, and `version` commands.
  - Implemented rules CEG001–CEG008.
  - Support for `terminal`, `json`, and `markdown` reporting formats.
  - Composite GitHub Action with step summary publishing.
  - Unprivileged Docker image running as non-root user.
  - Optional local FastAPI service.
  - Verified on Ubuntu 22.04/24.04 and Windows 10/11.

---

## Semantic Versioning Policy

ENV-GUARD adheres to Semantic Versioning (`MAJOR.MINOR.PATCH`):
- **MAJOR:** Incompatible architectural changes or breaking CLI/schema modifications.
- **MINOR:** New backward-compatible features, rules, or reporter capabilities.
- **PATCH:** Backward-compatible bug fixes and security remediations.

During the `0.x` pre-release phase, minor releases may introduce new validation rules or schema refinements as the ecosystem evolves.

---

## Checking Your Version

Inspect the currently installed version at any time:

```bash
composeguard version
```

Or query programmatically in Python:

```python
import compose_env_guard
print(compose_env_guard.__version__)
```
