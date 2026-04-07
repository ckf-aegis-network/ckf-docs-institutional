
### Content (ENGLISH, Aegis++++)
```md
# CONTROL ROOM — E-CARD V1 READ-ONLY ENDPOINTS (AEGIS++++)

## Principles
- GET-only
- Cache-Control: no-store
- No PII
- No raw tokens
- Fail-closed: if data missing → ok:false with sealed/error code
- Responses include proof pointers when available

Base mount (recommended):
- `/api/debug` for Control Room read-only endpoints

---

## 1) List latest E-Cards (summary)
GET `/api/debug/ckf-pay/ecards/latest?limit=25&status=ACTIVE`

Response (200):
```json
{
  "ok": true,
  "ts": "2026-01-30T14:10:00.000Z",
  "limit": 25,
  "items": [
    {
      "id": "ec_01HX...ULID",
      "status": "ACTIVE",
      "holderRef": "acc_01HV...ULID",
      "issuedAt": "2026-01-30T13:45:00.000Z",
      "expiresAt": "2026-02-29T23:59:59.000Z",
      "rightsCount": 3,
      "shareable": true,
      "rotatable": true,
      "proof": { "manifestHash": "sha256:BASE64..." }
    }
  ]
}
