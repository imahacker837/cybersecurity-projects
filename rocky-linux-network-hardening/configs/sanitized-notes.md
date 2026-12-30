# Sanitized Hardening Notes

## Baseline (Before)
- `firewall-cmd --list-all`: `FirewallD is not running`
- Listening sockets (`ss -tulpn`, unprivileged): `udp/5353`, `udp/323` (loopback), `tcp/631` (loopback), `tcp/22`, `tcp/9090`

## Changes Applied
```bash
sudo systemctl enable --now firewalld
sudo systemctl disable --now cockpit.socket
sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket
sudo firewall-cmd --permanent --remove-service=cockpit
sudo firewall-cmd --permanent --remove-service=dhcpv6-client
sudo firewall-cmd --reload
