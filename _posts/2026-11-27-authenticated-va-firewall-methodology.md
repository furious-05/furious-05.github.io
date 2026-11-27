---
title: "Nessus Authenticated VA Scanning — Field Notes"
date: 2026-11-27
categories: [Field Notes, VAPT]
tags: [vapt, authenticated-scan, nessus, vulnerability-assessment, linux, windows, firewall, router, database]
description: Practical field notes for setting up authenticated Nessus scans across Linux, Windows, Firewalls, Routers, and Databases. Based on real-world engagement experience covering 200+ devices.
---

## Overview

An **authenticated (credentialed) Nessus scan** goes far deeper than a port scan. It logs into the target using provided credentials and executes local checks — inspecting patch levels, software inventory, registry settings, and configurations that are simply invisible from the network.

The key rule across all asset types:

> **If the `Auth Type` column in the Nessus progress bar shows `Fail` — do not stop there.** For databases especially, that column is not the final word. Always verify authentication by looking up the asset-specific plugin ID in the scan results.

---

## 1. Linux & Unix Servers

### Credential Type in Nessus
**SSH** — Select `SSH` as the credential type.

### Account Requirements
- Any standard user account is fine — **root is not required** to authenticate.
- However, for **complete and accurate results** (package checks, file permission audits, full configuration review), the account should have sudo/root-level access, or you will get partial results.
- Use either **username + password** or **SSH private key** (key-based is recommended).

### Port Requirements

| Port | Protocol | Required? |
| :--- | :--- | :--- |
| **22** (or custom SSH port, e.g., `2233`, `2222`) | TCP | ✅ Yes — reachable from scanner |

> **If SSH is running on a non-standard port** (like `2233` or `2222`), confirm the exact port with the IT team and configure it in the Nessus credential settings accordingly.

### Connectivity Check

```bash
# From Linux scanner
nc -zvw3 <target-ip> 22

# Or test with SSH directly
ssh username@<target-ip> -p 22
```

### Verify Authentication Succeeded

After the scan, check **Plugin ID 19506 (Nessus Scan Information)**. The output should contain:

```
Credentialed checks : yes, as 'username' via ssh
```

**Other relevant plugins:**
- **Plugin 141118** — Valid Credentials Provided (SSH login succeeded)
- **Plugin 102094 / 102095** — Triggered if Nessus used sudo/privilege escalation

---

## 2. Windows Servers

### Credential Type in Nessus
**Windows** — Select `Windows` as the credential type.

### Two Cases

#### Case 1 — Domain Joined Server or Domain Controller

- Use a **Domain Administrator account**.
- For **Domain Controllers specifically**, a Domain Admin is mandatory — there are no local accounts on a DC to use as an alternative.
- In Nessus, enter the **domain name** in the domain field along with the credentials.

#### Case 2 — Standalone (Workgroup) Windows Server

- Use a **local administrator account** — a user with full local admin privileges.
- Quick check: the account must be able to access `\\<server-ip>\ADMIN$` over SMB.
- **If using a local account**, you must disable Windows UAC remote token filtering on the target:

```powershell
# Run on the target server — allows local admin full token over network
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f
```

- In Nessus, leave the domain field blank for standalone servers.

### Port Requirements

| Port | Protocol | Required? |
| :--- | :--- | :--- |
| **135** | TCP | ✅ Yes — RPC Endpoint Mapper (required for WMI) |
| **139** | TCP | ✅ Yes — NetBIOS Session (legacy SMB fallback) |
| **445** | TCP | ✅ Yes — Primary SMB port (authentication + registry access) |
| **49152–65535** | TCP (Dynamic) | ✅ Yes — RPC dynamic ports used by WMI after port 135 handshake |

> **Important:** Port 135 initiates the RPC session, but WMI then negotiates a **random high port (49152–65535)**. If your intermediate firewall blocks this range, the SMB login may succeed but WMI-based checks will fail. Enable RPC inspection on the firewall or pin the RPC dynamic port range.

### Connectivity Check

