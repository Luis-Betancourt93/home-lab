# 🛠️ Troubleshooting: DHCP Reservation Not Applying to Ubuntu VM

**Date:** December 2026
**Systems:** Proxmox VE 9.3 · Ubuntu Server 26.04 LTS (VM 100) · eero router
**Result:** ✅ Resolved: VM now gets its reserved IP (192.168.4.50) after every reboot

---

## The problem

I created a **DHCP reservation** on my eero router so my Ubuntu Server VM would always get the same IP address (`192.168.4.50`). That way my SSH command never changes.

After rebooting the VM, it came back with a **different IP (`192.168.4.29`)** and my SSH connection timed out.

![Proxmox showing the wrong IP](./screenshot/01-wrong-ip.png)

---

## Troubleshooting steps

### 1. Check the reservation matches the right device
A DHCP reservation links a **MAC address** to an IP address. I compared the VM's MAC address in Proxmox (**Hardware → Network Device**, and the guest agent's network info) with the MAC address in the eero reservation.

**Result:** ✅ Both showed `bc:24:11:xx:xx:xx`. The reservation itself was correct.

![MAC address in Proxmox](./screenshot/02-proxmox-mac.png)
![MAC address in eero reservation](./screenshot/03-eero-reservation.png)

### 2. Force the VM to request a new address
```bash
sudo networkctl renew ens18
ip a show ens18
```
**Result:** ❌ Still `192.168.4.29`. The renewal only asked to keep the current lease, and the router agreed.

I also noticed `valid_lft 14382sec`, the DHCP **lease time** remaining (~4 hours).

![Renew still showing .29](./screenshot/04-renew-still-29.png)

### 3. Look at how Ubuntu identifies itself to DHCP
When a device requests an IP (the DORA process: Discover, Offer, Request, Acknowledge), it sends a **client identifier**.

By default, Ubuntu Server's network service (systemd-networkd, configured through **netplan**) sends a **DUID** (DHCP Unique Identifier) instead of its MAC address. My eero matches reservations by **MAC address**, so it didn't recognize the VM as the reserved device and handed out any free address from the pool.

**Root cause found.**

---

## The fix

I edited the netplan config to tell Ubuntu to identify itself using its MAC address:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Added one line under `ens18`:

```yaml
network:
  ethernets:
    ens18:
      dhcp4: true
      dhcp6: true
      dhcp-identifier: mac      # ← added
      match:
        macaddress: bc:24:11:xx:xx:xx
      set-name: ens18
  version: 2
```

Applied the change:
```bash
sudo netplan apply
```

![Netplan config](./screenshot/05-netplan-config.png)

---

## Verification
- ✅ VM received `192.168.4.50`
- ✅ Rebooted the VM (`sudo reboot`): it **kept** `192.168.4.50`
- ✅ SSH from my Mac works: `ssh kingz@192.168.4.50`
- ✅ Took a Proxmox snapshot (`reservation-working`) as a known-good restore point

![SSH login showing 192.168.4.50](./screenshot/06-ssh-success.png)

---

## What I learned
- **A correct reservation isn't enough.** The client also has to identify itself the way the router expects (MAC vs. DUID).
- **Renewing a lease doesn't always get a new address.** It asks to keep the current one.
- **Fix the root cause, not the symptom.** Moving the reservation to `.29` would have "worked" until the next lease change. Fixing the client identifier makes any reservation stick.
- Real-world practice for CompTIA A+ topics: **DHCP (DORA, leases, reservations), MAC addresses, IP configuration and subnet masks** (my eero uses a `/22`).
