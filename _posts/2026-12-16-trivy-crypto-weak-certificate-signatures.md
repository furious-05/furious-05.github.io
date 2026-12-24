---
title: "Trivy — Detect Certificates Signed With Weak MD2, MD4, or MD5 Hashes (PR #11543)"
date: 2026-12-16
categories: [Open Source Contributions, Trivy]
tags: [open-source, trivy, aquasecurity, golang, cryptography, certificates, appsec]
description: Added rule CRYPTO-0006 to Trivy's crypto scanner to detect X.509 certificates signed with obsolete and broken MD2, MD4, or MD5 hash algorithms.
image:
  path: /assets/OpenSource/trivy-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Trivy ([aquasecurity/trivy](https://github.com/aquasecurity/trivy)) |
| **Pull Request** | [aquasecurity/trivy#11543](https://github.com/aquasecurity/trivy/pull/11543) |
| **Status** | Merged |

---

## Problem Solved

X.509 certificates signed with legacy hash algorithms like **MD2, MD4, or MD5** are cryptographically broken and vulnerable to practical collision attacks, allowing attackers to forge trusted certificates. While Trivy already flagged SHA-1 certificate signatures (`CRYPTO-0001`), it did not yet have a dedicated check catching even weaker MD2/MD4/MD5 signatures inside container images, filesystems, and repositories.

This contribution adds rule **`CRYPTO-0006`** to Trivy's cryptography scanner so teams automatically catch obsolete certificate signatures during security scans and CI/CD checks.

---

## What Was Added

**Updated Areas:** `pkg/crypto/`, `pkg/crypto/scanner/`, and `docs/guide/scanner/crypto.md` (including unit tests)

### 1. New High-Severity Rule (`CRYPTO-0006`)
- Added **`CRYPTO-0006`** (*MD2, MD4 or MD5 certificate signature*) with **HIGH** severity to Trivy's crypto rule catalog.
- Detects certificates signed using:
  - `md2WithRSAEncryption` (`1.2.840.113549.1.1.2`)
  - `md4WithRSAEncryption` (`1.2.840.113549.1.1.3`)
  - `md5WithRSAEncryption` (`1.2.840.113549.1.1.4`)

### 2. Shared Signature Matching Logic
- Refactored signature-hash matching into reusable helpers shared cleanly between `CRYPTO-0001` (SHA-1) and `CRYPTO-0006` (MD2/MD4/MD5) to avoid duplicate code.

### 3. Documentation & Unit Tests
- Updated Trivy's official crypto scanner documentation to list the new rule.
- Added unit tests covering MD2, MD4, and MD5 signed certificates to verify accurate detection.

---

## Key Benefits

- **Stronger Crypto Posture:** Automatically flags critically weak certificate signatures before they reach production.
- **Cleaner Rule Architecture:** Shared hash-matching logic makes adding future cryptographic signature checks straightforward.
