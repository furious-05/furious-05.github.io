---
title: "Velociraptor — Sigma v2.0 `cased` Modifier Support (PR #5250)"
date: 2026-12-17
categories: [Open Source Contributions, Velociraptor]
tags: [open-source, velociraptor, dfir, sigma, detection-engineering, golang]
description: Added Sigma v2.0 |cased modifier support to Velociraptor's native Sigma evaluator so detection rules can enforce exact case-sensitive string and wildcard matching.
image:
  path: /assets/OpenSource/velociraptor-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Velociraptor ([Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)) |
| **Pull Request** | [Velocidex/velociraptor#5250](https://github.com/Velocidex/velociraptor/pull/5250) |
| **Status** | Merged |

---

## Problem Solved

By default, Sigma detection rules perform **case-insensitive** comparisons. However, in real-world threat hunting and detection engineering — especially on Linux systems, command-line flags (like `-e` vs. `-E`), Base64-encoded strings, or exact process arguments — uppercase vs. lowercase matters and case-insensitive rules can produce noisy false positives.

Sigma v2.0 introduced the **`|cased`** modifier for exact case-sensitive matching. This contribution implements `|cased` inside Velociraptor's native Sigma engine so analysts can run modern Sigma v2.0 rules directly on endpoints without rewriting them.

---

## What Was Added

**Updated Areas:** `vql/sigma/evaluator/modifiers/` and `vql/sigma/` (including unit and golden tests)

### 1. Case-Sensitive String & Wildcard Matching
- Updated Velociraptor's Sigma pattern compiler and cache so rules using `|cased` preserve exact character casing during literal and wildcard (`*`, `?`) matches.

### 2. Broad Modifier Compatibility
- Works seamlessly across standard string modifiers in any order:
  - Exact matches (`Field|cased`, `Field|cased|all`)
  - Substring and prefix/suffix checks (`contains|cased`, `cased|contains`, `startswith|cased`, `endswith|cased`)
  - Windows dash expansion (`windash|contains|cased`)
  - Field references (`Field|fieldref|cased`) and Base64/UTF-16 transformers (`base64|contains|cased`)

### 3. Strict Validation & Automated Tests
- Rejects invalid modifier combinations (such as `re`, `cidr`, numeric comparisons `gt`/`lt`, or `vql` combined with `cased`) with clear error messages instead of silently misbehaving.
- Added unit tests and end-to-end Sigma golden test cases to verify exact behavior.

---

## Example Sigma Rule Usage

```yaml
detection:
  selection:
    CommandLine|contains|cased:
      - ' -EncodedCommand '
      - ' -NoP '
  condition: selection
```

---

## Key Benefits

- **Higher Detection Accuracy:** Reduces false positives when case-sensitive flags, Linux paths, or encoded strings matter.
- **Sigma v2.0 Compatibility:** Keeps Velociraptor's native Sigma evaluator aligned with the latest Sigma specification.
