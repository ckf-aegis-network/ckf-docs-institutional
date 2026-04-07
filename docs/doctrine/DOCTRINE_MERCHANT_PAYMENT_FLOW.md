# CKF Aegis Network  
## Doctrine — Merchant → Payment Flow (Aegis++++)

### Status
Institutional / Audit-Ready / Non-Custodial

---

## 1. Purpose

This doctrine defines the official payment flow between a merchant or partner
and the CKF Aegis Network, from commercial integration to effective settlement.

CKF Pay acts strictly as a **payment orchestration and authorization layer**.
It does **not** hold customer funds, does **not** execute fiat transfers directly,
and does **not** operate as a payment institution.

---

## 2. Roles & Responsibilities

### Merchant / Partner
- Provides goods or services to the end user
- Supplies settlement coordinates (IBAN / PSP account / external rail)
- Never holds CKF, cryptographic secrets, or system keys

### CKF Pay (Orchestrator)
- Validates payment intents
- Enforces business, security, and rail rules
- Produces append-only, verifiable payment evidence
- Issues authorization decisions (approve / reject)

### External Settlement Entity
- Bank, PSP, licensed payment provider, or partner entity
- Executes the actual fiat or external settlement
- Operates independently from CKF Pay

---

## 3. Integration Phase (Merchant Onboarding)

Merchant integration is declarative and non-custodial.

CKF Pay records:
- Merchant identifier
- Authorized rails (SEPA, partner rail, etc.)
- Allowed currencies and regions
- Commercial references

No banking account is opened by CKF.
No customer funds are ever entrusted to CKF.

---

## 4. Payment Flow

### Step 1 — Intent Creation
A payment intent is created with:
- Amount
- Currency
- Merchant reference
- Authorized rail
- Expiration (TTL)

The intent is written to an append-only ledger (`intents.jsonl`).

---

### Step 2 — Validation & Authorization
CKF Pay performs:
- Structural validation
- Anti-replay checks
- Rate-limit enforcement
- Rail eligibility verification

All decisions are journaled in an immutable event ledger.

---

### Step 3 — Optional E-Card Path
When an e-card is used:
- A single-use share token is minted
- Only a cryptographic hash is persisted
- The token is non-replayable and time-bound

---

### Step 4 — Settlement Execution
Upon authorization:
- CKF Pay emits an authorization proof
- An external entity executes the actual settlement
- CKF Pay never touches fiat or customer funds

---

## 5. Evidence & Auditability

All steps produce:
- Append-only ledgers
- Hash-based proofs
- Replay-safe authorization records

These records can be exported as Evidence Packs
for banks, auditors, or regulators.

---

## 6. Regulatory Positioning

CKF Pay:
- Is not a custodian
- Is not a payment institution
- Does not store or transfer fiat
- Does not process card PAN data

CKF Pay qualifies as a **payment orchestration and verification system**.

---

## 7. Security Principles (Aegis++++)

- Fail-closed by default
- No secrets persisted in clear
- No PII stored
- Non-custodial design
- Immutable evidence

---

## 8. Conclusion

This architecture enables scalable merchant payments
while maintaining strong legal, technical, and operational separation
between authorization and settlement.

CKF Pay is designed to scale **slower than trust**.
