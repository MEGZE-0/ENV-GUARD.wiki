# HTTP API Reference

ENV-GUARD provides an optional local HTTP API built with FastAPI. It runs the exact same validation engine as the CLI (`scan_project`), but receives file *contents* across HTTP rather than reading from the host filesystem.

---

## Architecture & Security Boundary

- **Localhost by Default:** Bound strictly to `127.0.0.1:8000`. Do not publish on `0.0.0.0` or expose beyond your machine without an authenticating reverse proxy and TLS.
- **Zero Host Filesystem Access:** Clients send file *contents* in JSON bodies. The API creates an ephemeral, private temporary directory, runs the scanner, collects the report, and shreds the directory upon request completion.
- **DNS Rebinding Prevention:** Validates the `Host` header against `localhost`, `127.0.0.1`, and `[::1]`. Unauthorized hostnames return `403 Forbidden`.
- **Cross-Origin & CSRF Filtering:** Rejects cross-origin POST requests and cross-site fetches.
- **Resource Constraints:**
  - Maximum request body: 1 MiB (`1,048,576 bytes`).
  - Maximum single file size: 256 KiB (`262,144 bytes`).
  - Maximum files per request: 25 files.

---

## Starting the API

Install dependencies and start the service:

```bash
pip install ".[api]"
composeguard serve
```

Interactive OpenAPI documentation is immediately available at `http://127.0.0.1:8000/docs`.

---

## Endpoints

### 1. Web Dashboard: `GET /`
Serves the single-page application (SPA) Web Dashboard HTML.

**Request:**
```bash
curl http://127.0.0.1:8000/
```

**Response (200 OK):**
`Content-Type: text/html; charset=utf-8` returning the interactive dashboard HTML interface.

---

### 2. Static Assets: `GET /static/{filename}`
Serves client-side dashboard CSS and JavaScript assets (`dashboard.css`, `dashboard.js`). Restricted strictly to authorized static files within the package UI directory.

---

### 3. Health Check: `GET /health`
Returns the operational status and package version.

**Request:**
```bash
curl http://127.0.0.1:8000/health
```

**Response (200 OK):**
```json
{
  "status": "ok",
  "version": "0.2.0"
}
```

---

### 4. Rule Registry: `GET /api/v1/rules`
Returns the complete catalog of implemented rules and their specifications.

**Request:**
```bash
curl http://127.0.0.1:8000/api/v1/rules
```

**Response (200 OK):**
```json
[
  {
    "id": "CEG001",
    "title": "Undocumented interpolation reference",
    "default_severity": "warning",
    "detects": "A variable referenced in a Compose file is not documented in the environment template.",
    "does_not_detect": "Whether the variable is provided by the runtime shell or CI secrets."
  }
]
```

---

### 5. Scan Demo Presets: `GET /api/v1/scan/demo`
Returns pre-packaged example project files for instant UI testing and demonstration.

**Parameters:**
- `preset` (query string): Either `healthy` (default) or `broken`.

**Request:**
```bash
curl "http://127.0.0.1:8000/api/v1/scan/demo?preset=broken"
```

**Response (200 OK):**
```json
{
  "preset": "broken",
  "files": {
    "compose.yaml": "services:\n  api:\n    image: example/api:${IMAGE_TAG:-latest}\n...",
    ".env.sample": "IMAGE_TAG=latest\n..."
  }
}
```

---

### 6. Scan Files: `POST /api/v1/scan`
Executes an in-memory scan of provided file contents.

**Request:**
```bash
curl -X POST http://127.0.0.1:8000/api/v1/scan \
  -H "Content-Type: application/json" \
  -d '{
    "files": {
      "compose.yaml": "services:\n  api:\n    image: app:${TAG}\n",
      ".env.example": "TAG=1.0.0\n"
    },
    "fail_on": "error"
  }'
```

**Response (200 OK):**
```json
{
  "schema_version": "1.0",
  "tool": {"name": "compose-env-guard", "version": "0.2.0"},
  "project": "api-request",
  "status": "passed",
  "fail_on": "error",
  "counts": {"error": 0, "warning": 0, "info": 0},
  "files": [
    {"path": "compose.yaml", "kind": "compose", "status": "analyzed"},
    {".env.example": "template", "status": "analyzed"}
  ],
  "services": ["api"],
  "findings": []
}
```

### HTTP Error Codes

| Status Code | Description |
| :---: | :--- |
| `400` | Invalid request headers (e.g. malformed `Content-Length`) or unrecognized demo preset. |
| `403` | Forbidden. Request rejected by security middleware (invalid `Host` header, unauthorized cross-origin `Origin`, or `Sec-Fetch-Site: cross-site`). |
| `404` | Static asset or endpoint not found. |
| `413` | Request body exceeds the 1 MiB limit. |
| `422` | Validation error (unusable JSON, missing Compose file, file exceeding 256 KiB, or invalid file names). Error details never echo submitted file contents. |
| `500` | Internal server error. Details are logged by exception class only. |
