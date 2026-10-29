# Troubleshooting & Common Issues

Use this diagnostic guide to resolve common issues encountered when installing or running ENV-GUARD.

---

## Symptom 1: `composeguard: command not found`

- **Cause:** Python virtual environment is not activated, or the installation directory is not in your system `$PATH`.
- **Diagnosis:** Run `which composeguard` (Linux/macOS) or `Get-Command composeguard` (PowerShell).
- **Solution:**
  - Activate your virtual environment: `source .venv/bin/activate` or `.\.venv\Scripts\Activate.ps1`.
  - Alternatively, invoke the CLI via Python module syntax: `python -m compose_env_guard.cli scan .`.

---

## Symptom 2: PowerShell Blocks `Activate.ps1`

- **Cause:** Windows PowerShell restricts script execution by default.
- **Diagnosis:** Error message: `File ...\Activate.ps1 cannot be loaded because running scripts is disabled on this system`.
- **Solution:**
  Run once in PowerShell:
  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
  ```

---

## Symptom 3: `Error: No Compose file found` (Exit Code 2)

- **Cause:** ENV-GUARD did not find `compose.yaml`, `compose.yml`, `docker-compose.yaml`, or `docker-compose.yml` in the target directory.
- **Diagnosis:** Check filenames in the target directory.
- **Solution:**
  Explicitly point the scanner to your file using `--compose`:
  ```bash
  composeguard scan . --compose custom-compose.yaml
  ```

---

## Symptom 4: False Positive CEG001 on CI Secret Variables

- **Cause:** A variable like `${GITHUB_TOKEN}` or `${AWS_SECRET_ACCESS_KEY}` is injected by CI and intentionally absent from `.env.example`.
- **Solution:**
  Add the variable to `.composeguard.yaml`:
  ```yaml
  version: 1
  external_variables:
    - GITHUB_TOKEN
    - AWS_SECRET_ACCESS_KEY
  ```

---

## Symptom 5: Port 8000 Already in Use during `composeguard serve`

- **Cause:** Another local service is bound to port 8000.
- **Solution:**
  Specify an alternate port:
  ```bash
  composeguard serve --port 8888
  ```

---

## Symptom 6: Docker Container Fails with Permission Denied

- **Cause:** Docker volume mount missing read permissions for UID 10001 (`composeguard`).
- **Solution:** Ensure the target directory is readable by all users on the host:
  ```bash
  chmod -R a+r ./my-project
  ```
