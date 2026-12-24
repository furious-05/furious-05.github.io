---
title: "Nuclei — Route MSSQL Module Through Fastdialer & Fix Error Handling (PR #8082)"
date: 2026-11-09
categories: [Open Source Contributions, Nuclei]
tags: [open-source, nuclei, projectdiscovery, golang, mssql, database-security, fastdialer]
description: Integrated Nuclei's Fastdialer into the JavaScript MSSQL module and improved cross-platform network vs. authentication error classification.
image:
  path: /assets/OpenSource/nuclei-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Nuclei ([projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)) |
| **Pull Request** | [projectdiscovery/nuclei#8082](https://github.com/projectdiscovery/nuclei/pull/8082) |
| **Status** | Merged |

---

## Problem Solved

Nuclei's JavaScript database modules for PostgreSQL, MySQL, and Oracle all routed connections through Nuclei's **Fastdialer** so that custom DNS resolvers (`-resolvers`), scan proxies (`-proxy`), and network policies were consistently enforced. However, the **MSSQL** module bypassed Fastdialer and relied on the local OS resolver instead. On top of that, its error handling contained a leftover PostgreSQL-specific error string check (`no pg_hba.conf entry for host`), causing inconsistent error classification across platforms.

This contribution brings the MSSQL module in line with the rest of Nuclei's database modules and makes connection vs. login error reporting reliable across Linux, macOS, and Windows.

---

## What Was Fixed

**Updated Areas:** `pkg/js/libs/mssql/` (including unit and regression tests)

### 1. Fastdialer Integration for MSSQL
- Implemented a custom `HostDialer` backed by Nuclei's Fastdialer for both hostname resolution and TCP dialing.
- Ensures custom DNS resolvers, scan proxies, and dial-time network restrictions are respected during MSSQL scans.

### 2. Unified Connection Helper
- Consolidated `connect()` and `ExecuteQuery()` into a single shared connection path so all MSSQL operations behave consistently.

### 3. Accurate Cross-Platform Error Classification
- Removed the leftover PostgreSQL-specific error check.
- Added clean error classification that properly separates transport/network failures (timeouts, closed ports, blocked hosts) from real SQL Server authentication failures (such as `Login failed for user`), including on Windows.

### 4. Regression & Unit Tests
- Added unit and regression tests covering dialer injection, network policy enforcement, closed-port errors, context cancellation, and error classification.

---

## Key Benefits

- **Consistent Proxy & DNS Support:** MSSQL templates now properly obey `-proxy`, `-resolvers`, and Nuclei network policies.
- **Cleaner Scan Results:** Distinguishes unreachable hosts from invalid SQL credentials reliably across all operating systems.
