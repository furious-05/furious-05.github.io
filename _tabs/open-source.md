---
layout: page
title: Open Source
icon: fas fa-code-branch
order: 5
---

# Open Source Contributions

A log of my merged open-source contributions to security tools and frameworks. Each tool has its own section with individual entries documenting the problem solved, technical changes, and pull request links.

---

## Tools Overview

| Tool | Repository | Contributions |
| :--- | :--- | :--- |
| [**Sliver**](#sliver) | [BishopFox/sliver](https://github.com/BishopFox/sliver) | 1 merged PR |

---

## Sliver

> **Repository:** [BishopFox/sliver](https://github.com/BishopFox/sliver) — Open-source cross-platform adversary emulation & red team C2 framework.

### Standalone `armory` CLI Subcommand & Unattended Install/Update Flags

- **Pull Request:** [BishopFox/sliver#2456](https://github.com/BishopFox/sliver/pull/2456)
- **Closes Issue:** [BishopFox/sliver#880](https://github.com/BishopFox/sliver/issues/880)
- **Status:** Merged (`Dec 11, 2026`)

#### Summary
Added standalone CLI access and unattended automation flags (`-y` / `--yes` and multi-package installation) for `armory` so operators and provisioning workflows (Ansible, Dockerfiles, attack boxes, CI pipelines) can install and update Sliver armory packages directly from the OS shell without starting an interactive console or connecting to a teamserver.

#### What Was Contributed
- **Standalone `sliver-client armory` CLI Subcommand** (`client/cli/armory.go`, `client/cli/cli.go`):
  - Registered `armory` directly on `sliver-client`'s root command, allowing all armory operations (`install`, `update`, `search`, `info`, `add`, `rm`, `refresh`, etc.) to run directly from the shell.
- **Unattended `-y` / `--yes` & Multi-Package Support** (`client/command/armory/commands.go`, `install.go`, `update.go`):
  - Extended `armory install` from single-package to multi-package/bundle installation in a single command.
  - Added `-y` / `--yes` to `armory install` to skip overwrite and TUI confirmations, failing fast if invoked with no package arguments.
  - Propagated non-interactive mode into package, dependency, and bundle resolution so ambiguous multi-armory matches return an explicit `--armory` disambiguation error instead of blocking on interactive prompts.
  - Added `-y` / `--yes` to `armory update` to apply available updates automatically without blocking on interactive TUI forms.
- **Unit Tests** (`client/cli/armory_test.go`, `client/command/armory/install_test.go`):
  - Added tests covering root CLI wiring, multi-argument `install` validation, `-y` / `--yes` flag behavior on `install` and `update`, and non-interactive ambiguity handling.

#### Example Usage
```bash
# Install multiple armory packages unattended from the shell
sliver-client armory install -y rubeus seatbelt

# Update all installed armory packages unattended
sliver-client armory update -y
```
