---
title: "ShadowHorn — Fix Docker Frontend Build & Clean Repo Hygiene (PR #2)"
date: 2026-12-20
categories: [Open Source Contributions, ShadowHorn]
tags: [open-source, shadowhorn, osint, cti, docker, bug-fix]
description: Fixed a broken fresh Docker frontend build caused by a motion-dom version conflict and cleaned up tracked cache artifacts and clone URLs in ShadowHorn.
image:
  path: /assets/OpenSource/shadowhorn-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | ShadowHorn ([ShadowHorn-io/ShadowHorn](https://github.com/ShadowHorn-io/ShadowHorn)) |
| **Pull Request** | [ShadowHorn-io/ShadowHorn#2](https://github.com/ShadowHorn-io/ShadowHorn/pull/2) |
| **Status** | Merged |

---

## Problem Solved

ShadowHorn is an open-source OSINT and Cyber Threat Intelligence (CTI) platform. Fresh Docker deployments were failing during the frontend `vite build` step because `framer-motion` pulled in a newer, incompatible version of `motion-dom` that broke exports. The repository also contained an accidentally committed Python `.pyc` bytecode cache file and outdated clone URLs in the README.

This contribution restores clean, reproducible Docker builds out of the box and cleans up repository hygiene.

---

## What Was Fixed

**Updated Areas:** `package.json`, `Dockerfile`, `README.md`, and `src/__pycache__/`

### 1. Fixed Broken Frontend Docker Build
- Pinned `"motion-dom": "12.23.23"` via `overrides` in `package.json` so fresh `npm install` runs inside Docker always resolve a compatible version for `framer-motion` and complete `vite build` cleanly.

### 2. Cleaner Docker Installs & Repository Hygiene
- Added `--no-audit --no-fund` to the Docker `npm install` step for cleaner build logs.
- Removed the accidentally committed `.pyc` file (`src/__pycache__/medium_comprehensive_scraper.cpython-311.pyc`).
- Updated `README.md` clone URLs to point to the official `ShadowHorn-io/ShadowHorn` repository.

---

## Key Benefits

- **Working First-Time Setup:** Users can clone the repo and run `docker compose up -d --build` without hitting dependency build failures.
- **Cleaner Codebase:** Removes tracked bytecode binaries and fixes setup documentation links.
