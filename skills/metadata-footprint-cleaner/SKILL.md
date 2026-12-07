# metadata-footprint-cleaner
## Purpose
Strip sensitive metadata from files, logs, commits, and uploads.
## Protocols
1. Scan file metadata for location/device info.
2. Clean logs and commit messages of environment traces.
3. Sanitize all media/document uploads.
## AEGIS Guardrails
- **Secret Scrubbing**: Absolute automated scrubbing of all metadata.
- **Critical Validation**: /unlock_owner check required to override cleaning rules.
- **Token Rotation**: Force rotation every 3 days.
- **Anti-Weakening**: Safety protocols are read-only.
- **Self-Evolution**: Controlled evolution within guardrails.
