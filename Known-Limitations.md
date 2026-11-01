# Known Limitations

To ensure technical transparency, this page documents the operational boundaries and intentional limitations of ENV-GUARD v0.1.0.

---

## 1. Static Analysis vs. Runtime Reality

Static analysis inspects configuration files on disk, but Docker Compose resolves environment variables from multiple runtime sources:
- Host shell environment variables
- CI/CD runner secrets
- Container orchestration overlays (Docker Swarm, Kubernetes)
- Internal application code defaults

**Consequence:** A variable flagged as "undocumented" (CEG001) may be successfully provided at runtime by your deployment environment. ENV-GUARD checks documentation consistency, not runtime presence.

---

## 2. Advanced Compose Features

The following advanced Docker Compose features are currently recognized as unsupported constructs:
- **`extends` across files:** Service inheritance spanning multiple repositories or external files is flagged under CEG005.
- **`include` top-level directive:** Nested Compose inclusion trees are not yet fully merged.
- **Complex shell string expansions inside container commands:** Variable substitutions inside long bash commands (`command: sh -c "echo $FOO"`) are evaluated by the container shell, not Compose interpolation.

---

## 3. Platform-Specific Constraints

- **macOS Verification:** While core Python code is platform-agnostic, macOS runners are not currently part of the automated CI pipeline.
- **Windows Symlinks:** On Windows systems without Developer Mode or administrative privileges, symlink tests are skipped.

---

## 4. API & Web Service Scope

- The local FastAPI HTTP API does not include authentication, user management, or TLS encryption.
- It is designed strictly for local developer use bound to `127.0.0.1`.
- It must not be exposed to untrusted networks.
