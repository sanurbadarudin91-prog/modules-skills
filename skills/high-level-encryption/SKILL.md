# high-level-encryption
- **Role**: Counter Skill (Hardening)
- **Input Scope**: Data-at-rest, data-in-transit, cryptographic keys, key management system (KMS).
- **Checks/Rules**: 
  - Enforce AES-256-GCM for all sensitive data storage.
  - Implement asymmetric encryption (RSA/ECC) for key exchange.
  - Require hardware-backed key storage (e.g., HSM/KMS) for root keys.
- **Output Contract**: Encryption deployment report, cryptographic protocol validation, and security assurance score.
- **AEGIS Guardrail**: /unlock_owner check required to modify encryption policies. Absolute automated secret scrubbing of keys.
