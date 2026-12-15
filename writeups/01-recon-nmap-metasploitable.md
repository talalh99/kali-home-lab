# Writeup #1 — Recon: First Nmap Scan of Metasploitable 2

**Date:** December 14, 2026

## Objective

Bring the isolated lab network online and run my first reconnaissance scan: confirm Kali can reach the Metasploitable 2 target on VirtualBox's internal network (`labnet`), then enumerate the target's services and versions with Nmap. All activity is against my own VMs on an isolated internal network with no internet access for the target.

## Tools

- **Kali Linux** (VirtualBox VM, originally from SAIT ITSC 320) — attacker/recon machine
  - Adapter 1: Internal Network `labnet` (Paravirtualized / virtio-net)
  - Adapter 2: NAT (for updates)
- **Metasploitable 2** (VirtualBox VM, 1024 MB RAM, 1 CPU, existing `.vmdk`) — intentionally vulnerable target
  - Adapter 1: Internal Network `labnet` only, no NAT
- **Nmap 7.95**
- **ping / ip / ifconfig**

## Commands & steps

### 1. Verify both Kali adapters are up

```bash
ip a
```

`eth0` (labnet) was up with no IPv4 address yet, and `eth1` (NAT) had `10.0.3.15/24`.

![Kali ip a showing eth0 and eth1 up](../screenshots/05-kali-both-adapters-ip-a.png)

### 2. Assign static IPs on labnet

The internal network has no DHCP server, so Metasploitable initially showed only loopback (`127.0.0.1`). I assigned static addresses on the same /24:

Kali:
```bash
sudo ip addr add 192.168.56.100/24 dev eth0
sudo ip link set eth0 up
```

Metasploitable 2 (logged in as `msfadmin`):
```bash
sudo ifconfig eth0 192.168.56.101 netmask 255.255.255.0 up
```

> Note: these static IPs are temporary and reset when the VMs shut down, so this step needs to be repeated each session until made persistent.

### 3. Ping test — confirm connectivity

```bash
ping -c 4 192.168.56.101
```

Result: **4 packets transmitted, 4 received, 0% packet loss**, rtt min/avg/max/mdev = 0.652/1.436/2.261/0.629 ms. The lab network is live.

![Ping 0% loss and static IP setup on both VMs](../screenshots/06-ping-0-loss-static-ips.png)

### 4. Nmap service/version + default script scan

```bash
nmap -sV -sC 192.168.56.101 -oN ~/scan1.txt
```

- `-sV` — service/version detection
- `-sC` — default NSE scripts
- `-oN ~/scan1.txt` — save normal output to a file for the writeup

![Nmap scan running](../screenshots/07-nmap-scan-running.png)

The scan completed in **21.27 seconds** (1 host up). The visible tail of the output (SMB script results) showed:

- OS: Unix (Samba 3.0.20-Debian)
- Computer name: `metasploitable`
- Domain name: `localdomain`
- FQDN: `metasploitable.localdomain`
- `smb-security-mode`: account_used: guest, authentication_level: user, challenge_response: supported, **message_signing: disabled (dangerous, but default)**
- `nbstat`: NetBIOS name: METASPLOITABLE
- `smb2-time`: Protocol negotiation failed (SMB2)

![Nmap results — Samba enumeration](../screenshots/08-nmap-samba-results.png)

The full port/service list is in `~/scan1.txt` on the Kali VM; only the results visible in the screenshots above are documented here.

### Troubleshooting along the way

- Kali hit an **e1000 network-driver hang** (`Detected Tx Unit Hang` on eth1) — fixed by switching both Kali adapters to **Paravirtualized (virtio-net)**.
- Black-screen boots were fixed after raising Kali's video memory from 16 MB to **128 MB**.
- Adapter 1 had been left disabled at one point, so only NAT showed in `ip a` — re-enabling it brought `eth0` (labnet) up alongside `eth1` (NAT).

## Key takeaway

Recon starts with connectivity: no DHCP on an isolated internal network means assigning static IPs by hand, and a clean ping (0% loss) proves the lab segment works before scanning. Nmap's `-sV -sC` combination then goes beyond "port open" — the default scripts enumerated the target's Samba version (3.0.20-Debian), hostname/domain, guest account use, and flagged SMB message signing as disabled, which is exactly the kind of detail that decides what to test next in the exploitation phase.
