# CKF Pay — Fail-Closed Security Model (Aegis++++)

## Principle
Any uncertainty results in **denial**, not fallback.

---

## Failure Scenarios

- Ledger write failure → Authorization denied
- Replay detected → Request rejected
- Rate-limit store unavailable → Service unavailable
- Invalid intent → Authorization refused
- Missing dependency → System does not start

---

## Explicit Non-Behaviors

- No silent fallback
- No degraded authorization
- No best-effort approval
- No implicit trust

---

## Outcome

- Zero unsafe authorization
- No financial exposure
- Predictable failure behavior

---

## Institutional Interpretation

Fail-closed design is preferred for
high-integrity financial orchestration systems.
