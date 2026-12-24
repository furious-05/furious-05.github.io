---
title: "ShadowHorn — Container Hardening, Healthcheck & Nginx Security Headers (PR #4)"
date: 2026-12-20
categories: [Open Source Contributions, ShadowHorn]
tags: [open-source, shadowhorn, osint, cti, docker, nginx, container-security, hardening]
description: Hardened ShadowHorn's deployment by running the backend as a non-root user, adding /api/health with Docker HEALTHCHECK, removing hardcoded JWT placeholders, and configuring Nginx security headers.
image:
  path: /assets/OpenSource/shadowhorn-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | ShadowHorn ([ShadowHorn-io/ShadowHorn](https://github.com/ShadowHorn-io/ShadowHorn)) |
| **Pull Request** | [ShadowHorn-io/ShadowHorn#4](https://github.com/ShadowHorn-io/ShadowHorn/pull/4) |
| **Status** | Merged |

---

## Problem Solved

ShadowHorn's Docker setup ran its backend application as `root`, shipped a hardcoded placeholder `JWT_SECRET` in container configs, lacked a health endpoint for container orchestration, and served the frontend through Nginx without standard browser security headers.

This contribution hardens both the backend container and the Nginx reverse proxy to follow production security best practices.

---

## What Was Changed

**Updated Areas:** `backend/Dockerfile`, `backend/app.py`, `docker-compose.yml`, and `nginx.conf`

### 1. Non-Root Backend Container
- Created a dedicated unprivileged `shadowhorn` user (UID `1000`), assigned ownership of `/app`, and configured Gunicorn to run as non-root.

### 2. Health Endpoint & Docker `HEALTHCHECK`
- Added `GET /api/health` to verify live MongoDB connectivity (`200 OK` when connected, `503` when degraded).
- Wired a native Docker `HEALTHCHECK` using Python's standard library so Docker automatically monitors backend health.

### 3. Removed Hardcoded `JWT_SECRET` Placeholders
- Removed placeholder `JWT_SECRET` defaults from `backend/Dockerfile` and `docker-compose.yml` so the backend automatically uses its secure, persisted 256-bit secret when no custom key is provided.

### 4. Nginx Security Headers & Optimization
- Disabled `server_tokens` to avoid leaking Nginx version info.
- Added standard browser security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy`.
- Enabled `gzip` compression and immutable caching for static `/assets/`.

---

## Key Benefits

- **Reduced Blast Radius:** Running the backend as a non-root user limits impact if the web app is ever compromised.
- **Hardened Web Delivery:** Protects users against clickjacking and MIME-sniffing while improving frontend load speed and container observability.
