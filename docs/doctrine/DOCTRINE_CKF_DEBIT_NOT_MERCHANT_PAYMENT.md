# CKF Aegis Network  
## Doctrine — CKF Debit ≠ Merchant Payment (Aegis++++)

### Status
Foundational / Non-Custodial / Institutional

---

## 1. Core Principle

Within the CKF Aegis Network:

**The debit of CKF tokens is not a merchant payment.**

These two operations serve different purposes
and occur at different layers of the system.

---

## 2. Definition of CKF Debit

A CKF debit is an **internal authorization settlement**.

It represents:
- The user’s commitment to a transaction
- The consumption of CKF value
- A final and irreversible internal accounting action

The CKF debit:
- Occurs at authorization time
- Is atomic and append-only
- Is independent of external fiat settlement

---

## 3. Definition of Merchant Payment

A merchant payment is:
- A fiat or external value transfer
- Executed by a bank, PSP, or licensed entity
- Governed by external financial regulations

Merchant payment:
- Occurs after authorization
- Is executed outside CKF Pay
- Is legally and operationally independent

---

## 4. Temporal Separation

| Step | Operation | Actor |
|----|---------|------|
| Authorization | CKF debit | CKF Pay |
| Settlement | Fiat transfer | External entity |

This separation is intentional
and structurally enforced.

---

## 5. Non-Custodial Guarantee

CKF Pay:
- Never holds user fiat
- Never holds merchant fiat
- Never intermediates funds

The CKF debit does not create custody,
escrow, or payment execution obligations.

---

## 6. Failure Handling

If merchant settlement fails:
- CKF debit remains valid
- Resolution is handled commercially
- No automatic fiat rollback occurs

This mirrors standard authorization/capture models
used in traditional payment systems.

---

## 7. Institutional Interpretation

This doctrine ensures:
- Clear accounting boundaries
- No commingling of funds
- Regulatory clarity
- Auditability without financial exposure

---

## 8. Conclusion

CKF debit represents **authorization finality**,
not merchant settlement.

This distinction is fundamental
to the CKF Pay architecture.
