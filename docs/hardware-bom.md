# Hardware Bill of Materials (BOM)

This inventory separates **currently owned equipment** (used immediately in Phase 1) from **planned acquisitions** for the full rack build.

---

## 1. Owned Hardware (Phase 1 Ready)

| Role | Device / Model | Primary Purpose | Current Specs / OS | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Interim Firewall** | Meraki Go Firewall | Phase 1 edge security, NAT, DHCP, and basic segmentation | Cloud-managed appliance | **Owned** |
| **Interim Switch** | Meraki Go 8-Port Switch | Phase 1 LAN switching for NAS, deskstation, and mini PCs | 8-port Gigabit switch | **Owned** |
| **NAS / Primary Storage** | Synology DS923+ | Plex, Photos, Documents, Primary Storage | 16TB Installed | **Owned** |
| **Monitoring Server** | HP EliteDesk Mini (#1) | LibreNMS, Uptime Kuma, Docker, Pi-hole | 16GB RAM, 512GB SSD, Windows | **Owned** |

---

## 2. Planned Hardware & Virtual Appliances

| Role | Recommended Model | Purpose | Minimum Specs | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Switch** | Aruba 2930F 24-Port | VLANs, Enterprise Switching, Port Mirroring (SPAN) | Layer 3 Managed Switch | \$150 – \$250 |
| **Firewall** | FortiGate VM (Initially) | Perimeter Security, Inter-VLAN Routing, VPN | Virtual Appliance | \$0 – \$100 |
| **Server #1 (Core/Compute)** | Supermicro 5019A | Proxmox VE, Active Directory, DNS, DHCP, Windows Server | 64GB RAM, 2x 2TB SATA SSD (RAID 1) | \$600 – \$900 |
| **Server #2 (Security/Backup)** | Supermicro SYS-1019D-8C or Xeon-D System | Security Onion, Wazuh, Local Backups | 64GB RAM, 2x 4TB SATA SSD (RAID 1) | \$700 – \$1,000 |
| **Offsite Backup Node** | HP EliteDesk Mini (#2) + 8TB USB Drive | Offsite 3-2-1 Backup Target | 16GB RAM, 8TB External USB Drive | TBD (2nd unit + drive needed) |
| **UPS** | APC Smart-UPS 1500RM | Power Protection & Graceful Shutdown | 1500VA Rack Mount | \$150 – \$400 |
| **Rack** | StarTech 25U Rack (or Similar) | Equipment Housing & Airflow/Cable Organization | 25U Floor Rack | \$150 – \$300 |

### Estimated Remaining Hardware Budget (Listed Items)

- **Core Listed Purchases (Switch, Firewall, Server #1, Server #2, UPS, Rack):** **\$1,750 – \$2,950**
- **Additional Items to Account For:**
  - Second HP EliteDesk Mini + 8TB USB Drive for the offsite backup node
  - Rack shelves/rails (for the Synology DS923+ and HP EliteDesk Mini), 24-port Cat6 patch panel, Cat6 patch cables, and SFP+/DAC uplinks (if using 10GbE SFP+ on the Aruba 2930F / Supermicro nodes)

---

## 3. Hardware Selection Notes

- **Meraki Go Firewall & 8-Port Switch (Owned):** Provides a clean, managed Phase 1 network right out of the box without relying on an ISP combo router. Once the FortiGate VM and Aruba 2930F are deployed in Phase 2, the Meraki Go gear can either stay at the home/WAN edge or be repurposed for the offsite backup location.
- **Aruba 2930F 24-Port:** Supports full Layer 3 static/dynamic routing, 802.1Q VLAN tagging, ACLs, SNMP telemetry for LibreNMS, and port mirroring (SPAN) required to feed network traffic to Security Onion on Server #2.
- **Supermicro 5019A (Server #1):** Compact 1U platform ideal for hosting Proxmox VE with Windows Server (AD DS, DNS, DHCP) plus the FortiGate VM (if virtualized on Server #1) with mirrored 2TB SATA SSDs for OS/VM resilience.
- **Supermicro SYS-1019D-8C / Xeon-D (Server #2):** High core/thread density and 64GB RAM are well-suited for Security Onion's packet capture/indexing pipeline alongside Wazuh manager and backup staging on 2x 4TB SATA SSDs in RAID 1.
- **HP EliteDesk Mini #1 (Windows):** Running Docker Desktop / WSL2 or Hyper-V allows immediate deployment of Uptime Kuma, Pi-hole, and LibreNMS during Phase 1 without waiting for rack servers.
- **APC Smart-UPS 1500RM:** Provides runtime during brownouts/outages and supports automated shutdown orchestration (via Network Management Card / SNMP or USB NUT) so the Synology DS923+ and Proxmox hosts power down cleanly.
