# Architecture Diagrams

Visual reference for the transition from **Phase 1 (Owned Hardware)** to the **Target Enterprise Rack Architecture**, plus backup dataflow and physical rack layout.

---

## 1. Phase 1 Topology (Current Owned Hardware)

Currently operating on a **single flat network (no VLAN segmentation yet)** as the starting baseline.

![Current Home Network Topology Diagram](../assets/current-network-topology.jpg)

> **Diagram Notes:**
> - **Reference Image Note:** The uploaded image above shows the pre-cleanup layout. After re-cabling, the core switch is confirmed as a **Meraki Go 8-Port Switch** with the TV and TV HP Elite Mini wired directly into Ports 5–6 (see updated Mermaid diagram and port table below).
> - **"Desktop PC (Win 10)"** next to the Synology NAS in the visual diagram represents the **Rack HP Elite Mini** (`HP EliteDesk Mini #1`, Windows).
> - **Synology DS923+:** Built with 4×4TB drives (16TB total raw); currently using a 4TB RAID allocation with plans to re-RAID cleanly once dedicated compute servers are added.
> - **Remaining Ports & Wireless:** Ports 7–8 (including the Meraki Go AP uplink) and full PC specs will be documented once confirmed.

```mermaid
flowchart LR
    ISP["ISP Modem / WAN"] --> MFW["Meraki Go Firewall (Owned)<br/>Edge Security | DHCP | Routing"]
    MFW -->|"Port 1 (Internet)"| MSW["Meraki Go 8-Port Switch (Owned)<br/>Phase 1 Core Switching"]
    MSW -->|"Port 2"| NAS["Synology DS923+ NAS (Owned)<br/>4x4TB (16TB Total)"]
    MSW -->|"Port 3"| DESK["Deskstation<br/>(Workstation Drop)"]
    MSW -->|"Port 4"| MON["Rack HP Elite Mini (Owned)<br/>Monitoring / Docker / Pi-hole"]
    MSW -->|"Port 5"| TV["TV<br/>(LG 4K Smart TV)"]
    MSW -->|"Port 6"| TVMINI["TV HP Elite Mini (Owned)<br/>Streaming Host"]
    TVMINI -.->|"HDMI"| TV
    MON -.->|"SNMP / HTTP Health Checks"| NAS
```

### Meraki Go 8-Port Switch Port Map (Current Flat VLAN)

| Port | Connected Device | Notes |
| :---: | :--- | :--- |
| **Port 1** | Internet (Meraki Go Firewall) | WAN/gateway uplink |
| **Port 2** | NAS (Synology DS923+) | 4×4TB (16TB total raw) |
| **Port 3** | Deskstation | Desk workstation drop |
| **Port 4** | Rack HP Elite Mini | Monitoring / core services node |
| **Port 5** | TV | Wired network connection |
| **Port 6** | TV HP Elite Mini | Connected to TV via HDMI for streaming |
| **Port 7** | *Unassigned / Pending* | Available (or AP uplink pending confirmation) |
| **Port 8** | *Unassigned / Pending* | Available |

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
