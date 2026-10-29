# System Architecture

ENV-GUARD is designed around a single, decoupled analysis engine. All client entrypoints (CLI, GitHub Action script, and local FastAPI server) feed into this engine without maintaining duplicated parsing or evaluation logic.

---

## Architectural Diagram

```mermaid
flowchart TB
    subgraph EntryPoints["Client Entrypoints"]
        CLI["CLI (cli.py)<br/>Typer commands & Rich rendering"]
        API["HTTP API (api.py)<br/>FastAPI in-memory file scans"]
        ACTION["GitHub Action (action.yml)<br/>ci-scan.sh step summary"]
    end

    subgraph CoreEngine["Analysis Engine"]
        SCAN["scanner.py<br/>scan_project() orchestrator"]
        CP["compose_parser.py<br/>yaml.compose AST node tree"]
        DP["dotenv_parser.py<br/>Regex template key extraction"]
        INT["interpolation.py<br/>State-machine ${...} tokenizer"]
        RULES["rules.py<br/>CEG001–CEG008 evaluator"]
        SEC["security.py<br/>Filesystem sandbox & limits"]
    end

    subgraph Outputs["Report Generation"]
        MODELS["models.py<br/>Pydantic schemas & Report facts"]
        REP["reporters.py<br/>Terminal, JSON & Markdown formatters"]
    end

    CLI --> SCAN
    API -->|"Temp isolated dir"| SCAN
    ACTION --> CLI
    SCAN --> CP
    SCAN --> DP
    CP --> INT
    SCAN --> SEC
    CP --> RULES
    SCAN --> RULES
    SCAN --> MODELS
    MODELS --> REP
```

---

## Execution Pipeline

When `scan_project()` executes, the following pipeline runs deterministically:

1. **Boundary & Configuration Validation:**
   `security.py` checks that the project directory exists and canonicalizes its path. `.composeguard.yaml` is loaded and validated against the Pydantic schema.
2. **Compose File Discovery & AST Parsing:**
   `compose_parser.py` parses each target file with `yaml.compose`. It constructs a syntax node tree that preserves line numbers, identifies duplicate mapping keys, and extracts service declarations.
3. **Interpolation Tokenization:**
   `interpolation.py` scans every string node inside `image:`, `environment:`, and other service blocks. It isolates variable tokens (`$VAR`, `${VAR:-default}`), handling escape sequences (`$$`).
4. **Template Parsing:**
   `dotenv_parser.py` reads `.env.example` or `.env.sample`. It extracts declared keys and line numbers while discarding real values.
5. **Privacy & `env_file` Evaluation:**
   Referenced `env_file` paths are validated against the project root. Non-template private files are flagged as unverified (CEG007) unless explicitly allowed.
6. **Rule Evaluation:**
   `rules.py` compares facts from the Compose AST against the template facts. Rules CEG001 through CEG008 evaluate conditions and produce normalized `Finding` objects.
7. **Post-Processing & Sorting:**
   Findings are filtered against disabled rules, customized severity overrides are applied, and findings are stably sorted by rule ID, file path, line number, variable name, and service name.
8. **Report Delivery:**
   The immutable `Report` model is generated and passed to the chosen reporter (Terminal, JSON, or Markdown).
