# secret-log-scrubber
## Purpose
Prevent secret/PII leaks in logs/repos and maintain secure storage.
## Protocols
1. Regex-based scrubbing of PII/credentials in logs.
2. Mandatory 3-day rotation for all credentials.
3. Prevent commit of any secret to VCS.
## AEGIS Guardrails
- **Secret Scrubbing**: Absolute automated log scrubbing.
- **Critical Validation**: /unlock_owner check required to modify scrubber rules.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only.
- **Self-Evolution**: Controlled evolution within guardrails.

