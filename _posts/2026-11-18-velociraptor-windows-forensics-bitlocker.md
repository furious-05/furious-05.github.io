---
title: "Velociraptor — Windows.Forensics.BitLocker Artifact (PR #5145)"
date: 2026-11-18
categories: [Open Source Contributions, Velociraptor]
tags: [open-source, velociraptor, dfir, windows-forensics, bitlocker, ransomware, vql]
description: Added the Windows.Forensics.BitLocker artifact to Velociraptor for auditing BitLocker drive encryption status, Group Policies, and lifecycle security events.
image:
  path: /assets/OpenSource/velociraptor-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Velociraptor ([Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)) |
| **Pull Request** | [Velocidex/velociraptor#5145](https://github.com/Velocidex/velociraptor/pull/5145) |
| **Status** | Merged |

---

## Problem Solved

BitLocker is Windows' built-in full-disk encryption feature. During incident response, ransomware investigations, or security audits, analysts often need to confirm whether sensitive drives were actually encrypted at rest, check BitLocker policy configurations, and spot unauthorized attempts by attackers to disable BitLocker (`manage-bde -off`), remove key protectors, or decrypt drives before data theft or extortion.

This contribution adds the **`Windows.Forensics.BitLocker`** forensic artifact to Velociraptor so teams can triage BitLocker status, policies, and security events across endpoints at scale.

---

## What Was Added

**Artifact File:** `artifacts/definitions/Windows/Forensics/BitLocker.yaml`

### 1. `VolumeStatus`
- Queries Windows WMI (`Win32_EncryptableVolume`) for every disk volume on the host.
- Reports clear, human-readable details for each drive: drive letter, volume type (OS, Fixed, or Removable), encryption method (such as `XTS-AES 128/256` or `AES-128/256`), protection status (`On` / `Off`), and encryption or decryption progress.

### 2. `Policies`
- Reads BitLocker Group Policy and system configuration keys from the Windows Registry (`HKLM\SOFTWARE\Policies\Microsoft\FVE` and `HKLM\SYSTEM\CurrentControlSet\Control\BitLocker`).
- Helps analysts audit TPM/PIN requirements, recovery key escrow settings, and enforced encryption algorithms.

### 3. `ManagementEvents`
- Parses the `Microsoft-Windows-BitLocker` Windows Event Logs (`.evtx`) into a clean timeline with readable action labels.
- Tracks critical lifecycle events including protection enabled/disabled (`768` / `769`), encryption/decryption started and completed (`770`, `773`, `774`, `775`), volume lock/unlock (`778` / `779`), key protectors added/deleted (`784` / `785`), recovery key backup to AD/Entra ID (`813`), and recovery password unlocks (`845` / `852`).

---

## Built-in Safeguards & Filtering

- **Focused Hunts:** Supports filtering by drive letter (`DriveLetterRegex`), specific event IDs (`EventIdRegex`), and date range (`DateAfter` / `DateBefore`).
- **Locked File Support:** Uses Velociraptor's `auto` accessor so event logs can still be parsed via raw NTFS fallback if locked.
- **MITRE ATT&CK Context:** Mapped to **T1486** (Data Encrypted for Impact) and **T1552** (Unsecured Credentials).
