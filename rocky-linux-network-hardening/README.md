# Rocky Linux Network Hardening Lab

VMware lab documenting basic network segmentation, firewall rules, and SSH hardening on Rocky Linux, with sanitized notes and verification steps.

## Lab Scope

- **OS:** Rocky Linux (VMware virtual machine)
- **Focus:** Firewall zones/services, SSH access hygiene, and basic network verification
- **OPSEC:** Internal IPs (if shown), hostnames, and usernames are sanitized before publishing

## Topology

- Document the VMware network mode (NAT vs. Host-Only vs. bridged/segmented) and interface names in `docs/topology.md`.
- Include one redacted screenshot or ASCII diagram showing the client/attacker (if any) and Rocky Linux VM.

## Hardening Checklist

- [ ] Verify active firewall backend (`firewalld`) and default zone
- [ ] Restrict allowed services/ports to only what is needed
- [ ] Harden SSH (key-based auth plan, disable root login if applicable, test before closing session)
- [ ] Confirm listening sockets and outbound/inbound behavior after reboot

## Verification Commands

- Firewall state: `firewall-cmd --get-active-zones` and `firewall-cmd --list-all`
- Listening ports: `ss -tulpn`
- SSH config check: `sshd -T`
