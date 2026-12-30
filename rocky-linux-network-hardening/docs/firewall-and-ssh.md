# Firewall & Service Hardening

## Baseline Findings (Before)
- **Host Firewall:** `firewalld` was disabled/not running.
- **Listening Ports (`sudo ss -tulpn`):**
  - `tcp/22` (`sshd`) — listening on all interfaces (`0.0.0.0:22`, `[::]:22`)
  - `tcp/9090` (`systemd` / Cockpit socket) — listening on all interfaces (`*:9090`)
  - `udp/5353` (`avahi-daemon` / mDNS) — listening on all interfaces
  - `tcp/631` (`cupsd`) & `udp/323` (`chronyd`) — bound to localhost only (`127.0.0.1` / `[::1]`)

## Hardening Actions Taken
1. Enabled and started `firewalld` (`sudo systemctl enable --now firewalld`).
2. Disabled unused network-facing services:
   - `sudo systemctl disable --now cockpit.socket`
   - `sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket`
3. Restricted `public` zone (`ens160`) to SSH only:
   - `sudo firewall-cmd --permanent --remove-service=cockpit`
   - `sudo firewall-cmd --permanent --remove-service=dhcpv6-client`
   - `sudo firewall-cmd --reload`

## Verification (After)
- `sudo firewall-cmd --list-all` confirms `public (default, active)` on `ens160` with only `services: ssh` allowed.
- `sudo ss -tulpn` confirms `9090` (Cockpit) and `5353` (mDNS) are no longer listening.

## SSH Hardening (`/etc/ssh/sshd_config.d/99-hardening.conf`)

- **Before (`sudo sshd -T`):** `permitrootlogin yes`, `maxauthtries 6`, `passwordauthentication no`, `pubkeyauthentication yes`
- **Hardening applied:**
  - `PermitRootLogin no`
  - `PasswordAuthentication no`
  - `KbdInteractiveAuthentication no`
  - `PubkeyAuthentication yes`
  - `MaxAuthTries 3`
  - `X11Forwarding no`
  - `AllowTcpForwarding no`
- **Verification:** `sudo sshd -t` passed with no errors, followed by `sudo systemctl reload sshd`.
