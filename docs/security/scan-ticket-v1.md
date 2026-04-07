# Scan Ticket v1 — Pioneer QR Claim (AEGIS+++)

**File path:** `/docs/security/scan-ticket-v1.md`  
**Status:** Draft v1.0 (institutional baseline)  
**Scope:** Pioneer QR landing + claim hardening (anti-bot / anti-replay / fail-closed)

---

## 0. Goal

The **Scan Ticket** pattern ensures that a QR scan **cannot be mass-claimed** via copied URLs, scripts, or replayed requests.

It provides a **short-lived, server-signed ticket** required for any `claim` mutation, with strict **TTL**, **nonce anti-replay**, and **fail-closed verification**.

This is designed to keep UX friction close to zero while breaking bot farms.

---

## 1. Threat Model (what we block)

### 1.1 Attacks
- **Replay**: Reusing a captured ticketSig to claim multiple times.
- **Automation**: Scripted mass-claim from the same or many IPs.
- **QR URL leakage**: QR parameters shared publicly leading to uncontrolled claiming.
- **Token stuffing**: Sending oversized inputs to crash / memory abuse.
- **Proxy confusion**: Incorrect `trust proxy` causing IP-based controls to fail.

### 1.2 Non-goals
- Strong identity KYC.
- Perfect Sybil resistance.
- Token-economics or governance power (Pioneer remains **reputation/access only**).

---

## 2. High-Level Flow

```
User scans QR → opens claim page (GET)
       ↓ (auto)
Client requests ticket (POST /api/pioneer/ticket)
       ↓
Server returns { ticket, ticketSig, exp }
       ↓
Client submits claim with { ticket, ticketSig } (POST /api/pioneer/claim)
       ↓
Server verifies: signature + TTL + nonce-unused (+ optional rate-limit)
       ↓
Claim accepted → return receipt
```

**Mutation gating rule:** No valid ticket → **deny**.

---

## 3. Ticket Format (payload)

### 3.1 Required fields
| Field | Type | Description |
|---|---|---|
| `v` | number | Ticket schema version (start `1`) |
| `scope` | string | Must be `"pioneer_claim"` |
| `code` | string | Campaign / QR code identifier (allowlisted) |
| `ts` | number | Server-issued timestamp (seconds) |
| `exp` | number | Expiration timestamp (seconds) |
| `nonce` | string | Random nonce (min 96 bits recommended) |

### 3.2 Example payload
```json
{
  "v": 1,
  "scope": "pioneer_claim",
  "code": "SEASON1-GAMING-001",
  "ts": 1760000000,
  "exp": 1760000060,
  "nonce": "uE3mA7gk8m2Q5p9Xr1..."
}
```

### 3.3 Canonical encoding
- Encode payload as **compact JSON** then Base64URL.
- Server computes signature over: `ticket` (the Base64URL string), not raw JSON.
- Reject payloads > **512 bytes** (fail-closed) to prevent abuse.

---

## 4. Signature Scheme (server-only)

### 4.1 Preferred (AEGIS+++ baseline): HMAC-SHA256
- Server holds secret: `PIONEER_TICKET_HMAC_KEY`
- Signature: `ticketSig = base64url(HMAC_SHA256(key, ticket))`

**Why HMAC?**
- Fast, no asymmetric key management.
- Ticket is **not** meant to be publicly verifiable—only server must verify.

### 4.2 Optional (future): Ed25519
Only if you need portable receipts that 3rd parties can verify.

---

## 5. API Schema (Ticket / Claim)

> **Namespace**: `/api/pioneer/*`  
> In your server, Pioneer is mounted as `/api/pioneer` and scan router is mounted globally. See `admin-server.js` for current mounts. fileciteturn0file0

### 5.1 POST `/api/pioneer/ticket`
Issue a short-lived ticket for a given QR campaign code.

**Request (JSON)**
```json
{
  "code": "SEASON1-GAMING-001"
}
```

**Response (JSON)**
```json
{
  "ok": true,
  "ticket": "eyJ2IjoxLCJzY29wZSI6InBpb25lZXJfY2xhaW0iLCJjb2RlIjoiU0VBU09OMS1HQU1JTkctMDAxIiwidHMiOjE3NjAwMDAwMDAsImV4cCI6MTc2MDAwMDA2MCwibm9uY2UiOiJ1RTNtQTdnazhtMlE1cDlYcjEuLi4ifQ",
  "ticketSig": "8nQp...Base64Url...",
  "exp": 1760000060
}
```

**Server rules**
- `code` must be:
  - trimmed
  - length ≤ 64
  - match allowlist regex: `^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$`
  - optional allowlist of known campaign codes (recommended)
- TTL is computed server-side (ignore client TTL).

### 5.2 POST `/api/pioneer/claim`
Claim action requiring a valid ticket.

**Request (JSON)**
```json
{
  "ticket": "....base64url...",
  "ticketSig": "....base64url...",
  "claim": {
    "email": "optional@example.com",
    "displayName": "optional"
  }
}
```

**Response (JSON)**
```json
{
  "ok": true,
  "receipt": {
    "receiptId": "scanrcpt_3f2a9c1e...",
    "code": "SEASON1-GAMING-001",
    "issuedAt": "2026-03-05T10:32:11.000Z"
  }
}
```

**Fail responses**
- `400 bad_request` (invalid format / too large / malformed)
- `401 unauthorized` (missing/invalid signature)
- `409 conflict` (nonce replay detected)
- `410 gone` (expired ticket)
- `429 rate_limited`
- `503 claim_temporarily_unavailable` (freeze mode)

---

## 6. TTL Rules (hard requirements)

