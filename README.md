# Kali Linux Home Lab

**Status: Completed Dec 14, 2026** — recon, two root exploits, and Wireshark detection/SOC analysis done; flagship writeup linked below.

## How I got here

My path into IT and cybersecurity started at SAIT, where I completed a Software Development diploma (2023–2025). Software development taught me how systems are built — but it was my security class, **Software Security (ITSC 320)**, that changed my direction.

In ITSC 320 we worked hands-on with a **Kali Linux virtual machine**, practising both offensive and defensive techniques in a controlled lab environment. For the first time I wasn't just writing code — I was seeing how systems get attacked, how vulnerabilities actually work, and how defenders detect and stop them. That shift from "how do I build this?" to "how does this break, and how do I protect it?" is what pulled me into cybersecurity.

Alongside ITSC 320, **Introduction to Network Systems (CPNT 217)** gave me the networking foundation underneath it all — how traffic moves, how devices talk to each other, and where the weak points are. I built Ubuntu and Windows VMs for labs and assignments, ran Cisco Packet Tracer simulations, and kept my Kali VM after the course ended because I knew I wasn't done with it.

After SAIT I kept going:
- **York University School of Continuing Studies** — Cyber Security Fundamentals Extension Certificate (Jan–May 2026), including an IAM research paper
- **Google Cybersecurity Professional Certificate** (Oct 2026)
- **TryHackMe** — completed the Pre Security (SEC0) pathway in Dec 2026 (19 hours, certificate of completion), now working through Cyber Security 101 toward SOC Analyst 1. Writeups: [github.com/talalh99/tryhackme-writeups](https://github.com/talalh99/tryhackme-writeups)
- **University of Lethbridge** — Post-Diploma BSc in Computer Science (Co-op), graduating April 2028
- **ERA (Electronic Recycling Association)** — volunteer Computer Technician in Calgary, hands-on hardware refurbishment
- **Calgary Humane Society** — Database Stewardship Intern (Jun–Aug 2026), working with sensitive data where confidentiality and access control were real, not theoretical

The more I learned, the clearer it got: I want a career in IT and cybersecurity — ideally as a cybersecurity or cloud engineer. Protecting systems, understanding attackers, and helping organizations stay secure is the work I want to do long-term.

## Why this lab

Courses and certificates teach concepts. A home lab proves you can do the work.

This repo documents me reviving my original SAIT Kali VM and building it into a structured lab — attacking my own target machines, then flipping to the defender's side to see what the attacks look like in logs and packet captures. Every phase is written up with screenshots, commands, and what I learned, the same way I document my TryHackMe rooms.

It's also preparation: I'm targeting IT and cybersecurity student/co-op roles for 2027, including the City of Calgary (where I've worked in Recreation since 2022), and I want real, documented, hands-on proof of skill — not just a list of courses.

## Setup

- **Kali Linux** — VirtualBox VM (originally from SAIT ITSC 320), NAT adapter for updates + internal `labnet` adapter for lab traffic
- **Metasploitable 2** — intentionally vulnerable target VM, internal network only, no internet access
- Snapshots taken before every phase so the lab can always roll back to clean
- All attacks run only against my own VMs on an isolated internal network

## Phases

1. **Recon & scanning** — nmap service/version detection, enumeration
2. **Exploitation** — Metasploit, Hydra, DVWA web attacks (own VMs only)
3. **Detection / blue team** — Wireshark captures, log analysis, what a SOC analyst would see
4. **Active Directory** (stretch) — domain setup, common AD attacks and detections in-lab

## Writeups

**Start here:** [Flagship writeup — From Attack to Alert: full lab, SOC analyst view](WRITEUP-full-lab-soc-analyst.md) (Dec 14, 2026) — isolated lab build + troubleshooting, recon, two root shells (vsftpd bind, Samba reverse), Wireshark detection with alert triage, IOCs, MITRE ATT&CK mapping, and containment.

Each phase gets a writeup: Objective / Tools / Commands & steps / Key takeaway, with screenshots.

- [Writeup #1 — Recon: First Nmap Scan of Metasploitable 2](writeups/01-recon-nmap-metasploitable.md) (Dec 14, 2026) — labnet online, ping 0% loss, `nmap -sV -sC` in 21.27s
- [Writeup #2 — Exploitation: vsftpd 2.3.4 Backdoor Root Shell](writeups/02-vsftpd-backdoor-root-shell.md) (Dec 14, 2026) — Metasploit `vsftpd_234_backdoor`, unauthenticated root shell (`uid=0`) on Metasploitable 2
- [Writeup #3 — Exploitation: Samba Usermap Script Root Shell](writeups/03-samba-usermap-root-shell.md) (Dec 14, 2026) — Metasploit `multi/samba/usermap_script`, reverse shell to Kali, root (`uid=0`) again
- [Writeup #4 — Detection (SOC View): Wireshark Capture of the Samba Exploit](writeups/04-detection-wireshark-samba.md) (Dec 14, 2026) — SMB negotiate/session setup on 139, then target connects out to Kali 4444; what a SOC would alert on

## Links

- TryHackMe: [tryhackme.com/p/tt4lal](https://tryhackme.com/p/tt4lal)
- LinkedIn: [linkedin.com/in/talal-habib5](https://www.linkedin.com/in/talal-habib5)
- TryHackMe writeups: [github.com/talalh99/tryhackme-writeups](https://github.com/talalh99/tryhackme-writeups)
