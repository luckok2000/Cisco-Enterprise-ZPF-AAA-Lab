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

---

## Phase 2: SDN Network Controller Integration

To demonstrate Software-Defined Networking (SDN) visibility alongside the existing ZPF, ACL, and AAA/TACACS+ controls, a Cisco Packet Tracer Network Controller (`PT-Controller0`) was integrated into the isolated lab management layer.

### Architecture and Placement
- **Controller Host:** `PT-Controller0` placed in the dedicated Management/AAA zone attached to `Switch2` (`G0/2`).
- **Addressing:** Static IP `192.168.6.50/24`, default gateway `192.168.6.1`.
- **Credential Hygiene:** CLI discovery credentials were configured using local placeholder references only (`<REDACTED_CLI_USER>`, `<REDACTED_CLI_PASS>`, `<REDACTED_ENABLE_SECRET>`). No real passwords or shared keys appear in documentation or screenshots.

### CDP/CLI Discovery Results (`Enterprise-Scan`)
The `Enterprise-Scan` and `new_device_detection` discovery jobs completed cleanly over the internal management and transit paths. All four internal infrastructure devices transitioned to **Managed**, while the untrusted external `ISP-ROUTER` (`203.0.113.1`, RFC 5737) accurately returned **Unreachable**:

| Hostname | Type | Management / Transit IP | Collection Status |
| :--- | :--- | :--- | :--- |
| `Router3` | Router | `192.168.6.1` | Managed |
| `Switch2` | Switch | `192.168.6.2` | Managed |
| `Router2` | Router | `192.168.4.1` | Managed |
| `EDGE-ROUTER` | Router | `203.0.113.2` | Managed |
| `ISP-ROUTER` (external) | Router | `203.0.113.1` | Unreachable |

### Production Hardening and Binary Policy
- **HTTP vs. HTTPS:** The simulated lab controller GUI ran on HTTP inside an isolated Packet Tracer environment. Production deployments must enforce HTTPS/TLS, separate controller API/discovery credentials from local device fallback logins, and restrict Management Plane access by dedicated VLAN and ACL.
- **Local Binary Policy:** Packet Tracer binary project files (PKT/PKA) remain strictly local and are excluded from this repository.

### Phase 2 Screenshots (Sanitized)

#### 1. Controller Dashboard Before Discovery (0% Health Level)
![SDN Controller Dashboard Before Discovery](assets/sdn/sdn-dashboard-before.png)

#### 2. Discovery Jobs Complete (`Enterprise-Scan` & `new_device_detection`)
![SDN Discovery Jobs Complete](assets/sdn/sdn-discovery-complete.png)

#### 3. Managed Device Inventory (4 Managed, External ISP Unreachable)
![SDN Managed Devices Inventory](assets/sdn/sdn-managed-devices.png)

---

## Phase 2.1: Live Health Telemetry, QoS Policy Push & AAA Verification

Following initial discovery, live controller telemetry, Southbound device inventory, zero-touch QoS provisioning, and AAA separation-of-duties enforcement were verified directly on `Router3`.

### Live Health Dashboard Jump
- **Baseline (Pre-Discovery):** `0%` health across empty host and device widgets.
- **Post-Discovery Telemetry:** **Hosts: 8** (`87%` Ping succeeded, `12%` Ping failed) and **Network Devices: 5** (`80%` Managed across the 4 internal devices, `20%` Unmanaged external `ISP-ROUTER`).

### Router3 Live Inventory Pull (Southbound API)
Inspecting the `Update Network Device` record confirmed `PT-Controller0` pulled full hardware, software, and neighbor state over its Southbound session:
- **Device:** `Router3` (`192.168.6.1`), Platform `ISR4300` / Product `ISR4331`, IOS `15.4`
- **Interfaces & Status:** `9` interfaces, Collection Status `Managed`, Reachability Status `Reachable`
- **Mapped Neighbors (`5`):** `Switch` (`GigabitEthernet0/1`), `Router2` (`192.168.3.1`), `EDGE-ROUTER` (`192.168.5.2`), `Switch2` (`192.168.6.2`), and `Laptop0` (`192.168.8.2`)

### Zero-Touch QoS Policy Push
Configured directly in the controller GUI with zero manual router CLI edits:
- **Scope:** `lab_r3` bound to `Router3` (`192.168.6.1`)
- **Policy:** `web_priority` set to Relevance Level **`Business-Relevant`** for protocol **`HTTPS`** on Scope `lab_r3`

### AAA/TACACS+ Separation of Duties Verification
- **Console Access (`line con 0`):** Retains local emergency recovery fallback (`localadmin`) for break-glass access when centralized AAA is bypassed or unreachable.
- **Remote VTY/SSH (`ssh -l netadmin 192.168.6.1`):** Enforces centralized **TACACS+** authentication (`netadmin`) verified interactively from `Laptop0`.

