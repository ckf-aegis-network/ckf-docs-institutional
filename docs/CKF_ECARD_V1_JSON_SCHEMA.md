# CKF E-CARD V1 — JSON SCHEMA (AEGIS++++)

## Scope
- Internal CKF ecosystem only (V1).
- Not a payment card. No funds custody. No external settlement.
- Server-side enforcement. UI is read-only.

---

## 1) Object: ECardV1 (canonical)

```json
{
  "schema": "ckf.ecard.v1",
  "id": "ec_01HX...ULID",
  "version": 1,
  "status": "ACTIVE",
  "issuedAt": "2026-01-30T13:45:00.000Z",
  "expiresAt": "2026-02-29T23:59:59.000Z",

  "holder": {
    "subjectType": "CKF_ACCOUNT",
    "subjectId": "acc_01HV...ULID"
  },

  "rights": [
    { "type": "ACCESS_SERVICE", "serviceId": "CKF_VPN" },
    { "type": "FEATURE", "feature": "EXPORT_EVIDENCE" },
    { "type": "USAGE_LIMIT", "serviceId": "CKF_AUDIT", "unit": "COUNT", "limit": 1, "window": "MONTH" }
  ],

  "constraints": {
    "region": "GLOBAL",
    "audience": "INTERNAL_ONLY",
    "transferable": false,
    "shareable": true,
    "sharePolicy": {
      "mode": "LINK_TOKEN",
      "tokenHash": "sha256:BASE64...",
      "rotatable": true
    }
  },

  "security": {
    "revocable": true,
    "rotatable": true,
    "antiReplay": { "required": true },
    "proof": {
      "manifestHash": "sha256:BASE64...",
      "ledgerRef": "ledger/ecards/2026-01-30.jsonl#12345"
    }
  },

  "meta": {
    "label": "CKF E-Card V1 — Premium Access",
    "notes": "Internal usage only.",
    "tags": ["V1", "INTERNAL", "PREMIUM"]
  }
}