- **Default TTL**: `60 seconds`
- Allowed range: **30–180 seconds**
- **Clock skew window**: ± `15 seconds` (server compares to `now`)
- Ticket must satisfy:
  - `exp > now - skew`
  - `ts <= now + skew`
  - `exp - ts <= maxTTL` (prevents long-lived tickets)

**Fail-closed:** any violation → deny.

---

## 7. Nonce + Anti-Replay Rules (hard requirements)

### 7.1 Replay definition
A nonce is considered replayed if the same `nonce` appears **twice** in valid claims **within its TTL window**.

### 7.2 Storage requirements
Use a short-term store with TTL:
- Store key: `nonceHash = sha256(nonce)` (never store raw)
- TTL: `(exp - now) + 30s safety margin` (minimum 90s typical)

### 7.3 Accept criteria
On claim:
1) validate ticket + signature + TTL  
2) `nonceHash` **must not exist** in store  
3) write `nonceHash` immediately (atomic if possible)  
4) proceed to finalize claim  

If store fails (write/read error): **fail-closed** to 503.

### 7.4 Store options
- **In-memory Map** (Phase 0 / single-node)
  - with periodic purge
- **Redis** (multi-node / scale)
  - `SET nonceHash 1 NX EX <ttlSeconds>`

---

## 8. Logging Rules (institutional, no PII)

### 8.1 What to log
Log **event + reason** without leaking secrets:
- event: `ticket_issued`, `claim_ok`, `claim_deny`
- reason: `expired`, `bad_sig`, `replay`, `bad_code`, `rate_limited`, `frozen`
- derived fields only:
  - `ipHash = sha256(ip + salt)` (salt server-secret)
  - `uaHash = sha256(user-agent)`
  - `code` (campaign id)
  - `nonceHashPrefix` (first 8 chars) for correlation only

### 8.2 What NOT to log
- No raw `ticket`
- No raw `ticketSig`
- No raw `nonce`
- No email (unless separately approved and stored with compliance basis)

---

## 9. Rate Limiting (recommended)

### 9.1 Endpoint limits (baseline)
- `/api/pioneer/ticket`: 10/min per IP
- `/api/pioneer/claim`: 6/min per IP

If behind Cloudflare, ensure `trust proxy` is only enabled when explicitly configured (you already follow this pattern). fileciteturn0file0

### 9.2 Fail mode
If limiter store fails: return `503 service_unavailable` (fail-closed for mutation).

---

## 10. Freeze Mode (anti-attack switch)

A single env-driven switch to stop claims without code changes:

- `PIONEER_MODE=freeze` → `/api/pioneer/claim` returns:
  - HTTP `503`
  - body: `Claim temporarily unavailable.`

(You already referenced this pattern in your patches and routing decisions.) fileciteturn0file0

---

## 11. Configuration (Environment Variables)

| Variable | Required | Default | Notes |
|---|---:|---:|---|
| `PIONEER_TICKET_HMAC_KEY` | **YES (prod)** | none | 32+ bytes random secret |
| `PIONEER_SCAN_TICKET_TTL_SECONDS` | no | 60 | clamp 30–180 |
| `PIONEER_SCAN_TICKET_SKEW_SECONDS` | no | 15 | clock skew window |
| `PIONEER_MODE` | no | `live` | set to `freeze` to disable claim |
| `PIONEER_TICKET_RATE_MAX_PER_MIN` | no | 10 | per IP |
| `PIONEER_CLAIM_RATE_MAX_PER_MIN` | no | 6 | per IP |

**Key generation (example)**: use a 32–64 byte random key from your OS crypto RNG; never commit it.

---

## 12. Implementation Checklist (Phase 0 → Phase 1)

### 12.1 Phase 0 — Minimal AEGIS+++ (single node)
- [ ] Add `POST /api/pioneer/ticket` route
- [ ] Add `POST /api/pioneer/claim` guard requiring `{ticket, ticketSig}`
- [ ] Implement HMAC signing & verification
- [ ] Implement nonce store (in-memory Map + purge)
- [ ] Enforce strict input bounds (lengths + max JSON size)
- [ ] Add rate limit (in-memory ok for now)
- [ ] Add freeze mode `PIONEER_MODE=freeze`
- [ ] Add safe logs (hashed IP/UA, reasons only)
- [ ] Add unit tests: signature/ttl/replay/oversize

### 12.2 Phase 1 — Scale-ready hardening
- [ ] Replace nonce store with Redis (`SET NX EX`)
- [ ] Replace rate limiter with Redis (or persistent ledger store if you prefer)
- [ ] Add structured audit stream (JSONL append-only) without PII
- [ ] Add “receiptId” derivation (hash-based) for user-visible proofs

---

## 13. Test Matrix (must-pass)

### 13.1 Ticket issuance
- [ ] valid code returns ok + exp
- [ ] invalid code rejects (400)
- [ ] oversize payload rejects (413 or 400)

### 13.2 Claim verification
- [ ] missing ticketSig rejects (401)
- [ ] bad signature rejects (401)
- [ ] expired ticket rejects (410)
- [ ] replayed nonce rejects (409)
- [ ] freeze mode returns 503
- [ ] rate limited returns 429

### 13.3 Logging safety
- [ ] logs never include ticketSig/ticket/nonce
- [ ] logs contain reason + hashed identifiers only

---

## 14. Security Notes (Aegis)

- **Fail-closed** on any validation/store error.
- Keep **ticket TTL short** (60s) to reduce replay window.
- Never accept a client-provided TTL or timestamp.
- Never accept `Authorization` semantics for this flow; keep it isolated.
- Keep public QR landing pages public, but keep mutation endpoints protected by Scan Ticket.

---

## 15. Change Control

Any future changes to ticket schema must:
- bump `v`
- remain backward compatible for at least one release window
- be documented in this file under a new “v2” section

