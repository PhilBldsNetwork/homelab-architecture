# Network Segmentation & VLAN Plan

> **Note:** In **Phase 1**, the owned **Meraki Go Firewall** and **Meraki Go 8-Port Switch** handle edge routing, DHCP reservations, and local switching on a flat network. The subnets, VLAN IDs, and gateway IPs below are a **proposed design template** for when the FortiGate VM and Aruba 2930F 24-Port switch are introduced in **Phase 2**. Adjust the IP scheme if your existing home network uses a conflicting range.

---

## 1. Proposed VLAN & Subnet Allocation

| VLAN ID | Name | Subnet | Gateway | DHCP Range | Purpose & Member Devices |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **10** | `MGMT` | `10.10.10.0/24` | `10.10.10.1` | Static Only | Switch management, Proxmox host interfaces, Supermicro IPMI/BMC, APC UPS NMC |
| **20** | `INFRA` | `10.10.20.0/24` | `10.10.20.1` | Static Only | Windows Server (AD DS, DNS, DHCP), Pi-hole, FortiGate internal services |
| **30** | `SERVERS` | `10.10.30.0/24` | `10.10.30.1` | Static Only | Synology DS923+, Plex, Photos, Documents, general application VMs |
| **40** | `SECURITY` | `10.10.40.0/24` | `10.10.40.1` | Static Only | Supermicro #2 (Security Onion, Wazuh), HP EliteDesk Mini #1 (LibreNMS, Uptime Kuma) |
| **50** | `TRUSTED_LAN` | `10.10.50.0/24` | `10.10.50.1` | `.100 – .200` | Personal PCs, laptops, administrative workstations |
| **60** | `MEDIA_IOT` | `10.10.60.0/24` | `10.10.60.1` | `.100 – .220` | Smart TVs, streaming boxes, IoT devices (allowed Plex port `32400` to Synology only) |
| **99** | `GUEST` | `10.10.99.0/24` | `10.10.99.1` | `.100 – .200` | Isolated guest devices (internet-only, client isolation enabled) |

---

## 2. Routing & Switching Roles

- **Perimeter & Inter-VLAN Firewall (FortiGate VM):**
  - Acts as default gateway (Router-on-a-Stick via 802.1Q trunk, or upstream of Aruba 2930F L3 transit VLAN).
  - Enforces inter-VLAN firewall policies, NAT/PAT, IPS, and SSL/IPsec/WireGuard VPN for remote admin and offsite backup replication.
- **Core Switch (Aruba 2930F 24-Port):**
  - Enforces access/trunk port assignments across VLANs `10, 20, 30, 40, 50, 60, 99`.
  - Provides dedicated **SPAN / Port Mirroring** port(s) feeding Server #2's capture NIC for Security Onion NSM inspection.
  - Exposes SNMPv3 metrics to LibreNMS.

---

## 3. Inter-VLAN Firewall Policy Matrix (Summary)

| Source VLAN | Destination VLAN | Allowed Ports / Protocols | Policy Intent |
| :--- | :--- | :--- | :--- |
| `TRUSTED_LAN (50)` | `MGMT (10)` | HTTPS (`443`), SSH (`22`), IPMI/HTTPS | Admin workstation access to switch/hypervisor/UPS UI |
| `TRUSTED_LAN (50)` | `SERVERS (30)` | SMB (`445`), HTTPS (`443`, `5001`), Plex (`32400`) | File shares, Synology DSM, media access |
| `TRUSTED_LAN (50)` | `SECURITY (40)` | HTTPS (`443`), Kibana/Wazuh/LibreNMS/Uptime Kuma ports | Viewing monitoring and SIEM dashboards |
| `MEDIA_IOT (60)` | `SERVERS (30)` | TCP `32400` (Synology IP only) | Streaming from Plex without exposing SMB/DSM |
| `ALL INTERNAL` | `INFRA (20)` | DNS (`53`), DHCP (`67/68`), NTP (`123`) | Centralized name resolution (Pi-hole -> AD DNS) & time sync |
| `SECURITY (40)` | `ALL INTERNAL` | SNMP (`161`), ICMP, Wazuh (`1514/1515`), Syslog (`514/6514`) | Monitoring polls and agent log/telemetry ingestion |
| `GUEST (99)` | `ANY INTERNAL` | **DENY ALL** (DNS/DHCP only if local, otherwise WAN only) | Full isolation from homelab assets |

---

## 4. DNS Resolution Chain

1. **Clients (`50`, `60`)** -> **Pi-hole** (ad/tracker blocking) -> **Windows AD DNS** (`INFRA` VLAN 20, resolves internal lab domain) -> **FortiGate / Upstream Encrypted DNS (DoT/DoH)**.
2. **Infrastructure & Servers (`10`, `20`, `30`, `40`)** -> **Windows AD DNS** directly for deterministic internal resolution and Active Directory SRV records.
