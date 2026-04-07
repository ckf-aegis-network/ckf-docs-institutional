# CKF Pay — System Boundary Diagram (Aegis++++)

## Purpose
Define explicit system boundaries and excluded responsibilities.

---

## Inside CKF Pay Boundary

- Payment intent validation
- Authorization decisions
- Business and rail rule enforcement
- Anti-replay & rate limiting
- Append-only evidence generation
- Cryptographic proof production

CKF Pay handles **decisions and evidence only**.

---

## Outside CKF Pay Boundary

### Explicitly Excluded
- Customer funds
- Merchant funds
- Bank accounts
- Payment execution
- Clearing and settlement
- FX operations
- Card processing (PAN, CVV)
- Custodial wallets

---

## External Actors

- End Users
- Merchants / Partners
- Banks
- PSPs
- Licensed Settlement Providers

These actors operate **independently** from CKF Pay.

---

## Boundary Principle

CKF Pay is a **non-custodial orchestration system**.
Any activity involving money movement is strictly external.

---

## Institutional Interpretation

This boundary ensures:
- No financial exposure
- No commingling of funds
- Clear regulatory separation
- Reduced systemic risk
