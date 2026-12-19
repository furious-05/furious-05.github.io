---
title: Open Source
icon: fas fa-code-branch
order: 5
---

# Open Source Contributions

This page tracks my merged and active open source contributions across cybersecurity tools, grouped by tool.

---

## Sliver

**Repository:** [BishopFox/sliver](https://github.com/BishopFox/sliver)

### Standalone `armory` CLI & Unattended Automation ([PR #2456](https://github.com/BishopFox/sliver/pull/2456))

- **Status:** Merged (2026-12-11)
- **Closes:** [BishopFox/sliver#880](https://github.com/BishopFox/sliver/issues/880)
- **Summary:** Added standalone CLI access and unattended automation flags to Sliver's `armory` package manager so operators and provisioning workflows (scripts, Dockerfiles, Ansible) can install and update packages without starting an interactive console or connecting to a teamserver.
- **What Was Added:**
  - Exposed `sliver-client armory` directly on the root CLI (`client/cli/armory.go`, `client/cli/cli.go`).
  - Extended `armory install` to accept multiple packages in a single command (`client/command/armory/install.go`).
  - Added `-y` / `--yes` unattended confirmation flags to `armory install` and `armory update` (`client/command/armory/commands.go`, `install.go`, `update.go`), along with unit tests.
- **Full Write-Up:** [Sliver — Standalone Armory CLI & Unattended Automation (PR #2456)](/posts/sliver-armory-standalone-cli/)
