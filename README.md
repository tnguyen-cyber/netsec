# SMB Centralized Network

### Objective
 Design, deploy, and secure the base network infrastructure for a small business that had zero IT infrastructure with no predecessor or any existing frameworks. I included VLAN segmentation, dual WireGuard VPN, layered firewall policy, and active IDS/IPS on Ubiquiti UniFi hardware previously* connected to Comcast Business Fiber - an Ethernet Dedicated Internet Circuit.

![Status](https://img.shields.io/badge/status-production-brightgreen)
![Hardware](https://img.shields.io/badge/hardware-Ubiquiti%20UniFi%20UDM%20Pro-blue)
![VPN](https://img.shields.io/badge/VPN-WireGuard-orange)
![IPS](https://img.shields.io/badge/IPS-70%2C955%20signatures-red)

---
###  Main Issues
- Small business lacked network infrastructure, segmentation, security, threat detection & monitoring, IT frameworks, best security practices, and remote access solutions - creating security risks and operational inefficiencies. This emphasized the need of a more secure and centralized network with stricter **assigned** and **managed** employee access policies and segmented networks; reducing inadvertent data loss, leakage, breaches, and significant financial loss.
- Small business was expanding operationally but had latency and performance issues with the existing network, which was consumer-grade managed hardware along with disproportionate bandwidth. This created bottlenecks and connectivity issues as more devices were added, impacting productivity and user experience.
---
### Network Design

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
<br>

**Design rationale:** I put printers on the Staff VLAN to make them accessible to non-technical users without needing to manage separate printer VLANs or complex firewall rules. In this case, there was no need for a separate printer VLAN since the number of communal office printers were small (1) and only used by staff devices. If the network had more printers or required stricter access controls, I would have considered a dedicated printer VLAN with specific firewall rules to allow access from staff devices while blocking other traffic.

---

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
- **Restrictions:** Limited access to Staff VLAN for printer access, blocked from NAS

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
| DISCOVERY_PORTS | Port | 5xxx, 1xx | mDNS/SNMP |
| HTTPS | Port | 4** | HTTPS traffic |

#### LAN In Rules (Inbound Traffic Control)

| Priority | Rule Name | Action | Source | Destination | Port |
|---|---|---|---|---|---|
| 20000 | Allow Admin VPN to LAN | Accept | Admin_VPN_Network | Any | Any |
| 20001 | Allow VPN Discovery | Accept | VPN_Network | Staff Network | DISCOVERY_PORTS |
| 20002 | Block VPN to NAS | Drop | VPN_Network | xxx.xxx.xx.xx | - |
| 20003 | Block VPN to Staff VLAN | Drop | VPN_Network | Staff Network | Any |
| 20004 | Block Staff VLAN to NAS | Drop | Staff_Network | xxx.xxx.xx.xx | - |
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
**Update Schedule:** Monthly  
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

### Key Design Decisions

- WireGuard over OpenVPN because of small attack surface, faster performance, and simpler configuration.
- Named objects in firewall policies provide clarity and efficiency in firewall management; objects are configured specifically for **scalability** - as the network grows, rules become more complex. 
- When specific IPs object updates are needed, they can be done in one place without needing to edit multiple rules, reducing the risk of misconfiguration and ensuring consistency across the firewall policy.
- Creating **access tiers** of VPNs, especially with remote access/workers, limits potential compromise and also helps identify the source of potential security incidents, helping make **quarantining and remediation** more efficient.
- Some rules are in a disabled state intentionally, with scalability in mind. For example, the Staff VPN rules are pre-configured but disabled because the staff VPN is not yet provisioned as the SMB owner did not require VPN use. 
- This allows for a seamless activation process when the staff and/or remote workers VPN is ready to be deployed by simply enabling the existing rule without needing to create new ones and risking misconfiguration and access/permissions under time pressure.

---
## Planned Enhancements
- [ ] Complete Attacks & Reconnaissance category (6/7 → 7/7)
- [ ] Complete Protocol Vulnerabilities category (11/12 → 12/12)
- [ ] Enable provisioned Staff and Remote VPN rules when approved
- [ ] Honeypot deployment and monitoring for early threat detection and intelligence gathering


---

## Skills Demonstrated

`Network Architecture` `VLAN Design` `WireGuard VPN` `Firewall Policy` `IDS/IPS` `Ubiquiti UniFi` `TCP/IP` `DHCP` `DNS` `Static IP Provisioning` `Network Segmentation` `Least-Privilege Design` `Defense-in-Depth` `Threat Detection` `Security Operations`


## Results & Metrics

- **4** VLANs designed and deployed from zero
- **16** custom firewall rules with named network objects
- **2** WireGuard VPN servers with distinct access tiers
- **70,955** active IDS/IPS threat signatures
- **6** threat detection categories configured
- **100%** WAN uptime since deployment
- **3ms** average latency
- **0** security incidents since deployment
- Centralized, secure, and segmented network infrastructure, increasing security and operational efficiency for a growing SMB.
- Remote access solution with access tiers, improving productivity for remote workers while maintaining security controls.
- Scalable design with pre-configured rules and objects, allowing for seamless future expansion without risking misconfiguration.

