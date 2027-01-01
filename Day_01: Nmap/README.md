# 🔍 Nmap: Notes and Command Guide

**Nmap (Network Mapper)** is a free, open-source tool for network discovery and security auditing. It finds live hosts, open ports, running services and OS details.

> ⚠️ Scan only systems you own or have written permission to test. Replace `<target>` with your lab machine.

## Core ideas

- There are **65,535 usable ports for TCP**, and the same number for UDP.
- A default scan checks the **1,000 most common** TCP ports, not ports 1 to 1000.
- **Port scanning** lists open ports and services. **Network scanning** lists live hosts. **Vulnerability scanning** checks for known weaknesses.

```mermaid
flowchart LR
    A["Find hosts"] --> B["Find ports"] --> C["Identify services"] --> D["Run scripts"] --> E["Report and fix"]
```

## Port states

| State | Meaning |
|---|---|
| `open` | A service is accepting connections |
| `closed` | Reachable, but nothing is listening |
| `filtered` | A firewall or filter prevents a decision |
| `unfiltered` | Reachable, but open or closed is unknown |
| `open\|filtered` | No response, so it could be either |

## 1. Targets

| Command | Purpose |
|---|---|
| `nmap 192.168.1.1` | One IP |
| `nmap example.com` | Domain (with permission) |
| `nmap 192.168.1.1 192.168.1.2` | Several IPs |
| `nmap 192.168.1.1-20` | Range |
| `nmap 192.168.1.0/24` | Subnet |
| `nmap -iL targets.txt` | Input from a list file |
| `nmap 192.168.1.0/24 --exclude 192.168.1.5` | Skip a host |
| `nmap -6 <ipv6-target>` | IPv6 |

## 2. Host discovery

| Command | Purpose |
|---|---|
| `nmap -sL <subnet>` | List targets without probing them |
| `nmap -sn <subnet>` | Find live hosts, no port scan |
| `nmap -Pn <target>` | Assume host is up (ping blocked) |
| `nmap -PS22,80 <target>` | TCP SYN ping |
| `nmap -PA80 <target>` | TCP ACK ping |
| `nmap -PU53 <target>` | UDP ping |
| `nmap -PE <target>` | ICMP echo ping |
| `nmap -PR <subnet>` | ARP ping on a local network |
| `nmap -n` / `-R` | Never / always resolve DNS names |

## 3. Ports

| Command | Purpose |
|---|---|
| `-p 80` | One port |
| `-p 1-100` | Range |
| `-p 21,22,80` | Selected ports |
| `-p-` | All ports from 1 to 65535 |
| `-p http,ftp,ssh` | By service name |
| `-p U:53,T:21,80` (with `-sS -sU`) | UDP and TCP together |
| `-F` | Fast scan, top 100 |
| `--top-ports 500` | Most common 500 |
| `--exclude-ports 25` | Skip ports |
| `--open` | Show open ports only |

## 4. Scan types

Most of these need `sudo`.

| Flag | Name | What it does |
|---|---|---|
| `-sS` | SYN (half-open) | Default with root. Does not complete the handshake |
| `-sT` | TCP connect | Completes the handshake. Default without root |
| `-sU` | UDP | Scans UDP ports. Slow |
| `-sA` | ACK | Maps firewall filtering. Does not find open ports |
| `-sW` | Window | ACK variant that reads the TCP window. Not about Windows |
| `-sM` | Maimon | FIN/ACK probe |
| `-sN` `-sF` `-sX` | Null, FIN, Xmas | Unusual flag probes. Unreliable against Windows |
| `-sY` / `-sZ` | SCTP INIT / COOKIE-ECHO | SCTP services |
| `-sO` | IP protocol | Which IP protocols are supported |
| `-sI <zombie>` | Idle scan | Advanced indirect scan |
| `-b <ftp-server>` | FTP bounce | Legacy technique |

> ACK and SYN scans answer **different questions**. An ACK scan cannot replace a blocked SYN scan.

