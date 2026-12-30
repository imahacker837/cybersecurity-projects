# INC-01: Repeated SSH Authentication Failures (Simulated Triage)

- **Status:** Simulated / Template (No Live Workspace)
- **Severity:** Medium
- **MITRE ATT&CK:** T1110 (Brute Force)

## 1. Summary
Draft triage record modeling an alert triggered by `queries/ssh-brute-force-hunt.kql` against a Linux host (`ens160` / SSH).

## 2. Investigation Checklist
- [ ] Confirm whether the source IP is internal/NAT, VPN, or external (`198[.]51[.]100[.]25` example).
- [ ] Check if any subsequent `Accepted publickey` or session events occurred for the same user/host.
- [ ] Verify SSH hardening posture (`PermitRootLogin no`, `PasswordAuthentication no`, key-only auth).

## 3. Containment & Response
- Block abusive external source IPs at the perimeter/NSG if confirmed malicious.
- Enforce firewall allowlists/rich rules where feasible and review `auth`/`secure` logs.
