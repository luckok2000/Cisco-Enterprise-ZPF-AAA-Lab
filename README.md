# Cisco Enterprise Network Security Lab (ZPF, ACL, AAA/TACACS+, NAT/PAT)

A sanitized, portfolio-ready **Cisco Packet Tracer** enterprise network security case study demonstrating multi-zone segmentation with a **Zone-Based Policy Firewall (ZPF)**, **Extended and Standard ACLs**, centralized **AAA/TACACS+**, **Syslog**, **DNS/DHCP**, **VoIP (7960 IP Phones)**, network printers, and **PAT/NAT overload** at the WAN edge.

> **Credential Hygiene and OPSEC Notice:** All lab shared keys and local fallback passwords were redacted prior to publication (`<REDACTED_TACACS_KEY>` and `<REDACTED_LOCAL_PASS>`). External ISP and Web networks use RFC 5737 documentation prefixes (`203.0.113.0/30` and `198.51.100.0/24`). No real credentials, personal emails, or phone numbers are included in this repository.

---

## Project Summary

This lab models a segmented multi-zone enterprise network built to enforce least-privilege east-west traffic control, stateful inspection between user and transit zones, centralized device authentication, and outbound address translation:

- **Stateful Inspection:** Cisco Zone-Based Policy Firewall (`ZF-MGR-TO-TRANSIT`) inspects approved management traffic and drops unmatched sessions via `class-default`.
- **Stateless Filtering:** Extended ACL `SALES_IN` isolates department subnets and blocks unauthorized SSH (`TCP/22`) access to critical infrastructure.
- **Identity and Logging:** Centralized **AAA/TACACS+** authentication (`<REDACTED_TACACS_KEY>`) with local fallback (`<REDACTED_LOCAL_PASS>`) and centralized **Syslog** collection hosted on `Server0`.
- **Enterprise Services:** Integrated **DNS**, **DHCP**, **VoIP (Cisco 7960 IP Phones)**, and shared network printers across segmented LANs.
- **WAN Edge Translation:** `EDGE-ROUTER` performs **PAT/NAT overload** using Standard ACL `10` to translate approved internal subnets onto the RFC 5737 external transit link.

---

## Topology and Addressing Table

| Zone / Segment | Subnet | Gateway | Role and Key Endpoints |
| :--- | :--- | :--- | :--- |
| **SALES (INSIDE)** | `192.168.1.0/24` | `192.168.1.1/24` | Sales workstations, VoIP (7960 IP Phones), department printer |
| **MANAGERS (INSIDE)** | `192.168.2.0/24` | `192.168.2.1/24` | Management workstations, VoIP (7960 IP Phones), department printer |
| **SERVER (DMZ)** | `192.168.4.0/24` | `192.168.4.1/24` | `Server0` (AAA/TACACS+, Syslog, DNS, DHCP, internal services) |
| **Internal Transit** | `/30` point-to-point links | Router P2P endpoints | Routed core and distribution interconnects between internal routers |
| **External ISP Link** | `203.0.113.0/30` | ISP transit (RFC 5737) | Simulated WAN uplink connected to `EDGE-ROUTER` outside interface |
| **External Web** | `198.51.100.0/24` | Simulated public host (RFC 5737) | External test web server reachable via PAT/NAT overload |

---

## Security Policy Breakdown

See [`docs/POLICY_MATRIX.md`](docs/POLICY_MATRIX.md) for the full source-to-destination rule matrix.

### 1. Extended ACL: `SALES_IN`
Applied inbound on the `SALES` gateway interface to restrict lateral movement and administrative access:
- **Deny** `SALES` (`192.168.1.0/24`) to `MANAGERS` (`192.168.2.0/24`)
- **Deny** `SALES` (`192.168.1.0/24`) to internal Router Transit `/30` networks
- **Deny** SSH (`TCP/22`) from `SALES` to `Server0` (`192.168.4.0/24`)
- **Permit** remaining authorized business traffic (DNS, DHCP, HTTP/HTTPS, VoIP, printing)

### 2. Zone-Based Policy Firewall: `ZF-MGR-TO-TRANSIT`
Stateful firewall policy applied between the `MANAGERS` zone and the `TRANSIT` zone using `ACL-MGR-TO-TRANSIT`:
- **Matched Traffic (`inspect`):** Allows stateful inspection and return traffic for **HTTP** (`TCP/80`), **HTTPS** (`TCP/443`), **DNS** (`UDP/TCP 53`), **ICMP**, and **DHCP/bootps** (`UDP/67-68`).
- **Unmatched Traffic (`class-default`):** Explicitly set to **`drop`** to prevent unauthorized protocols from traversing out of the `MANAGERS` zone.

### 3. Edge Translation: `EDGE-ROUTER` Standard ACL `10`
- Standard ACL **`10`** identifies approved internal RFC 1918 source subnets permitted to undergo **PAT/NAT overload** onto the `EDGE-ROUTER` outside interface (`203.0.113.0/30`) when reaching external destinations (`198.51.100.0/24`).

### 4. Centralized AAA/TACACS+ and Syslog
- Routers authenticate administrative logins against `Server0` using TACACS+ with shared secret `<REDACTED_TACACS_KEY>`.
- Local emergency fallback account uses `<REDACTED_LOCAL_PASS>` when the AAA server is unreachable.
- Device events, ACL hits, and authentication telemetry forward to `Server0` over Syslog for centralized review.

---

## Documentation and Assets

- **Policy Matrix:** [`docs/POLICY_MATRIX.md`](docs/POLICY_MATRIX.md)
- **Topology Asset Instructions:** [`assets/README.md`](assets/README.md)

## Placeholders for Publication

Add the following sanitized artifacts after final canvas cleanup (see [`assets/README.md`](assets/README.md)):

- `assets/topology-redacted.png` (redacted Packet Tracer topology diagram with key labels removed and minor label overlap cleaned up)
- Optional sanitized CLI verification outputs:
  - `show policy-map type inspect zone-pair sessions`
  - `show access-lists`
  - `show ip nat translations`
  - `show logging` (confirming Syslog delivery to `Server0` with no credential strings)

## Visual Architecture

### 1. Clean Vector Overview (Sanitized)
![Cisco Enterprise ZPF and AAA Topology](assets/cisco-zpf-topology-4k.png)

### 2. Original Cisco Packet Tracer Topology (OPSEC-Redacted)
Authentic lab build capture with TACACS+ shared key and local fallback credentials redacted prior to publication.

![Original Packet Tracer Topology - Redacted](assets/topology-redacted.png)
