# CKF Aegis Network — Partners Directory & Institutional Sponsoring (Aegis++++)

This document defines an **Aegis-compliant** way to surface *partners* and *institutional sponsors*.

## Partners Directory ("internal partner pages")

**Goal:** provide a curated list of compatible services without using ad networks.

**Rules (hard):**
- No third-party ad scripts.
- No trackers / pixels.
- No programmatic bidding / CPM networks.
- Only **whitelisted** entries, validated by the Architect.
- The page copy must remain **CKF-owned** (CKF speaks; the partner does not control the wording).

**Display:**
- A short summary of why the service is compatible.
- A link to the partner's HTTPS website.
- Optional badge ("Verified", "Infrastructure", "Audit-ready", etc.).

## Institutional Sponsoring

**Goal:** allow a limited number of entities to financially support CKF Aegis Network, in a sober and institutional way.

**Rules (hard):**
- Sponsoring is **not advertising**.
- Visibility is minimal and factual (name + label + link).
- No tracking, no user profiling.
- No guarantee of performance or endorsement beyond compatibility.

## Payment models (recommended)

1) **Fixed fee (preferred):** monthly / quarterly / yearly support.
2) **Qualified usage fee:** payment per activation/subscription (not per click).
3) **Value-based:** payment in CKF or contribution to ecosystem services.

## Governance & safety

- All changes to partners/sponsors lists are **journaled** (append-only) in REPORT_DIR.
- Expiry dates are supported and should be used for time-bound entries.
- Removal or disablement must be possible at any time.

## Legal / compliance notes

- Partner pages and sponsorship labels must include a short disclosure line like:
  - "Partner listing" for directory items
  - "Institutional sponsor" for sponsors
- Keep billing terms, SLAs and commercial obligations in separate documents.
