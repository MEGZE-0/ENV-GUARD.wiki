# Practical Examples & Use Cases

This guide walks through realistic Docker Compose scenarios and demonstrates how ENV-GUARD identifies and resolves configuration inconsistencies.

---

## Scenario 1: Standard Backend API + Database

### Target Setup
Directory: `my-api/`
- `compose.yaml`
- `.env.example`

`compose.yaml`:
```yaml
services:
  web:
    image: node:20-alpine
    environment:
      PORT: ${PORT:-3000}
      DATABASE_URL: ${DATABASE_URL}
      JWT_SECRET: ${JWT_SECRET}
    ports:
      - "127.0.0.1:${PORT:-3000}:3000"
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### The Mistake
`.env.example` contains:
```dotenv
PORT=3000
DATABASE_URL=postgres://user:pass@db:5432/app
DB_USER=app
# Developer forgot to document JWT_SECRET and DB_PASSWORD!
```

### Running the Scan
```bash
composeguard scan my-api/
```

### Findings
```text
[WARNING] CEG001 — JWT_SECRET
  Referenced in compose.yaml but not documented in .env.example (service: web).
  Location: compose.yaml:6

[WARNING] CEG001 — DB_PASSWORD
  Referenced in compose.yaml but not documented in .env.example (service: db).
  Location: compose.yaml:18
```

### The Fix
Update `.env.example` with clear placeholder values:
```dotenv
JWT_SECRET=change-me-to-a-secure-random-key
DB_PASSWORD=change-me-postgres-password
```
Re-running `composeguard scan my-api/` now returns `Final status: Passed`.

---

## Scenario 2: Handling Externally Injected Secrets

### The Challenge
In a Kubernetes staging pipeline, `REGISTRY_AUTH_TOKEN` is injected directly by the CI agent environment, not by developer `.env` files. We want to prevent CEG001 warnings without putting dummy values in `.env.example`.

### The Fix: `.composeguard.yaml`
Create `.composeguard.yaml`:
```yaml
version: 1
external_variables:
  - REGISTRY_AUTH_TOKEN
```
Now ENV-GUARD acknowledges that `REGISTRY_AUTH_TOKEN` is intentionally managed outside the local template.

---

## Scenario 3: Optional Local Environment Overrides

### Target Setup
A service supports optional developer overrides:
```yaml
services:
  api:
    image: app:latest
    env_file:
      - path: ./local.dev.env
        required: false
```
Because `required: false` is explicitly specified, ENV-GUARD will **not** raise a CEG003 error if `local.dev.env` is missing from fresh checkouts.
