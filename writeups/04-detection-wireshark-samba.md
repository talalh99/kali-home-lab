# Writeup #4 — Detection (SOC View): Wireshark Capture of the Samba Exploit

**Date:** December 14, 2026

## Objective

Flip to the defender's side. After exploiting Samba for a root reverse shell in Writeup #3, re-run the same attack while capturing traffic in Wireshark on Kali, and read the capture the way a SOC analyst would: what does the exploit look like on the wire, which packets give it away, and what could detection alert on? All activity is against my own VMs on the isolated VirtualBox internal network (`labnet`); Kali is `192.168.56.100`, Metasploitable 2 is `192.168.56.101`.

## Tools

- **Kali Linux** (VirtualBox VM) — attacker and capture point, `192.168.56.100` on `labnet` (`eth0`); `eth1` is NAT for updates and is not part of the lab traffic
- **Metasploitable 2** (VirtualBox VM) — target, `192.168.56.101`, internal network only
- **Wireshark** — packet capture on Kali `eth0`
- **Metasploit Framework** — `exploit/multi/samba/usermap_script`, payload `cmd/unix/reverse_netcat` (same setup as Writeup #3)

## Commands & steps

### 1. Start the capture on the lab interface

```bash
sudo wireshark
```

In the Wireshark welcome screen I selected **`eth0`** — the `labnet` adapter. Picking the right interface matters: `eth1` is the NAT adapter, so capturing there would show update/internet traffic and miss the attack entirely.

![Wireshark welcome screen, eth0 (labnet) selected](../screenshots/18-wireshark-eth0-selected.png)

Double-clicking `eth0` started the capture ("Capturing from eth0"). At first the packet list was empty — the lab network is quiet until something talks, which makes the attack traffic stand out when it comes.

![Capturing from eth0, packet list still empty](../screenshots/19-wireshark-capturing-eth0.png)

### 2. Re-run the Samba exploit

With the capture running, I re-ran the Writeup #3 exploit from `msfconsole` (`RHOSTS 192.168.56.101`, `LHOST 192.168.56.100`, reverse handler on Kali port 4444). The capture filled in immediately.

### 3. Read the capture: SMB in, reverse shell out

The first two packets are background noise from the target — NetBIOS `BROWSER` announcements (Local Master Announcement, Domain/Workgroup Announcement) from `192.168.56.101` to the broadcast address `192.168.56.255`. Normal for an old Samba box, and a good reminder that not everything in a capture is the attack.

Then the exploit sequence, starting about 4.45 seconds into the capture:

| # | Source → Destination | Protocol | What it is |
|---|---|---|---|
| 3 | `.100:39575 → .101:139` | TCP | `[SYN]` — Kali opens a connection to the target's NetBIOS session port (139) |
| 4–5 | `.101:139 → .100:39575` | TCP | `[SYN, ACK]` / `[ACK]` — three-way handshake completes |
| 6 | `.100 → .101` | SMB | Negotiate Protocol Request |
| 8 | `.101 → .100` | SMB | Negotiate Protocol Response |
| 10 | `.100 → .101` | SMB | Session Setup AndX Request (391 bytes) — this is where the crafted username carrying the command injection rides |
| 11 | `.101:40641 → .100:4444` | TCP | `[SYN]` — **the target initiates a brand-new outbound connection to Kali port 4444**, ~9 ms after the Session Setup |
| 12–13 | `.100:4444 ↔ .101:40641` | TCP | `[SYN, ACK]` / `[ACK]` — reverse-shell connection established |
| 15+ | `.100:4444 ↔ .101:40641` | TCP | `[PSH, ACK]` packets both ways — the interactive shell traffic (commands and output) |

![SMB Negotiate and Session Setup on port 139, then target SYN to Kali 4444](../screenshots/20-wireshark-smb-negotiate-session-setup.png)

Two things jump out. First, the SMB conversation is on **port 139** (NetBIOS session service, legacy SMB) rather than modern SMB on 445 — consistent with the old Samba 3.0.20 the Nmap scan found in Writeup #1. Second, the direction flip: Kali connects *in* to 139, and milliseconds after the Session Setup AndX Request, the *server* connects *out* to Kali on 4444. A file server suddenly dialing out to a workstation port right after an SMB session setup is the whole attack in one picture.

### 4. Shell traffic and teardown

After the handshake, the 4444 connection carries a stream of small `[PSH, ACK]` packets in both directions — the pattern of an interactive shell (short commands one way, short output the other), not bulk file transfer. Around 10.47s the original SMB connection to port 139 is torn down with `[FIN, ACK]` while the shell connection keeps going — the exploit no longer needs SMB once the shell is up. Unrelated DHCP Discover broadcasts (`0.0.0.0 → 255.255.255.255`) also appear in the capture; they're background noise from the lab network having no DHCP server (the reason I set static IPs in Writeup #1), not part of the attack.

![Reverse-shell PSH traffic on 4444, SMB FIN teardown, DHCP noise](../screenshots/21-wireshark-reverse-shell-4444-traffic.png)

Useful display filters for isolating this in a bigger capture:

```
ip.addr == 192.168.56.101
tcp.port == 4444
tcp.port == 139
```

## Detection ideas

What a SOC could alert on, from this capture:

- **Server-initiated outbound connection:** a server (especially a file/SMB server) opening a new TCP connection to a workstation or unknown host is abnormal. Egress rules that block servers from initiating outbound connections to non-allowlisted ports would have stopped the reverse shell cold.
- **SMB session setup immediately followed by an outbound connection** from the same host (here, ~9 ms later) — correlating the two events is a high-confidence exploit signal.
- **Port 4444:** Metasploit's default reverse-handler port. Alerting on it is cheap and catches lazy/default setups, though a real attacker would change it — so it can't be the only rule.
- **Legacy SMB on 139 / old Samba versions:** asset inventory + vulnerability scanning would have flagged Samba 3.0.20 long before exploitation. Disabling legacy SMB/NetBIOS where it isn't needed removes the attack surface.
- **Shell metacharacters in the SMB username** in the Session Setup request — an IDS rule (Suricata/Snort) inspecting SMB session setup for command-injection characters targets this exact flaw.
- **Interactive-shell traffic pattern:** small, frequent PSH packets both ways on a nonstandard port, sustained after the triggering protocol (SMB) has disconnected.

## Key takeaway

The exploit that felt like one `run` command in Metasploit is, on the wire, a clear two-act story: an SMB negotiate + session setup into port 139, then the server immediately connecting back out to port 4444 and trading small interactive packets. Neither half is subtle — the detection value is in the *combination and direction*: inbound legacy-SMB session, then outbound connection from the server. That's the SOC lesson from this phase: you don't need to decrypt anything or know the exact CVE to spot this; baselining which hosts should initiate connections, and alerting when a server does, catches the reverse shell even if the exploit itself is missed. Patching Samba and disabling legacy SMB would prevent it; egress control and the correlation above would detect/contain it.
