# Settlement Driver Interface (Aegis++++)

## Purpose

Define a standard interface for settlement drivers
without providing any implementation.

---

## Interface Responsibilities

A settlement driver MUST:
- Receive an authorization proof
- Validate external execution eligibility
- Execute settlement under its own responsibility
- Return an execution reference

---

## Forbidden Capabilities

A settlement driver MUST NOT:
- Access CKF user balances
- Access CKF internal ledgers
- Hold CKF-managed funds
- Expose execution credentials to CKF Pay

---

## Interface Methods (Conceptual)

- validateAuthorization(proof)
- executeSettlement(proof, externalInstruction)
- returnExecutionReference()

---

## Status

Interface only.
No driver implementation is provided in V2 Dormant.
