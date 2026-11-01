# Frequently Asked Questions (FAQ)

### 1. Does ENV-GUARD read or upload my secret keys?
**No.** Real `.env` files are never read by default. When an example template is inspected, the parser reads text and retains only variable names. Scanning makes no outbound network requests. The optional local HTTP API receives submitted file contents; do not submit real secrets.

### 2. Does ENV-GUARD modify my files?
**No.** ENV-GUARD is strictly a read-only static analyzer. It never writes to, formats, or alters your project files.

### 3. How is ENV-GUARD different from `docker compose config`?
`docker compose config` validates the full Docker Compose YAML schema and attempts to interpolate variables against your current shell environment. ENV-GUARD specializes in **template hygiene, team documentation consistency, and cross-file validation**, detecting problems before a `.env` file is even created.

### 4. Can I run ENV-GUARD in CI/CD pipelines other than GitHub Actions?
**Yes.** Because ENV-GUARD is distributed as a standard Python package and Docker container, it runs seamlessly in GitLab CI, Bitbucket Pipelines, CircleCI, Jenkins, or pre-commit hooks. Exit code `0` indicates success, and `1` indicates threshold failure.

### 5. Why is a variable flagged as undocumented when it has a default value like `${PORT:-8080}`?
Even with a fallback default, documenting the variable in `.env.example` informs other developers and DevOps engineers that this configuration option exists and can be tuned. If you prefer to omit it, add it to `external_variables` in `.composeguard.yaml`.

### 6. Can I ignore certain rules for specific projects?
**Yes.** Use `.composeguard.yaml`:
```yaml
version: 1
disabled_rules:
  - CEG004
```

### 7. Is ENV-GUARD free and open source?
**Yes.** It is licensed under the OSI-approved [MIT License](https://github.com/MEGZE-0/ENV-GUARD/blob/main/LICENSE) and free for both personal and commercial use.
