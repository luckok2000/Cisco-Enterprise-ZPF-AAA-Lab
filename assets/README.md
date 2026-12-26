# Topology and Lab Assets

## Phase 1: Topology Assets

- `assets/topology-redacted.png` - OPSEC-redacted original Cisco Packet Tracer topology capture (shared key and fallback password labels removed).
- `assets/cisco-zpf-topology-4k.png` - Sanitized dark-mode vector overview (`3840x2160`).
- `assets/cisco-zpf-social-1200x627.png` - Portfolio and social preview card (`1200x627`).

## Phase 2: SDN Network Controller Assets (`assets/sdn/`)

Clean, metadata-stripped PNG captures from the `PT-Controller0` integration lab:

- `assets/sdn/sdn-dashboard-before.png` - Initial dashboard baseline (0% Health Level prior to discovery).
- `assets/sdn/sdn-discovery-complete.png` - `Enterprise-Scan` and `new_device_detection` completed status.
- `assets/sdn/sdn-managed-devices.png` - Inventory showing 4 internal devices Managed and external `ISP-ROUTER` (`203.0.113.1`) Unreachable.

All PNG files in `assets/sdn/` were re-encoded via Pillow to strip optional metadata chunks (`tEXt`, `iTXt`, `zTXt`, `eXIf`). Captures displaying unmasked password fields were explicitly excluded. Packet Tracer binary project files (PKT/PKA) remain strictly local and are never stored in this directory.

## Pre-Upload Redaction Checklist

Before adding or updating screenshots in this directory:

- Remove any visible lab key or password labels from the Packet Tracer canvas (never display real TACACS+ shared keys or local fallback passwords).
- Skip any screenshot showing unmasked password or secret input fields.
- Fix minor overlapping interface, IP, or subnet text labels so every zone (`SALES`, `MANAGERS`, `SERVER DMZ`, `/30` transit links, and RFC 5737 external blocks) reads cleanly.
- Strip PNG metadata chunks and confirm no personal emails, phone numbers, local user paths, or unrelated workspace names appear in the capture or image metadata.
