---
title: "Real-World Guide: Authenticated Vulnerability Assessment Across Firewalls & Restricted Networks"
date: 2026-11-27
categories: [Field Notes, VAPT]
tags: [vapt, authenticated-scan, firewall, vulnerability-assessment, nessus, red-team]
description: A practical methodology and operational checklist for performing authenticated vulnerability scans across enterprise firewalls, IDS/IPS, and segmented zones.
---

## 🎯 Introduction

In enterprise security assessments, an **Unauthenticated Scan** (external port scan and banner grab) only reveals the surface of an organization's exposure. To accurately assess security posture, identify missing patches, detect outdated software libraries, and uncover insecure local configurations, organizations rely on **Authenticated (Credentialed) Vulnerability Assessments (VA)**.

However, in real-world corporate environments, scanning across segmented network zones, internal firewalls (Palo Alto, Fortinet, Check Point), and strict endpoint host firewalls often results in scan timeouts, blocked RPC connections, and credential authentication failures.

This field note outlines the end-to-end methodology, firewall requirements, host prerequisites, and troubleshooting techniques for conducting smooth authenticated vulnerability scans.

---

## 🧱 Enterprise Firewall Challenges & Architecture

When running centralized vulnerability scanners (e.g., Tenable Nessus, Qualys Cloud Agent/Scanner, Rapid7 Nexpose/InsightVM), scanners typically sit in a dedicated Management or Security DMZ.

```text
[ Scanner Appliance (10.10.50.10) ]
              │
    [ Internal Enterprise Firewall ]  <--- State drops, DPI, RPC inspection
              │
    ┌─────────┴─────────┐
    ▼                   ▼
[ Server Zone ]    [ User / Workstation Zone ]
(Windows/Linux)     (Strict Host Firewalls / UAC)
```

### 1. The Dynamic RPC Port Challenge
For Windows targets, scanners use **MSRPC (Microsoft Remote Procedure Call)** to query system information, installed patches, and the registry.

* **Initial Connection:** Port `TCP 135` (RPC Endpoint Mapper).
* **Secondary Connection:** The Endpoint Mapper assigns a dynamic, ephemeral high port in the range `TCP 49152 - 65535` (Windows Server 2008+ / Windows Vista+).
* **Firewall Failure Mode:** If the intermediate firewall allows port 135 but blocks high ephemeral ports, the scanner cannot establish the secondary connection, leading to scan timeouts and failed credential checks.

#### Solutions:
1. **Enable RPC Inspection / ALG:** Enterprise firewalls (e.g., Palo Alto Networks App-ID `ms-rpc`, Fortinet MSRPC helper) dynamically track the RPC Endpoint Mapper session and open the negotiated high port pinhole automatically.
2. **Restrict Windows RPC Ephemeral Port Range:** If network policy forbids wide port ranges, pin Windows RPC to a specific static port range via registry:
   ```powershell
   # Restrict RPC dynamic ports to 50000-50100
   reg add HKLM\SOFTWARE\Microsoft\Rpc\Internet /v Ports /t REG_MULTI_SZ /d "50000-50100" /f
   reg add HKLM\SOFTWARE\Microsoft\Rpc\Internet /v PortsInternetAvailable /t REG_SZ /d "Y" /f
   reg add HKLM\SOFTWARE\Microsoft\Rpc\Internet /v UseInternetPorts /t REG_SZ /d "Y" /f
   ```

### 2. Required Firewall Rules (Matrix)

| Source | Destination | Protocol / Ports | Purpose |
| :--- | :--- | :--- | :--- |
| **Scanner IP** | Target Subnets | `TCP 445` | SMB File & Printer Sharing (Admin shares `ADMIN$`, `C$`) |
| **Scanner IP** | Target Subnets | `TCP 135` | RPC Endpoint Mapper |
| **Scanner IP** | Target Subnets | `TCP 49152-65535` | RPC Dynamic Ephemeral Ports |
| **Scanner IP** | Target Subnets | `TCP 5985 / 5986` | WinRM (Alternative/modern credentialed audit) |
| **Scanner IP** | Target Subnets | `TCP 22` | SSH (Linux / Unix Targets) |
| **Scanner IP** | Target Subnets | `TCP 161 (UDP)` | SNMP Queries (Network devices, printers) |

> ⚠️ **Firewall Tip:** Ensure SYN Flood protections and TCP session rate limiting on firewalls do not throttle the scanner IP during intensive discovery scans.

---

## 💻 Windows Host Prerequisites

### 1. Remote UAC (LocalAccountTokenFilterPolicy)
By default, Windows User Account Control (UAC) strips administrative tokens for local accounts connecting over the network (e.g., via SMB or WMI), granting only standard user privileges even if the user is in the `Administrators` group.

