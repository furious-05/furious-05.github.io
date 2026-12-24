---
title: "Nuclei — Native MQTT JavaScript Protocol Library (PR #8075)"
date: 2026-11-06
categories: [Open Source Contributions, Nuclei]
tags: [open-source, nuclei, projectdiscovery, golang, mqtt, iot-security, javascript]
description: Added the native nuclei/mqtt JavaScript protocol library to Nuclei so templates can detect MQTT brokers, test anonymous access, and publish or subscribe to topics.
image:
  path: /assets/OpenSource/nuclei-banner.png
---

## Contribution Details

| Field | Details |
| :--- | :--- |
| **Tool** | Nuclei ([projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)) |
| **Pull Request** | [projectdiscovery/nuclei#8075](https://github.com/projectdiscovery/nuclei/pull/8075) |
| **Closes Issue** | [projectdiscovery/nuclei#8077](https://github.com/projectdiscovery/nuclei/issues/8077) |
| **Status** | Merged |

---

## Problem Solved

MQTT is one of the most widely used messaging protocols in IoT, industrial systems, and internal telemetry pipelines — and exposed brokers allowing anonymous access or weak credentials are a common security risk. Previously, writing Nuclei templates to test MQTT services required manually crafting raw binary protocol packets over TCP.

This contribution adds a native **`nuclei/mqtt`** module to Nuclei's JavaScript runtime so security researchers and template authors can write clean, reliable MQTT checks in just a few lines of JavaScript.

---

## What Was Added

**Updated Areas:** `pkg/js/libs/mqtt/`, `pkg/js/compiler/`, and generated Go/TypeScript bindings (including unit tests)

### 1. Built-In MQTT 3.1.1 Protocol Support
- Implemented MQTT 3.1.1 packet encoding and decoding directly in Go with **zero third-party dependencies**.
- Registered the `nuclei/mqtt` module into Nuclei's JavaScript runtime along with TypeScript definitions for easy template authoring.

### 2. High-Level Detection & Security Helpers
- **`mqtt.IsMQTT`:** Checks whether a target port is running an active MQTT broker.
- **`mqtt.IsAnonymousAllowed`:** Tests whether the broker accepts unauthenticated (anonymous) connections.

### 3. Full MQTT Client Operations
- **`Connect` / `ConnectAuth`:** Connects to brokers using custom credentials, client IDs, and TLS options.
- **`Subscribe` / `Publish` / `Ping`:** Lets templates subscribe to topics to read exposed messages, publish test messages, and send keepalive pings.

### 4. Network Policy & Unit Tests
- Routes all connections through Nuclei's network controls so target restrictions and scan proxy settings are honored automatically.
- Added comprehensive unit tests covering packet parsing, anonymous connections, authentication rejection, publish/subscribe flows, ping/pong, and clean connection teardown.

---

## Key Benefits

- **Easier IoT & OT Security Checks:** Template authors can audit MQTT brokers without hand-building raw binary packets.
- **Zero External Dependencies:** Clean pure-Go implementation integrated directly into Nuclei.
- **Policy Compliant:** Respects Nuclei's built-in proxy and network restriction settings out of the box.
