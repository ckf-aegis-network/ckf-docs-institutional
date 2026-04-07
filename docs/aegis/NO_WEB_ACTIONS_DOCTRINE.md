# NO WEB ACTIONS DOCTRINE — AEGIS+++

## Purpose
This doctrine enforces a strict separation between **observation** and **action**
within the CKF Aegis Network.

The web interface is designed to **observe only**.
It must never trigger, mutate, or influence the system state.

---

## Core Principles

1. **Web UI is Read-Only**
   - No POST, PUT, PATCH, DELETE
   - No toggles, buttons, sliders, or forms
   - No side effects

2. **UI ≠ Source of Truth**
   - All authoritative data lives in append-only ledgers
   - UI only reflects server-side aggregated snapshots

3. **No Hidden Actions**
   - No action disguised as “view”
   - No query parameter triggers
   - No JavaScript-initiated mutations

4. **Actions Are Off-Web**
   All system actions must be executed via:
   - CLI tools
   - Signed scripts
   - Timelock-controlled execution
   - Multisig or Guardian approval

---

## Security Guarantees

- Fail-closed design
- Zero trust toward browsers
- Resistance to coercion, pressure, or social engineering
- Audit-ready by design

---

## Governance Statement

The CKF Aegis Network SHALL NOT:
- Add web-based administrative actions
- Introduce interactive control panels
- Delegate authority to any browser UI

This doctrine is **non-negotiable** and **permanent**.

---

## Status
- Version: AEGIS+++
- Scope: All Control Room & Observatory UIs
- Enforcement: Mandatory
