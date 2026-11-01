# Project Roadmap

## Released: v0.1.0 initial public preview

CLI, CEG001–CEG008, terminal/JSON/Markdown reports, optional local HTTP API, Docker packaging and the composite GitHub Action.

## Current hardening work

Malformed-input diagnostics, YAML resource limits, privacy regression tests, accurate release documentation and cross-platform verification. See application pull requests for implementation and test evidence.

## v0.2.0 candidate: read-only dashboard

A separately reviewed localhost-first HTML/CSS/JavaScript interface around the existing API: explicitly selected files, severity filters, findings, accessible keyboard controls and local report exports. Require Host/Origin defenses, packaged asset tests and browser/a11y coverage before release. `serve --open` is not an option on main.

## Separate future proposal: Env Safe

No release or implementation date is committed. Evaluate authenticated encryption, passphrase KDF, key storage and rotation, recovery, private file permissions, atomic writes, safe plaintext input/export and browser threats through a dedicated security review. Encrypted files are not automatically safe to commit.
