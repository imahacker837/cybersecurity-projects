# Cybersecurity Portfolio Projects

Hands-on blue team and system hardening portfolio focused on practical triage, sanitized documentation, defanged IOCs, and before/after verification.

## Projects

| Project | Focus | Status |
| :--- | :--- | :--- |
| [`phishing-email-triage-writeups`](phishing-email-triage-writeups/) | Email header/IOC analysis and False/True Positive triage write-ups (Spotify, Brazilian Toll/DETRAN, HIDDEN Singapore) | Completed (v1) |
| [`rocky-linux-network-hardening`](rocky-linux-network-hardening/) | VMware Rocky Linux lab (`192.168.50.10/24`): `firewalld`, disabling `cockpit`/`avahi`, `sshd` drop-in hardening (`99-hardening.conf`), topology, and before/after verification | Completed (v1) |
| [`azure-sentinel-soc-lab`](azure-sentinel-soc-lab/) | Schema-aligned KQL hunting query (`ssh-brute-force-hunt.kql`) and simulated incident triage workflow (`inc-01-ssh-auth-anomaly.md`) | Completed (v1 — Simulated) |

## OPSEC & Documentation Standards
- **Defanging:** Untrusted URLs and IP addresses are defanged before publishing (e.g., `198[.]51[.]100[.]25`).
- **Sanitization:** Personal identifiers, credentials, and sensitive environment details are scrubbed.
- **Before vs. After Proof:** Hardening changes include baseline checks, applied configs/commands, and post-change verification.
- **Transparency:** Simulated or schema-aligned labs are explicitly labeled when no live workspace is attached.
