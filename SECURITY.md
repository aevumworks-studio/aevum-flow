# Security — ÆVUM FLOW

## Reporting a vulnerability

Please report security issues **privately** (GitHub private vulnerability
reporting on the public repository, when enabled) instead of opening a
public issue. Do not include personal documents or credentials.
We aim to acknowledge reports and fix confirmed issues before the next
release. No absolute security guarantee is made or implied. Responsible
reporters are credited with their permission. / Damos credito a quien
reporta de forma responsable, con su permiso.

## Security design (summary)

- Preview with concrete changes + explicit, single-use consent bound to
  the authorized changes, parameters and resources; replay is denied.
- Originals preserved; rollback verifies provenance (transaction id,
  file identity and expected hash) and never deletes third-party
  modified files automatically.
- Concurrency lock: one execution at a time per work area.
- Path traversal and symlink-escape protections; resource limits
  (file size, pages, time, batch limits).
- Offline deterministic tools; restrictive CSP (`connect-src 'none'`);
  local IPC between UI and bundled engine, no listening TCP port.
- No administrative credentials or private keys inside the installer.
- Extracted monetary amounts require human review; ambiguous formats
  are flagged, never silently confirmed.
