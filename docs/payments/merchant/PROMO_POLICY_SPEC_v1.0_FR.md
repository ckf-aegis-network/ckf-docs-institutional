# File: /docs/payments/merchant/PROMO_POLICY_SPEC_v1.0_FR.md

# CKF Aegis Network — PromoPolicy Spec v1.0 (AEGIS++++)

## 1) Objectif
Permettre aux marchands de créer des promotions **simples, massifiables, et sûres** (effet waouu), sans ouvrir de surface d’attaque :
- **Promo = règle serveur** (jamais “au feeling” du front)
- **Read-only côté client** (le client ne décide rien)
- **Fail-closed** : si un élément est invalide → promo non appliquée

## 2) Principes AEGIS++++ (non négociables)
1. **Scope strict** : un token Marchand ne peut lire/écrire que sur **son `merchantId`**.
2. **Caps obligatoires** : plafonds en % et en montant remisé (par période).
3. **TTL obligatoire** : une promo ne peut pas être “infinie” par défaut.
4. **Audit immuable** : chaque action (create/activate/pause/stop) génère un événement d’audit.
5. **No-PII** : aucune donnée client (email/tel/nom) dans les événements.
6. **Anti-replay** : actions sensibles protégées par nonce / idempotency key (selon ton standard Aegis).
7. **Fail-closed** : si la promo ne passe pas la validation → `eligible=false`, `discount=0`.

## 3) Modèle de données — PromoPolicy
### 3.1. Schéma (JSON)
```json
{
  "promoId": "promo_7H2K9",
  "merchantId": "m_12345",
  "status": "DRAFT",
  "title": "Happy Hour CKF",
  "type": "PERCENT_OFF",
  "percentOff": 10,
  "currency": "CKF",
  "validFrom": "2026-02-25T08:00:00.000Z",
  "validTo": "2026-02-25T18:30:00.000Z",

  "constraints": {
    "minGrossAmount": 0,
    "maxDiscountPerTx": 50,
    "maxDiscountTotal": 500,
    "maxRedemptions": 100
  },

  "eligibility": {
    "railAllowlist": ["QR", "LINK"],
    "ckfOnly": true
  },

  "accounting": {
    "discountFunding": "MERCHANT_MARGIN",
    "feeTreatment": "FEES_ON_NET"
  },

  "safety": {
    "createdBy": "merchant_user_1",
    "createdAt": "2026-02-25T07:10:00.000Z",
    "updatedAt": "2026-02-25T07:20:00.000Z",
    "version": 1
  }
}