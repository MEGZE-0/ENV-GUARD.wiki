# Configuration Files & Project Structure

ENV-GUARD analyzes project configuration files statically within your repository boundary.

---

## File Discovery Conventions

When you run `composeguard scan .`, the engine automatically discovers files according to standard conventions:

### 1. Compose Files
If `--compose` is not explicitly provided, ENV-GUARD searches the project root for the first matching standard Compose file in this priority order:
1. `compose.yaml`
2. `compose.yml`
3. `docker-compose.yaml`
4. `docker-compose.yml`

Variants such as `compose.prod.yaml` or `docker-compose.override.yml` are recognized when explicitly specified using `--compose`.

### 2. Environment Templates
If `--env-example` is not specified, ENV-GUARD searches for:
1. `.env.example`
2. `.env.sample`

If neither exists, the scanner proceeds with an empty template set, which will cause all Compose variable references to be flagged under CEG001.

---

## Project Configuration: `.composeguard.yaml`

To customize scanner behavior across your team, create an optional `.composeguard.yaml` file in the project root:

```yaml
version: 1

# Disable specific rules globally across this project
disabled_rules:
  - CEG004    # Suppress warnings for template variables not referenced in Compose

# Override default rule severities
severity_overrides:
  CEG001: error    # Elevate undocumented references from warning to error

# Declare variables known to be injected externally (e.g. CI secrets or shell)
# Prevents CEG001 warnings without requiring dummy template values
external_variables:
  - CI_COMMIT_SHA
  - AWS_REGION
  - KUBERNETES_SERVICE_HOST

# Define strict service-level environment contracts (CEG006)
services:
  api:
    required_env:
      - DATABASE_URL
      - JWT_SECRET
  worker:
    required_env:
      - REDIS_URL
```

### Configuration Validation
`.composeguard.yaml` is strictly validated using Pydantic. Any unknown fields or unrecognized rule IDs will cause the scan to abort with exit code `2` to prevent typos from silently disabling safety checks.

---

## Compose Environment Syntaxes Supported

ENV-GUARD understands both standard Docker Compose environment declaration formats:

### Mapping (Dictionary) Format
```yaml
services:
  web:
    environment:
      DATABASE_URL: ${DATABASE_URL}
      PORT: 8080
      DEBUG: "true"
```

### Sequence (List) Format
```yaml
services:
  web:
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - PORT=8080
      - DEBUG=true
```

Both forms are normalized by the parser into consistent service environment facts.

---

## Understanding `env_file` Directives

Docker Compose supports multiple ways to declare `env_file`:

### Single String
```yaml
services:
  app:
    env_file: ./config/app.env
```

### List of Files
```yaml
services:
  app:
    env_file:
      - ./config/common.env
      - ./config/app.env
```

### Detailed Object with `required` Flag
```yaml
services:
  app:
    env_file:
      - path: ./config/local.override.env
        required: false    # Missing file will NOT trigger CEG003
```

---

## The Privacy Boundary

By default, ENV-GUARD **refuses to read** private environment files such as `.env`, `.env.local`, or `config/production.env` to prevent accidental processing of real secrets.
- Such files are reported as **unverified** under rule `CEG007`.
- To allow the scanner to inspect variable *names* in a private file, pass `--include-env-file <filename>`. Values are discarded immediately in memory.
