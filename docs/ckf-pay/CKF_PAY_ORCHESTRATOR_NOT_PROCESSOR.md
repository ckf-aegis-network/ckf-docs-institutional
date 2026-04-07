# CKF Pay = Orchestrator, Not Processor
**Version**: 1.0.0  
**Standard**: Aegis++++  
**Status**: ACTIVE  
**Audience**: Financial Institutions, Partners, Auditors, Governance

---

## 1. Statement

CKF Pay is an orchestration layer.

CKF Pay is **not**:
- a payment processor,
- an e-money issuer,
- a card scheme,
- a custodian of payment credentials,
- a custodian of client funds.

---

## 2. What CKF Pay Does

CKF Pay performs four functions only:

1) **Policy selection**  
Selects an eligible rail based on governance-approved rules.

2) **Intent declaration**  
Records a payment intent in an append-only ledger (hash-only references).

3) **Evidence production**  
Produces audit artifacts (snapshots, manifests) that can be verified offline.

4) **Execution delegation**  
Delegates execution to an external rail driver, treated as replaceable infrastructure.

---

## 3. What CKF Pay Never Does

CKF Pay never:
- stores PAN/CVV or card credentials,
- embeds provider credentials into public-facing surfaces,
- executes payments without a ledger intent record,
- activates rails silently,
- exposes mutable payment actions via a public web UI.

---

## 4. Governance Controls

Rail activation/deactivation is governed by:
- **Timelock** (standard lifecycle),
- **Guardian kill-switch** (emergency stop),
- immutable snapshot evidence.

Operators and developers cannot bypass governance by configuration edits.
If governance validation fails, the system fails closed.

---

## 5. Fail-Closed Guarantee

If any of the following conditions occurs:
- registry missing/corrupted,
- driver unavailable,
- ledger write fails,
- policy validation fails,
- evidence seal fails,

then:
> **No execution is allowed.**

Availability never overrides consistency.

---

## 6. Compliance Positioning (Neutral by Design)

Because CKF Pay:
- does not hold client funds,
- does not store payment credentials,
- delegates execution to external rails,
- provides verifiable evidence,

it remains a **neutral orchestration and evidence layer**.

This is a deliberate architectural choice to preserve:
- auditability,
- reversibility,
- provider independence,
- long-term institutional trust.

---

## 7. Institutional Outcome

CKF Pay can be presented to institutions as:
- a supervised multi-rail orchestration layer,
- with clear governance boundaries,
- and offline-verifiable evidence.

No rail is mandatory. No provider is permanent. No execution is silent.

---

**End of Doctrine**
