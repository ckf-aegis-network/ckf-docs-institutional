# CKF Pay — Authorization Debit vs Settlement Execution (Aegis++++)

## High-Level Flow

[ User ]
   |
   | Purchase request (CKF E-Card)
   v
[ CKF Pay ]
   |
   | Authorization
   | + CKF Debit (internal)
   v
[ Authorization Proof ]
   |
   | Settlement instruction
   v
[ External Bank / PSP ]
   |
   | Fiat transfer
   v
[ Merchant ]

---

## Key Distinctions

### CKF Debit
- Occurs at authorization
- Internal to CKF ecosystem
- Represents value consumption
- Append-only and irreversible

### Merchant Payment
- Occurs after authorization
- Executed externally
- Involves fiat or external rails
- Regulated financial activity

---

## Separation Guarantee

- No fiat flows into CKF Pay
- No CKF flows to the merchant
- Authorization and settlement are decoupled

---

## Institutional Reading

This diagram demonstrates:
- Temporal separation
- Legal separation
- Risk containment