```powershell
# Run from the scanning machine
Test-NetConnection -ComputerName <target-ip> -Port 135
Test-NetConnection -ComputerName <target-ip> -Port 139
Test-NetConnection -ComputerName <target-ip> -Port 445
```

All three should return `TcpTestSucceeded : True`.

### Additional Host Requirements

- **Remote Registry service** must be running on the target:
  ```powershell
  # On the target server
  Set-Service -Name RemoteRegistry -StartupType Automatic
  Start-Service -Name RemoteRegistry
  ```
- **File and Printer Sharing** (SMB) must be allowed through Windows Firewall:
  ```powershell
  Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
  ```

### Verify Authentication Succeeded

| Plugin ID | Name | What It Means |
| :--- | :--- | :--- |
| **19506** | Nessus Scan Information | Check for `Credentialed checks : yes` |
| **10394** | SMB Log In Possible | SMB credentials accepted |
| **10400** | SMB Registry Remotely Accessible | Full registry access — deep scan confirmed |
| **24269** | WMI Available | WMI checks are running successfully |
| **24786** | Scan Not Performed with Admin Privileges | ⚠️ Login worked but account lacks admin rights |
| **21745** | OS Security Patch Assessment Failed | ❌ Authentication failed entirely |

---

## 3. Firewalls (Cisco ASA, Palo Alto, FortiGate)

### Credential Type in Nessus
**SSH** — Firewalls are treated very similarly to Linux from a Nessus credential perspective.

### Account Requirements
- SSH access with an **admin-level account** is required.
- A standard read-only user will result in incomplete checks — many configuration commands require elevated privilege.
- **Cisco ASA:** Account must be privilege level 15 (or use an enable password).
- **Palo Alto:** Admin account with read access to configuration and operational commands.
- **FortiGate:** Admin account with `super_admin` profile or equivalent.

### Port Requirements

| Port | Protocol | Required? |
| :--- | :--- | :--- |
| **22** (or custom SSH management port) | TCP | ✅ Yes — reachable from scanner |

> There must be no network-level blockage between the scanner and the firewall's management interface on port 22. Many firewalls only allow SSH from specific management subnets — ensure the scanner IP is whitelisted.

### Connectivity Check

```bash
# From scanner
nc -zvw3 <firewall-mgmt-ip> 22

# Or
ssh admin@<firewall-mgmt-ip>
```

### Verify Authentication Succeeded

- Check **Plugin 19506** for `Credentialed checks : yes`.
- **Plugin 141118** — Confirms valid SSH credentials were accepted.
- If compliance checks are configured, go to the **Compliance** tab in results — if all show `NOT RUN`, the account lacked sufficient privilege.

---

## 4. Routers & Network Devices

### Credential Type in Nessus
**SSH** (preferred) or **SNMP** (fallback)

### Option 1: SSH (Recommended)

If the router supports SSH CLI access, use SSH — it provides the richest scan results.

- Account should have **privilege level 15** (Cisco) or equivalent admin access.
- SSH must be reachable from the scanner on port 22 (or custom SSH port).

```bash
# Connectivity check
nc -zvw3 <router-ip> 22
ssh admin@<router-ip>
```

In Nessus: Use `SSH` credential type.

### Option 2: SNMP (When SSH Is Not Available)

If SSH CLI is not available, use SNMP as a fallback.

- **SNMPv2c:** Provide the read-only community string configured on the device.
- **SNMPv3:** Provide username, security level (`authPriv` or `authNoPriv`), and auth/privacy protocols (SHA/AES recommended).
- The device must allow SNMP queries from the scanner's IP — check access control lists (ACLs) on the device.

| Port | Protocol | Required? |
| :--- | :--- | :--- |
| **161** | UDP | ✅ Yes — SNMP |
| **22** | TCP | ✅ Yes — if using SSH |

> SNMP-based scans are less thorough than SSH-based scans. SNMP gives inventory and version data, but SSH allows Nessus to run direct configuration checks.

---

## 5. Databases

### How Database Scanning Works

Database scanning in Nessus works differently from OS scanning. Nessus connects to the **database service directly** using database credentials (not the OS account) and runs SQL-level checks.

