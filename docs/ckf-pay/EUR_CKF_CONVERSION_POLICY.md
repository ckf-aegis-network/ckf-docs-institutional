# B) EUR ↔ CKF Conversion Policy  
**Fixed Rate and Signed Epoch Model**

---

## B1) Aegis++++ Design (Recommended)

This policy defines the controlled mechanisms used to convert EUR-denominated values into CKF units within the CKF Pay settlement layer.

The conversion logic is intentionally simple, auditable, and fail-closed.

---

## Pilot Phase — Fixed Rate

- A single fixed rate: `EUR_TO_CKF_FIXED`
- Stable and predictable
- Easy to explain and validate with partners
- No dynamic adjustment during the pilot phase

This phase prioritizes **operational clarity over optimization**.

---

## Stable Phase — Signed Epoch Rate

- One rate per defined time window (**1 hour or 24 hours**)
- Each rate is published as a **signed rate object**
- All rate objects are archived and verifiable

---

## Fail-Closed Behavior

- If no valid signed rate is available:
  - CKF settlement is **disabled**
  - Automatic fallback to FIAT is allowed only if mode = `AUTO`
  - If mode = `CKF_ONLY`, the transaction is rejected

No implicit rate is ever assumed.

---

## Governance Alignment

- Rate publication is governed
- Rate updates are traceable
- Historical rates are immutable once archived

---

## Closing Statement

Conversion within CKF Pay is treated as a **critical monetary boundary**.

Predictability, verifiability, and restraint  
override flexibility at all times.

---
