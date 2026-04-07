# CKF Aegis Network — Audit-Ready Charter (Aegis++++)

## Purpose
Ensure the CKF Aegis Network ecosystem remains **audit-ready** at all times for:
backup, audit, accounting, taxation, incident response, and litigation/disputes.

## Non-negotiable principles
1. **UI ≠ Source of Truth**
   - Every UI is **read-only**.
   - Evidentiary data lives **outside the webroot**, in append-only files.

2. **Institutional exports**
   - Every export is timestamped and includes `manifest.json` and `checksums.sha256`.
   - Ed25519 signing is **optional**, enabled via governance/ops.

3. **Separation of powers**
   - UI: read-only.
   - Exports: controlled via `ADMIN_TOKEN` + Zero-Trust.
   - Every proof generation is journaled (append-only).

4. **Traceability**
   - Each export writes an `export_build` line to `admin-journal.log` (append-only).

5. **Minimization**
   - No unnecessary data / no raw PII.
   - Logs are exposed via allowlist only.

## Official rooms
- Control Room: global visibility, no bulk export.
- Logs Explorer: inspection, limited read window.
- Debug Observatory: incidents + hash-chain.
- **Archives & Compliance Room**: official export point.
- **Finance & Fiscal Room**: accounting views + period listing; exports via Archives.

## “Surprise audit” response (internal SLA)
- A “minimal audit” export must be possible in < 5 minutes:
  - Governance + Security + Logs + Metrics.
- A “full audit” export must be possible without changing code.

## Prohibitions
- Mutating buttons in public UIs.
- Exports without manifest/checksums.
- Exports writing outside `REPORT_DIR/exports`.
