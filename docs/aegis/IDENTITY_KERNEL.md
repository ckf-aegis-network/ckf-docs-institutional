# CKF Aegis Network — Identity Kernel (Aegis++++)

## Non-negotiable invariants (ADN)
1. UI is READ-ONLY. No mutating action from browser.
2. Mutations require CLI on Operator Machine + Safe/Timelock execution path.
3. No secrets in front-end (no HMAC keys, no root tokens, no private data).
4. Strict separation of powers: propose ≠ execute ≠ validate.
5. Fail-closed in production when integrity/lock is uncertain.
6. Auditability by default: state is observable, and artifacts are hash-sealed.

## Allowed evolution
- Modular changes via capsules only (manifest + reports + rollback).
- Deprecation must follow Sunset Protocol (active → deprecated → disabled → removed).
