---
layout: page
title: Field Notes
icon: fas fa-book-open
order: 4
---

# 📖 Operational Field Notes & Playbooks

Welcome to my personal cybersecurity field notes repository. This section documents real-world methodologies, commands, cheatsheets, and operational workflows gathered during live engagements across **Vulnerability Assessment & Penetration Testing (VAPT)**, **Compromise Assessment (CA)**, and **Digital Forensics & Incident Response (DFIR)**.

---

## 🎯 Quick Navigation

| Area | Focus Areas | Key Playbooks |
| :--- | :--- | :--- |
| [🛡️ **VAPT**](#-vulnerability-assessment--penetration-testing-vapt) | Network, Host, Web & API VAPT | Authenticated VA, Web & API Pentesting, Firewall Traversal |
| [🕵️‍♂️ **Compromise Assessment**](#-compromise-assessment-ca) | Proactive Threat Hunting & Triage | Persistence Audits, LOLBins, Lateral Movement Detection |
| [🚨 **DFIR**](#-digital-forensics--incident-response-dfir) | Forensics & Incident Handling | Evidence Triage, Memory Analysis, Windows Artifacts |
| [📝 **How to Add Notes**](#-how-to-add-new-notes) | Contribution & Setup | Markdown structure & category guide |

---

## 🛡️ Vulnerability Assessment & Penetration Testing (VAPT)

### 📌 Authenticated Vulnerability Assessment (VA) Overview
Authenticated (credentialed) vulnerability scanning provides deep internal visibility into target systems, patch levels, software inventory, and insecure configurations that remote, unauthenticated port scans simply cannot see.

#### 1. Firewall & Network Traversal Requirements
When the vulnerability scanner (e.g., Tenable Nessus, Qualys, Rapid7 InsightVM) resides in a separate network zone, firewalls and IDS/IPS can break authenticated scanning:

* **Scanner IP Whitelisting:** Request bidirectional or scanner-to-target allow rules for the scanner appliance/agent IP. Ensure stateful inspection or deep packet inspection (DPI) does not tear down long-lived TCP sessions.
* **Windows Target Ports:**
  * `TCP 445` (SMB) — Required for accessing admin shares (`IPC$`, `ADMIN$`, `C$`) and registry.
  * `TCP 135` (RPC Endpoint Mapper) + **Dynamic RPC Ports (`TCP 49152-65535`)**.
  * `TCP 5985` (HTTP) / `5986` (HTTPS) — For WinRM-based auditing.
* **Linux Target Ports:**
  * `TCP 22` (SSH) — For remote shell execution and package checks.

#### 2. Windows Host Requirements (Credentialed Scan Checklist)
* **Domain-Joined / Domain Controller:** Use a **Domain Administrator** account and specify the domain name in Nessus.
* **Standalone (Workgroup) Server:** Use a **local administrator** account capable of accessing `\\<server-ip>\ADMIN$` over SMB.
* **Required Ports:** `TCP 135`, `TCP 139`, `TCP 445`, and dynamic RPC ports (`TCP 49152-65535`).

#### 3. Linux Host Preparation
* Prefer SSH Key Authentication (`ed25519` or `rsa-4096`) over passwords.
* Grant sudo access for commands required to inspect package versions without interactive TTY prompt:
  ```bash
  # /etc/sudoers.d/va-scanner
  va-scanner ALL=(ALL) NOPASSWD: ALL
  Defaults:va-scanner !requiretty
  ```

---

## 🕵️‍♂️ Compromise Assessment (CA)

### 📌 Core Hypothesis & Triage Scope
A Compromise Assessment determines whether an organization's network has been breached, whether an active adversary is currently residing inside, or whether historical unauthorized persistence remains undetected.

### 🔍 Hunting Checkpoints

#### 1. Persistence Mechanisms
* **Scheduled Tasks:** Look for recently registered tasks or tasks calling script engines (`powershell.exe`, `wscript.exe`, `mshta.exe`, `cmd.exe`):
  ```powershell
  Get-ScheduledTask | Where-Object { $_.TaskPath -notmatch "Microsoft|Windows" } | Select-Object TaskName, TaskPath, State
  ```
* **Auto-Start Registry Keys:**
  * `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` / `RunOnce`
  * `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` / `RunOnce`
  * Startup folders (`shell:startup` and `shell:common startup`)
* **New Windows Services (Event ID 7045):** Check for unusual service binaries or services executing from `C:\Users\`, `C:\ProgramData\`, or `C:\Temp\`.

#### 2. Account & Privilege Audits
* Newly created domain or local administrators (Event IDs `4720`, `4728`, `4732`).
* Dormant or disabled accounts showing recent successful authentications (`4624` Type 2 or Type 10).
* Kerberoastable SPNs on highly privileged service accounts.

#### 3. Living-off-the-Land (LOLBins) & Suspicious Processes
* Command execution spawned by unexpected parents:
  * `w3wp.exe` -> `cmd.exe` / `powershell.exe` (Web shell indicator)
  * `sqlservr.exe` -> `cmd.exe` (xp_cmdshell abuse)
  * `winword.exe` / `excel.exe` -> `cmd.exe` / `powershell.exe` (Malicious document)
* Encoded PowerShell commands:
  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-PowerShell/Operational'; Id=4104} -MaxEvents 50
  ```

---

## 🚨 Digital Forensics & Incident Response (DFIR)

### 📌 Evidence Triage & Order of Volatility
Follow the RFC 3227 order of volatility during live response:
1. **Volatile Memory (RAM):** Memory dump via `DumpIt`, `WinPmem`, or FTK Imager Lite.
2. **Network State:** Active connections, listening sockets, routing tables (`netstat -ano`, `Get-NetTCPConnection`).
3. **Running Processes:** Process tree, loaded DLLs, command lines (`Get-Process`, `wmic process get CommandLine`).
4. **Disk Artifacts:** Prefetch, Shimcache, Amcache, MFT, Event Logs (`.evtx`).

### 🛠️ Key Windows Forensics Artifacts

| Artifact | Location | Forensic Value |
| :--- | :--- | :--- |
| **Prefetch** | `C:\Windows\Prefetch\*.pf` | Proves binary execution, execution timestamp, file count |
| **Shimcache** | `SYSTEM` Registry Hive (`AppCompatCache`) | Path, file size, last modified timestamp of executables |
| **Amcache** | `C:\Windows\appcompat\Programs\Amcache.hve` | SHA-1 file hashes, install timestamps, execution evidence |
| **UserAssist** | `NTUSER.DAT` (ROT13 encoded) | GUI application execution count and last launch time |
| **Shellbags** | `UsrClass.dat` | Proves user opened and browsed specific folders, including on USB/network drives |
| **Security Event Log** | `C:\Windows\System32\winevt\Logs\Security.evtx` | Authentication logs (`4624`), failed logons (`4625`), privilege elevation (`4672`) |

---

## 📚 Deep-Dive Articles & Guides

Check out in-depth walkthroughs and writeups in these categories:

* 📄 **[Nessus Authenticated VA Scanning — Field Notes](/posts/nessus-authenticated-va-scanning/)** — Practical notes for setting up authenticated Nessus scans across Linux, Windows, Firewalls, Routers, and Databases.
* 📄 **[API Security Testing — Field Notes](/posts/api-security-testing-field-notes/)** — Real-world API pentesting methodology covering environment parity, multi-account IDOR/RBAC testing, endpoint purpose analysis, and OWASP API checks.
* 📄 **[Web Application Pentesting — Field Notes](/posts/web-application-pentesting-field-notes/)** — Layered loop methodology for web app pentesting covering safe replica setup, unauthenticated discovery, privilege escalation loops, and RCE testing.
* 📄 **[Active Directory Pentesting — Field Notes](/posts/active-directory-pentesting-field-notes/)** — Production-safe AD pentesting methodology covering lockout-safe testing, non-destructive verification, misconfigurations vs. CVEs, and binary-free collection from Linux.

---

## 📝 How to Add New Notes

To add a new technical note or deep-dive post that appears automatically under this section:

1. Create a new markdown file in `_posts/` with the format `YYYY-MM-DD-title.md`.
2. Include the following frontmatter:
   ```yaml
   ---
   title: "Your Note Title"
   date: YYYY-MM-DD
   categories: [Field Notes, VAPT] # or [Field Notes, DFIR], [Field Notes, Compromise Assessment]
   tags: [vapt, firewall, active-directory, incident-response]
   ---
   ```
3. Push to `main` — GitHub Actions will automatically rebuild and deploy your site!
