# 🖥️ Home Lab
 
My hands-on lab for practicing **IT support, networking and cybersecurity** skills while I study for CompTIA A+.
Everything here is built, broken and fixed by me, and documented step by step with screenshots.
 
> 🔒 Sensitive details (passwords, public IP addresses, license keys) are blurred or removed from all screenshots.
 
---
 
## 🧰 Hardware
 
| Device | Role | Specs |
|---|---|---|
| **Dell G3 laptop** | Proxmox virtualization server | Intel i5-8300H · 32 GB RAM (upgraded from 16 GB) · 1 TB Samsung 860 EVO SSD |
| **UGREEN NASync DXP4800 Plus** | Network storage (NAS) | 4-bay NAS |
| **TP-Link TL-SG116P** | Network switch | 16-port gigabit, PoE (Power over Ethernet), unmanaged |
 
## 🗺️ Network Layout
 
```
Internet ──► ISP router ──► TP-Link 16-port PoE switch
                                 ├── Dell G3 (Proxmox server)
                                 ├── UGREEN NAS
                                 ├── Wi-Fi access points
                                 └── Home devices (TVs, streaming, consoles)
```
 
---
 
## 🚧 Projects
 
| # | Project | Status | Docs |
|---|---|---|---|
| 1 | Hardware upgrade: Dell G3 RAM 16 GB → 32 GB | ✅ Done | [hardware-upgrade](./01-hardware-upgrade) |
| 2 | Install and configure Proxmox VE on the Dell G3 | 🔄 In progress | [proxmox](./02-proxmox) |
| 3 | Set up the UGREEN NAS for network storage and backups | ⏳ Planned | — |
| 4 | Pi-hole: network-wide DNS (Domain Name System) filtering | ⏳ Planned | — |
| 5 | Windows Server Active Directory lab: users, groups, Group Policy | ⏳ Planned | — |
| 6 | Network segmentation with VLANs (virtual LANs) and a firewall (OPNsense) | ⏳ Planned | — |
 
Each project folder has its own README with **the goal, the steps I followed, screenshots, problems I hit and how I fixed them, and what I learned.**
 
---
 
## 🎯 Skills Practiced
 
- Hardware upgrades and troubleshooting
- Virtualization (Proxmox VE, virtual machines, containers)
- Networking fundamentals: IP addressing, DHCP, DNS, switching
- Storage and backups (NAS)
- Windows Server and Active Directory administration
- Security basics: segmentation, filtering, least privilege
## 📚 Currently Studying
 
- **CompTIA A+** (220-1201 Core 1 and 220-1202 Core 2)
- Next: CompTIA Network+, then Security+
---
 
📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/luis-betancourt-8a216315b/) · See my other work on my [GitHub profile](https://github.com/Luis-Betancourt93)
