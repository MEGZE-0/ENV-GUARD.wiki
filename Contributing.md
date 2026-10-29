# Contributing to ENV-GUARD

Thank you for your interest in contributing to ENV-GUARD! We welcome bug fixes, documentation improvements, test coverage enhancements, and feature proposals.

---

## Community Code of Conduct

ENV-GUARD adheres to the Contributor Covenant Code of Conduct. Please read [CODE_OF_CONDUCT.md](https://github.com/MEGZE-0/ENV-GUARD/blob/main/CODE_OF_CONDUCT.md) before participating in issues, discussions, or pull requests.

---

## How Can I Contribute?

### 1. Reporting Bugs
- Search existing [GitHub Issues](https://github.com/MEGZE-0/ENV-GUARD/issues) to ensure the problem has not already been reported.
- Open a new issue using the **Bug Report** template.
- Include:
  - OS and Python version (`python --version`).
  - Exact command executed.
  - Minimal reproducible example of `compose.yaml` and `.env.example`.
  - Expected vs. actual output.

### 2. Proposing Features & Enhancements
- Start by opening a [GitHub Discussion](https://github.com/MEGZE-0/ENV-GUARD/discussions) under "Ideas".
- Clearly explain the problem the feature solves and provide minimal YAML/CLI examples.

### 3. Submitting Pull Requests
- Fork the repository and create a feature branch from `main`:
  `git checkout -b feature/my-enhancement`
- Ensure your changes follow our coding style:
  `ruff check . && ruff format --check .`
- Add tests covering all new behavior or bug fixes.
- Confirm all tests pass:
  `pytest --cov=compose_env_guard`
- Use Conventional Commit messages (`feat:`, `fix:`, `docs:`, `test:`).
- Open your pull request against `main`.

---

## Security Vulnerabilities

Please **do not** file public issues for security vulnerabilities or potential secret leakages. Refer to [SECURITY.md](https://github.com/MEGZE-0/ENV-GUARD/blob/main/SECURITY.md) and submit findings through [GitHub Private Vulnerability Reporting](https://github.com/MEGZE-0/ENV-GUARD/security/advisories/new).
