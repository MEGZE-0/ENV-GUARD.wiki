# Docker Setup & Usage

ENV-GUARD can be executed entirely inside Docker, eliminating any requirement to install Python or dependencies on the host machine.

---

## Security Model: Non-Root & Read-Only

ENV-GUARD's Docker architecture adheres to strict least-privilege standards:
1. **Non-Root Execution:** The image defines an unprivileged user `composeguard` (`UID 10001`, `GID 10001`).
2. **Read-Only Root Filesystem:** Can run with `--read-only` without requiring temporary writeable directories.
3. **Zero Docker Socket Mount:** ENV-GUARD does **not** need `/var/run/docker.sock`. Never mount the Docker socket into the scanner container.
4. **No Network Access:** Core scanning operations work completely offline (`--network none`).

---

## Building the Docker Image

From the root of the repository:

```bash
docker build -t compose-env-guard .
```

Verify image creation:
```bash
docker run --rm compose-env-guard version
# Output: composeguard 0.2.0
```

---

## Scanning a Local Project with Docker

Mount your local project directory into `/workspace` with the **read-only (`:ro`)** flag:

### Linux / macOS

```bash
docker run --rm \
  --network none \
  --read-only \
  -v "$PWD:/workspace:ro" \
  compose-env-guard scan /workspace
```

### Windows (PowerShell)

```powershell
docker run --rm `
  --network none `
  --read-only `
  -v "${PWD}:/workspace:ro" `
  compose-env-guard scan /workspace
```

### Generating Machine-Readable Reports via Docker

To save JSON or Markdown reports to your host disk, mount an output folder:

```bash
docker run --rm \
  -v "$PWD:/workspace:ro" \
  -v "$PWD/reports:/output:rw" \
  compose-env-guard scan /workspace --format json --output /output/scan-report.json
```

---

## Running the HTTP API & Dashboard with Docker Compose

ENV-GUARD includes a production-hardened `compose.yaml` to run the FastAPI service and Web Dashboard:

```bash
# 1. Build and start the service in detached mode
docker compose up --build -d

# 2. Check service status
docker compose ps

# 3. Test the health endpoint
curl http://127.0.0.1:8000/health
# {"status":"ok","version":"0.2.0"}

# 4. Access the Web Dashboard and API Docs
# Open http://localhost:8000/ in your browser for the Web Dashboard
# Open http://localhost:8000/docs for interactive OpenAPI docs

# 5. Stop the container
docker compose down
```

### compose.yaml Security Highlights

```yaml
services:
  api:
    build: .
    command: ["serve", "--host", "0.0.0.0", "--port", "8000"]
    ports:
      # Bound to localhost interface only: never published on 0.0.0.0
      - "127.0.0.1:8000:8000"
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```