**Important:** The **`Auth Type: Fail`** shown in the Nessus scan progress bar does **not** mean the database scan failed. The progress bar reflects OS-level authentication. For databases, **always check the specific plugin ID** in the scan results to determine if the database login was successful.

### Setup in Nessus

1. Add the target IP normally.
2. In **Credentials**, go to the database section and select the database type.
3. Provide:
   - **Database username and password**
   - **Database port** (e.g., 1521 for Oracle, 1433 for MSSQL)
   - **Instance name / SID** (where applicable)

### Port Requirements

| Database | Default Port | Protocol |
| :--- | :--- | :--- |
| **Oracle** | 1521 | TCP |
| **Microsoft SQL Server** | 1433 | TCP |
| **MySQL / MariaDB** | 3306 | TCP |
| **PostgreSQL** | 5432 | TCP |

The database port must be reachable from the scanner.

```bash
# Connectivity check
nc -zvw3 <db-server-ip> 1521   # Oracle
nc -zvw3 <db-server-ip> 1433   # SQL Server
```

Or on Windows:
```powershell
Test-NetConnection -ComputerName <db-server-ip> -Port 1433
Test-NetConnection -ComputerName <db-server-ip> -Port 1521
```

### Verify Authentication Succeeded (Plugin IDs)

**Do not rely on the progress bar for databases.** Search these Plugin IDs in the scan results:

| Database | Plugin ID | Plugin Name |
| :--- | :--- | :--- |
| **Oracle** | **91825** | Oracle DB Login Possible |
| **Microsoft SQL Server** | **91827** | Microsoft SQL Server Login Possible |

If the plugin appears with status **Info** in the results → database authentication succeeded.  
If the plugin is **absent** from the results → authentication failed — recheck credentials, port, and network access.

---

## Troubleshooting Quick Reference

### Step 1 — Verify Port Reachability First

Always confirm ports are open before investigating credentials.

**From Linux:**
```bash
nc -zvw3 <target-ip> <port>
```

**From Windows:**
```powershell
Test-NetConnection -ComputerName <target-ip> -Port <port>
```

**Install connectivity tools if not available:**
```bash
# Debian/Ubuntu
sudo apt install ncat netcat-openbsd

# RHEL/CentOS
sudo yum install nmap-ncat
```

```powershell
# Windows — install Nmap (includes ncat)
# Or use built-in PowerShell Test-NetConnection
```

### Step 2 — Credential Verification Checklist

| Asset Type | First Plugin to Check | Expected Result |
| :--- | :--- | :--- |
| Linux/Unix | **19506** | `Credentialed checks : yes, as 'user' via ssh` |
| Windows | **10394 + 10400** | Both present = full access confirmed |
| Firewall/Router | **19506** | `Credentialed checks : yes` |
| Oracle DB | **91825** | Plugin present in results |
| SQL Server | **91827** | Plugin present in results |

### Step 3 — Common Failures and Fixes

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Windows — Plugin 21745 triggered | Authentication failed | Verify credentials, check if account is locked/expired |
| Windows — SMB login OK but no registry data | UAC remote token filtering active | Set `LocalAccountTokenFilterPolicy = 1` |
| Windows — WMI checks empty | Dynamic RPC ports blocked on firewall | Allow TCP 49152–65535 from scanner, or enable RPC inspection |
| Windows — RemoteRegistry check fails | Service is stopped | Start `RemoteRegistry` service on target |
| Linux — Scan very slow or hangs | Shell `PS1` prompt is fewer than 4 characters | Set `PS1` to a 4+ character value in `.bashrc` |
| Linux — Partial results only | Non-privileged account without sudo | Add sudo access for the scan user |
| Firewall — All compliance checks `NOT RUN` | Account lacks admin privilege | Use admin-level account; for Cisco use privilege 15 |
| Database — Plugin 91825/91827 absent | DB port blocked or wrong credentials | Check port reachability and credential correctness |
| SNMP scan — No results | ACL on device blocking scanner IP | Whitelist scanner IP in device SNMP ACL |
