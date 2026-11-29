<!--
Repo: linux-host-hardening
Before publishing:
- Check your IT 350 course policy and ask your professor if class work can be public.
- Ask your 3 teammates if they're OK with it being public.
- Post only your own Enhancements work, your own screenshots, and your own config snippets.
- Do NOT post the assignment sheet, rubric, the full team report, teammates' sections, or the graded report.
- Fill every [TODO]. Delete these comments when done.
-->

# Linux Host Hardening: Attack, Harden, Verify

> Team project (4 people, IT 350, Fall 2026) where we attacked a simulated small-business network, hardened it, and re-ran the attack to prove the fix held. **I owned the Enhancements section: the extra hardening controls beyond the baseline fix.**

## Overview
We secured a simulated coffee-shop network running on Proxmox. The goal was to find a vulnerable service, exploit it from an attacker VM, apply countermeasures, and confirm the attack no longer worked.

**Lab setup**

| VM | Role |
|---|---|
| Kali Linux | Attacker |
| Metasploitable (LAMP stack) | Vulnerable target |
| Ubuntu | Hardened host |
| Proxmox | Hypervisor running all VMs |

## Tools and technologies
- Proxmox VE, Ubuntu, Kali Linux, Metasploitable
- [TODO: tools you personally used, e.g. ufw, fail2ban, sshd_config, nmap]

## Team process (summary)
1. Scanned the target to find exposed services.
2. Exploited a vulnerable service from Kali: **[TODO: name the service and exploit, only if you're allowed to share it]**.
3. Applied countermeasures to close the hole.
4. Re-ran the same attack to verify the fix held.

## My part: Enhancements
I designed and documented additional hardening controls on top of the baseline fix.

| Control | What it protects against | How I verified it |
|---|---|---|
| [TODO: control 1] | [TODO] | [TODO] |
| [TODO: control 2] | [TODO] | [TODO] |
| [TODO: control 3] | [TODO] | [TODO] |

Sample config (my own work only):
```bash
# [TODO: paste a short, sanitized snippet of a control you configured]
```

## Results
- Before hardening: [TODO: what the attack achieved]
- After hardening: [TODO: what happened when the attack was re-run]

| Screenshot | What it shows |
|---|---|
| `screenshots/[TODO]-before.png` | [TODO: attack succeeding] |
| `screenshots/[TODO]-after.png` | [TODO: attack blocked] |

## What I learned
- [TODO: e.g. why verification matters as much as the fix]
- [TODO: e.g. defense in depth, one control is not enough]
- [TODO: working in a 4-person security team]

## Credits
Team of 4, IT 350 at Illinois State University. Teammates: [TODO: names only if they agree].

---
*Lab work in an isolated virtual environment. Never test against systems you don't own.*
