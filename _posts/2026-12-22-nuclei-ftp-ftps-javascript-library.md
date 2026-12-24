---
title: "Nuclei — Native FTP & FTPS JavaScript Protocol Library (PR #9033)"
date: 2026-12-22
categories: [Open Source Contributions, Nuclei]
tags: [open-source, nuclei, projectdiscovery, golang, ftp, ftps, javascript]
description: Added the pure-Go nuclei/ftp JavaScript protocol library to Nuclei supporting plaintext FTP, implicit FTPS, explicit AUTH TLS, banner grabbing, and anonymous login checks.
image:
  path: /assets/OpenSource/nuclei-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Nuclei ([projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)) |
| **Pull Request** | [projectdiscovery/nuclei#9033](https://github.com/projectdiscovery/nuclei/pull/9033) |
| **Status** | Merged |

---

## Problem Solved

Testing FTP and FTPS services for exposed banners, anonymous login, weak credentials, or misconfigured extensions is a staple of network vulnerability assessments. Without a built-in JavaScript module, Nuclei templates had to rely on low-level raw socket scripting that was fragile for multi-line FTP responses and TLS upgrades (`AUTH TLS`).

This contribution adds **`nuclei/ftp`**, a pure-Go FTP and FTPS JavaScript library built directly into Nuclei with full network policy enforcement and safety bounds.

---

## What Was Added

**Updated Areas:** `pkg/js/libs/ftp/`, `pkg/js/compiler/`, and generated Go/TypeScript bindings (including unit tests)

### 1. Ready-to-Use Security Helpers
- **`IsFTP(host, port)`:** Probes whether a target responds with an FTP `220` greeting.
- **`GrabBanner(host, port)`:** Connects and returns the server's `220` greeting banner.
- **`IsAnonymousAllowed(host, port)`:** Tests whether anonymous FTP access is enabled.
- **`CheckLogin(host, port, username, password)`:** Verifies credentials and cleanly closes the session.

### 2. Full FTP & FTPS `Client` Class
- Supports **plaintext FTP**, **implicit FTPS** (`TLS: true`), and **explicit FTPS** (`StartTLS: true` via `AUTH TLS`) with configurable timeouts.
- Provides structured methods for `Login`, `Features` (`FEAT`), `Syst` (`SYST`), custom `Command` execution, and graceful `Close` (`QUIT`).

### 3. Built-In Safety Controls
- Enforces Nuclei's `fastdialer` and `NetworkPolicy` restrictions on every connection.
- Blocks CRLF/NUL command injection in arguments and caps response size (`1024` lines / `64 KiB`) to prevent memory exhaustion against malicious or misbehaving servers.

---

## Key Benefits

- **Complete FTP/FTPS Coverage:** Supports plaintext, implicit TLS, and explicit `AUTH TLS` in one native library.
- **Fast Template Authoring:** Common checks like anonymous FTP and banner grabbing take a single function call.
- **Safe at Scale:** Protects scanners from oversized server responses, hangs, and command injection.
