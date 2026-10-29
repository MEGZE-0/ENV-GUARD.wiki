# Project Roadmap

This roadmap outlines past milestones, active work, and planned architectural evolutions for ENV-GUARD.

---

## Milestone Definitions

- **Released:** Fully implemented, verified by automated test suites, and available in public releases.
- **In Progress:** Currently under active implementation on dedicated feature branches.
- **Planned:** Formally specified and scheduled for near-term implementation.
- **Under Consideration:** Exploratory proposals requiring architectural review and threat modeling.

---

## Version Milestones

### v0.1.0 — Initial Public Preview (Released)
- Core AST node-based Compose parser (`yaml.compose`).
- State-machine interpolation tokenizer for Docker Compose `${...}` syntax.
- Rules CEG001 through CEG008 covering variable documentation, duplicates, missing files, and unused template keys.
- CLI application `composeguard` with configurable failure thresholds.
- Terminal reporter with Rich formatting and CP437 console fallback.
- Machine-readable JSON reporter (`schema_version: 1.0`).
- Markdown table reporter suitable for CI step summaries.
- Official composite GitHub Action (`action.yml`).
- Unprivileged Docker image and Compose service definition.
- Optional local FastAPI HTTP service.

---

### v0.2.0 — Web Dashboard & Security Hardening (Released)
- Integrated local browser dashboard served via `composeguard serve --open`.
- Zero-Node.js architecture: pure semantic HTML5, responsive CSS tokens, and vanilla ES6 JavaScript.
- Drag-and-drop file dropzone and folder picker for zero-friction project scanning.
- Dynamic severity filters (Errors, Warnings, Info) and instant search bar.
- Service and template inspection tables with inline rule explanation modals.
- Client-side JSON and Markdown export downloads.
- Built-in preloaded demo presets for healthy and broken projects (`/api/v1/scan/demo`).
- Hardened security middleware: strict localhost binding, DNS rebinding prevention (`Host` validation), and cross-origin request filtering.
- Standardized SPDX license identifiers and academic citation metadata (`CITATION.cff`).

---

### v0.3.0 — Env Safe Vault Subsystem (Planned)
- Cryptographic vault file format (`.composeguard.vault`) for storing and synchronizing environment values across developer machines.
- Authenticated Encryption with Associated Data (AES-256-GCM / ChaCha20-Poly1305).
- Memory-hard Key Derivation Function via Argon2id (64 MiB, 3 iterations, 4 lanes).
- Native Docker Compose secrets integration and memory-only child process injection (`composeguard vault run`).
- Strict isolation: zero-secret-leakage guarantee maintained across all scanner reports.
- *Status: Architecture and threat model published in `docs/architecture/env-safe.md`. Implementation scheduled following comprehensive cryptographic review.*
