# Introduction to ENV-GUARD

Docker Compose is one of the most widely adopted orchestration tools for local development, staging environments, and single-host production deployments. However, managing environment variables across Docker Compose services, `.env` files, and shared team templates is notoriously error-prone.

**ENV-GUARD** (packaged as `compose-env-guard`) was created to solve this specific problem through reliable, privacy-first static analysis.

---

## The Problem: The "Silent Failure" of Environment Variables

In Docker Compose files, three distinct configuration concepts look deceptively similar but behave very differently at runtime:

```yaml
services:
  web:
    # 1. Compose Interpolation:
    # Evaluated on the HOST machine by Compose during config compilation.
    # The variable is NOT passed to the container unless explicitly mapped.
    image: myregistry.org/api:${IMAGE_TAG}

    # 2. Container Environment Mapping:
    # Passed into the container namespace as an OS environment variable.
    environment:
      DATABASE_URL: ${DATABASE_URL}
      LOG_LEVEL: info

    # 3. Environment File Ingestion:
    # Loads every key-value pair from a local file into the container.
    env_file:
      - ./config/app.env
```

When teams collaborate on complex Compose stacks, common problems arise:
1. **Undocumented References:** A developer introduces `${STRIPE_SECRET_KEY}` into `compose.yaml` but forgets to document it in `.env.example`. A new teammate or CI runner starts the container with an empty string, causing runtime exceptions.
2. **Missing Required Env Files:** A Compose file declares `env_file: ./config/missing.env`. If that file does not exist on the target host, container startup aborts immediately.
3. **Template Drift & Duplication:** As `.env.example` grows over years, keys get duplicated with contradictory sample values, confusing operators.
4. **Dead / Unused Variables:** Environment variables remain in templates long after the service code or Compose file has removed the reference.

---

## What ENV-GUARD Analyzes

ENV-GUARD runs as a zero-knowledge static analyzer against your project files:

- **Compose YAML Files:** Parses `compose.yaml`, `docker-compose.yml`, and custom override files into concrete AST node trees, preserving line numbers and comments without resolving arbitrary Python objects.
- **Environment Templates:** Parses `.env.example` or `.env.sample` to extract declared variable names and line locations.
- **Interpolation References:** Analyzes every `$VAR`, `${VAR}`, `${VAR:-default}`, and `${VAR:?error}` syntax token across all service definitions.
- **Env File Directives:** Validates that referenced `env_file` paths exist within the allowed project boundary and checks whether they are marked `required: false`.
- **Cross-File Consistency:** Performs bidirectional cross-referencing between template declarations and Compose references.

---

## What ENV-GUARD Intentionally Does Not Do

To maintain a strict security boundary and avoid false certainty, ENV-GUARD has deliberate scope boundaries:

1. **It does not check whether variables are set in your shell.** A variable missing from `.env.example` might be provided by a CI secret runner, AWS SSM, or host shell. ENV-GUARD flags it as **undocumented** (a warning), not as "missing at runtime."
2. **It does not validate secret values.** ENV-GUARD reads selected file text and retains variable names for reports. Private `.env` files are not read by default; explicitly included files and templates are parsed, including their values, which are discarded from reports.
3. **It does not execute application code.** If your Go or Node.js application reads `os.Getenv("SECRET")` directly without mentioning it in `compose.yaml`, ENV-GUARD cannot observe that code-level dependency and will report the template key as "potentially unused."
4. **It does not replace `docker compose config`.** It is a companion tool focused purely on environment hygiene and template synchronization.
