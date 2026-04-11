# SMB Centralized Network

### Description
 I designed, deployed, and secured this base network infrastructure for a small business that had zero IT infrastructure with no predecessor or any existing frameworks. I included VLAN segmentation, dual WireGuard VPN, layered firewall policy, and active IDS/IPS on Ubiquiti UniFi hardware previously* connected to Comcast Business Fiber - an Ethernet Dedicated Internet Circuit.

![Status](https://img.shields.io/badge/status-production-brightgreen)
![Hardware](https://img.shields.io/badge/hardware-Ubiquiti%20UniFi%20UDM%20Pro-blue)
![VPN](https://img.shields.io/badge/VPN-WireGuard-orange)
![IPS](https://img.shields.io/badge/IPS-70%2C955%20signatures-red)

---

### Hardware
- Ubiquiti Dream Machine Pro (UDM Pro)
- Ubiquiti USW Pro Max 24 Port Switch
- Ubiquiti UniFi Access Point
- Synology NAS DS923+

--- 

### Process
#### Architecture Summary

```
ISP (Comcast Business Fiber)
        │
        ▼
┌─────────────────────────────┐
│   Ubiquiti UniFi UDM Pro    │  
│   WAN1: Static IP           │ 
|   WAN2: Failover IP         │
│   IDS/IPS: CyberSecure      │
└──────────────┬──────────────┘
               │
               ▼
    USW Pro Max 24 Port Switch
               │                        ← + honeypot
    ┌──────────┼──────────┬──────────┬───────────┐
    ▼          ▼          ▼          ▼           ▼
 VLAN 10     VLAN 20    VLAN 30    VLAN 40    VLAN 50
  Core        Staff    Security     IoT       Staff Personal Devices
xxx.xxx.10 xxx.xxx.20 xxx.xxx.30  xxx.xxx.40  xxx.xxx.50

```
### Network Design

#### Hardware Inventory

| Device | Model | Role |
|---|---|---|
| Router/Controller | Ubiquiti UniFi Dream Machine Pro | Core router, IDS/IPS, VPN server |
| Switch | USW Pro Max 24 Port | Managed switching, port configurations, trunking, failover |
| Access Points | U6 Enterprise | Private Network, WPA3 |
| NAS | Synology DS923+ | Media and data repository |
| Workstations | Mixed/Hybrid; Windows OS, mac OS | Designated workstations |
| Company-Owned Devices | iOS, Andriod | Mobile devices and tablet endpoints |


#### VLAN Segmentation

| VLAN ID | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | Core Network | xxx.xxx.10.0/24 | Primary/Network infrastructure |
| 20 | Staff Network | xxx.xxx.20.0/24 | Employee workstations & printers |
| 30 | Security Network | xxx.xxx.30.0/24 | Security systems |
| 40 | IoT Network | xxx.xxx.40.0/24 | IoT and untrusted devices |
| 50 | Staff Personal Devices | xxx.xxx.50.0/24 | Approved employee personal devices |

**Design rationale:** I put printers on the Staff VLAN to make them accessible to non-technical users without needing to manage separate printer VLANs or complex firewall rules. In this case, there was no need for a separate printer VLAN since the number of communal office printers were small (1) and only used by staff devices. If the network had more printers or required stricter access controls, I would have considered a dedicated printer VLAN with specific firewall rules to allow access from staff devices while blocking other traffic.

#### VPN Architecture

Two independent WireGuard VPN servers with distinct access tiers:

**Admin Remote VPN:**
- **Purpose:** Full LAN access for administrative operations
- **Access:** All VLANs, all resources
- **Users:** IT Administrator, Operations Manager, and select senior leadership

**Remote VPN:**
- **Purpose:** Scoped access for remote/off-site workers, split tunnel configuration
- **Access:** Google Workspace IPs, [CRM] applications, [Storefront] IPs on HTTPS (TCP 443)
- **Users:** Authorized remote workers & respective devices
- **Restrictions:** Limited access to Staff VLAN, blocked from NAS

---
### Firewall Policy

#### Named Network Objects

| Object Name | Type | Value | Purpose |
|---|---|---|---|
| Admin_VPN_Network | IPv4/Subnet | xx.x.x.x/24 | Admin VPN clients |
| VPN_Network | IPv4/Subnet | xx.x.x.x/24 | Remote staff VPN clients |
| All_LAN_Networks | IPv4/Subnet | xxx.xxx.xx.x/24 | Internal Networks; VLAN 20, 40, 50 (Limited Access)  |
| Google_Workspace_IPs | IPv4/Subnet | Multiple | Google Workspace endpoints |
|[Storefront]_IPs | IPv4/Subnet | Multiple | [Storefront] endpoints |
|[CRM]_IPs | IPv4/Subnet | Multiple | [CRM] endpoints |
| DISCOVERY_PORTS | Port | 5xxx, 1xxx, 1xx, 1xx, 1xx | mDNS/discovery protocols |
| HTTPS | Port | 4** | HTTPS traffic |

#### LAN In Rules (Inbound Traffic Control)

| Priority | Rule Name | Action | Source | Destination | Port |
|---|---|---|---|---|---|
| 20000 | Allow Admin VPN to LAN | Accept | Admin_VPN_Network | Any | Any |
| 20001 | Allow VPN Discovery | Accept | VPN_Network | Any | DISCOVERY_PORTS |
| 20002 | Block VPN to NAS | Drop | VPN_Network | xxx.xxx.xx.xx | Any |
| 20003 | Block VPN to Staff VLAN | Drop | VPN_Network | Staff Network | Any |
| 20004 | Block Staff VLAN to NAS | Drop | Staff_Network | xxx.xxx.xx.xx | Any |
| 60001-60004 | Allow Network Traffic | Accept | Per-VLAN | Any | Any |

#### LAN Out Rules (Outbound Traffic Control)

| Priority | Rule Name | Action | Source | Destination | Port |
|---|---|---|---|---|---|
| 20000 | Allow Admin VPN to Internet | Accept | Admin_VPN_Network | Any | Any |
| 20001 | Allow Worker VPN to Google Workspace | Accept | VPN_Network | Google_Workspace_IPs | HTTPS |
| 20002 | Allow Worker VPN to Internet | Accept | VPN_Network | Any | Any |
| 60001-60004 | Allow Network Traffic | Accept | Any | Per-VLAN | Any |

**Design rationale:** Worker VPN clients are restricted to Google Workspace IPs on HTTPS — internet browsing traffic is split tunnel, cannot reach internal systems without requesting access, and cannot access the NAS. This is application-layer traffic control enforcing least-privilege remote access.

---

### Intrusion Detection & Prevention

**Platform:** UniFi CyberSecure Enhanced (Proofpoint + Cloudflare)  
**Status:** Active  
**Signatures:** 70,955 active  
**Update Schedule:** Monthly, 3:00AM  
**Applied To:** Core Network

### Active Detection Categories

| Category | Coverage | Status |
|---|---|---|
| Botnets & Threat Intelligence | 5 of 5 | ✅ Full coverage |
| Viruses, Malware & Spyware | 4 of 4 | ✅ Full coverage |
| Hacking & Exploits | 5 of 5 | ✅ Full coverage |
| Peer to Peer & Dark Web | 3 of 3 | ✅ Full coverage |
| Attacks & Reconnaissance | 6 of 7 | 🔄 Active |
| Protocol Vulnerabilities | 11 of 12 | 🔄 Active |

<br>

**Additional features configured:**
- Device and Traffic Identification: Enabled
- SSL Certificate for block pages: Deployed
- Memory Optimized: Enabled
- Detection Mode: Notify and Block

---

## Results & Metrics

- **4** VLANs designed and deployed from zero
- **15** custom firewall rules with named network objects
- **2** WireGuard VPN servers with distinct access tiers
- **70,955** active IDS/IPS threat signatures
- **6** threat detection categories configured
- **100%** WAN uptime since deployment
- **3ms** average latency
- **0** security incidents since deployment

---

## Key Design Decisions

**Why WireGuard over OpenVPN?**
- small attack surface, faster performance, and simpler configuration.

**Why named network objects in firewall rules?**
Named objects make rules readable, maintainable, and scalable. When Google updates its Workspace IP ranges, updating the `Google_Workspace_IPs` object updates every rule that references it simultaneously — no individual rule editing required.

**Why separate Admin and Remote VPN servers?**
Access tiering ensures that a compromised worker credential cannot be used to gain full LAN access. Remote VPN compromise is limited to internet access and Google Workspace — not internal systems.

**Why stage the Staff VPN firewall rules in disabled state?**
Pre-writing rules in a disabled state means when staff VPN is provisioned, activation requires enabling a checkbox — not reconfiguring policy from scratch. Change management built into the architecture.

---

## Planned Enhancements

- [ ] Honeypot deployment (UniFi CyberSecure)
- [ ] Complete Attacks & Reconnaissance category (6/7 → 7/7)
- [ ] Complete Protocol Vulnerabilities category (11/12 → 12/12)
- [ ] Enable Staff VPN rules when staff VPN is provisioned
- [ ] Network monitoring dashboard
- [ ] Automated alerting for IDS/IPS detections

---

## Skills Demonstrated

`Network Architecture` `VLAN Design` `WireGuard VPN` `Firewall Policy` `IDS/IPS` `Ubiquiti UniFi` `TCP/IP` `DHCP` `DNS` `Static IP Provisioning` `Network Segmentation` `Least-Privilege Design` `Defense-in-Depth` `Threat Detection` `Security Operations`
### Results

