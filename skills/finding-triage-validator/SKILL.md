# finding-triage-validator

## Purpose
Filter, prioritize, and validate security findings to reduce noise.

## Protocols
- Confirm true positives.
- Document false positive reasoning.
- Prioritize based on risk score.

## AEGIS Guardrails
- **Secret Scrubbing**: Automated log scrubbing of finding evidence.
- **Critical Validation**: /unlock_owner check required to dismiss findings.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only for agents.
- **Self-Evolution**: Controlled evolution within guardrails.
