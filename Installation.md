# Installation Guide

ENV-GUARD requires **Python 3.11 or newer**.

> ℹ️ **PyPI Note:** ENV-GUARD is currently in active development (`v0.2.0`). It is not yet distributed via `pip install compose-env-guard` on public PyPI. Follow the Git clone or wheel build instructions below.

---

## Prerequisites

Verify your Python installation:

```bash
# Linux / macOS
python3 --version

# Windows PowerShell
py --version
```
Ensure the reported version is `3.11.x`, `3.12.x`, or `3.13.x`.

---

## Method 1: Local Git Clone (Recommended)

### Linux & macOS

```bash
# 1. Clone the repository
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD

# 2. Create an isolated virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install core CLI and dependencies (add [api] for Web Dashboard)
pip install --upgrade pip
pip install ".[api]"

# 4. Verify installation
composeguard version
```

### Windows (PowerShell)

```powershell
# 1. Clone the repository
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD

# 2. Create and activate a virtual environment
py -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install core CLI and dependencies (add [api] for Web Dashboard)
python -m pip install --upgrade pip
python -m pip install ".[api]"

# 4. Verify installation
composeguard version
```

> **Troubleshooting PowerShell Script Execution:**
> If PowerShell displays `File ...\Activate.ps1 cannot be loaded because running scripts is disabled on this system`, run:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```
> Alternatively, execute the CLI directly without script activation:
> ```powershell
> .\.venv\Scripts\composeguard.exe version
> ```

---

## Method 2: Optional HTTP API & Web Dashboard Dependencies

If you plan to use the local FastAPI service or the interactive Web Dashboard, install the `api` extra:

```bash
pip install ".[api]"
```

This installs `fastapi>=0.110` and `uvicorn>=0.29` alongside the core dependencies.

---

## Method 3: Building and Installing a Wheel Artifact

To test packaging or distribute ENV-GUARD across internal machines without Git:

```bash
# Install the standard build tool
pip install build

# Build wheel and sdist
python -m build

# Install the generated wheel from dist/
pip install dist/compose_env_guard-0.2.0-py3-none-any.whl
```

---

## Method 4: Docker Container (No Local Python Required)

If you prefer not to install Python locally, build the container image:

```bash
git clone https://github.com/MEGZE-0/ENV-GUARD.git
cd ENV-GUARD
docker build -t compose-env-guard .
```

Scan any local project directory by mounting it read-only:

```bash
# Linux / macOS
docker run --rm -v "$PWD:/workspace:ro" compose-env-guard scan /workspace

# Windows PowerShell
docker run --rm -v "${PWD}:/workspace:ro" compose-env-guard scan /workspace
```

---

## Dependency Breakdown

ENV-GUARD strictly bounds its core runtime dependencies:

| Package | Purpose | Why Chosen |
| :--- | :--- | :--- |
| `typer>=0.12` | CLI parsing | Declarative, type-safe command-line interface. |
| `rich>=13.7` | Terminal output | Accessible colors, text tables, and cross-platform terminal formatting. |
| `pydantic>=2.6` | Data modeling | Strict schema validation for configurations and reports. |
| `PyYAML>=6.0.1` | YAML AST parsing | Safe low-level node tree representation preserving line numbers. |
| `python-dotenv>=1.0` | Template parsing | Robust extraction of variable names from `.env` templates. |
| `fastapi>=0.110` *(optional)* | HTTP API & UI | High-performance asynchronous local web server. |
| `uvicorn>=0.29` *(optional)* | ASGI server | Lightweight localhost server runtime. |
