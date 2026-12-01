# Mundomi public HTTPS probe

Manual, bounded HTTPS acceptance checks for the public diagnostic site.

- GitHub-hosted ubuntu-24.04; four-minute timeout; empty token permissions.
- Manual dispatch only. No secrets, third-party Actions, installs or retries.
- Three invalid-certificate controls, one positive control, five fixed public targets.
- Normal certificate and hostname validation; exact size, SHA-256 and MIME checks.
- Public JSON evidence in job logs, including CA provenance and estimated observer country/ASN/provider.

A green job covers TLS controls and target checks. Review foreign provenance separately. One runner is one observer; this is not uptime or production certification.
