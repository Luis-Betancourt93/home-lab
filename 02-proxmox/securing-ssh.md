# 🔐 Securing SSH: Key-Based Login Only
 
**Date:** December 2026
**Systems:** macOS (client) · Ubuntu Server 26.04 LTS VM on Proxmox (server)
**Result:** ✅ The server only accepts SSH logins from devices with my private key. Password logins and direct root logins are disabled.
 
> 🔒 No screenshots on purpose: this write-up covers access to my server, so it shows the steps and settings only. No keys, fingerprints or credentials are included.
 
---
 
## Why
 
By default, SSH (Secure Shell, port 22) lets anyone who can reach the server **try to log in with a password**. Passwords can be guessed by automated **brute-force attacks**, reused across sites, or phished.
 
**Key-based authentication** replaces the password with a key pair:
- **Public key** = a lock. It's stored on the server and is safe to share.
- **Private key** = the only key that opens it. It **never leaves my computer** and is protected by a passphrase.
When I connect, the server checks that I have the matching private key, **without the private key ever being sent.**
 
---
 
## Steps
 
### 1. Generate a key pair (on my Mac)
```bash
ssh-keygen -t ed25519
```
- `ed25519` is a modern, fast and secure key type.
- Saved to the default location (`~/.ssh/id_ed25519` and `~/.ssh/id_ed25519.pub`).
- Protected with a **passphrase**, so the key is useless if my laptop is stolen.
### 2. Copy the public key to the server
```bash
ssh-copy-id <user>@<server-ip>
```
This adds my public key to `~/.ssh/authorized_keys` on the server, the list of keys allowed to log in.
 
### 3. Make it convenient (macOS)
`~/.ssh/config` on my Mac:
```
Host *
  UseKeychain yes
  AddKeysToAgent yes
  IdentityFile ~/.ssh/id_ed25519
 
Host ubuntu
  HostName <server-ip>
  User <user>
```
```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```
- macOS Keychain remembers the passphrase.
- Now I connect with just `ssh ubuntu`. This works because the server has a **DHCP reservation**, so its IP never changes ([see the DHCP troubleshooting write-up](./troubleshooting-dhcp-reservation.md)).
### 4. Disable password and root logins (on the server)
Checked existing SSH config files:
```bash
ls /etc/ssh/sshd_config.d/
# 50-cloud-init.conf  ← created by the installer, allows password login
```
 
Created my own file:
```bash
sudo nano /etc/ssh/sshd_config.d/01-hardening.conf
```
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
| Setting | What it does |
|---|---|
| `PasswordAuthentication no` | No logins with a password |
| `KbdInteractiveAuthentication no` | Closes another way SSH can prompt for a password |
| `PermitRootLogin no` | Nobody can log in directly as root; admins log in as a normal user and use `sudo` |
 
**Why `01-`?** SSH reads these files in alphabetical order and **the first value it finds wins**. `01-hardening.conf` is read before `50-cloud-init.conf`, so my settings take priority.
 
### 5. Test, apply, verify
```bash
sudo sshd -t                     # check for typos; no output = OK
sudo systemctl restart ssh       # apply the change
sudo sshd -T | grep -Ei 'passwordauthentication|kbdinteractive|permitrootlogin'
# all three show: no
```
**Safety:** I kept an existing SSH session open while testing, with the Proxmox console as a backup, so a mistake couldn't lock me out.
 
---
 
## Verification
- ✅ `ssh ubuntu` → logs in with the key
- ✅ Forcing a password login is refused:
```bash
ssh -o PubkeyAuthentication=no <user>@<server-ip>
# Permission denied (publickey).
```
- ✅ Took a Proxmox snapshot (`ssh-hardened`) as a known-good restore point
---
 
## Lessons learned
- **Check the prompt before running commands.** My first test ran *on the server itself* (SSH'ing into itself) instead of from my Mac, which gave a confusing "Broken pipe" error. The prompt (`user@ubuntu-server` vs. my Mac's) shows which machine you're on.
- **Check fingerprints.** The first time you connect to a server, SSH shows its fingerprint. Comparing it to a known value protects against man-in-the-middle (on-path) attacks.
- **Only my Mac has a key right now.** To connect from another computer, I'll generate a key there and add its public key to the server (via my Mac's session or the Proxmox console).
- Related CompTIA topics: **SSH (port 22), public/private key pairs, brute-force attacks, server hardening, least privilege.**
 