* For **Domain Accounts** (`DOMAIN\ScannerAdmin`), domain admin or delegated admin rights bypass this restriction automatically.
* For **Local Accounts** (`.\LocalAdmin`), UAC remote filtering must be disabled on the target:
  ```powershell
  # Disable UAC remote restriction for local admin accounts
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f
  ```

### 2. Enable Remote Registry Service
The scanner inspects installed software versions and patch hotfixes via the Windows Registry remotely.

```powershell
# Set RemoteRegistry service to Automatic and start it
Set-Service -Name RemoteRegistry -StartupType Automatic
Start-Service -Name RemoteRegistry
```

### 3. File & Printer Sharing (SMB)
Verify that SMBv2/v3 is enabled and not blocked by the Windows Defender Firewall:
```powershell
# Enable File and Printer Sharing rule group in Windows Firewall
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
```

---

## 🐧 Linux / Unix Host Prerequisites

### 1. Dedicated Scanner User & SSH Key
Create a dedicated user for scanning rather than sharing generic root credentials:

```bash
# Add scan user
sudo useradd -m -s /bin/bash scanner_user

# Add authorized SSH public key
sudo mkdir -p /home/scanner_user/.ssh
sudo chmod 700 /home/scanner_user/.ssh
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5... scanner_key" | sudo tee /home/scanner_user/.ssh/authorized_keys
sudo chmod 600 /home/scanner_user/.ssh/authorized_keys
sudo chown -R scanner_user:scanner_user /home/scanner_user/.ssh
```

### 2. Sudoers Configuration Without TTY
Vulnerability scanners execute commands in non-interactive batch sessions. If `requiretty` is enabled, the scan will fail:

```bash
# Place inside /etc/sudoers.d/scanner
echo "scanner_user ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/scanner
echo "Defaults:scanner_user !requiretty" | sudo tee -a /etc/sudoers.d/scanner
sudo chmod 440 /etc/sudoers.d/scanner
```

---

## 🔍 Verification & Scan Execution Workflow

```mermaid
flowchart LR
    A["1. Pre-Check (Port Reachability)"] --> B["2. Single Target Auth Test"]
    B --> C["3. Full Subnet Scan"]
    C --> D["4. Verify Plugin 19506 / Auth Success"]
```

### Step 1: Pre-Check Network Connectivity
Before launching a full-scale scan, verify basic port accessibility from the scanner host:

```powershell
# Windows PowerShell test
Test-NetConnection -ComputerName 192.168.10.50 -Port 445
Test-NetConnection -ComputerName 192.168.10.50 -Port 135

# Linux bash test
nc -zvw3 192.168.10.50 22
nc -zvw3 192.168.10.50 445
```

### Step 2: Validate Credential Success in Nessus
In Tenable Nessus, always check the following informational plugins to verify authenticated access succeeded:

* **Plugin ID 19506 (Nessus Scan Information):** Check the field:
  * `Credentialed checks : yes`
* **Plugin ID 21745 (Authentication Failure - Local Checks Not Run):** If this plugin appears, authentication failed or access was denied.
* **Plugin ID 10394 (Microsoft Windows SMB Log In Possible):** Confirms SMB credentials succeeded.
* **Plugin ID 24269 (Windows Management Instrumentation (WMI) Available):** Confirms WMI is accessible.

---

## 🛠️ Common Troubleshooting Guide

| Issue / Symptom | Root Cause | Solution |
| :--- | :--- | :--- |
| **Nessus Plugin 21745 Triggered** | Incorrect password, disabled account, or expired domain credentials | Verify credentials with `net use \\target\ipc$ /u:user pass` |
| **SMB Login OK, Local Checks Fail** | UAC remote token filtering or `RemoteRegistry` stopped | Set `LocalAccountTokenFilterPolicy = 1` and start `RemoteRegistry` |
| **Connection Timeouts on Windows** | Dynamic RPC ports blocked by intermediate firewall | Configure RPC Inspection on firewall or restrict RPC port range |
| **Linux SSH Auth Fails** | `requiretty` enforced in sudoers or Root SSH disabled | Add `Defaults:user !requiretty` in `/etc/sudoers.d/` |
| **False Positives on Inactive Ports** | Firewall proxying SYN packets (SYN-proxy / fake ACKs) | Disable firewall TCP interception for the scanner IP |

---

## 🎯 Summary

Authenticated vulnerability assessments are essential for accurate vulnerability prioritization and risk management. By ensuring proper firewall rules (especially for dynamic RPC), configuring remote registry and UAC token policies on Windows, and establishing non-interactive sudo access on Linux, security teams can conduct seamless, high-fidelity security audits without disrupting operations.
