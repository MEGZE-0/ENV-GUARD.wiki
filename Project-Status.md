# Project Status

This page provides an objective, verified status report of the ENV-GUARD repository, supported environments, and release availability.

---

## 📦 Current Release

| Metric | Status |
| :--- | :--- |
| **Current Published Release** | `v0.2.0` |
| **Release Tag** | [`v0.2.0`](https://github.com/MEGZE-0/ENV-GUARD/releases) |
| **Release Date** | October 2026 |
| **Release Type** | Web Dashboard & Security Hardening Release |
| **PyPI Status** | **Not yet published to PyPI.** Install from Git clone or build local wheels. |
| **Repository Visibility** | Public ([MEGZE-0/ENV-GUARD](https://github.com/MEGZE-0/ENV-GUARD)) |

---

## 🖥️ Platform Verification Matrix

| Platform / Environment | Verification Level | Evidence / Notes |
| :--- | :--- | :--- |
| **Ubuntu Linux (24.04 / 22.04)** | **Verified** | Tested in local sandbox and passed on GitHub Actions CI across Python 3.11, 3.12, and 3.13. |
| **Windows 10 / 11 (PowerShell)** | **Verified** | Verified locally and executed on GitHub-hosted `windows-latest` runner via composite action job. |
| **macOS (Intel / Apple Silicon)** | **Untested** | Standard Python and Docker commands are syntactically compatible, but no automated macOS runner is currently configured in CI. |
| **Docker Engine (Linux daemon)** | **Verified** | Verified on GitHub Actions runner with real Docker daemon for non-root execution and health checks. |
| **Docker Desktop for Windows** | **Verified** | Basic CLI container scans verified with local volume mounting (`${PWD}:/workspace:ro`). |

---

## 🧪 Quality Gate Verification

Every commit to `main` must pass the mandatory release-quality-gate workflow:

- **Linting:** Zero warnings with `ruff check .`.
- **Formatting:** 100% compliant with `ruff format --check .`.
- **Test Suite:** Over 280 test cases across parsing, interpolation, security boundaries, API, Web Dashboard UI serving, and CLI.
- **Test Coverage:** $\ge 94\%$ total branch/statement coverage (enforced threshold is $\ge 85\%$).
- **Secret Redaction Audit:** Dedicated test suite (`test_secret_leakage.py`) guarantees that dummy secrets are never echoed in reports, logs, or error responses.
- **Package Integrity:** Clean builds with `python -m build` producing valid source archives (`.tar.gz`) and platform-independent wheels (`.whl`).

---

## ⚠️ Known Open Considerations

1. **PyPI Distribution:** The project is prepared for publication, but package distribution on PyPI awaits final maintainer release signing.
2. **macOS CI Coverage:** Adding a `macos-latest` runner to the GitHub Actions test matrix is scheduled for an upcoming release.
3. **Advanced Compose Directives:** Compose `extends` and `include` directives across multi-repository structures are recognized as unsupported constructs (CEG005).

---

## 🔗 Useful Links

- [GitHub Releases](https://github.com/MEGZE-0/ENV-GUARD/releases)
- [Issue Tracker](https://github.com/MEGZE-0/ENV-GUARD/issues)
- [Changelog](https://github.com/MEGZE-0/ENV-GUARD/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/MEGZE-0/ENV-GUARD/blob/main/ROADMAP.md)
