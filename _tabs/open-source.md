---
title: Open Source
icon: fas fa-code-branch
order: 5
---

# Open Source Contributions

This page tracks my **merged** open-source contributions across cybersecurity tools, grouped by tool. Each entry explains the purpose of the contribution, what was added or fixed, and links to the full write-up.

---

## Velociraptor

**Repository:** [Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)

### 1. `Windows.Forensics.Recall` Artifact ([PR #5130](https://github.com/Velocidex/velociraptor/pull/5130))
- **Status:** Merged
- **Purpose:** Enable DFIR and compromise assessment teams to safely discover and triage Windows 11 Copilot Recall storage, captured window activity, OCR text, and image snapshots at scale.
- **What Was Contributed:** Added the `Windows.Forensics.Recall` VQL artifact (`StorageValidation`, `WindowCaptures`, `TextSearch`, `ImageSnapshots`) with privacy safeguards (`UploadImages` disabled by default) and MITRE ATT&CK mapping.
- **Full Write-Up:** [Velociraptor — Windows.Forensics.Recall Artifact (PR #5130)](/posts/velociraptor-windows-forensics-recall/)

### 2. `Windows.Forensics.BitLocker` Artifact ([PR #5145](https://github.com/Velocidex/velociraptor/pull/5145))
- **Status:** Merged
- **Purpose:** Help incident responders and auditors verify disk encryption at rest, inspect BitLocker Group Policies, and detect unauthorized attempts to disable BitLocker or decrypt volumes.
- **What Was Contributed:** Added the `Windows.Forensics.BitLocker` VQL artifact covering `VolumeStatus` (WMI), `Policies` (Registry), and `ManagementEvents` (BitLocker `.evtx` lifecycle logs) with filtering and raw NTFS fallback.
- **Full Write-Up:** [Velociraptor — Windows.Forensics.BitLocker Artifact (PR #5145)](/posts/velociraptor-windows-forensics-bitlocker/)

### 3. Sigma v2.0 `cased` Modifier Support ([PR #5250](https://github.com/Velocidex/velociraptor/pull/5250))
- **Status:** Merged
- **Purpose:** Allow modern Sigma v2.0 detection rules to enforce exact case-sensitive matching inside Velociraptor, reducing false positives on case-sensitive flags, Linux paths, and Base64 strings.
- **What Was Contributed:** Implemented the `|cased` modifier across string, wildcard, affix, `windash`, `fieldref`, and Base64/UTF-16 comparisons, with strict validation and unit/golden tests.
- **Full Write-Up:** [Velociraptor — Sigma v2.0 `cased` Modifier Support (PR #5250)](/posts/velociraptor-sigma-cased-modifier/)

### 4. Sigma v2.0 `exists` Modifier Support ([PR #5274](https://github.com/Velocidex/velociraptor/pull/5274))
- **Status:** Merged
- **Purpose:** Enable Sigma v2.0 detection rules to reliably test whether a field is present or absent independently of empty/zero values (`""`, `0`, `false`).
- **What Was Contributed:** Implemented `|exists: true/false` across direct event fields, nested dotted paths, and VQL-mapped fields, along with validation and unit/golden tests.
- **Full Write-Up:** [Velociraptor — Sigma v2.0 `exists` Modifier Support (PR #5274)](/posts/velociraptor-sigma-exists-modifier/)

---

## Nuclei

**Repository:** [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)

### 1. Native MQTT JavaScript Protocol Library ([PR #8075](https://github.com/projectdiscovery/nuclei/pull/8075))
- **Status:** Merged | **Closes:** [projectdiscovery/nuclei#8077](https://github.com/projectdiscovery/nuclei/issues/8077)
- **Purpose:** Allow Nuclei JavaScript templates to detect MQTT brokers, test anonymous connections, and publish/subscribe to topics without hand-crafting raw binary TCP packets.
- **What Was Contributed:** Built the pure-Go `nuclei/mqtt` library (MQTT 3.1.1, zero external dependencies) with `IsMQTT`, `IsAnonymousAllowed`, full client operations, network policy enforcement, TypeScript definitions, and unit tests.
- **Full Write-Up:** [Nuclei — Native MQTT JavaScript Protocol Library (PR #8075)](/posts/nuclei-mqtt-javascript-library/)

### 2. Route MSSQL Module Through Fastdialer & Fix Error Handling ([PR #8082](https://github.com/projectdiscovery/nuclei/pull/8082))
- **Status:** Merged
- **Purpose:** Align the JavaScript MSSQL module with other Nuclei database libraries so `-proxy`, `-resolvers`, and network policies are respected and network vs. login errors are classified accurately across platforms.
- **What Was Contributed:** Integrated Nuclei's Fastdialer via `HostDialer`, unified connection handling, removed a leftover PostgreSQL error check, added cross-platform error classification, and added unit/regression tests.
- **Full Write-Up:** [Nuclei — Route MSSQL Module Through Fastdialer & Fix Error Handling (PR #8082)](/posts/nuclei-mssql-fastdialer-and-error-handling/)

### 3. Native FTP & FTPS JavaScript Protocol Library ([PR #9033](https://github.com/projectdiscovery/nuclei/pull/9033))
- **Status:** Merged
- **Purpose:** Give template authors a clean, safe way to audit FTP and FTPS services (plaintext, implicit TLS, and explicit `AUTH TLS`) for banners, anonymous access, and credentials.
- **What Was Contributed:** Added the pure-Go `nuclei/ftp` library with helpers (`IsFTP`, `GrabBanner`, `IsAnonymousAllowed`, `CheckLogin`), full `Client` methods, `NetworkPolicy` enforcement, CRLF/NUL injection protection, response caps, and unit tests.
- **Full Write-Up:** [Nuclei — Native FTP & FTPS JavaScript Protocol Library (PR #9033)](/posts/nuclei-ftp-ftps-javascript-library/)

---

## Sliver

**Repository:** [BishopFox/sliver](https://github.com/BishopFox/sliver)

### 1. Standalone `armory` CLI & Unattended Automation ([PR #2456](https://github.com/BishopFox/sliver/pull/2456))
- **Status:** Merged | **Closes:** [BishopFox/sliver#880](https://github.com/BishopFox/sliver/issues/880)
- **Purpose:** Let operators and provisioning workflows (scripts, Dockerfiles, Ansible) install and update Sliver Armory packages straight from the shell without opening the interactive console or connecting to a teamserver.
- **What Was Contributed:** Exposed `sliver-client armory` as a standalone CLI subcommand, enabled multi-package installs, added `-y` / `--yes` unattended flags to `install` and `update`, handled non-interactive ambiguity safely, and added unit tests.
- **Full Write-Up:** [Sliver — Standalone Armory CLI & Unattended Automation (PR #2456)](/posts/sliver-armory-standalone-cli/)

---

## Trivy

**Repository:** [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

### 1. Detect Certificates Signed With MD2, MD4, or MD5 ([PR #11543](https://github.com/aquasecurity/trivy/pull/11543))
- **Status:** Merged
- **Purpose:** Automatically flag X.509 certificates signed with cryptographically broken MD2, MD4, or MD5 hash algorithms during Trivy scans.
- **What Was Contributed:** Added high-severity rule `CRYPTO-0006` (`md2WithRSAEncryption`, `md4WithRSAEncryption`, `md5WithRSAEncryption`), refactored shared signature-hash matching logic with `CRYPTO-0001`, updated docs, and added unit tests.
- **Full Write-Up:** [Trivy — Detect Certificates Signed With Weak MD2, MD4, or MD5 Hashes (PR #11543)](/posts/trivy-crypto-weak-certificate-signatures/)

---

## osquery

**Repository:** [osquery/osquery](https://github.com/osquery/osquery)

### 1. Fix Dangling Pointer Bug in macOS `scnetwork` ([PR #9290](https://github.com/osquery/osquery/pull/9290))
- **Status:** Merged | **Closes:** [osquery/osquery#9272](https://github.com/osquery/osquery/issues/9272)
- **Purpose:** Fix a use-after-scope memory safety bug and improve stability in osquery's macOS network reachability event publisher.
- **What Was Contributed:** Replaced block-scoped socket addresses with outer-scope `sockaddr_storage`, properly initialized BSD `sin_len`/`sin6_len` fields, and added a `nullptr` safety check.
- **Full Write-Up:** [osquery — Fix Dangling Pointer Bug in macOS scnetwork (PR #9290)](/posts/osquery-scnetwork-dangling-pointer-fix/)

---

## ShadowHorn

**Repository:** [ShadowHorn-io/ShadowHorn](https://github.com/ShadowHorn-io/ShadowHorn)

### 1. Fix Docker Frontend Build & Clean Repo Hygiene ([PR #2](https://github.com/ShadowHorn-io/ShadowHorn/pull/2))
- **Status:** Merged
- **Purpose:** Restore clean, reproducible first-time Docker builds and remove tracked bytecode cache files and outdated README clone links.
- **What Was Contributed:** Pinned `motion-dom@12.23.23` in `package.json` to fix `vite build`, cleaned up `npm install` output in `Dockerfile`, removed tracked `.pyc` artifacts, and updated clone URLs.
- **Full Write-Up:** [ShadowHorn — Fix Docker Frontend Build & Clean Repo Hygiene (PR #2)](/posts/shadowhorn-docker-build-and-repo-hygiene/)

### 2. Pool MongoDB Clients & Harden JWT Authentication ([PR #3](https://github.com/ShadowHorn-io/ShadowHorn/pull/3))
- **Status:** Merged
- **Purpose:** Eliminate backend MongoDB connection leaks, block API access until default credentials are rotated, and secure JWT signing across multi-worker Gunicorn setups.
- **What Was Contributed:** Added fork-safe MongoDB connection pooling, enforced HTTP `403` (`must_change_password`) on non-auth routes, rejected placeholder JWT secrets with persisted 256-bit key fallback, and added 7 backend unit tests.
- **Full Write-Up:** [ShadowHorn — Pool MongoDB Clients & Harden JWT Authentication (PR #3)](/posts/shadowhorn-mongodb-pooling-and-jwt-hardening/)

### 3. Container Hardening, Healthcheck & Nginx Security Headers ([PR #4](https://github.com/ShadowHorn-io/ShadowHorn/pull/4))
- **Status:** Merged
- **Purpose:** Harden ShadowHorn's production container deployment, add container health monitoring, and protect frontend delivery with standard HTTP security headers.
- **What Was Contributed:** Configured the backend container to run as a non-root `shadowhorn` user, added `GET /api/health` + Docker `HEALTHCHECK`, removed hardcoded JWT placeholders, and added Nginx security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`) with `gzip` and asset caching.
- **Full Write-Up:** [ShadowHorn — Container Hardening, Healthcheck & Nginx Security Headers (PR #4)](/posts/shadowhorn-container-hardening-and-nginx-security/)
