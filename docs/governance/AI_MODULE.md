# CKF Aegis — AI Wallet Risk Scan
Module Documentation (Aegis Parano)

## 1. Overview

The AI Wallet Risk Scan module provides an **indicative risk signal** associated with blockchain wallet addresses.

It combines:
- Local heuristics
- Optional on-chain signals
- Optional external AI enrichment

The module is designed with **strict security, privacy, and scope boundaries**.

---

## 2. Purpose & Scope

### 2.1 Intended Purpose
- Provide contextual risk indicators
- Assist internal decision-making
- Support monitoring and analytics

### 2.2 Explicit Non-Purpose
This module is **NOT** intended to:
- Provide financial advice
- Provide legal or compliance determinations
- Classify wallets as illicit or lawful
- Replace due diligence or human judgment

---

## 3. Nature of AI Output

All outputs from this module are:

- **Indicative**
- **Probabilistic**
- **Non-deterministic**

Risk scores and labels represent **signals**, not facts.

> AI-based risk analysis is provided for informational purposes only and must not be interpreted as financial, legal, or compliance advice.

---

## 4. Data Handling & Privacy

- No private keys are ever processed
- No wallet ownership inference is performed
- IP addresses are hashed or discarded
- No sensitive payloads are logged

The module is designed to minimize data exposure by default.

---

## 5. Security Controls

The AI module is protected by:
- HMAC-signed requests
- Nonce-based anti-replay protection
- Strict payload size limits
- Rate limits (compute profile)
- Circuit breakers
- Egress firewall restrictions

External AI calls, when enabled:
- Are allowlisted
- Are time-bound
- Are size-restricted
- Fail safely when unavailable

---

## 6. Failure Behavior

If any dependency fails:
- The module degrades gracefully
- No unsafe fallback is used
- The system remains operational

AI enrichment is **best-effort**, never mandatory.

---

## 7. Risk Classification Disclaimer

Risk levels and scores:
- Are relative, not absolute
- May change over time
- Depend on available signals at scan time

They should **not** be used as the sole basis for enforcement, denial of service, or legal conclusions.

---

## 8. Audit & Accountability

- AI calls and results are traceable
- No raw sensitive data is retained
- The module is auditable and disableable

---

## 9. Regulatory Positioning

This module does not:
- Perform KYC
- Perform AML determinations
- Make sanctions decisions

It is a **technical risk signal component**, not a regulatory authority.

---

## 10. Disclaimer

This module is provided “as is”, without warranties of accuracy or completeness.

Use of this module implies acceptance of its limitations.

---

End of document.
