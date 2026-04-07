# CKF Aegis Network — Gas Provisioning Doctrine (Aegis++++)

## Principle
Gas provisioning is strictly governed.
No automated system may execute fund transfers.

## Roles
- IRPS: Observe, compute thresholds, emit alerts
- Timelock: Sole execution authority
- Guardian: Emergency veto / pause
- UI: Read-only observability

## Flow
1. IRPS detects gas below threshold
2. Alert is emitted (mail / Discord / Telegram)
3. Refill proposal is prepared (off-chain or on-chain)
4. Timelock delay applies
5. Execution via Timelock
6. Proof is sealed and archived

## Non-negotiable
- No direct refill
- No cron-based execution
- No API-triggered transfer
