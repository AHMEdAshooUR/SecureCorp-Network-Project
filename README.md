# 🔒 SecureCorp Enterprise Network

**Multi-site network with defense-in-depth security, high availability, and full documentation.**

---

## 📌 Project Overview

SecureCorp is a fully functional enterprise network spanning **three sites** (Headquarters, Cairo, and Beni-Suef) with:

- **OSPF multi-area design** (Area 0, 10, 20) with MD5 authentication.
- **HSRP gateway redundancy** (Active/Standby) and **EtherChannel (LACP)** for core resiliency.
- **Centralized Internet breakout** via NAT/PAT at HQ.
- **NTP hierarchy** with HQ as master.

---

## 🔐 Key Security Features

- **VLAN Segmentation & ACLs** – Guest networks are completely isolated from internal RFC 1918 space. Users, HR, and Sales are restricted to local communication (Local-Only), while Voice is permitted across branches (Inter-Branch).
- **Access Layer Security** – Port-Security with Sticky MACs (Restrict mode), BPDUguard, Portfast, and Root Guard.
- **Dynamic ARP Inspection (DAI) & DHCP Snooping** – Protects against ARP spoofing and DHCP starvation attacks.
- **Control Plane Policing (CoPP)** – Unified policy on all Core switches to rate-limit OSPF, HSRP, DHCP, NTP, ICMP, and management traffic.
- **Port Hardening** – `switchport nonegotiate` (prevents VLAN hopping) and `no cdp enable` on user-facing ports.
- **Secure Management** – SSHv2 with AAA (local authentication), login blocking, and strict `REMOTE-SSH` ACLs (only trusted Management/Security VLANs).

---

## 🛠️ Technologies Used

| Category       | Technologies                                                    |
| :------------- | :-------------------------------------------------------------- |
| **Routing**    | OSPF (Multi-Area), Static Routes, MD5 Authentication            |
| **Switching**  | VLANs, Trunking (802.1Q), EtherChannel (LACP), STP (Rapid-PVST) |
| **Redundancy** | HSRP (Active/Standby), Root Guard                               |
| **Security**   | ACLs, Port-Security, DAI, DHCP Snooping, CoPP, SSHv2, AAA       |
| **Services**   | DHCP (Split-Scope), NTP (Hierarchical), NAT/PAT                 |
| **Platform**   | Cisco IOS 15.2 (Routers), vIOS-L2 15.2(4.0.55)E (Switches)      |

---

## 📁 Repository Structure

```text
SecureCorp-Network-Project/
│
├── README.md                                # You are here
├── docs/
│   └── SecureCorp-Network-Documentation.md  # Full technical documentation
├── diagrams/
│   ├── SecureCorp-Topology.png              # Overall topology
│   ├── HQ-Detailed-Topology.png
│   ├── Cairo-Detailed-Topology.png
│   └── BeniSuef-Detailed-Topology.png
├── configs/
│   ├── HQ/                                  # HQ-ED, CSW-HQ-A/B, ASW-HQ-1/2
│   ├── Cairo/                               # CIARO-ED, CSW-Cairo-A/B, ASW-CIARO-1/2
│   └── Beni-Suef/                           # BANI-EDG, CSW-BaniSuef-A/B, ASW-BaniSuef-1/2
└── validation/
    └── validation-outputs.txt                # Show commands and ping test results
```
