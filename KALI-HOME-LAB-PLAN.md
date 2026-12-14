# Kali Home Lab — Talal (Dec 2026)
Goal: documented project for IT resume before City of Calgary cyber student posting (late Jan/early Feb 2027).

## Setup (VirtualBox, host-only/internal network — never bridge attack VMs to home LAN)
- Kali Linux (existing SAIT VM, update: sudo apt update && sudo apt full-upgrade)
- Target 1: Metasploitable 2 or DVWA on Ubuntu VM
- Target 2: Windows VM (eval) — later AD: Windows Server eval DC + Win10/11 client
- Snapshot every VM before attacks. IPs static on internal network.

## Phase 1 — Recon & scanning (week 1)
nmap -sV -sC, enum4linux, nikto, gobuster. Document open ports/services, writeup #1.

## Phase 2 — Exploitation (week 2)
Metasploit vs Metasploitable (vsftpd, UnrealIRCd), Hydra SSH brute (own VM only), DVWA SQLi/XSS. Screenshots, writeup #2.

## Phase 3 — Detection / blue team (week 3)
Wireshark captures of scans/attacks, Windows Event Logs, Sysmon if AD built. Write detections: what a SOC analyst would see. Writeup #3.

## Phase 4 — Active Directory (stretch)
Server DC, users/groups, Kerberoasting/AS-REP in lab only, BloodHound. Writeup #4.

## Deliverables
GitHub repo talalh99/kali-home-lab: README (diagram, setup), writeups Objective/Tools/Commands/Key takeaway, screenshots.
Resume bullet only after Phase 1-2 done. LinkedIn project after Phase 3.
Rules: own VMs only, no scanning others, snapshots, internal network.