## 5. Service and OS detection

| Command | Purpose |
|---|---|
| `-sV` | Service versions |
| `-sV --version-intensity 8` | Range 0 to 9 (default 7). More probes, slower |
| `-sV --version-light` | Intensity 2, faster |
| `-sV --version-all` | Intensity 9 |
| `-O` | OS detection (capital O) |
| `-O --osscan-guess` | Show best guesses |
| `-O --osscan-limit` | Only try promising targets |
| `-O --max-os-tries 2` | Limit attempts (needs a number) |
| `-A` | OS, versions, default scripts and traceroute |

An old version **may** have known vulnerabilities. Confirm it, then report or patch.

## 6. Nmap Scripting Engine (NSE)

Scripts are usually in `/usr/share/nmap/scripts/`. The count varies by version (605 `.nse` files in 7.94).

| Command | Purpose |
|---|---|
| `-sC` | Default scripts |
| `--script http-title` | One script |
| `--script "http-*"` | All HTTP scripts (keep the quotes) |
| `--script "ftp-*"` / `"ssh-*"` | FTP or SSH scripts |
| `--script vuln` | Vulnerability checks. Can be intrusive |
| `--script "default and safe"` | Combine categories |
| `--script-help http-title` | Read about a script |
| `--script-args key=value` | Pass options |
| `sudo nmap --script-updatedb` | Refresh the script database |

**Categories:** auth, broadcast, brute, default, discovery, dos, exploit, external, fuzzer, intrusive, malware, safe, version, vuln.

Wildcards such as `"http-*"` include intrusive and brute-force scripts. Use them only in your lab. `firewall-bypass` targets one specific firewall weakness and is not a general bypass.

## 7. Timing and performance

Use a capital `T`.

| Flag | Name | Notes |
|---|---|---|
| `-T0` | Paranoid | Extremely slow |
| `-T1` | Sneaky | Very slow |
| `-T2` | Polite | Gentler on the network |
| `-T3` | Normal | Default |
| `-T4` | Aggressive | Good for fast, reliable networks |
| `-T5` | Insane | May miss results |

Also: `--min-rate`, `--max-rate`, `--max-retries`, `--host-timeout`, `--scan-delay`.

## 8. Firewall and IDS testing (authorized only)

| Flag | What it does | How defenders notice |
|---|---|---|
| `-f`, `--mtu 16` | Fragments packets | IDS reassembly |
| `-D RND:5` | Adds decoy addresses | Correlating traffic and TTLs |
| `-g 53` | Sets source port | Rules that check more than the port |
| `--data-length 25` | Pads packets | Behaviour-based detection |
| `--spoof-mac 0` | Random MAC on local network | Switch port monitoring |
| `-S <ip>` | Spoofs source IP | Ingress filtering |

## 9. Output and troubleshooting

| Command | Purpose |
|---|---|
| `-v` / `-vv` | More detail |
| `-d` | Debugging |
| `--reason` | Why a port has its state |
| `--packet-trace` | Show packets |
| `-oN file.txt` | Normal output |
| `-oX file.xml` | XML |
| `-oG file.gnmap` | Grepable |
| `-oA name` | All three |
| `--resume file` | Continue a saved scan |
| `--traceroute` | Route to the host |
| `--iflist` | Your interfaces and routes |

## ⭐ Combinations to remember

```bash
sudo nmap -sn 192.168.56.0/24                      # who is there?
sudo nmap -p- -T4 --open <target> -oN ports.txt    # all open TCP ports
sudo nmap -sV -sC -p 21,22,80 <target> -oA detail  # dig into them
sudo nmap -sU --top-ports 50 <target>              # common UDP ports
```

## 🧠 Quick self-check

1. Why is `-sT` noisier in application logs than `-sS`?
2. What does `filtered` tell you?
3. Which ports does a plain `nmap <target>` check?

📚 Official guide: https://nmap.org/book/man.html
