# CKF Pay — E-Card Lifecycle Diagram (Aegis++++)

## Overview
The CKF E-Card is **not a card**.
It is a controlled authorization mechanism.

---

## Lifecycle Stages

1. Mint
   - Single-use token generated
   - Token delivered to user
   - Only token hash persisted

2. Storage
   - Hash-only record
   - Append-only ledger
   - No secret stored

3. Use (Redeem)
   - Token validated
   - Anti-replay enforced
   - Authorization decision emitted

4. Termination
   - Token marked as redeemed or expired
   - Cannot be reused

5. Rotation (Optional)
   - Old token revoked
   - New token minted

---

## Security Properties

- No PAN
- No balance
- No custody
- Non-replayable
- Time-bound

---

## Institutional Interpretation

The E-Card is an **authorization primitive**, not a payment instrument.
