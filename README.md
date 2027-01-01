<div align="center">

# 🛡️ 30+ ***Cybersecurity Tools with Challenges***

### Learn by doing. Document everything. Build in public.

![Duration](https://img.shields.io/badge/Duration-January%202027-blue)
![Tools](https://img.shields.io/badge/Tools-30-success)
![Projects](https://img.shields.io/badge/Projects-5-orange)
![Level](https://img.shields.io/badge/Level-Beginner%20Friendly-brightgreen)
![Purpose](https://img.shields.io/badge/Purpose-Educational-lightgrey)

</div>

---

## 👋 Welcome

This repository follows my 31-day practical cybersecurity journey: one focused tool session from Monday to Saturday and a project every Sunday. Notes and lab work are added as I go, so you can learn alongside me.

| If you are a... | You can use this repo to... |
|---|---|
| 🎓 **Student** | Follow a structured path from networking basics to forensics |
| 🔐 **Cyber student** | Practise commands in a lab and compare notes |
| 💼 **Professional** | Refresh tools or review my project work |
| 🌱 **Career switcher** | See what hands-on security practice looks like |

## 🧭 Table of Contents

- [Learning Roadmap](#-learning-roadmap)
- [Lab Setup](#-lab-setup)
- [Tools and Progress](#-tools-and-progress)
- [Sunday Projects](#-sunday-projects)
- [How to Follow Along](#-how-to-follow-along)
- [Repository Structure](#-repository-structure)
- [Ethics and Safety](#%EF%B8%8F-ethics-and-safety)

## 🗺 Learning Roadmap

```mermaid
flowchart LR
    A["🔍 Week 1<br/>Recon"] --> B["🌐 Week 2<br/>Web Security"]
    B --> C["📡 Week 3<br/>Traffic and SIEM"]
    C --> D["🔑 Week 4<br/>Passwords and PrivEsc"]
    D --> E["🧪 Week 5<br/>Forensics and Malware"]
```

### Daily learning cycle

```mermaid
flowchart LR
    L["📖 Learn the tool"] --> P["💻 Practise in lab"]
    P --> N["📝 Write notes"]
    N --> G["⬆️ Push to GitHub"]
    G --> S["📣 Share on LinkedIn"]
```

## 🧰 Lab Setup

| Component | Suggested option | Used for |
|---|---|---|
| Virtualization | VirtualBox or VMware | Running lab machines |
| Analyst machine | Kali Linux | Most tools |
| Practice targets | Metasploitable 2, DVWA, OWASP Juice Shop | Safe testing |
| Windows VM | Evaluation edition | Sysmon and forensics |
| Online labs | TryHackMe | Guided practice |

```mermaid
flowchart LR
    K["Kali Linux VM"] <-->|Host-only network| T["Vulnerable target VM"]
    K -.->|Logs and captures| S["Splunk / Wazuh"]
```

> 💡 Keep vulnerable machines on a **host-only network**. Never expose them to the internet.

## 📚 Tools and Progress

**Status:** ⬜ Not started · 🟨 In progress · ✅ Done

Replace `<lab-ip>` with your own lab machine's address. Replace `example.com` only with a domain you are allowed to assess.

<details open>
<summary><b>🔍 Week 1: Reconnaissance and Network Discovery</b></summary>

| # | Tool | What it does | Starter command | Status |
|---|---|---|---|---|
| 1 | Nmap | Finds open ports and services | `nmap -sV <lab-ip>` | ⬜ |
| 2 | Netcat | Reads and writes network connections | `nc -v <lab-ip> 80` | ⬜ |
| 3 | WHOIS / Dig | Looks up domain and DNS records | `dig example.com ANY` | ⬜ |

</details>

<details>
<summary><b>🌐 Week 2: Web Recon, Scanning and Interception</b></summary>

| # | Tool | What it does | Starter command | Status |
|---|---|---|---|---|
| 4 | Sublist3r / Amass | Discovers subdomains | `amass enum -passive -d example.com` | ⬜ |
| 5 | theHarvester | Gathers public emails and hosts | `theHarvester -d example.com -b crtsh` | ⬜ |
| 6 | Gobuster | Finds hidden web paths | `gobuster dir -u http://<lab-ip> -w /usr/share/wordlists/dirb/common.txt` | ⬜ |
| 7 | Nikto | Checks web servers for known issues | `nikto -h http://<lab-ip>` | ⬜ |
| 8 | Burp Suite Community | Intercepts and edits web requests | GUI: Proxy tab | ⬜ |
| 9 | SQLmap | Tests for SQL injection | `sqlmap -u "http://<lab-ip>/page.php?id=1" --batch` | ⬜ |
| 10 | OWASP ZAP | Scans web apps for vulnerabilities | GUI: Automated Scan | ⬜ |

</details>

<details>
<summary><b>📡 Week 3: Packet Analysis, Traffic and SIEM</b></summary>

| # | Tool | What it does | Starter command | Status |
|---|---|---|---|---|
| 11 | Wireshark | Analyses packets visually | Filter: `http.request` | ⬜ |
| 12 | tcpdump | Captures packets in the terminal | `sudo tcpdump -i eth0 -w capture.pcap` | ⬜ |
| 13 | Zeek | Turns traffic into structured logs | `zeek -r capture.pcap` | ⬜ |
| 14 | Suricata | Detects threats using rules | `suricata -r capture.pcap -l logs/` | ⬜ |
| 15 | Splunk Free | Searches and visualizes logs | `index=main \| stats count by sourcetype` | ⬜ |
| 16 | Wazuh | Monitors endpoints and raises alerts | GUI: Security events | ⬜ |
| 17 | Sysmon | Records detailed Windows activity | `sysmon64 -accepteula -i` | ⬜ |

</details>

<details>
<summary><b>🔑 Week 4: Passwords, Exploitation and Enumeration</b></summary>

| # | Tool | What it does | Starter command | Status |
|---|---|---|---|---|
| 18 | Hydra | Tests login password strength | `hydra -l user -P passwords.txt ssh://<lab-ip>` | ⬜ |
| 19 | John the Ripper | Audits password hashes | `john --wordlist=wordlist.txt hashes.txt` | ⬜ |
| 20 | Hashcat | GPU-accelerated hash recovery | `hashcat -m 0 hashes.txt wordlist.txt` | ⬜ |
| 21 | Metasploit | Framework for testing exploits | `msfconsole` | ⬜ |
| 22 | Enum4linux | Enumerates SMB information | `enum4linux -a <lab-ip>` | ⬜ |
| 23 | BloodHound | Maps Active Directory attack paths | GUI: graph analysis | ⬜ |
| 24 | LinPEAS / WinPEAS | Finds privilege escalation paths | `./linpeas.sh` | ⬜ |

</details>

<details>
<summary><b>🧪 Week 5: Forensics, Malware Basics and Capstone</b></summary>

| # | Tool | What it does | Starter command | Status |
|---|---|---|---|---|
| 25 | Volatility 3 | Analyses memory images | `vol -f memory.raw windows.pslist` | ⬜ |
| 26 | Autopsy | Investigates disk images | GUI: New Case | ⬜ |
| 27 | FTK Imager | Creates and previews forensic images | GUI: Create Disk Image | ⬜ |
| 28 | YARA | Matches files against patterns | `yara rules.yar sample.bin` | ⬜ |
| 29 | Ghidra | Reverse engineers binaries | GUI: CodeBrowser | ⬜ |
| 30 | CyberChef + Python | Decodes data and automates tasks | `pip install scapy requests` | ⬜ |

</details>

## 🚀 Sunday Projects

| # | Date | Project | Tools | Deliverable | Status |
|---|---|---|---|---|---|
| 1 | Jan 3 | Automated Recon Script | Nmap, Netcat, WHOIS/Dig | Script and `.md` report | ⬜ |
| 2 | Jan 10 | Web App Recon and Audit | Sublist3r, Gobuster, Nikto, Burp, SQLmap/ZAP | Findings with severity and fixes | ⬜ |
| 3 | Jan 17 | Traffic and Alert Detection | tcpdump, Wireshark, Splunk/Wazuh | Detection rules and screenshots | ⬜ |
| 4 | Jan 24 | PrivEsc and Hardening | Enum4linux, Hydra, John/Hashcat, PEAS | Write-up and checklist | ⬜ |
| 5 | Jan 31 | Incident Response Playbook | Volatility, Autopsy, YARA, CyberChef, Python | IOCs and timeline | ⬜ |

## 📊 Progress Tracker
 
Status: ⬜ Not started · 🟨 In progress · ✅ Done
 
### Week 1: Reconnaissance and Network Discovery
 
| # | Date | Tool | Status |
|---|------|------|--------|
| 1 | Jan 1 | Nmap | ⬜ |
| 2 | Jan 2 | Netcat | ⬜ |
| 3 | Jan 2 | WHOIS / Dig | ⬜ |
 
### Week 2: Web Recon, Scanning and Interception
 
| # | Date | Tool | Status |
|---|------|------|--------|
| 4 | Jan 4 | Sublist3r / Amass | ⬜ |
| 5 | Jan 5 | theHarvester | ⬜ |
| 6 | Jan 6 | Gobuster | ⬜ |
| 7 | Jan 7 | Nikto | ⬜ |
| 8 | Jan 8 | Burp Suite Community | ⬜ |
| 9 | Jan 9 | SQLmap | ⬜ |
| 10 | Jan 9 | OWASP ZAP | ⬜ |
 
### Week 3: Packet Analysis, Traffic and SIEM
 
| # | Date | Tool | Status |
|---|------|------|--------|
| 11 | Jan 11 | Wireshark | ⬜ |
| 12 | Jan 12 | tcpdump | ⬜ |
| 13 | Jan 13 | Zeek | ⬜ |
| 14 | Jan 14 | Suricata | ⬜ |
| 15 | Jan 15 | Splunk Free | ⬜ |
| 16 | Jan 16 | Wazuh | ⬜ |
| 17 | Jan 16 | Sysmon | ⬜ |
 
### Week 4: Passwords, Exploitation and Enumeration
 
| # | Date | Tool | Status |
|---|------|------|--------|
| 18 | Jan 18 | Hydra | ⬜ |
| 19 | Jan 19 | John the Ripper | ⬜ |
| 20 | Jan 20 | Hashcat | ⬜ |
| 21 | Jan 21 | Metasploit Framework | ⬜ |
| 22 | Jan 22 | Enum4linux | ⬜ |
| 23 | Jan 23 | BloodHound | ⬜ |
| 24 | Jan 23 | LinPEAS / WinPEAS | ⬜ |
 
### Week 5: Forensics, Malware Basics and Capstone
 
| # | Date | Tool | Status |
|---|------|------|--------|
| 25 | Jan 25 | Volatility 3 | ⬜ |
| 26 | Jan 26 | Autopsy | ⬜ |
| 27 | Jan 27 | FTK Imager | ⬜ |
| 28 | Jan 28 | YARA | ⬜ |
| 29 | Jan 29 | Ghidra | ⬜ |
| 30 | Jan 30 | CyberChef + Python (Scapy / Requests) | ⬜ |
 
## 🚀 Sunday Projects
 
| Project | Date | Description | Status |
|---------|------|-------------|--------|
| 1 | Jan 3 | Automated Basic Recon Script | ⬜ |
| 2 | Jan 10 | Mini Web App Recon and Audit Report | ⬜ |
| 3 | Jan 17 | Home-Lab Traffic and Alert Detection Dashboard | ⬜ |
| 4 | Jan 24 | Local Lab PrivEsc and Hardening Checklist | ⬜ |
| 5 | Jan 31 | Incident Response and Malware Triage Playbook | ⬜ |
 

## 🤝 How to Follow Along

1. ⭐ **Star** this repo to find it again
2. 🍴 **Fork** it and reset the status column
3. 🧰 Set up your lab
4. 📅 Take one tool at a time, at your own pace
5. 📝 Write notes using the template below
6. 💬 Open an **Issue** to ask a question or suggest a fix

<details>
<summary><b>📝 Notes template</b></summary>

```markdown
# Tool name

## What is it?
## When would a defender or tester use it?
## Commands I practised
## What I found in my lab
## How to detect or prevent this
## Mistakes and lessons learned
```

</details>

## 📁 Repository Structure

```text
.
├── week-1-recon/
├── week-2-web-security/
├── week-3-traffic-siem/
├── week-4-passwords-exploitation/
├── week-5-forensics-malware/
├── projects/
└── README.md
```

Folders are added as the challenge progresses.

## 🎓 Also Studying

- Cisco: CCNA v8, Cybersecurity Analyst, CyberOps Associate
- EC-Council CTF challenges

## ⚖️ Ethics and Safety

> **Only test systems you own or have explicit permission to test.** Unauthorized scanning or access can be illegal.

This repository is for education. It does not publish TryHackMe flags or answers, real credentials, or data from third-party systems.

---

<div align="center">

**If this helps your learning, please ⭐ the repository.**

*One tool at a time. Consistency over perfection.*

</div>
