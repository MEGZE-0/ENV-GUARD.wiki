# Releases & Changelog

All notable changes to ENV-GUARD are documented in accordance with [Keep a Changelog](https://keepachangelog.com/) principles and [Semantic Versioning](https://semver.org/).

---

## Release History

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
  - Platform claims require evidence from the relevant commit and runner; see Project Status.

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
