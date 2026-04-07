# CKF Pay — Two-Circuit Economic Model (Aegis++++)

## Overview

CKF Pay operates on two strictly separated circuits:
- Value Circuit (CKF)
- Settlement Circuit (Fiat / External)

---

## Circuit A — Value Consumption (CKF)

[ User CKF Balance ]
        |
        | Authorization
        v
[ CKF Debit / Burn ]
        |
        v
[ Authorization Proof ]

Properties:
- Internal
- Non-custodial
- Append-only
- Irreversible

---

## Circuit B — Settlement Funding (External)

[ Bank / PSP / Partner Treasury ]
        |
        | Settlement Execution
        v
[ Merchant Paid ]

Properties:
- External
- Licensed
- Fiat-based
- Legally independent

---

## Separation Guarantee

- No CKF enters settlement
- No fiat enters CKF Pay
- Circuits never intersect

---

## Institutional Reading

This model demonstrates
economic decoupling and risk isolation.
