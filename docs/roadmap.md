# Phased Implementation Roadmap

This roadmap breaks the build into 5 incremental phases so each step adds working capability without requiring all hardware upfront.

---

## Phase 1: Owned Hardware Baseline (Current)
**Hardware:** Meraki Go Firewall, Meraki Go 8-Port Switch, Synology DS923+ (16TB), HP EliteDesk Mini #1 (Windows, 16GB RAM, 512GB SSD)

- [ ] Place the **Meraki Go Firewall** behind the ISP modem (bridge/passthrough mode if applicable) and connect the **Meraki Go 8-Port Switch** for wired lab links.
- [ ] Document current LAN IP assignments and reserve static DHCP leases on the Meraki Go Firewall for the Synology DS923+ and HP EliteDesk Mini #1.
- [ ] Configure Synology DS923+ storage pool, Btrfs snapshots, SMB shares (Documents, Photos), and Plex Media Server.
- [ ] Enable SNMPv3 on Synology DSM for monitoring.
- [ ] On HP EliteDesk Mini #1 (Windows), set up Docker Desktop (WSL2 backend) or Hyper-V Linux VM to run:
  - [ ] **Uptime Kuma** for service availability checks (DSM, Plex, Meraki Go gateway, external WAN).
  - [ ] **LibreNMS** for SNMP telemetry (Synology disk health, temperatures, network throughput).
  - [ ] **Pi-hole** for network-wide DNS filtering (point test devices first, then Meraki Go DHCP DNS).

---

## Phase 2: Rack, Power Protection & Core Networking
**New Hardware:** StarTech 25U Rack, APC Smart-UPS 1500RM, Aruba 2930F 24-Port Switch, FortiGate VM

- [ ] Assemble StarTech 25U Rack and install APC Smart-UPS 1500RM at U1–U2.
- [ ] Rack and rack-shelf existing Synology DS923+ and HP EliteDesk Mini #1 onto UPS-protected outlets.
- [ ] Configure UPS graceful shutdown integration (NUT / Synology UPS server).
- [ ] Configure Aruba 2930F 24-Port switch with VLANs (`10, 20, 30, 40, 50, 60, 99`) per [docs/network-and-vlans.md](network-and-vlans.md).
- [ ] Deploy FortiGate VM (temporary host or directly on Server #1 once acquired), migrate lab switching/routing off the Meraki Go 8-Port Switch & Firewall onto the Aruba 2930F + FortiGate VM, and enforce inter-VLAN firewall policies and VPN (optionally repurposing the Meraki Go gear for home edge or the offsite node).

---

## Phase 3: Virtualization & Core Identity Services
**New Hardware:** Supermicro 5019A (64GB RAM, 2x 2TB SATA SSD RAID 1)

- [ ] Verify IPMI/BMC out-of-band management on `MGMT` VLAN 10.
- [ ] Install **Proxmox VE** on mirrored 2TB SATA SSDs.
- [ ] Migrate or host the **FortiGate VM** cleanly if running virtualized on Server #1.
- [ ] Provision **Windows Server** VM(s) for:
  - [ ] Active Directory Domain Services (AD DS)
  - [ ] Internal authoritative DNS (chained behind Pi-hole)
  - [ ] Centralized DHCP scopes for VLANs `50, 60, 99`
- [ ] Join Windows workstations/servers to the AD domain and enforce RBAC/GPO baselines.

---

## Phase 4: Security Operations (SIEM & NSM)
**New Hardware:** Supermicro SYS-1019D-8C or Xeon-D System (64GB RAM, 2x 4TB SATA SSD RAID 1)

- [ ] Configure IPMI/BMC on `MGMT` VLAN 10 and install base hypervisor/OS on mirrored 4TB SSDs.
- [ ] Configure a dedicated **SPAN / Port Mirror** on the Aruba 2930F switch forwarding internal/WAN traffic to Server #2's capture NIC.
- [ ] Deploy **Security Onion** for network security monitoring (Zeek, Suricata, packet inspection).
- [ ] Deploy **Wazuh** manager and roll out Wazuh agents to:
  - [ ] Windows Server (AD/DNS/DHCP)
  - [ ] HP EliteDesk Mini #1 (Windows)
  - [ ] Proxmox host(s) and Linux VMs
  - [ ] Synology DS923+ (via syslog forwarding)
- [ ] Validate alert pipelines and dashboards in Kibana/Wazuh/Security Onion.

---

## Phase 5: Offsite 3-2-1 Backup Completion
**New Hardware:** HP EliteDesk Mini #2 (16GB RAM) + 8TB USB Drive

- [ ] Provision HP EliteDesk Mini #2 with encrypted storage on the 8TB external USB drive.
- [ ] Seed the initial full backup locally over 1GbE before moving the unit offsite.
- [ ] Relocate HP EliteDesk Mini #2 to the offsite location and establish an automated, encrypted VPN tunnel back to the FortiGate VM.
- [ ] Schedule automated nightly/weekly incremental replication from Synology DS923+ (Hyper Backup / rsync) and Proxmox backups.
- [ ] Perform and document a quarterly **test restore** to verify backup integrity.
