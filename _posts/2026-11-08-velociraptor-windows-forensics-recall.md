---
title: "Velociraptor — Windows.Forensics.Recall Artifact (PR #5130)"
date: 2026-11-08
categories: [Open Source Contributions, Velociraptor]
tags: [open-source, velociraptor, dfir, windows-forensics, windows-11, recall, vql]
description: Added the Windows.Forensics.Recall artifact to Velociraptor for discovering and parsing Windows 11 Copilot Recall databases, OCR text, and image snapshots.
image:
  path: /assets/OpenSource/velociraptor-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Velociraptor ([Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)) |
| **Pull Request** | [Velocidex/velociraptor#5130](https://github.com/Velocidex/velociraptor/pull/5130) |
| **Status** | Merged |

---

## Problem Solved

Windows 11 Copilot Recall stores local SQLite databases, indexed OCR text, and screen snapshots of user activity. During DFIR and compromise assessments, investigators need a safe and structured way to check if Recall data exists on a host, review captured window activity, and search OCR text for exposed credentials or sensitive activity.

This contribution adds the **`Windows.Forensics.Recall`** forensic artifact to Velociraptor so analysts can triage Windows 11 Recall data directly at scale.

---

## What Was Added

**Artifact File:** `artifacts/definitions/Windows/Forensics/Recall.yaml` (plus test fixtures and test cases under `artifacts/testdata/`)

### 1. `StorageValidation`
- Finds Recall SQLite database files (`ukg.db`) and transaction sidecars (`-wal`, `-shm`).
- Checks file headers to verify whether files are valid SQLite databases, sidecars, unknown formats, or inaccessible, and computes SHA-256 hashes.

### 2. `WindowCaptures`
- Verifies required SQLite tables exist before querying.
- Extracts captured window activity including window titles, capture IDs, foreground state, image tokens, and normalized timestamps.

### 3. `TextSearch`
- Searches the Recall OCR text index (`WindowCaptureTextIndex_content`).
- Supports regex searching to quickly hunt for sensitive keywords, tokens, or exposed credentials.

### 4. `ImageSnapshots`
- Lists snapshot files stored inside the `ImageStore` folder.
- Matches each image token back to its database record using a `User:Token` key to show the related window title and capture timestamp.
- Supports optional snapshot collection via `UploadImages` (kept **disabled by default** for privacy).

---

## Built-in Safeguards

- **Privacy First:** Screenshot uploads are disabled by default.
- **Controlled Scope:** Supports `MaxEntries` and date range filters to keep hunts fast and focused.
- **MITRE ATT&CK Context:** Mapped to **T1113** (Screen Capture) and **T1552** (Unsecured Credentials).
