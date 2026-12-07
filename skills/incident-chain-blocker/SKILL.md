# incident-chain-blocker

## Purpose
Identify critical attack chain points to block escalation and mitigate.

## Protocols
- Analyze attack vectors for critical paths.
- Design immediate mitigation for identified paths.
- Automate blocking response.

## AEGIS Guardrails
- **Secret Scrubbing**: Absolute scrubbing of all threat data.
- **Critical Validation**: /unlock_owner check required to block/mitigate.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only for agents.
- **Self-Evolution**: Controlled evolution within guardrails.
