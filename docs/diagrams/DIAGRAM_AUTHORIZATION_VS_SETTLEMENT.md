# CKF Pay — Authorization vs Settlement Diagram (Aegis++++)

## Core Separation

Authorization and Settlement are **distinct and isolated functions**.

---

## Authorization Layer (CKF Pay)

Performs:
- Intent validation
- Eligibility checks
- Risk controls
- Authorization decisions
- Evidence generation

Produces:
- Approve / Reject decision
- Verifiable proof

Does NOT move funds.

---

## Settlement Layer (External)

Performs:
- Fund transfers
- Clearing
- Settlement finality
- Account debiting / crediting

Operates under:
- Banking or PSP license
- Independent legal responsibility

---

## Flow Representation

Merchant → CKF Pay → Authorization Proof  
Authorization Proof → Settlement Entity → Fund Transfer

No financial flow ever enters CKF Pay.

---

## Institutional Reading

This diagram visually enforces:
**Authorization ≠ Settlement**
