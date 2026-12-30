# Rocky Linux Network Hardening Lab

VMware lab documenting basic network segmentation, firewall rules, and service hardening on Rocky Linux, with sanitized notes and before/after verification.

## Lab Scope

- **OS:** Rocky Linux (VMware virtual machine)
- **Focus:** Firewall zones/services, unused service removal, and listening-port verification
- **OPSEC:** Internal IPs (`192.168.50.10/24` lab subnet), hostnames, and usernames are sanitized before publishing

## Topology

- Interface `ens160` (`UP`) on `192.168.50.10/24` in the `public` firewall zone.
- See [`docs/topology.md`](docs/topology.md) for the network layout and flow diagram.

## Hardening Checklist

- [x] Verify active firewall backend (`firewalld`) and default zone (`public` on `ens160`)
- [x] Restrict allowed services/ports to only what is needed (`ssh` only; removed `cockpit` and `dhcpv6-client`)
- [x] Disable unused network-facing services (`cockpit.socket`, `avahi-daemon.service`, `avahi-daemon.socket`)
- [x] Harden SSH (`99-hardening.conf`: `PermitRootLogin no`, `PasswordAuthentication no`, `MaxAuthTries 3`, `X11Forwarding no`, `AllowTcpForwarding no`; validated with `sshd -t` and reloaded)
- [x] Confirm listening sockets after changes (`sudo ss -tulpn` — only `sshd` external; `chronyd` & `cupsd` localhost-only)

## Documentation & Verification

- **Hardening walkthrough:** [`docs/firewall-and-ssh.md`](docs/firewall-and-ssh.md)
- **Sanitized command notes:** [`configs/sanitized-notes.md`](configs/sanitized-notes.md)
- **Firewall state:** `sudo firewall-cmd --get-active-zones` and `sudo firewall-cmd --list-all`
- **Listening ports:** `sudo ss -tulpn`
- **SSH config check:** `sudo sshd -T`
