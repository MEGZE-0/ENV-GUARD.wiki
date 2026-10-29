# Glossary of Terms

This glossary defines technical terms related to Docker Compose environment configuration and ENV-GUARD.

---

### AST (Abstract Syntax Tree)
A tree representation of the syntactic structure of a file. In ENV-GUARD, `yaml.compose` creates an AST node tree preserving exact line numbers, comments, and mapping keys.

### Compose Interpolation
The mechanism by which Docker Compose evaluates `$VAR` or `${VAR:-default}` references on the host machine before constructing the final container specification.

### Configuration Drift
The gradual divergence between documented environment variable requirements (in `.env.example`) and real service expectations in `compose.yaml` or application code.

### Dotenv File (`.env`)
A plain text configuration file containing key-value pairs (`KEY=value`). Typically ignored in Git to prevent secret exposure.

### Environment Template (`.env.example` / `.env.sample`)
A public template file tracked in version control that demonstrates which environment variables a project expects, typically populated with dummy or documentation values.

### `env_file`
A Docker Compose service-level configuration directive instructing Compose to inject all environment variables defined in an external file into the container at startup.

### External Variable
An environment variable supplied outside of local `.env` files (e.g. from the host shell, CI secrets, or AWS Secrets Manager) and acknowledged via `external_variables` in `.composeguard.yaml`.

### Finding
A discrete issue detected during a scan, containing a unique rule ID (e.g. `CEG001`), severity level, file location, explanation, remediation suggestion, and uncertainty caveat.

### Privacy by Design
The architectural principle ensuring that sensitive values are never read, printed, stored, or transmitted by the static analysis engine.

### Rule Severity
The classification of a finding's impact: `error` (blocks deployment), `warning` (potential misconfiguration), or `info` (informational or optimization note).

### Service Contract
A configuration block in `.composeguard.yaml` (`services.<name>.required_env`) requiring specific services to declare designated environment variables.

### Static Analysis
Analyzing software or configuration files without executing code, starting processes, or running containers.
