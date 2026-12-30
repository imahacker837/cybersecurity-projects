# Lab Topology

- **Hypervisor:** VMware (local VM)
- **Guest OS:** Rocky Linux
- **Primary Interface:** `ens160` (`UP`)
- **IPv4 Address:** `192.168.50.10/24` (private lab subnet; IPv6 link-local `fe80::20c:29ff:fede:757f/64`)
- **Firewall Zone:** `public` (default, active on `ens160` after enabling `firewalld`)

## Flow (Text Diagram)

```text
[Management / Lab Client]
          |
     (SSH / tcp:22)
          v
[Rocky Linux VM - ens160]
  - firewalld: public (ssh only)
  - localhost-only: chronyd (udp/323), cupsd (tcp/631)
