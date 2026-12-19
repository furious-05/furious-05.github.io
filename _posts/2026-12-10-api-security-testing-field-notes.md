---
title: "API Security Testing — Field Notes"
date: 2026-12-10
categories: [Field Notes, VAPT]
tags: [vapt, api-security, penetration-testing, owasp-api, idor, rbac, authorization, burp-suite]
description: Practical field notes and real-world methodology for API penetration testing — covering environment setup, multi-account testing for IDOR/RBAC, endpoint context, and OWASP API checks.
image:
  path: /assets/FieldNotes/api-security-banner.webp
---

## Overview

Real-world API penetration testing is not about throwing automated scanners at endpoints and calling it a day. Every API exists to serve specific business workflows, and vulnerabilities usually hide in **how endpoints handle authentication, authorization, and business logic** rather than just syntax-level bugs.

These field notes cover what to request before testing begins, how to approach endpoints from a real-world perspective, and the core checks to execute during an engagement.

---

## 1. Pre-Engagement Requirements (What to Request)

Before starting an API assessment, request the following from the client/IT team to avoid blind testing and incomplete coverage:

### 1.1 Exact Replica of the Production API
- **Always request a production-like replica** (or staging environment configured identically to production).
- **Why:** In UAT or dev environments, features, authentication checks, rate limits, WAF rules, or third-party integrations are often **intentionally disabled or mocked**. Testing against a stripped-down UAT environment gives false results and misses real production risks.
- Confirm whether a WAF or rate limiter is active, and request whitelisting only if testing raw application logic is part of scope (otherwise test with production controls in place first to verify bypasses/protections).

### 1.2 Multiple Test Accounts (Minimum 2 — Ideally 3)
Always request separate test accounts before testing starts:
- **1 × Low-Privileged Account (Standard User A)**
- **1 × High-Privileged Account (Admin / Manager)**
- *(Recommended)* **1 × Second Low-Privileged Account (Standard User B)**

**Why multiple accounts are mandatory:**
- Modern APIs frequently use **UUIDs, GUIDs, or long random hashes** instead of sequential integers (`101`, `102`, `103`). You cannot brute-force or guess another user's ID.
- Having two real accounts lets you capture a valid unique object ID from **Account A** and replay it using **Account B's** token to reliably test **IDOR / BOLA (horizontal)** and **RBAC / BFLA (vertical)** without guesswork.

### 1.3 API Documentation & Sample Traffic
- **Postman Collection** (with environment variables) or **OpenAPI / Swagger specification** (`swagger.json` / `openapi.yaml`).
- This ensures you have valid request structures, custom headers, query parameters, and nested JSON payloads from day one instead of guessing schema formats.
- Base URLs and all active API versions (e.g., `/api/v1/`, `/api/v2/`).

### 1.4 Hosted UAT / Frontend Web Access (Verify Real Impact)
- **Request access to the connected UAT/staging web application** alongside the API (for example, if a Swagger API is hosted on one port/URL and the frontend web app is running on port `8080`, ask for the web URL as well).
- **Why:** Even when an API returns `200 OK` on a `POST`/`PUT`/`PATCH`/`DELETE` call, you need to confirm whether those changes **actually persist and reflect in the live application UI** (e.g., a modified user role, approved transaction, updated profile, or injected Stored XSS payload).
- Checking the connected web UI turns raw API responses into **concrete, high-impact findings** with clear proof of business impact.

---

## 2. Think From a Real-World Perspective (Endpoint Purpose)

Do not apply a blanket rule to every endpoint. Understand **which endpoint exists for which purpose** in the application:

- **Public vs. Authenticated Endpoints:**
  - Does this endpoint *require* authentication based on what the business logic does?
  - Example: A `/api/products` or `/api/health` endpoint may intentionally be public, whereas `/api/orders/{id}` or `/api/user/profile` must strictly require authentication.
- **Role-Based Context:**
  - Which user roles are legitimately allowed to call this endpoint?
  - Which HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) should each role be able to invoke?
- **Data Sensitivity:**
  - What fields should this endpoint return to a standard user vs. an admin vs. an anonymous caller?

---

