# SecureEdgeRouter

Enterprise-grade, single-file Linux edge router with Zero-Trust enforcement, VPN-only routing, optional Tor chaining, stateful firewalling, and kernel hardening.

SecureEdgeRouter transforms a Linux host into a hardened policy-enforced gateway suitable for lab environments, research deployments, and advanced network engineering experimentation.

No daemon.
No GUI.
No framework.
One file. Deterministic behavior.

---

## Executive Overview

SecureEdgeRouter enforces:

- Default-deny firewall (INPUT, OUTPUT, FORWARD)
- WireGuard-only outbound routing (kill-switch enforced)
- Optional VPN → Tor transparent routing
- Explicit service exposure (80/443 supported)
- Stateful packet inspection
- NAT + controlled port forwarding
- DNS leak prevention
- SYN flood mitigation
- Kernel-level hardening
- Post-deployment health validation

The system prioritizes deterministic routing and minimal attack surface.

---

## Core Architecture

LAN Clients
    ↓
Stateful Firewall (Default DROP)
    ↓
Policy Enforcement Engine
    ↓
WireGuard Interface (wg0)
    ↓
[ Optional Tor Transparent Proxy ]
    ↓
Internet

Security Model:

- Fail-closed behavior
- No implicit routing
- Explicit exposure only
- No WAN fallback if VPN drops
- Upstream policy respected

---

## Feature Set

### Network Interface Management
- LAN/WAN bring-up
- Static or DHCP assignment
- WAN MAC randomization
- Reverse path filtering
- Redirect suppression
- Martian packet logging

### Firewall
- Default DROP policies
- Conntrack stateful inspection
- Explicit admin port allowlist
- Explicit service ports (80/443)
- SYN rate limiting on exposed ports
- LAN isolation (no lateral movement)

### NAT & Port Control
- WAN MASQUERADE
- Deterministic DNAT
- Explicit FORWARD chain rules
- No implicit exposure

### VPN Enforcement
- WireGuard interface validation
- All outbound traffic restricted to VPN interface
- Kill-switch blocks non-VPN traffic
- No silent WAN fallback

### Tor Integration (Optional)
- Transparent TCP redirection
- DNS redirection
- Owner-based exclusion
- VPN → Tor chained routing

Note: Tor does not support unsolicited inbound connectivity.

### DNS Protection
- Controlled /etc/resolv.conf
- Immutable DNS configuration
- Leak prevention enforcement

### Kernel Hardening
Applied sysctl controls:
- IP forwarding enabled
- Reverse path filtering enabled
- Redirects disabled
- TCP syncookies enabled
- Martian logging enabled

### SYN Flood Mitigation
Rate-limited connections on exposed ports:
- 25 connections/minute
- 50 burst allowance

### QoS (Optional)
- FQ-CoDel queue discipline
- Latency improvement
- Bufferbloat mitigation

### Health Validation Engine
Post-execution validation checks:
- WireGuard interface exists
- Tor TCP/DNS listeners active
- NAT rules applied
- Firewall default DROP enforced
- Port 80/443 rules present

Fail-fast if validation fails.

---

## Deployment Model

Single file:
router.py

Single configuration:
config.json

No background services.
Deterministic execution.

---

## Example Configuration

{
  "interfaces": {
    "eth1": "192.168.10.1/24",
    "eth0": "dhcp"
  },
  "firewall": {
    "admin_ports": [22],
    "service_ports": [80, 443]
  },
  "nat": {
    "wan": "eth0",
    "forward": []
  },
  "vpn": {
    "wireguard": "wg0"
  },
  "tor": {
    "trans_port": 9040,
    "dns_port": 5353
  },
  "dns": ["1.1.1.1", "8.8.8.8"]
}

---

## Execution

sudo python3 router.py config.json

Expected output:

Enterprise-grade router enforced: LAN -> VPN -> Tor -> Internet; ports 80/443 active

---

## Security Model Summary

Layer          Enforcement
---------------------------------------
Kernel         sysctl hardening
Firewall       Default deny + stateful
Routing        VPN-only egress
DNS            Leak prevention
Exposure       Explicit only
Failure mode   Kill-switch (fail closed)

---

## What This Project Does NOT Do

- Does not create public IP reachability
- Does not override ISP/VPN provider policies
- Does not bypass upstream restrictions
- Does not enable inbound connectivity through Tor
- Does not provide high-availability clustering
- Does not include a GUI

This is a policy enforcement gateway, not an infrastructure provider.

---

## Recommended Use Cases

- Advanced home lab perimeter
- Research network enforcement
- Privacy-focused outbound gateway
- Zero-Trust experimentation
- Security engineering portfolio project

---

## Future Enhancements

- nftables backend
- Multi-WAN failover
- Policy-based routing engine
- REST management API
- Structured logging export (SIEM)
- Containerized deployment
- High availability mode

---

## Compliance Notice

This project is intended for lawful, authorized, and controlled environments only. Users are responsible for compliance with provider agreements and applicable regulations.

---

## License

MIT License