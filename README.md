# Enterprise Homelab Architecture & Build Blueprint

A documented, phased blueprint for building a segmented, monitored, and security-focused enterprise homelab—starting from existing hardware and scaling into a full 25U rack environment with Layer 3 switching, Active Directory, SIEM/NSM telemetry, and offsite 3-2-1 backups.

---

## Current Status vs. Target State

| Component | Status | Role |
| :--- | :--- | :--- |
| **Meraki Go Firewall** | Owned | Phase 1 edge firewall & DHCP/routing (replaced/supplemented by FortiGate VM in Phase 2) |
| **Meraki Go 8-Port Switch** | Owned | Phase 1 LAN switching for NAS, deskstation, rack/TV HP Elite Minis, and TV |
| **Synology DS923+ (16TB)** | Owned | Primary storage, Plex, Photos, Documents, local snapshots |
| **HP EliteDesk Mini #1 (Windows, 16GB / 512GB)** | Owned | Phase 1 monitoring & core services (LibreNMS, Uptime Kuma, Docker, Pi-hole) |
| **Aruba 2930F 24-Port Switch** | Planned | Layer 3 managed switching, VLANs, SPAN/port mirroring |
| **FortiGate VM** | Planned | Perimeter firewall, inter-VLAN security policy, IPS, site-to-site/remote VPN |
| **Supermicro 5019A** | Planned | Proxmox VE hypervisor, Active Directory, DNS, DHCP, Windows Server |
| **Supermicro SYS-1019D-8C / Xeon-D** | Planned | Security Onion (NSM), Wazuh (SIEM/XDR), backup target |
| **HP EliteDesk Mini #2 + 8TB USB** | Planned | Offsite 3-2-1 backup replication node |
| **APC Smart-UPS 1500RM** | Planned | 1500VA rack-mount battery backup & graceful shutdown |
| **StarTech 25U Rack** | Planned | Physical rack housing and cable management |

---

## Target Architecture Overview

```mermaid
flowchart TB
    ISP["ISP Modem / WAN"] --> FW["FortiGate VM<br/>(Firewall / Routing / VPN)"]
    FW --> SW["Aruba 2930F 24-Port<br/>(Layer 3 Managed Switch / VLANs)"]

    SW -->|"VLAN 20/30"| S1["Supermicro 5019A<br/>Proxmox VE | AD | DNS | DHCP | Windows Server"]
    SW -->|"VLAN 40 + SPAN"| S2["Supermicro SYS-1019D-8C / Xeon-D<br/>Security Onion | Wazuh | Local Backups"]
    SW -->|"VLAN 30"| NAS["Synology DS923+ (Owned)<br/>16TB Primary Storage | Plex | Photos | Docs"]
    SW -->|"VLAN 40"| MON["HP EliteDesk Mini #1 (Owned - Windows)<br/>LibreNMS | Uptime Kuma | Docker | Pi-hole"]

    UPS["APC Smart-UPS 1500RM"] -.->|"Power + SNMP/USB Shutdown"| SW
    UPS -.-> S1
    UPS -.-> S2
    UPS -.-> NAS
    UPS -.-> MON

    FW -.->|"Encrypted VPN Tunnel"| OFFSITE["HP EliteDesk Mini #2 (Planned)<br/>Offsite 3-2-1 Backup + 8TB USB"]
```

---

## Repository Structure

| File | Description |
| :--- | :--- |
| [assets/current-network-topology.jpg](assets/current-network-topology.jpg) | Visual diagram of the current flat-network Phase 1 home topology |
| [docs/hardware-bom.md](docs/hardware-bom.md) | Full hardware inventory, owned vs. planned Bill of Materials, specs, and cost estimates |
| [docs/network-and-vlans.md](docs/network-and-vlans.md) | Proposed VLAN segmentation, IP subnet plan, firewall policy matrix, and DNS/DHCP design |
| [docs/architecture-diagrams.md](docs/architecture-diagrams.md) | Phase 1 vs. Target logical topologies, backup dataflow, and 25U physical rack layout |
| [docs/roadmap.md](docs/roadmap.md) | Step-by-step 5-phase implementation roadmap from owned hardware to full rack |
| [docs/backup-and-security.md](docs/backup-and-security.md) | 3-2-1 backup architecture, SIEM/NSM telemetry strategy, and power protection plan |

---

## Core Design Principles

1. **Start With What's Owned:** Deliver immediate value in Phase 1 using the Synology DS923+ and HP EliteDesk Mini (Windows) before purchasing rack hardware.
2. **Defense-in-Depth & Segmentation:** Separate management, identity, servers, security monitoring, trusted workstations, and IoT devices into dedicated VLANs controlled by FortiGate policies.
3. **Full Observability:** Combine availability/SNMP monitoring (Uptime Kuma + LibreNMS) with host and network security monitoring (Wazuh + Security Onion).
4. **Resilient 3-2-1 Backups:** Protect critical NAS data and VM workloads across local RAID/snapshots, a dedicated backup server, and an encrypted offsite node.
5. **Reproducible Documentation:** Track every IP, VLAN ID, hardware change, and phase milestone in version control.

---

## License

This project is licensed under the [MIT License](LICENSE).
