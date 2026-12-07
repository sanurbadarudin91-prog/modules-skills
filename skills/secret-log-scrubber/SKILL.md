# secret-log-scrubber
## Purpose
Enforce secure storage, credential rotation, and PII log scrubbing.
## Protocols
1. Automate PII/Secret detection in log streams.
2. Rotate all credentials/tokens every 3 days.
3. Mask sensitive log output.
## AEGIS Guardrails
- **Secret Scrubbing**: Absolute automated scrubbing.
- **Critical Validation**: /unlock_owner check for rule changes.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only.
- **Self-Evolution**: Controlled evolution within guardrails.
