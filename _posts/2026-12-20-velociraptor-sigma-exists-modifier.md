---
title: "Velociraptor — Sigma v2.0 `exists` Modifier Support (PR #5274)"
date: 2026-12-20
categories: [Open Source Contributions, Velociraptor]
tags: [open-source, velociraptor, dfir, sigma, detection-engineering, golang]
description: Added Sigma v2.0 |exists modifier support to Velociraptor's native Sigma evaluator so detection rules can reliably test whether a field is present or absent.
image:
  path: /assets/OpenSource/velociraptor-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Velociraptor ([Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)) |
| **Pull Request** | [Velocidex/velociraptor#5274](https://github.com/Velocidex/velociraptor/pull/5274) |
| **Status** | Merged |

---

## Problem Solved

In threat hunting and log analysis, you often need to check whether a field **exists at all** in an event — separate from whether its value is empty (`""`), `0`, or `false` (for example, checking whether a process event actually contains a `ParentCommandLine` or nested metadata field). Previously, Velociraptor's native Sigma engine did not support Sigma v2.0's **`|exists`** modifier.

This contribution adds full **`|exists`** support so Sigma v2.0 rules can cleanly test field presence or absence across both direct event data and VQL field mappings.

---

## What Was Added

**Updated Areas:** `vql/sigma/evaluator/` and `vql/sigma/` (including unit and golden tests)

### 1. Presence & Absence Evaluation (`|exists: true` / `false`)
- **`Field|exists: true`:** Matches whenever a field exists and is non-null — even if its value is an empty string (`""`), `0`, or `false`.
- **`Field|exists: false`:** Matches whenever a field is missing or null (`nil`).

### 2. Direct, Nested & Mapped Field Support
- Works consistently for direct event keys, nested dotted paths (like `Meta.Tag`), and VQL-mapped Sigma fields.

### 3. Input Validation & Automated Tests
- Rejects unsupported modifier combinations (such as `exists|contains`, `exists|cased`, or `fieldref|exists`) and invalid non-boolean inputs (`"yes"`, `1`, lists) with clear error messages.
- Added unit tests and end-to-end Sigma golden test cases covering direct, nested, and mapped lookups.

---

## Example Sigma Rule Usage

```yaml
detection:
  selection:
    ParentCommandLine|exists: false
  condition: selection
```

---

## Key Benefits

- **Accurate Field Checks:** Separates missing/null fields from valid empty or zero values.
- **Sigma v2.0 Compatibility:** Allows modern SigmaHQ rules using `|exists` to run natively inside Velociraptor.
