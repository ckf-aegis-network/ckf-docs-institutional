# CKF Pay — Auditor FAQ  
## CKF Debit vs Merchant Payment (Aegis++++)

---

## Q1. When is the user’s CKF balance debited?
At authorization time, before any merchant settlement.

---

## Q2. Does a CKF debit mean the merchant is paid?
No.
A CKF debit represents internal authorization finality,
not external payment execution.

---

## Q3. Why is the debit performed before settlement?
To:
- Prevent double spending
- Guarantee authorization finality
- Decouple internal accounting from external settlement

---

## Q4. What happens if settlement fails after the CKF debit?
The CKF debit remains valid.
Settlement resolution is handled commercially
outside CKF Pay.

---

## Q5. Does this imply CKF Pay holds funds temporarily?
No.
CKF Pay never holds fiat or merchant funds.
The CKF debit does not create custody.

---

## Q6. Is this model common in traditional payments?
Yes.
It is conceptually similar to authorization vs capture
in card payment systems.

---

## Q7. Could CKF Pay reverse a CKF debit?
Only under explicitly governed rules
(e.g. compensation policies),
not as part of settlement execution.

---

## Q8. Does this expose users to settlement risk?
No financial custody risk exists.
Commercial resolution mechanisms apply,
as in traditional payment systems.

---

## Q9. Does this require a payment institution license?
No.
CKF Pay does not execute payments,
does not hold funds,
and does not manage customer accounts.

---

## Q10. How is this audited?
Through:
- Append-only ledgers
- Authorization proofs
- Temporal correlation records

---

## Final Statement

CKF debit and merchant payment are
intentionally separated operations.

This separation is a cornerstone
of CKF Pay’s non-custodial architecture.
