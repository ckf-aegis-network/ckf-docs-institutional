# CKF Aegis Network
## Anchoring Runbook v1.0

Operational checklist for monthly audit anchoring.

---

# 1. Pre-Anchoring Checklist

Before anchoring:

- [ ] Audit log verified complete
- [ ] No pending entries
- [ ] JSON format validated
- [ ] Backup created
- [ ] File locked (append-only state confirmed)

---

# 2. Hash Generation

Step 1:
Export monthly log file

audit_log_YYYY_MM.json

Step 2:
Generate SHA256 hash

Example command:
sha256sum audit_log_YYYY_MM.json

Step 3:
Record resulting hash securely

---

# 3. Internal Recording

- Store hash in secure internal registry
- Commit hash to signed Git repository
- Encrypt and archive backup

---

# 4. L2 Anchoring Procedure (Arbitrum)

Step 1:
Prepare transaction payload containing:

{
  "ckf_audit_hash": "HASH_VALUE",
  "period": "YYYY-MM"
}

Step 2:
Submit transaction via Safe multisig wallet

Requirements:
- Minimum required signatures
- Gas confirmation
- Block confirmation verified

Step 3:
Record:

- Transaction hash
- Block number
- Timestamp

Add this reference to next audit entry.

---

# 5. Post-Anchoring Validation

- [ ] Transaction confirmed
- [ ] Hash matches recorded value
- [ ] Anchor reference stored
- [ ] Entry appended to audit log

---

# 6. Security Rules

- Never use personal wallet
- Never anchor from hot wallet
- Safe must be controlled by:
  - Timelock or SCU governance layer
- Private keys stored securely

---

# 7. Failure Handling

If anchoring fails:

- Do not modify original log
- Document failure
- Retry within 48 hours
- Append explanatory entry

---

# 8. Frequency

Default: Monthly

Optional advanced:
- Quarterly Mainnet checkpoint

---

End of Runbook
