# Linux Host Hardening: Attack, Harden, Verify

> Team project (4 people, IT 350, Fall 2026). We attacked a vulnerable server for a fictional coffee shop, hardened it, and re-ran the attacks to prove the fixes held. **I owned the Enhancements: three extra layers of hardening on top of each teammate's service fix.**

## Overview
The target was a Metasploitable3 server hosting the website for "Big Bean Brew," a fictional coffee shop. Each teammate attacked and fixed a different service. My job was to harden the whole server so that, even after the individual fixes, the easiest ways in were gone.

I based the work on NIST SP 800-123 (run only the services a server needs, limit who can reach them) and the CIS Benchmarks (disable unused accounts, set password expiration), using least privilege, default deny and defense in depth.

**Lab setup**

| VM | Role |
|---|---|
| Kali Linux | Attacker (nmap scans, exploit re-tests) |
| Metasploitable3 | Vulnerable target I hardened |
| Ubuntu | Client, used to confirm the website still worked |
| Proxmox | Hypervisor running all VMs |

## Tools and technologies
- UFW and iptables
- nmap (from Kali)
- `usermod`, `awk`, `/etc/passwd`
- `/etc/login.defs`, `sed`, `chage`
- Proxmox snapshots

## My part: Enhancements
Before changing anything, I took a Proxmox snapshot ("before enhancements") so I could roll back if something broke.

| Control | What it protects against | How I verified it |
|---|---|---|
| Default-deny firewall (UFW): block all inbound, allow port 80 for everyone and SSH (22) only from the lab network | Attackers reaching FTP, Samba, MySQL, IRC and other exposed services | nmap from Kali showed only 22 and 80 open, the rest filtered; the IRC exploit failed; the website still loaded from the Ubuntu client; UFW stayed active after a reboot |
| Locked 15 unused default accounts (weak passwords, one already cracked by our team) | Logging in with a guessed or cracked password | Listed every account with a login shell before and after; the cracked account showed status `L` (locked) and no login accounts were left |
| Password policy: expire after 90 days, minimum 1 day between changes | A stolen password working forever | Compared `/etc/login.defs` before (99999 / 0 / 7) and after (90 / 1) |

Sample config (my own work):
```bash
# Allow only what the business needs (incoming default is deny)
sudo ufw allow 80/tcp
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp

# Lock every regular account except the team's admin account
for u in $(awk -F: '$3>=1000 && $1!="vagrant" {print $1}' /etc/passwd); do
  sudo usermod -L -e 1 -s /usr/sbin/nologin "$u"
done

# Password aging
sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS   90/; s/^PASS_MIN_DAYS.*/PASS_MIN_DAYS   1/' /etc/login.defs
```

## The catch I found
UFW reported "active," but 16 older iptables rules were still letting traffic through to the vulnerable ports, and startup scripts put them back after every reboot. I only found this by scanning from Kali. I deleted those rules, disabled the scripts, then re-scanned and rebooted to confirm they stayed gone.

## Results
- **Before:** the firewall blocked only a few ports, FTP, Samba, MySQL and IRC were reachable, 15 weak-password accounts could log in, and passwords never expired.
- **After:** only ports 22 (lab network only) and 80 open, the IRC exploit failed, all unused accounts locked, new passwords expire after 90 days, and the website still worked for customers.

| Screenshot | What it shows |
|---|---|
| `screenshots/ufw-status.png` | UFW active, default deny, only 80 and 22 allowed |
| `screenshots/nmap-after.png` | Kali scan: 22 and 80 open, everything else filtered |
| `screenshots/website-still-up.png` | Big Bean Brew menu loading from the Ubuntu client |
| `screenshots/accounts-before.png` | Accounts with a login shell before hardening |
| `screenshots/accounts-after.png` | Accounts locked, listing empty |
| `screenshots/password-policy-before.png` | `/etc/login.defs` before (99999 / 0 / 7) |

## How the layers work together
The firewall controls who can reach the server. Account locking controls who can log in if someone gets through. The password policy limits how long a stolen password stays useful. Before, an attacker could reach SSH from anywhere, guess a weak default password and keep using it forever. Now SSH is limited to the lab network, those accounts are locked, and new passwords expire.

## What I learned
- A control can look correct and still fail. UFW said "active" while old iptables rules let attacks through. Verify from the attacker's side, not just with the config tool.
- Small typos matter. One wrong firewall rule opened every port, so I now read each rule back after entering it.
- Cheap, fast changes with no new software can remove the easiest ways into a small-business server.

## Next steps
- Nightly backups of the website and database
- SSH hardening: no root login, keys instead of passwords
- Hide Apache and PHP version numbers so attackers can't match an exploit to them
- Re-scan after every change

## Credits
Team of 4, IT 350 at Illinois State University.

## References
- Center for Internet Security. CIS Benchmarks. https://www.cisecurity.org/cis-benchmarks
- Scarfone, K., Jansen, W., & Tracy, M. (2008). NIST SP 800-123, Guide to General Server Security. https://csrc.nist.gov/pubs/sp/800/123/final

---
*Lab work in an isolated virtual environment. Never test against systems you don't own.*
