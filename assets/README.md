# Topology and Lab Assets

## Phase 1: Topology Assets

- `assets/topology-redacted.png` - OPSEC-redacted original Cisco Packet Tracer topology capture (shared key and fallback password labels removed).
- `assets/cisco-zpf-topology-4k.png` - Sanitized dark-mode vector overview (`3840x2160`).
- `assets/cisco-zpf-social-1200x627.png` - Portfolio and social preview card (`1200x627`).

## Phase 2 & 2.1: SDN Network Controller Assets (`assets/sdn/`)

Clean, metadata-stripped PNG captures from the `PT-Controller0` integration lab:

- `assets/sdn/sdn-dashboard-before.png` - Initial dashboard baseline (0% Health Level prior to discovery).
- `assets/sdn/sdn-discovery-complete.png` - `Enterprise-Scan` and `new_device_detection` completed status.
- `assets/sdn/sdn-managed-devices.png` - Inventory showing 4 internal devices Managed and external `ISP-ROUTER` (`203.0.113.1`) Unreachable.
- `assets/sdn/sdn-dashboard-after.png` - Post-discovery Health Dashboard (`Hosts: 8` at 87% reachable / 12% failed; `Devices: 5` at 80% Managed / 20% Unmanaged).
- `assets/sdn/sdn-router3-inventory.png` - `Update Network Device` modal showing `Router3` (`ISR4331`, IOS `15.4`, `9` interfaces, `Managed`/`Reachable`, `5` mapped neighbors).
- `assets/sdn/sdn-qos-policy.png` - QOS page showing Scope `lab_r3` (`Router3` `192.168.6.1`) and Policy `web_priority` (`Business-Relevant` / `HTTPS`).
- `assets/sdn/sdn-southbound-cli-proof.png` - Tight-cropped `Laptop0` SSH session (`ssh -l netadmin 192.168.6.1`) showing `PT_CONTROLLER_QUEUING_OUT` (61%), `PT_CONTROLLER_MARKING_IN` (`set ip dscp ef`), and `Match protocol HTTPS`.

All PNG files in `assets/sdn/` were re-encoded via Pillow to strip optional metadata chunks (`tEXt`, `iTXt`, `zTXt`, `eXIf`). Captures displaying AAA user setup tables, unmasked password fields, local file paths, or canvas sticky-note credentials were explicitly excluded. Packet Tracer binary project files (PKT/PKA) remain strictly local and are never stored in this directory.

## Pre-Upload Redaction Checklist

Before adding or updating screenshots in this directory:

- Remove any visible lab key or password labels from the Packet Tracer canvas (never display real TACACS+ shared keys or local fallback passwords).
- Skip any screenshot showing unmasked password or secret input fields.
- Fix minor overlapping interface, IP, or subnet text labels so every zone (`SALES`, `MANAGERS`, `SERVER DMZ`, `/30` transit links, and RFC 5737 external blocks) reads cleanly.
- Strip PNG metadata chunks and confirm no personal emails, phone numbers, local user paths, or unrelated workspace names appear in the capture or image metadata.
