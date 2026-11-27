# Backup Strategy & Security Baseline

---

## 1. 3-2-1 Backup Architecture

To protect personal documents, photos, media configs, and Active Directory/VM state against drive failure, ransomware, or site loss:

| Rule | Implementation in This Homelab |
| :--- | :--- |
| **3 Copies of Data** | 1) Primary on Synology DS923+ / Server #1<br/>2) Local backup on Supermicro #2 (2x 4TB RAID 1)<br/>3) Offsite backup on HP EliteDesk Mini #2 + 8TB USB |
| **2 Different Media/Systems** | Primary NAS array (Synology SHR/RAID + Btrfs) **and** separate server/USB target (`Supermicro #2` + `8TB USB`) |
| **1 Offsite Copy** | Encrypted replication over VPN to HP EliteDesk Mini #2 at a physically separate location |

### Backup & Restore Hygiene
- **Immutable / Versioned Snapshots:** Enable scheduled Btrfs snapshots on Synology DS923+ (hourly/daily retention) to recover rapidly from accidental deletion or encryption.
- **Encryption at Rest & In Transit:** All offsite backup jobs must use client-side encryption (e.g., Synology Hyper Backup encryption) over an encrypted VPN tunnel.
- **Restore Drills:** Schedule periodic test restores of a random folder and a critical VM config—an untested backup is not a verified backup.

---

## 2. Security & Telemetry Baseline

### Network & Access Controls
- **Zero Flat-Network Trust:** IoT/streaming devices (`MEDIA_IOT` VLAN 60) are restricted to Plex port `32400` on the Synology IP only—no access to DSM (`5000/5001`), SMB (`445`), or `MGMT` VLAN 10.
- **Out-of-Band Management Isolation:** Switch management, Proxmox UI, IPMI/BMC, and UPS NMC live exclusively on `MGMT` VLAN 10, reachable only from `TRUSTED_LAN` (or VPN) via FortiGate policy.
- **Least Privilege:** Separate daily workstation accounts from Domain Admin / Proxmox root / Synology admin accounts, with MFA enabled on DSM, FortiGate VPN, and Proxmox.

### Detection & Monitoring Stack
- **Availability & Infrastructure Health (HP EliteDesk Mini #1):**
  - **Uptime Kuma:** Service-level HTTP/TCP/ping uptime alerts.
  - **LibreNMS:** Switch interface errors, bandwidth, Synology SMART/RAID health, and UPS battery status via SNMPv3.
- **Host & Network Threat Detection (Supermicro #2):**
  - **Wazuh:** Host-based intrusion detection (FIM, Windows Event/AD auditing, vulnerability detection, syslog from Synology & FortiGate).
  - **Security Onion:** Passive network traffic analysis via Aruba 2930F SPAN port (Suricata IDS + Zeek protocol logs).

---

## 3. Power Protection & Graceful Shutdown

- All core rack gear (Switch, Server #1, Server #2, Synology DS923+, HP EliteDesk Mini #1) connects to the **APC Smart-UPS 1500RM**.
- **Shutdown Priority on Extended Outage:**
  1. Non-critical lab VMs shut down first (e.g., at 50% battery or 5 minutes on battery).
  2. Proxmox hosts (`Server #1`, `Server #2`) and Windows Server AD perform clean ACPI shutdown.
  3. Synology DS923+ flushes caches and enters Safe Mode / powers off cleanly before battery exhaustion.
