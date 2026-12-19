---
title: "osquery — Fix Dangling Pointer Bug in macOS scnetwork (PR #9290)"
date: 2026-11-12
categories: [Open Source Contributions, osquery]
tags: [open-source, osquery, cpp, macos, memory-safety, bug-fix, edr]
description: Fixed a use-after-scope dangling pointer bug, initialized BSD socket length fields, and added null-target handling in osquery's macOS scnetwork event publisher.
image:
  path: /assets/OpenSource/osquery-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | osquery ([osquery/osquery](https://github.com/osquery/osquery)) |
| **Pull Request** | [osquery/osquery#9290](https://github.com/osquery/osquery/pull/9290) |
| **Closes Issue** | [osquery/osquery#9272](https://github.com/osquery/osquery/issues/9272) |
| **Status** | Merged |

---

## Problem Solved

osquery uses its `scnetwork` event publisher on macOS to monitor network reachability changes for IP addresses and hostnames. When adding an IPv4 or IPv6 address, the code created the address struct inside an `if` / `else` block and stored a pointer to it. Once execution left that block, the variable went out of scope — leaving a **dangling pointer** (use-after-scope memory bug) that was then passed into macOS's `SCNetworkReachabilityCreateWithAddress` API.

On top of that, macOS expects the BSD socket length fields (`sin_len` and `sin6_len`) to be set, and the function did not check if creating the reachability target returned `nullptr`.

---

## What Was Fixed

**Updated File:** `osquery/events/darwin/scnetwork.cpp`

### 1. Eliminated the Dangling Pointer
- Replaced the block-scoped address variables with a single zero-initialized `sockaddr_storage` allocated in the outer function scope.
- Both IPv4 and IPv6 addresses now stay safely alive in memory when passed to `SCNetworkReachabilityCreateWithAddress`.

### 2. Set macOS Socket Length Fields
- Explicitly initialized `sin_len` for IPv4 (`sizeof(struct sockaddr_in)`) and `sin6_len` for IPv6 (`sizeof(struct sockaddr_in6)`) so macOS CoreFoundation receives properly structured socket addresses.

### 3. Added Null Safety Guard
- Added a `nullptr` check after calling `SCNetworkReachabilityCreateWithAddress` so invalid or failed targets return cleanly instead of being registered or causing crashes.

---

## Key Impact

- **Fixes Memory Safety Bug:** Eliminates use-after-scope undefined behavior in osquery's macOS network event monitoring.
- **Improves Agent Stability:** Ensures valid BSD socket structures and guards against null reachability handles on macOS endpoints.
