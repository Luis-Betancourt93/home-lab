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
| **eero** | Router, DHCP server and firewall | Main home router |
| **Ubiquiti access points (x2)** | Wi-Fi (upstairs and downstairs) | PoE powered |

## 🗺️ Network Layout

```
Fiber ──► ONT (optical network terminal) ──► eero router ──► TP-Link 16-port PoE switch
          demarc point: ISP ends, I begin     routing, DHCP,      │  (unmanaged, endspan PoE)
                                              firewall            ├── Ubiquiti AP (upstairs)    ← PoE
                                                                  ├── Ubiquiti AP (downstairs)  ← PoE
                                                                  ├── PoE security camera       ← PoE
                                                                  ├── Dell G3 (Proxmox server)
                                                                  ├── UGREEN NAS
                                                                  └── Home devices (TVs, streaming, consoles)
```

**Current state:** one flat network (no VLANs yet). Planned upgrade: segment IoT devices, home lab and guests into separate VLANs (see Project 7).

---

## 🚧 Projects

| # | Project | Status | Docs |
|---|---|---|---|
| 1 | Structured cabling: 1,000+ ft of Cat6A, 60+ RJ45 terminations (T568B), punch-down wall jack, custom patch cables | ✅ Done | [network-cabling](./00-network-cabling) |
| 2 | Hardware upgrade: Dell G3 RAM 16 GB → 32 GB | ✅ Done | [hardware-upgrade](./01-hardware-upgrade) |
| 3 | Proxmox VE on the Dell G3 + Ubuntu Server VM with SSH access and snapshots | 🔄 In progress | [proxmox](./02-proxmox) |
| 4 | Set up the UGREEN NAS for network storage and backups | ⏳ Planned | — |
| 5 | Pi-hole: network-wide DNS (Domain Name System) filtering | ⏳ Planned | — |
| 6 | Windows Server Active Directory lab: users, groups, Group Policy | ⏳ Planned | — |
| 7 | Network segmentation with VLANs (virtual LANs) and a firewall (OPNsense) | ⏳ Planned | — |

Each project folder has its own README with **the goal, the steps I followed, screenshots, problems I hit and how I fixed them, and what I learned.**

---

## 🔧 Troubleshooting Write-ups

Real problems I hit in the lab, how I found the root cause, and how I fixed it:

- [DHCP reservation not applying to Ubuntu VM](./02-proxmox/troubleshooting-dhcp-reservation.md): DHCP, MAC addresses, netplan

## 🔐 Security Hardening

- [Securing SSH: key-based login only](./02-proxmox/securing-ssh.md): SSH keys, disabling password and root logins

---

## 🎯 Skills Practiced

- Structured cabling: running Cat6A, crimping RJ45 (T568B), punch-down, toning and tracing cables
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
