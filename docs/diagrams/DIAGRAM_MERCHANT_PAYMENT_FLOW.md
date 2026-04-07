# CKF Pay — Institutional Payment Flow Diagram

## High-Level Architecture

[ End User ]
     |
     v
[ Merchant / Partner ]
     |
     |  Payment Request
     v
[ CKF Pay — Orchestrator ]
     |
     |  Authorization / Proof
     v
[ External Settlement Entity ]
     |
     v
[ Merchant Account ]

---

## Key Separation Principles

- CKF Pay never holds funds
- Settlement is executed externally
- Authorization and execution are strictly decoupled

---

## Data Flow

User → Merchant:
- Commercial transaction

Merchant → CKF Pay:
- Payment intent request

CKF Pay → Ledger:
- Intent
- Validation events
- Authorization decision

CKF Pay → Settlement Entity:
- Authorization proof

Settlement Entity → Merchant:
- Fiat or external settlement

---

## Audit View

All CKF Pay actions are:
- Logged
- Hash-sealed
- Append-only
- Exportable

---

## Institutional Reading

This diagram demonstrates:
- Non-custodial design
- Absence of balance holding
- Clear regulatory boundaries
- Evidence-first architecture