### Southbound CLI Proof (`Router3`)
Running `show policy-map` and `show class-map` directly over the TACACS+-authenticated SSH session confirmed `PT-Controller0` provisioned QoS objects automatically:
- `Policy Map PT_CONTROLLER_QUEUING_OUT` -> Class `Business-Relevant`: `Bandwidth remaining 61 (%) Max Threshold 64 (packets)`
- `Policy Map PT_CONTROLLER_MARKING_IN` -> Class `Business-Relevant`: `set ip dscp ef`
- `Class Map match-any Business-Relevant (id 4)` -> `Match protocol HTTPS`

### Phase 2.1 Screenshots (Sanitized)

#### 1. Health Dashboard After Discovery (Hosts 8 / 87%, Devices 5 / 80% Managed)
![SDN Controller Health Dashboard After Discovery](assets/sdn/sdn-dashboard-after.png)

#### 2. Router3 Live Inventory via Southbound API
![Router3 Live Inventory via Southbound API](assets/sdn/sdn-router3-inventory.png)

#### 3. Zero-Touch QoS Policy Push (`lab_r3` -> `web_priority` / HTTPS)
![SDN QoS Scope and Policy Push](assets/sdn/sdn-qos-policy.png)

#### 4. Router3 Southbound QoS CLI Proof via TACACS+ SSH
![Router3 Southbound QoS CLI Proof via TACACS+ SSH](assets/sdn/sdn-southbound-cli-proof.png)

---

## Phase 2.2: Cyber Observer Integration, Discovery & CVE Simulation

![Phase 2.2 Cyber Observer Architecture Banner](assets/cyberobserver/phase2_2_banner.png)

To add continuous visibility and simulated vulnerability alerting alongside ZPF, AAA/TACACS+, and the SDN Controller, a dual-NIC **`PT-CyberObserver0`** appliance was deployed on Dec 27, 2026 inside the `Switch2` management/control zone behind the ZPF (kept out of the DMZ).

### Dual-NIC Placement & Interface Configuration
- **`GigabitEthernet0` (Management):** `192.168.6.250/24`, default gateway `192.168.6.1` (`Switch2` management VLAN).
- **`GigabitEthernet1` (Monitored User Segment):** `192.168.1.250/24` connected to `Switch0` (`SALES`), no secondary default gateway.
- **Packet Tracer Note:** PT's default gateway warning requires assigning the default gateway explicitly to the management interface (`GigabitEthernet0`) rather than the monitored user-segment NIC.

### 10-Device Live Discovery (`Enterprise-Mgmt` + `internal_health_check`)
The `Enterprise-Mgmt` discovery profile and `internal_health_check` scan enumerated **10 live devices across 3 subnets** (`192.168.6.0/24`, `192.168.4.0/24`, and `192.168.1.0/24`):

| Hostname | Model / Type | IP Address | Software / IOS Version |
| :--- | :--- | :--- | :--- |
| `Router3` | `ISR4331` | `192.168.6.1` | IOS `15.4` |
| `Switch2` | `2960-24TT` | `192.168.6.2` | IOS `15.0` |
| `Server1` | `Server-PT` | `192.168.6.10` | Simulated server |
| `TacAcs` | `Server-PT` | `192.168.6.9` | Simulated server |
| `NetworkController` | `NetworkController` | `192.168.6.50` | Controller |
| `Router2` | `ISR4331` | `192.168.4.1` | IOS `15.4` |
| `PC1` | `PC-PT` | `192.168.1.100` | Endpoint |
| `PC2` | `PC-PT` | `192.168.1.102` | Endpoint |
| `PC3` | `PC-PT` | `192.168.1.101` | Endpoint |
| `Printer0` | `Printer-PT` | `192.168.1.50` | Network printer |

### Live Vulnerability Simulation Test (`CVE-TEST-2026-0001`)
To prove alert correlation end-to-end, a clearly labeled **lab simulation entry** was added to the Cyber Observer Vulnerability Database:
- **CVE ID:** `CVE-TEST-2026-0001` *(lab simulation only, not a real CVE identifier)*
- **Match Criteria:** Device Model `ISR4331`, Firmware/IOS Version `15.4`, **Severity `5` (High)**
- **Verified Alerts:** Both **`Router3` (`192.168.6.1`)** and **`Router2` (`192.168.4.1`)** triggered live **Severity `5`** alerts on the **Network Vulnerabilities** dashboard.

### Phase 2.2 Screenshots (Sanitized)

#### 1. Final Topology with Dual-NIC `PT-CyberObserver0` (OPSEC-Redacted)
![Phase 2.2 Cyber Observer Topology - Redacted](assets/cyberobserver/phase2_2_cyberobserver_topology.png)

#### 2. Network Device 10-Device Discovery Table
![Phase 2.2 Cyber Observer 10-Device Inventory](assets/cyberobserver/phase2_2_cyberobserver_inventory.png)

#### 3. Network Vulnerabilities Dashboard (`Router3` & `Router2` Severity 5 Alerts)
![Phase 2.2 Cyber Observer Vulnerability Alerts](assets/cyberobserver/phase2_2_cyberobserver_vulns.png)
