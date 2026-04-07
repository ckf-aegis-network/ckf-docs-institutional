# CKF Aegis Network — No Web Actions Doctrine

## Principle

No web-based interface within the CKF Aegis Network
is authorized to perform **state-mutating actions**.

This includes, without exception:
- configuration changes,
- governance actions,
- contract interactions,
- fund movements,
- emergency procedures,
- recovery operations.

---

## Definition

A **Web Action** is defined as any action that:
- changes system state,
- alters governance posture,
- impacts security configuration,
- triggers execution logic,
- bypasses slow governance paths.

All such actions are **explicitly forbidden** in Web UIs.

---

## Rationale

This doctrine exists to prevent:
- human error under stress,
- rushed decisions,
- UI compromise exploitation,
- social or institutional pressure,
- accidental privilege escalation.

Web interfaces are inherently:
- exposed,
- observable,
- replicable,
- pressure-prone.

They are therefore unsuitable for execution authority.

---

## Enforcement

- Any request to add a web action is rejected by default.
- “Temporary”, “emergency”, or “just this once” exceptions are invalid.
- Any deviation requires:
  - a doctrine revision,
  - a new version identifier,
  - a formal governance record.

---

## Authorized Execution Channels

All actions MUST be executed exclusively via:
- audited CLI tools,
- Safe multisignature flows,
- Timelock-governed processes,
- Guardian-validated paths.

These channels are intentionally:
- slower,
- auditable,
- deliberate.

---

## Non-Negotiability

This doctrine is **structural**, not optional.

Convenience, speed, pressure, or business urgency
do not constitute valid reasons for exception.

---

## Long-Term Objective

This doctrine ensures:
- institutional resilience,
- operator safety,
- governance legitimacy,
- long-term survivability of the ecosystem.

---

## Final Statement

> **If an action can be done from a browser,  
> it is considered unsafe by design.**

This rule protects the system,
and the humans operating it.
