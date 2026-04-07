# SAL Feature Flags (Aegis++++)

SAL_ENABLED=false
SAL_DRIVER_SEPA_ENABLED=false
SAL_DRIVER_PSP_ENABLED=false
SAL_DRIVER_PARTNER_ENABLED=false

---

## Rule

If SAL_ENABLED is false:
- No driver may load
- No settlement code may execute
- Any attempt must fail-closed
