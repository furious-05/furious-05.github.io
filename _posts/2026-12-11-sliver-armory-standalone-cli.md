---
title: "Sliver — Standalone Armory CLI & Unattended Automation (PR #2456)"
date: 2026-12-11
categories: [Open Source Contributions, Sliver]
tags: [open-source, sliver, golang, c2, cli, armory, red-team]
description: Added standalone terminal access and unattended -y/--yes flags to Sliver's armory package manager so operators can install and update tools automatically.
image:
  path: /assets/OpenSource/sliver-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Sliver C2 ([BishopFox/sliver](https://github.com/BishopFox/sliver)) |
| **Pull Request** | [BishopFox/sliver#2456](https://github.com/BishopFox/sliver/pull/2456) |
| **Closes Issue** | [BishopFox/sliver#880](https://github.com/BishopFox/sliver/issues/880) |
| **Status** | Merged |

---

## Problem Solved

Sliver includes **Armory**, a built-in package manager for installing red team tools and extensions (such as `rubeus`, `seatbelt`, and other BOFs/extensions). Previously, operators had to open the interactive `sliver-client` console, install tools one at a time, and manually confirm prompts. This made it difficult to automate attack-box setup in scripts, Dockerfiles, or Ansible playbooks.

This contribution allows operators to manage Armory packages directly from their regular terminal and run installs or updates completely hands-free.

---

## What Was Added

**Updated Areas:** `client/cli/` and `client/command/armory/` (including unit tests)

### 1. Run `armory` Directly From the Terminal
- Added `sliver-client armory` as a standalone command that works straight from the OS shell.
- Supports all regular Armory actions (`install`, `update`, `search`, `info`, `add`, `rm`, `refresh`) without needing to launch the interactive Sliver console or connect to a teamserver.

### 2. Install Multiple Packages in One Command
- Extended `armory install` so operators can install multiple tools or bundles in a single line instead of running separate commands for each package.

### 3. Hands-Free Automation (`-y` / `--yes`)
- Added `-y` / `--yes` flags to both `armory install` and `armory update`.
- Automatically accepts overwrite and update confirmations so setup scripts never pause waiting for manual input.

### 4. Safe Error Handling & Automated Tests
- If `-y` / `--yes` is used with no package names, or if two different armories provide the same tool name, the command exits cleanly with a clear error message instead of freezing on a selection menu.
- Added unit tests covering the new CLI command, multi-package installs, `-y` / `--yes` behavior, and conflict handling.

---

## Example Usage

```bash
# Install multiple tools directly from the terminal with no prompts
sliver-client armory install -y rubeus seatbelt

# Update all installed armory packages automatically
sliver-client armory update -y
```

---

## Key Benefits

- **Automation Ready:** Works smoothly inside Dockerfiles, Ansible playbooks, CI pipelines, and fresh red team VMs.
- **No Teamserver Required:** Operators can pre-install and update packages locally before starting an engagement.
- **No Hanging Scripts:** Clear, fast errors replace interactive menus whenever input is missing or ambiguous.
