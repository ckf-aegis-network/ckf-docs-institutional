# CKF Pay & CKF E-Card — EU Regulatory & Compliance FAQ

This document provides a clear, factual overview of the regulatory positioning
of CKF Pay and the CKF E-Card within the European Union context.

It is intended for regulators, auditors, partners, and institutional reviewers.

---

## What is CKF Pay?

CKF Pay is a **payment orchestration layer** designed to coordinate, structure,
and prove monetary events through append-only ledgers.

It does not operate as:
- a bank
- a payment service provider (PSP)
- an electronic money institution (EMI)
- a card issuer

CKF Pay does not process or access banking rails or card networks.

---

## Is CKF Pay a payment service under PSD2 / PSD3?

No.

CKF Pay does not:
- initiate bank transfers
- manage payment accounts
- execute payment transactions between external parties

It records and coordinates value movements within controlled and predefined contexts.

---

## Is the CKF E-Card electronic money?

No.

The CKF E-Card:
- is not redeemable in fiat currency
- is not accepted by the general public
- is not cash-equivalent
- does not operate on card networks
- does not grant universal purchasing power

It is a **controlled digital value instrument**, comparable to vouchers,
service credits, or internal allocation mechanisms.

---

## Why does the CKF E-Card not require KYC?

Under EU frameworks, KYC obligations apply when instruments are:
- cash-like
- broadly transferable
- convertible to fiat or liquid crypto-assets
- usable at scale or high value thresholds

The CKF E-Card is:
- scope-limited
- revocable
- expirable
- non-convertible
- traceable via append-only ledgers
- disabled by default until explicit activation

As such, it does not trigger mandatory KYC requirements in its current configuration,
provided that usage thresholds and constraints are respected.

---

## Does CKF Pay bypass AML obligations?

No.

CKF Pay includes:
- traceable event ledgers
- deterministic reconstruction of balances
- explicit activation and escalation gates

It does not claim AML exemption.
It operates below regulatory thresholds while maintaining full auditability.

---

## Can KYC be added if required?

Yes. By design.

CKF Pay includes **dormant escalation mechanisms** for:
- identity verification
- compliance enforcement
- licensing integration

These mechanisms are intentionally inactive until regulatory thresholds are reached.

Capability exists without forced activation.

---

## What happens if regulatory thresholds are reached?

If thresholds related to:
- value
- frequency
- openness
- convertibility
- jurisdiction

are reached, CKF Pay can:
- restrict or suspend functionality
- require identity verification
- enforce compliance workflows
- transition to a licensed operational model

The system defaults to **fail-closed** behavior.

---

## Is CKF Pay legally deployable in the EU today?

Yes, in its current configuration.

Deployment is limited to:
- controlled environments
- non-cash-equivalent use cases
- explicit governance oversight

Operational monetization remains disabled until legal and compliance readiness
is formally validated.

---

## Who controls activation decisions?

Activation of CKF Pay or CKF E-Card features is subject to:
- operator governance
- jurisdictional validation
- compliance confirmation

Technical readiness does not imply operational authorization.

---

## Summary for Regulators and Partners

- CKF Pay is an orchestration layer, not a payment institution
- CKF E-Card is a controlled value instrument, not electronic money
- No sensitive personal or banking data is stored
- KYC and licensing are anticipated, not bypassed
- Activation is gated, reversible, and auditable

---

> CKF Pay does not avoid regulation.  
> It is designed to meet regulation when required.
