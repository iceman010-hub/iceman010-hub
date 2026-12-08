<div align="center">

# Hey 👋, I'm Noe

<a href="https://github.com/iceman010-hub"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1200&color=39D353&center=true&vCenter=true&width=700&height=60&lines=IT+Systems+Administrator+%E2%86%92+Cybersecurity;Detection+Engineering+%C2%B7+Homelab+SOC;Entra+ID+%C2%B7+Intune+%C2%B7+Proxmox;119-page+security+program;CSET%3A+LOW+%E2%86%92+MODERATE%2FHIGH;8+VLANs+%C2%B7+3-layer+detection+%C2%B7+default+deny" alt="IT Systems Administrator to Cybersecurity. Detection engineering, homelab SOC, Entra ID, Intune, Proxmox." /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/noevalencia)
![Profile views](https://komarev.com/ghpvc/?username=iceman010-hub&style=for-the-badge&color=39D353&label=PROFILE+VIEWS)
![Focus](https://img.shields.io/badge/Focus-SOC%20%2F%20Detection-brightgreen?style=for-the-badge)

**Build → Detect → Investigate → Document → Improve**

</div>

---

### 🛡️ About Me

- 🖥️ IT Systems Administrator moving into cybersecurity, with an **AAS in Cybersecurity** from Dallas College.
- 🧪 I run a segmented home lab to practice what I don't touch day to day: network segmentation, intrusion detection, endpoint hardening, and a working SOC pipeline.
- 🔄 Rebuilding the lab as v2 (Nov 2026): a new Proxmox node runs my automation now, and next Wazuh and Security Onion move to a bigger host with RAIDZ2 storage.
- 🔍 Most interested in **detection engineering**: making an attack show up on the network *and* the host, and mapping what I catch to **MITRE ATT&CK** so the gaps are obvious.
- 📋 On the **GRC** side, I've run a full CISA CSET assessment against NIST CSF 2.0 and written the policies, incident response, and continuity plans to close what it found.
- ⚡ Fun fact: Just a fun Easter egg... there's a tripwire somewhere in my repos. If you go digging, I'll know. 🐤

---

### 📌 Portfolio Snapshot

| 🔢 Number | 📈 What it shows |
|---|---|
| **119-page** security program | A full proposal for a fictional 200-person aerospace company ([capstone](https://github.com/iceman010-hub/zos-cybersecurity-capstone)) |
| **CSET: LOW → MODERATE/HIGH** | CISA assessment against NIST CSF 2.0, before and after my redesign |
| **8 VLANs**, default deny | Home lab segmentation: nothing talks unless a rule allows it |
| **3-layer** detection | Edge Suricata → Security Onion → Wazuh, so an attack is seen on the wire *and* the host |
| **5 policies + IR + BCP** | SANS-based policy suite, incident response plan, and business continuity plan |
| **$1.86M** budget, 5-year TCO | The business case that goes with the security design |

---

### ✅ Latest Lab Changes

> Updated automatically from my homelab change log every 6 hours.

<!--NOW:START-->
- ✅ **2026-12-02** · Default deny between VLANs
- ✅ **2026-12-02** · Gateway rule "Allow Ping"
- ✅ **2026-12-02** · Gateway filter rule "Lab VLAN - Full Internal Access"
<!--NOW:END-->

---

### 📊 Skill Matrix

| Skill | Proof | Tools |
|---|---|---|
| 🧱 Network segmentation | 8-VLAN home lab: default deny between VLANs, Lab VLAN blocked from internal, WAN ping off | VLANs, firewall rules |
| 🔍 Intrusion detection | 3-layer pipeline: edge → NSM → SIEM | Suricata, Zeek, Security Onion |
| 🛡️ SIEM & endpoint detection | Detection test plan mapped to ATT&CK | Wazuh, Sysmon, MITRE ATT&CK |
| ⚔️ Attack simulation | Isolated lab range; first ATT&CK-mapped detection test planned | Nmap, Metasploit, Burp Suite |
| 📋 GRC & risk | CSET vs NIST CSF 2.0, 5 policies, IR + BCP | CSET, NIST CSF 2.0, SANS |
| 🪪 Identity & endpoints | Day job: cloud-only identity, app packaging, device prep | Entra ID, Intune, Microsoft 365 |
| 🖥️ Virtualization & Linux | Proxmox node, Ubuntu VMs, RH134 | Proxmox, Ubuntu, RHEL |
| 🔬 Digital forensics | Built a forensics USB: read-only boot, disk imaging, memory capture, Windows artifact parsing | CAINE, PALADIN, FTK Imager, Magnet RAM Capture, Velociraptor, Eric Zimmerman tools |
| ⚙️ Automation | Bots and scheduled jobs with automated tests | Python, Node.js, PowerShell, Bash, systemd |
| 📦 Tool packaging & release | One-click installer with hash-verified downloads, versioned GitHub Releases, dry-run mode, and safety checks before any disk is erased | Python, PowerShell, GitHub Releases, SHA256 |
| 🔐 Secure remote access | Replaced a key-only VPN with MFA access | NetBird, WireGuard |
| 📝 Change control | Inventory, baseline, and change log per NIST CM-2/3/8 | NIST 800-53, CIS Controls |

---

### 🚀 Featured Portfolio Highlights

| Highlight | What it shows |
|---|---|
| 🏠 **[Home Lab & Security Infrastructure](https://github.com/iceman010-hub/homelab)** | Defense in depth: 8-VLAN segmentation, a three-layer detection stack, NetBird remote access with MFA, and a CIA-triad [build guide](https://github.com/iceman010-hub/homelab/blob/main/BUILD-GUIDE.md) so you can build your own |
| 🧰 **[Rescue & Forensics USB](https://github.com/iceman010-hub/rescue-forensics-usb)** | One-click Windows setup that builds a bootable rescue and forensics USB with Ventoy: 40+ free tools, every download checked against a pinned SHA256, a boot menu sorted by job (backup, disk wipe, hardware tests, forensics, OS install), and guides for Secure Boot and evidence handling |
| 🛰️ **[ZOS Cybersecurity Infrastructure Proposal](https://github.com/iceman010-hub/zos-cybersecurity-capstone)** | A 119-page security program: CSET assessment, a custom Zero Trust governance framework (AZTOF), five SANS-based policies, IR and continuity plans, and a $1.86M budget |
| 🤖 **Homelab ops automation** | A Proxmox node (BIOS-updated, least-privilege API user, temperature alerts) running a Discord ops bot, file sync, and scheduled jobs as unprivileged services, with 24 changes logged per NIST CM-3. The "Latest Lab Changes" list above comes from it |

---

### 🧱 How I Work

- 🔨 **Build**: segmented networks, a layered SOC (edge IDS → Security Onion → Wazuh), and identity-based remote access with MFA.
- 📝 **Document**: written so someone else could run it, from a 119-page security program to a step-by-step lab build guide.
- ✅ **Maintain**: close weaknesses as I find them. When my VPN turned out to be key-only, I replaced it with self-hosted NetBird and MFA.
- 🎯 **Security+ foundation**: both featured projects are mapped to the CompTIA Security+ (SY0-701) domains.

---

### 🔭 Future Vision

I'm moving from keeping systems running to keeping them safe. Next up:

- 🎯 Turn my lab attacks into **tested detections**: every rule proven by an attack I ran myself.
- 🤖 Use **automation that stays human-approved**: it gathers, sorts, and alerts, and a person makes the call.
- 📈 Grow into **detection engineering and identity security**, building on the Entra ID and Intune work I do every day.

---

### 🎓 Certifications

| Status | Certification |
|---|---|
| ✅ | **CompTIA A+** |
| ✅ | **Google Cybersecurity Professional Certificate** (Dec 2026) |
| ✅ | **Red Hat System Administration II (RH134)**, completed via Red Hat Academy |
| 📚 | **CompTIA Security+**, in progress |
| 📚 | **HTB Certified Defensive Security Analyst (CDSA)**, in progress |

---

<details open>
<summary><b>🧰 Tools & Stack</b> (click to expand)</summary>

<br>

**🛡️ Defend:**
![Security Onion](https://img.shields.io/badge/Security%20Onion-7B2D8E?style=flat-square)
![Wazuh](https://img.shields.io/badge/Wazuh-3D8FC6?style=flat-square)
![Suricata](https://img.shields.io/badge/Suricata-DD2E44?style=flat-square)
![Zeek](https://img.shields.io/badge/Zeek-3A6EA5?style=flat-square)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat-square&logo=elastic&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-B31B1B?style=flat-square)
![Google SecOps (Chronicle)](https://img.shields.io/badge/Google%20SecOps%20%28Chronicle%29-4285F4?style=flat-square&logo=google&logoColor=white)
![Velociraptor](https://img.shields.io/badge/Velociraptor-4B5563?style=flat-square)
![FTK Imager](https://img.shields.io/badge/FTK%20Imager-0F4C81?style=flat-square)
![Microsoft Defender](https://img.shields.io/badge/Microsoft%20Defender-0078D4?style=flat-square)
![Huntress MDR](https://img.shields.io/badge/Huntress%20MDR-2E7D32?style=flat-square)
![KnowBe4](https://img.shields.io/badge/KnowBe4-F26722?style=flat-square)
![Canarytokens](https://img.shields.io/badge/Canarytokens-F5A623?style=flat-square)

**⚔️ Test:**
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Parrot OS](https://img.shields.io/badge/Parrot%20OS-15E0ED?style=flat-square&logo=parrotsecurity&logoColor=black)

**🖥️ Infrastructure:**
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=flat-square)
![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![RHEL](https://img.shields.io/badge/RHEL-EE0000?style=flat-square&logo=redhat&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat-square&logo=pi-hole&logoColor=white)
![Ventoy](https://img.shields.io/badge/Ventoy-2E86C1?style=flat-square)
![Ubiquiti UniFi](https://img.shields.io/badge/Ubiquiti%20UniFi-0559C9?style=flat-square&logo=ubiquiti&logoColor=white)
![Alta Labs](https://img.shields.io/badge/Alta%20Labs-1F2937?style=flat-square)

**🪪 Identity & admin:**
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat-square)
![Microsoft Intune](https://img.shields.io/badge/Microsoft%20Intune-0078D4?style=flat-square)
![Microsoft 365 Admin](https://img.shields.io/badge/Microsoft%20365%20Admin-D83B01?style=flat-square)
![Jira Admin](https://img.shields.io/badge/Jira%20Admin-0052CC?style=flat-square&logo=jira&logoColor=white)
![Slack Admin](https://img.shields.io/badge/Slack%20Admin-4A154B?style=flat-square)
![Datto RMM](https://img.shields.io/badge/Datto%20RMM-199ED9?style=flat-square)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)

**⚙️ Automation:**
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Microsoft Graph API](https://img.shields.io/badge/Microsoft%20Graph%20API-0078D4?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**📋 GRC & compliance:**
![NIST CSF 2.0](https://img.shields.io/badge/NIST%20CSF%202.0-1E4E8C?style=flat-square)
![CISA CSET](https://img.shields.io/badge/CISA%20CSET-005288?style=flat-square)
![CMMC 2.0](https://img.shields.io/badge/CMMC%202.0-1E4E8C?style=flat-square)
![NIST SP 800-171](https://img.shields.io/badge/NIST%20SP%20800--171-1E4E8C?style=flat-square)

</details>

---

### 📫 Connect

- 💼 [LinkedIn](https://www.linkedin.com/in/noevalencia)
- 📂 Find my work in the repos below

<div align="center">

> *"Things move at the speed of trust"*

</div>
