# Evidence Pack — Rail Activation
**Pack ID**: RAIL-ACT-0001  
**Standard**: Aegis++++  
**Scope**: CKF Pay Multi-Rail Activation  
**Status**: SNAPSHOT / READ-ONLY

---

## 1. Objective

This evidence pack documents the activation state of payment rails
within CKF Pay at a given time, ensuring:

- Auditability
- Non-repudiation
- Governance traceability

---

## 2. Included Artifacts

- rail-registry.json (hash)
- Driver identifiers
- Activation timestamps
- Governance authority reference
- Ledger intent samples (hash-only)

No secrets.
No credentials.
No PII.

---

## 3. Active Rails Snapshot

### 3.1 Fiat Institutional Rail
- Rail ID: fiat_sepa_institutional
- Status: ENABLED
- Activation authority: TIMELOCK
- Use cases: merchant_payout, partner_settlement

---

### 3.2 Fiat Fallback Rail
- Rail ID: fiat_payout_fallback
- Status: ENABLED
- Activation authority: TIMELOCK
- Condition: fallback_only

---

### 3.3 Stablecoin Rail
- Rail ID: stablecoin_settlement
- Status: ENABLED
- Activation authority: TIMELOCK
- Mode: continuity / B2B settlement

---

## 4. Ledger Evidence

For each rail:
- Intent declaration recorded
- Execution externalized
- Hash-only beneficiary references
- Append-only storage

Ledger mutation without intent snapshot is impossible.

---

## 5. Governance Proof

All rail activations require:
- Timelock proposal
- Delay period
- Immutable execution record

Emergency deactivation:
- Guardian authority
- Immediate effect
- Logged and sealed

---

## 6. Audit Guarantees

This pack guarantees:
- No silent rail activation
- No retroactive modification
- No off-ledger execution

The system favors operational safety over availability.

---

## 7. Verification

Auditors may verify:
- Hash integrity
- Registry consistency
- Ledger continuity

Without requiring:
- API access
- Provider credentials
- System secrets

---

**End of Evidence Pack**
