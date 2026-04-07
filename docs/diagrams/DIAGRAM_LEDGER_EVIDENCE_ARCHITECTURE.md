# CKF Pay — Ledger & Evidence Architecture (Aegis++++)

## Purpose
Describe how payment evidence is generated and preserved.

---

## Core Ledgers (Append-Only)

- intents.jsonl  
  Records payment intents and parameters

- events.jsonl  
  Records validation, authorization, and rejection events

- ecard_tokens.jsonl  
  Records hash-only lifecycle of e-card tokens

---

## Properties

- Append-only
- Time-ordered
- Hash-verifiable
- No mutation
- No deletion

---

## Evidence Pack Generation

Ledgers → Snapshot → Evidence Pack Export

Evidence Packs contain:
- Intent snapshots
- Authorization timelines
- Hash integrity metadata

---

## Security Guarantees

- No clear-text secrets
- No PII
- No PAN / IBAN stored
- Tamper detection via hashes

---

## Institutional Interpretation

This architecture provides:
- Full auditability
- Non-repudiation
- Legal-grade traceability
