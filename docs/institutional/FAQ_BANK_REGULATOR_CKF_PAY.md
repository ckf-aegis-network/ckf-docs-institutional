# CKF Pay — Bank & Regulator FAQ (Aegis++++)

## Q1. Do you hold customer or merchant funds?
**No.**
CKF Pay never holds, pools, or safeguards funds.
All settlement is executed by external licensed entities.

---

## Q2. Do you execute fiat transfers or SEPA payments?
**No.**
CKF Pay does not initiate or execute bank transfers.
It only issues authorization decisions and evidence.

---

## Q3. Are you a Payment Service Provider (PSP)?
**No.**
CKF Pay does not provide payment services.
It operates as a technical orchestration and verification layer.

---

## Q4. Do you require a payment institution or EMI license?
**No.**
CKF Pay performs no regulated payment activities:
- No fund custody
- No execution
- No account management

---

## Q5. Do you store card numbers, PANs, or sensitive payment data?
**No.**
CKF Pay does not process or store card data,
PANs, CVVs, or equivalent sensitive information.

---

## Q6. Do you perform currency exchange or FX services?
**No.**
Any FX operation is handled externally
by licensed settlement or banking partners.

---

## Q7. Can CKF Pay block or reverse a payment?
CKF Pay can **refuse authorization**.
It cannot reverse or claw back funds,
as it never executes settlement.

---

## Q8. How do you prevent fraud or replay attacks?
Through:
- Persistent anti-replay mechanisms
- Rate-limiting
- Single-use tokens (hash-only)
- Time-bound payment intents

All controls are fail-closed.

---

## Q9. What happens if CKF Pay is unavailable?
No funds are at risk.
Only authorization availability is impacted.
External settlement entities remain unaffected.

---

## Q10. Is personal data (PII) stored?
**No.**
CKF Pay ledgers contain no personal identity data.
All records are technical and cryptographic.

---

## Q11. Can your system be audited?
**Yes.**
CKF Pay produces append-only,
exportable evidence packs suitable for audit.

---

## Q12. Who is legally responsible for settlement?
The external settlement entity
(bank, PSP, or licensed partner) remains fully responsible.

---

## Q13. What is your regulatory classification?
CKF Pay is classified as:
- A technical payment orchestration layer
- A verification and evidence system
- A non-custodial infrastructure component

---

## Q14. Why is this architecture safe long-term?
Because it:
- Eliminates custody risk
- Avoids commingling of funds
- Preserves regulatory clarity
- Scales slower than trust

---

## Final Statement

CKF Pay is intentionally designed
to enable payment innovation
without assuming regulated financial roles.

This separation protects all parties involved.
