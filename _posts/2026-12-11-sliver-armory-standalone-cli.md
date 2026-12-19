---
title: "Sliver — Standalone armory CLI Subcommand & Unattended Flags (PR #2456)"
date: 2026-12-11
categories: [Open Source Contributions, Sliver]
tags: [open-source, sliver, golang, c2, cli, armory, red-team]
description: Added standalone CLI support and -y/--yes unattended flags for installing and updating Sliver armory packages without opening the interactive console.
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

Previously, installing or updating Sliver `armory` packages required launching the interactive `sliver-client` console and confirming prompts manually. This made it difficult to automate Sliver setup in scripts, Dockerfiles, Ansible playbooks, or attack boxes.

This contribution lets operators run `armory` commands directly from the normal terminal and install or update packages automatically without manual prompts.

---

## What Was Changed

### 1. Standalone `sliver-client armory` Command
- **Files:** `client/cli/armory.go`, `client/cli/cli.go`
- Exposed `armory` directly on `sliver-client` so commands like `install`, `update`, `search`, `info`, `add`, `rm`, and `refresh` work straight from the OS shell without opening the Sliver console or connecting to a teamserver.

### 2. Unattended `-y` / `--yes` & Multi-Package Install
- **Files:** `client/command/armory/commands.go`, `client/command/armory/install.go`, `client/command/armory/update.go`
- **Install multiple packages at once:** Updated `armory install` to accept multiple package or bundle names in a single command instead of just one.
- **Skip confirmation prompts (`-y` / `--yes`):** Added `-y` / `--yes` to `armory install` and `armory update` so automated scripts don't get stuck waiting on interactive prompts or TUI screens.
- **Safe failure on ambiguity:** In non-interactive mode, if no package is given or if multiple armories provide the same package name, the command fails cleanly with a clear error message instead of hanging.

### 3. Unit Tests
- **Files:** `client/cli/armory_test.go`, `client/command/armory/install_test.go`
- Added unit tests for the new CLI command, multi-package installs, `-y` / `--yes` flags, and error handling when package names conflict.

---

## Example Usage

```bash
# Install multiple armory packages directly from the terminal without prompts
sliver-client armory install -y rubeus seatbelt

# Update all installed armory packages automatically
sliver-client armory update -y
```
