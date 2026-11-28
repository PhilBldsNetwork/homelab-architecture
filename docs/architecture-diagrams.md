# Architecture Diagrams

Visual reference for the transition from **Phase 1 (Owned Hardware)** to the **Target Enterprise Rack Architecture**, plus backup dataflow and physical rack layout.

---

## 1. Phase 1 Topology (Current Owned Hardware)

Currently operating on a **single flat network (no VLAN segmentation yet)** as the starting baseline.

![Current Home Network Topology Diagram](../assets/current-network-topology.jpg)

> **Diagram Notes:**
> - **"Desktop PC (Win 10)"** next to the Synology NAS in the visual diagram represents the **HP EliteDesk Mini #1** (Windows).
> - **Synology DS923+:** Built with 4×4TB drives (16TB total raw); currently using a 4TB RAID allocation with plans to re-RAID cleanly once dedicated compute servers are added.
> - Exact switch port mappings and details for the secondary/TV PC will be updated once finalized.

```mermaid
flowchart LR
    ISP["ISP Modem / WAN"] --> MFW["Meraki Go Firewall (Owned)<br/>Edge Security | DHCP | Routing"]
    MFW -->|"1GbE"| MSW["Meraki Go 5-Port Switch (Owned)<br/>Phase 1 Core Switching"]
    MSW -->|"1GbE"| NAS["Synology DS923+ (Owned)<br/>4x4TB (16TB Total)"]
    MSW -->|"1GbE"| MON["HP EliteDesk Mini #1 (Owned - Windows)<br/>16GB RAM | 512GB SSD<br/>Docker: Pi-hole | Uptime Kuma | LibreNMS"]
    MSW -->|"Desk Drop (1GbE)"| LAPTOP["Work Laptop<br/>(ASUS Vivobook Pro 15-inch)"]
    MSW -->|"1GbE"| USW["Unmanaged 5-Port Switch"]
    USW --> TV["LG 4K Smart TV"]
    USW --> TVPC["SFF Desktop (TV PC)"]
    TVPC -.->|"HDMI"| TV
    USW --> AP["Meraki Go AP (Wi-Fi)<br/>Echo Dots | Smart Thermostat | Tablets"]
    MON -.->|"SNMP / HTTP Health Checks"| NAS
```

---

## 2. Target Logical & Security Topology

```mermaid
flowchart TB
    WAN["ISP Modem / WAN"] --> FW["FortiGate VM<br/>Firewall | IPS | VPN | Inter-VLAN Policy"]
    FW <-->|"802.1Q Trunk / Transit"| SW["Aruba 2930F 24-Port L3 Switch"]

    subgraph VLAN20_30["Compute & Storage (VLANs 20 / 30)"]
        S1["Supermicro 5019A (64GB)<br/>Proxmox VE<br/>AD DS | DNS | DHCP | Windows Server"]
        NAS["Synology DS923+ (16TB)<br/>Plex | Photos | Documents"]
    end

    subgraph VLAN40["Security & Monitoring (VLAN 40)"]
        S2["Supermicro SYS-1019D-8C (64GB)<br/>Security Onion | Wazuh | Local Backups"]
        MON["HP EliteDesk Mini #1 (Windows)<br/>LibreNMS | Uptime Kuma | Pi-hole"]
    end

    SW -->|"Trunk"| S1
    SW -->|"Access / LACP"| NAS
    SW -->|"Access + SPAN Mirror Port"| S2
    SW -->|"Access"| MON

    S1 -.->|"Wazuh Agent / Syslog"| S2
    NAS -.->|"Syslog / SNMP"| S2
    NAS -.->|"SNMPv3"| MON

    FW <==>|"Site-to-Site / WireGuard VPN"| OFFSITE["HP EliteDesk Mini #2 (Planned)<br/>Offsite Location + 8TB USB Drive"]
```

---

## 3. 3-2-1 Backup Dataflow

```mermaid
flowchart LR
    SRC["Primary Data<br/>Synology DS923+ (16TB)<br/>& Proxmox VMs (Server #1)"] -->|"Copy 1: Local Btrfs Snapshots"| NAS_SNAP["Synology Local Snapshots"]
    SRC -->|"Copy 2: Automated Local Backup"| S2_BKP["Supermicro #2 Backup Store<br/>(2x 4TB RAID 1)"]
    SRC -->|"Copy 3: Encrypted Replication via VPN"| OFF["Offsite HP EliteDesk Mini #2<br/>+ 8TB USB Drive"]
```

---

## 4. Proposed 25U Physical Rack Layout (StarTech 25U)

Mounted heaviest items at the bottom for stability and front-to-back airflow:

| Rack Units (U) | Equipment | Notes |
| :---: | :--- | :--- |
| **U25** | 24-Port Cat6 Patch Panel | Top-of-rack structured terminations |
| **U24** | 1U Cable Management Brush / Organizer | Clean patch routing to switch |
| **U23** | **Aruba 2930F 24-Port Switch** | Core L3 switching + SPAN port |
| **U21–U22** | *Blank / Airflow Spacer* | Room for future expansion or router |
| **U20** | **Supermicro 5019A (Server #1)** | Proxmox, AD, DNS, DHCP, Windows Server |
| **U19** | **Supermicro SYS-1019D-8C (Server #2)** | Security Onion, Wazuh, Backups |
| **U15–U18** | 2U/4U Vented Shelf: **Synology DS923+ & HP EliteDesk Mini #1** | Non-rackmount owned units + airflow clearance |
| **U03–U14** | *Reserved Expansion Space (12U)* | Future servers, JBOD, or PDU spacing |
| **U01–U02** | **APC Smart-UPS 1500RM (2U)** | Bottom-mounted for low center of gravity |
