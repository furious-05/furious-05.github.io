---
title: "ShadowHorn — Pool MongoDB Clients & Harden JWT Authentication (PR #3)"
date: 2026-12-20
categories: [Open Source Contributions, ShadowHorn]
tags: [open-source, shadowhorn, osint, cti, python, jwt, mongodb, appsec]
description: Centralized fork-safe MongoDB connection pooling, enforced mandatory default-password rotation, and hardened multi-worker JWT secret management in ShadowHorn's backend.
image:
  path: /assets/OpenSource/shadowhorn-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | ShadowHorn ([ShadowHorn-io/ShadowHorn](https://github.com/ShadowHorn-io/ShadowHorn)) |
| **Pull Request** | [ShadowHorn-io/ShadowHorn#3](https://github.com/ShadowHorn-io/ShadowHorn/pull/3) |
| **Status** | Merged |

---

## Problem Solved

During a security and reliability review of ShadowHorn's backend, three production issues stood out:
1. Multiple backend modules opened brand-new `MongoClient()` connections per request without pooling, leading to connection leaks under load.
2. Users logging in with the default password were not blocked at the API layer from accessing application endpoints before changing it.
3. Weak placeholder `JWT_SECRET` values could be accepted, and multi-worker Gunicorn setups risked generating mismatched signing keys across workers.

This contribution resolves all three issues with proper connection pooling, strict password-rotation enforcement, secure JWT key persistence, and unit tests.

---

## What Was Fixed

**Updated Areas:** `backend/db.py`, `backend/auth.py`, `backend/app.py`, report/correlation modules, and `backend/tests/test_auth_and_db.py`

### 1. Centralized MongoDB Connection Pooling
- Created a thread-safe, fork-safe MongoDB client pool (`get_mongo_client`) keyed by process ID and URI.
- Replaced standalone `MongoClient()` instantiations across the app, auth, report generation, and correlation modules to eliminate connection leaks.

### 2. Mandatory Default-Password Rotation Enforcement
- Blocked all non-auth API routes with HTTP `403` (`must_change_password: true`) until the user rotates the default password, while keeping `/api/auth/verify` and `/api/auth/change-password` accessible to complete the rotation flow.

### 3. Secure Multi-Worker JWT Secret Handling
- Rejected known placeholder secrets (such as `change-me-in-production`).
- When no custom `JWT_SECRET` is configured, automatically generates and persists a 256-bit secret in MongoDB so every Gunicorn worker signs and verifies tokens with the exact same key.

### 4. Backend Unit Tests
- Added 7 unit tests covering MongoDB connection pooling, PBKDF2 password hashing, JWT tamper rejection, default-password rotation enforcement, and placeholder secret rejection.

---

## Key Benefits

- **Stronger API Security:** Prevents default-credential bypasses and eliminates weak placeholder JWT signing keys.
- **Better Stability Under Load:** Stops MongoDB connection leaks and keeps JWT sessions consistent across multiple Gunicorn workers.
