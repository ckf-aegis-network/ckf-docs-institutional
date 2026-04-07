# CONTROL ROOM READ-ONLY CHARTER — AEGIS+++

## Mission
The Control Room provides real-time visibility into the CKF Aegis Network
without exposing any control or execution capability.

---

## Allowed Capabilities

- Live status visualization
- Read-only metrics and health indicators
- Time-based comparisons
- Snapshot integrity display (hash, timestamp)
- Automatic refresh (fixed interval)

---

## Forbidden Capabilities

- Any form of mutation
- User-triggered refresh
- Configuration changes
- Session-bound decisions
- State caching with intent

---

## Technical Constraints

- GET-only endpoints
- Strict CSP with nonce
- No localStorage / sessionStorage for logic
- Cache-Control: no-store

---

## Compliance

This Control Room complies with:
- Institutional audit requirements
- Regulatory inspection use-cases
- Long-term archival standards

---

## Status
- Version: AEGIS+++
- Binding: Yes
