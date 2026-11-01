# Development Guide

This guide is for developers and contributors working directly on the ENV-GUARD codebase.

---

## Prerequisites

- **Python:** 3.11, 3.12, or 3.13.
- **Git:** Standard git client.
- **Docker:** Optional, needed only for containerized test suites.

---

## Setting Up Your Development Environment

```bash
# 1. Clone repository
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD

# 2. Create virtual environment
python -m venv .venv
source .venv/bin/activate       # On Windows: .\.venv\Scripts\Activate.ps1

# 3. Install in editable mode with development & test tools
pip install --upgrade pip
pip install -e ".[dev]"
```

The `[dev]` optional dependencies include:
- `pytest>=8` and `pytest-cov>=5`
- `httpx>=0.27` (TestClient backend)
- `ruff>=0.5` (Fast linter and formatter)
- `build>=1.2` (Packaging artifact generator)

---

## Running the Test Suite

Run the full pytest suite with branch coverage reporting:

```bash
pytest --cov=compose_env_guard --cov-report=term-missing
```

### Coverage Standard
- Project configuration enforces a minimum coverage threshold of **85.0%** in `pyproject.toml`.
- The 2026-11-01 clean baseline measured **94.39%** coverage on Windows/Python 3.11.15 excluding Docker tests. The configured coverage gate is 85%; see commit-specific CI for hosted results.

---

## Code Quality & Linting

ENV-GUARD strictly uses **Ruff** for linting and code formatting:

```bash
# Check code for lint violations
ruff check .

# Check formatting compliance
ruff format --check .

# Automatically apply formatting
ruff format .
```

### Configuration Standards
- Target version: Python 3.11 (`py311`).
- Line length: 110 characters.
- Lint rule sets: `E`, `F`, `W` (pycodestyle / Pyflakes), `I` (isort), `B` (flake8-bugbear), `UP` (pyupgrade), `S` (flake8-bandit security), `SIM` (flake8-simplify), `RUF` (Ruff-specific rules).

---

## Adding a New Validation Rule

To propose or implement a new rule (e.g. `CEG009`):
1. Register the new `RuleSpec` in `src/compose_env_guard/rules.py` with a unique ID, title, default severity, detects description, and uncertainty boundaries.
2. Implement detection logic in `analyze_project()` in `rules.py` or parser hooks.
3. Add comprehensive unit tests in `tests/test_rules.py` or `tests/test_scanner.py`.
4. Update rule documentation in `docs/rules.md`.
5. Run `pytest` and `ruff check .` to confirm zero regressions.