## 3. Core Real-World API Testing Checklist

### 3.1 Authentication & Token Security
- **Unauthenticated Access Check:** Strip `Authorization` headers, API keys, and session cookies from endpoints that should require login and replay the request.
- **JWT / Token Checks:**
  - Decode the JWT payload to check for sensitive data or internal claims.
  - Test signature verification (`alg: none`, modified payload with original signature, weak HMAC secrets).
  - Verify token expiration (`exp`) is enforced on the server, and check if tokens are invalidated after **logout** or **password reset**.
- **OTP / MFA / Login Flows:** Check for missing rate limits, response manipulation, or reusable OTPs/reset tokens.

### 3.2 Authorization — IDOR / BOLA & RBAC / BFLA
*(Using Burp Repeater / Autorize with your multi-account tokens)*

- **Horizontal Privilege Escalation (IDOR / BOLA):**
  1. Log in as **User A** and capture a valid resource ID (path `/users/{uuid}`, query `?orderId=...`, or JSON body `{"account_id": "..."}`).
  2. Replay the exact request with **User B's** `Authorization` token.
  3. Test across **all methods**: `GET` (read), `PUT`/`PATCH` (modify), and `DELETE` (remove). Even if `GET` returns `403`, `PUT` or `DELETE` is often left unprotected.
- **Vertical Privilege Escalation (RBAC / BFLA):**
  1. Capture admin-only endpoints using the **Privileged Account** (e.g., `/api/admin/users`, `/api/reports/export`, user approval/deletion routes).
  2. Replay them using the **Low-Privileged Account's** token.
- **HTTP Method Tampering:** Change `GET` → `POST` / `PUT` / `DELETE` or override via `X-HTTP-Method-Override` to see if authorization middleware only checks specific verbs.

### 3.3 Excessive Data Exposure & Mass Assignment (BOPLA)
- **Excessive Data Exposure:** Inspect full JSON responses in Burp — even if the frontend UI only displays `name` and `email`, the API might still return `password_hash`, `internal_notes`, `ssn`, `role`, or `api_key`.
- **Mass Assignment:** During registration or profile updates (`POST`/`PUT`/`PATCH`), inject extra privileged fields into the JSON body and observe if the backend accepts and persists them:
  ```json
  {
    "username": "testuser",
    "email": "test@example.com",
    "role": "admin",
    "isAdmin": true,
    "is_verified": true
  }
  ```

### 3.4 Input Validation, Injection & Parser Attacks
- **SQL / NoSQL Injection:** Test parameters and JSON values for SQLi (`'`, `"`, time-based) and NoSQLi operators (`{"$ne": null}`, `{"$gt": ""}`).
- **SSRF (Server-Side Request Forgery):** Test any parameter accepting URLs, webhooks, callbacks, avatars, or PDF/file imports against internal IPs (`127.0.0.1`, `169.254.169.254`) or an out-of-band collaborator.
- **Content-Type Switching & XXE:** Test changing `Content-Type: application/json` to `application/xml` or `application/x-www-form-urlencoded` to check for parser bypasses or XXE.
- **Path Traversal / File Upload:** Test filename/download parameters (`../../etc/passwd`) and upload endpoints (MIME type vs. extension checks, SVG XSS).

### 3.5 Rate Limiting, Resource Consumption & Inventory
- **Lack of Rate Limiting:** Test high-value actions (`/login`, `/forgot-password`, `/verify-otp`, `/send-sms`, `/export`) for missing throttling or IP-header bypasses (`X-Forwarded-For`, `X-Real-IP`).
- **Unrestricted Resource Consumption:** Test pagination parameters (`?limit=100000` or `?pageSize=-1`) and batch/GraphQL queries to see if the server allows expensive responses.
- **Old / Shadow API Versions (Improper Inventory Management):**
  - If the app uses `/api/v2/users`, check if `/api/v1/users` or `/api/beta/users` is still active. Older versions frequently lack fixes, MFA, or rate limiting applied to the latest version.
- **CORS Misconfiguration:** Send `Origin: https://evil.com` and verify the response does **not** reflect the arbitrary origin alongside `Access-Control-Allow-Credentials: true`.
