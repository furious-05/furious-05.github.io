---
title: "Sliver — Standalone armory CLI Subcommand & Unattended Flags (PR #2456)"
date: 2026-12-11
categories: [Open Source Contributions, Sliver]
tags: [open-source, sliver, golang, c2, cli, armory, red-team]
description: Added standalone CLI access and unattended automation flags (-y/--yes, multi-package install) for Sliver's armory package manager in BishopFox/sliver#2456.
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Sliver C2 ([BishopFox/sliver](https://github.com/BishopFox/sliver)) |
| **Pull Request** | [BishopFox/sliver#2456](https://github.com/BishopFox/sliver/pull/2456) |
| **Closes Issue** | [BishopFox/sliver#880](https://github.com/BishopFox/sliver/issues/880) |
| **Status** | Merged (`Dec 11, 2026`) |
| **Diff** | 7 files changed (`+225 / -71`) |

---

## Summary

Added standalone CLI access and unattended automation flags (`-y` / `--yes` and multi-package installation) for `armory` so operators and provisioning workflows (Ansible, Dockerfiles, attack boxes, CI pipelines) can install and update Sliver armory packages directly from the OS shell without starting an interactive console or connecting to a teamserver.

---

## Key Changes

### 1. Standalone `sliver-client armory` CLI Subcommand
- **Files:** `client/cli/armory.go`, `client/cli/cli.go`
- Registered `armory` directly on `sliver-client`'s root command (reusing `armory.Commands(con)` with `GroupID` cleared), allowing all armory operations (`install`, `update`, `search`, `info`, `add`, `rm`, `refresh`, etc.) to run directly from the shell.

### 2. Unattended `-y` / `--yes` & Multi-Package Support
- **Files:** `client/command/armory/commands.go`, `client/command/armory/install.go`, `client/command/armory/update.go`
- Updated `armory install` from `cobra.RangeArgs(0, 1)` to `cobra.ArbitraryArgs` so multiple packages or bundles can be installed in one command.
- Added `-y` / `--yes` to `armory install`: skips overwrite prompts and the `all` TUI confirmation (`forms.Confirm`), and fails fast with an explicit error before refreshing remote indexes if passed with zero package arguments.
- Propagated non-interactive mode into package, dependency, and bundle resolution (`resolvePackageForCommand` / `buildInstallListWithOptions`) so ambiguous multi-armory command matches fail with a `--armory` disambiguation error instead of hanging on `forms.Select`.
- Added `-y` / `--yes` to `armory update`: automatically applies all available updates instead of blocking on `forms.ArmoryUpdateForm`.

### 3. Unit Tests
- **Files:** `client/cli/armory_test.go`, `client/command/armory/install_test.go`
- Added unit tests covering root CLI wiring, multi-argument `install` validation, `-y` / `--yes` flags on `install` and `update`, and non-interactive ambiguity rejection.

---

## Example Usage

```bash
# Install multiple armory packages unattended from the OS shell
sliver-client armory install -y rubeus seatbelt

# Update all installed armory packages unattended
sliver-client armory update -y
```
