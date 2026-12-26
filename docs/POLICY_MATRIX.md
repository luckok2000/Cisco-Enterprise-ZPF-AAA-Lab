# Enterprise Security Policy Matrix

Summary mapping of enforced ACL, Zone-Based Policy Firewall (ZPF), NAT/PAT, and management-plane controls for the multi-zone Cisco Packet Tracer lab. All credentials are redacted (`<REDACTED_TACACS_KEY>`, `<REDACTED_LOCAL_PASS>`), and external networks use RFC 5737 documentation prefixes.

| Zone / Source | Destination | Service / Port | Action | Enforcing Control |
| :--- | :--- | :--- | :--- | :--- |
| `SALES (INSIDE)` `192.168.1.0/24` | `MANAGERS (INSIDE)` `192.168.2.0/24` | Any | **DENY** | Extended ACL `SALES_IN` |
| `SALES (INSIDE)` `192.168.1.0/24` | Internal Router Transit (`/30` links) | Any | **DENY** | Extended ACL `SALES_IN` |
| `SALES (INSIDE)` `192.168.1.0/24` | `Server0` (`SERVER DMZ` `192.168.4.0/24`) | SSH (`TCP/22`) | **DENY** | Extended ACL `SALES_IN` |
| `SALES (INSIDE)` `192.168.1.0/24` | `SERVER (DMZ)` / Approved Destinations | Authorized services (non-blocked) | **PERMIT** | Extended ACL `SALES_IN` |
| `MANAGERS (INSIDE)` `192.168.2.0/24` | `TRANSIT` Zone | HTTP (`TCP/80`), HTTPS (`TCP/443`) | **INSPECT** (allow + stateful return) | ZPF `ZF-MGR-TO-TRANSIT` (`ACL-MGR-TO-TRANSIT`) |
| `MANAGERS (INSIDE)` `192.168.2.0/24` | `TRANSIT` Zone | DNS (`UDP/TCP 53`) | **INSPECT** (allow + stateful return) | ZPF `ZF-MGR-TO-TRANSIT` (`ACL-MGR-TO-TRANSIT`) |
| `MANAGERS (INSIDE)` `192.168.2.0/24` | `TRANSIT` Zone | ICMP (Echo / Diagnostics) | **INSPECT** (allow + stateful return) | ZPF `ZF-MGR-TO-TRANSIT` (`ACL-MGR-TO-TRANSIT`) |
| `MANAGERS (INSIDE)` `192.168.2.0/24` | `TRANSIT` Zone | DHCP / bootps (`UDP/67-68`) | **INSPECT** (allow + stateful return) | ZPF `ZF-MGR-TO-TRANSIT` (`ACL-MGR-TO-TRANSIT`) |
| `MANAGERS (INSIDE)` `192.168.2.0/24` | `TRANSIT` Zone | All other protocols (`class-default`) | **DROP** | ZPF `ZF-MGR-TO-TRANSIT` (`class-default`) |
| Approved Internal Subnets | External Web `198.51.100.0/24` (via `203.0.113.0/30`) | Outbound permitted traffic | **TRANSLATE (PAT/NAT Overload)** | `EDGE-ROUTER` Standard ACL `10` |
| Managed Routers | `Server0` (`SERVER DMZ` `192.168.4.0/24`) | AAA / TACACS+ (`TCP/49`) | **ALLOW** (`<REDACTED_TACACS_KEY>`) | Router AAA config (local fallback `<REDACTED_LOCAL_PASS>`) |
| Managed Routers | `Server0` (`SERVER DMZ` `192.168.4.0/24`) | Syslog (`UDP/514`) | **ALLOW** | Router logging export to `Server0` |

## Notes

- **Stateful vs. Stateless:** `ZF-MGR-TO-TRANSIT` tracks session state for matched traffic and automatically permits return packets, while `SALES_IN` evaluates packets statelessly on ingress.
- **Credential Handling:** No plaintext TACACS+ shared keys or local fallback passwords are stored in this matrix.
