---

# B) 🧠 Politique de conversion €↔CKF (Fixe puis Epoch signé)

## B1) Design Aegis++++ (ce que je recommande)

### Phase pilote (FIXE)
- Un taux fixe `EUR_TO_CKF_FIXED`
- Stable et simple à expliquer aux partenaires

### Phase stable (EPOCH signé)
- Un taux par fenêtre **1h ou 24h**
- Chaque taux = un **objet signé** + archivé
- Fail-closed : si pas de taux valide → settlement CKF indisponible (fallback FIAT si `AUTO`, sinon refus si `CKF_ONLY`)

---
