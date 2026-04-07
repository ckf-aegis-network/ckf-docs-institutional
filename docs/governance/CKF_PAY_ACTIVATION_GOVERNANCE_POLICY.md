# CKF Pay & CKF E-Card — Activation Governance Policy

## Purpose

This document defines the governance framework governing the activation
and deactivation of CKF Pay and the CKF E-Card.

Activation is treated as a **governance decision**, not a technical operation.

---

## Core Principle

> Capability does not imply activation.

CKF Pay and the CKF E-Card may be technically operational while remaining
intentionally inactive.

---

## Activation Conditions

Activation requires **all** of the following conditions to be met:

1. **Technical Readiness**
   - System deployed and verified
   - Append-only ledgers operational
   - Security controls active

2. **Timelock Governance**
   - Activation request submitted
   - Mandatory delay enforced
   - No guardian veto during delay

3. **External Validation**
   - Legal opinion, license, or formal partner validation
   - Validation evidence recorded and auditable

4. **Kill Switch Availability**
   - Immediate deactivation mechanism operational
   - No dependency on external approval

---

## Deactivation Rule

Deactivation may occur **immediately**, without timelock,
in the event of:

- regulatory uncertainty
- legal instruction
- security incident
- governance decision
- risk signal

Fail-closed behavior applies.

---

## Authority & Responsibility

No single individual may activate CKF Pay or the CKF E-Card unilaterally.

Activation authority is distributed across:
- governance mechanisms
- external validation
- time-delayed execution

---

## Auditability

All activation and deactivation events:
- are recorded
- are timestamped
- are immutable
- are exportable

---

## Final Statement

CKF Pay and the CKF E-Card are designed to be activated **only when justified**,
and deactivated **without delay when necessary**.

This policy prioritizes:
- legal clarity
- institutional trust
- long-term resilience
