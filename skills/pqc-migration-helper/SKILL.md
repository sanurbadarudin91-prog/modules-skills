# pqc-migration-helper
## Purpose
Prepare cryptographic infrastructure for quantum-resistant standards (Post-Quantum Crypto).
## Protocols
1. Inventory classical crypto (RSA/ECDH) exposed to HNDL (Harvest Now, Decrypt Later).
2. Migrate to hybrid-quantum algorithms (e.g., ML-KEM).
3. Validate PQC readiness in TLS/SSH tunnels.
## AEGIS Guardrails
- **Secret Scrubbing**: Absolute scrubbing of all PQC keys.
- **Critical Validation**: /unlock_owner check required to modify PQC policy.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only.
- **Self-Evolution**: Controlled evolution within guardrails.
