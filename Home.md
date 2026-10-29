# 🛡️ ENV-GUARD — Official Documentation

**Catch Docker Compose environment configuration mistakes before they break your deployment.**

Welcome to the official documentation portal for **ENV-GUARD** (application package: `compose-env-guard`, CLI command: `composeguard`). ENV-GUARD is a specialized, open-source, privacy-focused static analysis tool designed to audit Docker Compose environment configurations, verify variable documentation in templates, detect missing required environment files, and prevent configuration drift across deployment environments.

---

## 🚀 At a Glance

- **Primary Goal:** Eliminate broken deployments caused by undeclared or misconfigured Docker Compose environment variables.
- **Privacy by Design:** Reads only variable *names* and structural syntax. Real secret values are **never** read, logged, stored, or transmitted.
- **Zero Runtime Dependencies:** Completely static analysis. Does not require running containers, a Docker daemon, databases, or external network access to scan files.
- **Current Version:** `v0.2.0` ([Release Notes](Releases-and-Changelog))
- **License:** OSI-Approved [MIT License](https://github.com/MEGZE-0/ENV-GUARD/blob/main/LICENSE)
- **Maintainer:** [MEGZE-0](https://github.com/MEGZE-0)

---

## ⚡ 60-Second Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD

# 2. Create and activate a Python virtual environment (Python >= 3.11)
python -m venv .venv
source .venv/bin/activate       # On Windows: .\.venv\Scripts\activate

# 3. Install the package with optional web dashboard support
python -m pip install ".[api]"

# 4. Scan a Docker Compose project directory via CLI
composeguard scan examples/healthy-project

# 5. Or launch the interactive Web Dashboard in your browser
composeguard serve --open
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

---

## 📚 Documentation Navigation

| Topic | Description |
| :--- | :--- |
| **[Introduction](Introduction)** | Learn why environment drift occurs and what ENV-GUARD checks. |
| **[Features](Features)** | Explore the rule engine, CLI, reporters, Docker image, Web Dashboard, and API. |
| **[Project Status](Project-Status)** | Review verified platforms, version compatibility, and roadmap. |
| **[Installation](Installation)** | Installation guides for Linux, Windows PowerShell, and macOS. |
| **[Quick Start](Quick-Start)** | Step-by-step walkthrough analyzing healthy and broken example stacks. |
| **[Docker Setup](Docker-Setup)** | Run the scanner or the API as an isolated, non-root Docker container. |
| **[CLI Reference](CLI-Reference)** | Comprehensive manual for all `composeguard` commands and flags. |
| **[Configuration Files](Configuration-Files)** | File discovery rules, syntax forms, and `.composeguard.yaml` options. |
| **[Validation Rules](Validation-Rules)** | Detailed index of detection rules (CEG001 through CEG008). |
| **[Reports & Exit Codes](Reports-and-Exit-Codes)** | Guide to Terminal, JSON, and Markdown outputs and exit codes (0, 1, 2). |
| **[API Reference](API-Reference)** | Documentation for the optional local FastAPI HTTP service and Web Dashboard. |
| **[GitHub Actions](GitHub-Actions)** | Configure automated pull-request scanning using the official action. |
| **[Practical Examples](Practical-Examples)** | Real-world Docker Compose scenarios and remediation workflows. |
| **[Security & Privacy](Security-and-Privacy)** | Technical details on privacy boundaries, secret redaction, and path checks. |
| **[Known Limitations](Known-Limitations)** | Explicit operational boundaries and what ENV-GUARD does not analyze. |
| **[Troubleshooting](Troubleshooting)** | Diagnostic steps and fixes for common errors and edge cases. |
| **[FAQ](FAQ)** | Frequently asked questions regarding performance, secrets, and tooling. |
| **[Architecture](Architecture)** | Internal subsystems, AST node parsing, and execution lifecycle. |
| **[Development Guide](Development-Guide)** | Guide for contributors: test suites, Ruff formatting, and code standards. |
| **[Contributing](Contributing)** | Community guidelines, issue templates, and pull-request workflow. |
| **[Roadmap](Roadmap)** | Project milestones from v0.1.0/v0.2.0 to proposed encrypted vaults. |
| **[Glossary](Glossary)** | Definitions of key Docker Compose and environment concepts. |

---

## 🤝 Community & Project Stewardship

ENV-GUARD is an open-source project maintained under the stewardship of **[MEGZE-0](https://github.com/MEGZE-0)**.

- **Discussion Forum:** Join architectural discussions and ask questions on [GitHub Discussions](https://github.com/MEGZE-0/ENV-GUARD/discussions).
- **Issue Tracker:** Report reproducible bugs or suggest enhancements on [GitHub Issues](https://github.com/MEGZE-0/ENV-GUARD/issues).
- **Security Vulnerabilities:** Submit sensitive security reports privately via [GitHub Security Advisories](https://github.com/MEGZE-0/ENV-GUARD/security/advisories/new).
