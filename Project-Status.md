# Project Status

Verified against GitHub and main on 2026-11-01.

- Published release: [v0.1.0 initial public preview](https://github.com/MEGZE-0/ENV-GUARD/releases/tag/v0.1.0), marked pre-release.
- Main version: 0.1.0 at `b542226d6339b5e5bf90d7e15b9bbb497eb62969`.
- No v0.2.0 release is published. A dashboard exists on a separate local feature branch; it is not in main or the release.
- Python >=3.11; CI configures Python 3.11, 3.12 and 3.13 on Ubuntu plus Windows and Ubuntu composite-action smoke jobs.
- This audit's clean baseline on Windows/Python 3.11.15: 258 passed, 8 OS-capability skips, 94.39% coverage, excluding Docker tests because their availability probe times out. Full baseline collection fails on that timeout.
- Docker Desktop's daemon is unresponsive in the audit environment. No current local container verification is claimed.
- Windows 10, macOS and every Docker Desktop configuration have not been independently verified by this audit.
- Consult the relevant [Actions run](https://github.com/MEGZE-0/ENV-GUARD/actions) for commit-specific hosted results. A workflow definition is not proof of success.
- Package distribution remains by source checkout or locally built wheel; no package was published by this audit.

## Proposals

The read-only browser dashboard is a v0.2.0 candidate. Env Safe is a separate design requiring cryptographic review; no vault implementation or secret-management routes are included.
