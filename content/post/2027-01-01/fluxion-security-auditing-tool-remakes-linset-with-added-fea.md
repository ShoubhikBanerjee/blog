---
title: "Fluxion security‑auditing tool remakes linset with added features"
slug: "fluxion-securityauditing-tool-remakes-linset-with-added-features"
description: "Fluxion, a security‑auditing and social‑engineering research tool that remakes linset, has been released with enhanced functionality and active maintenance."
date: 2027-01-01T22:07:17+05:30
tags: [Fluxion, WirelessSecurity, PenTesting]
categories: ["AI", "Cybersecurity", "Penetration Testing", "Network Security"]
image: "https://avatars.githubusercontent.com/u/26823878?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Fluxion security‑auditing tool remakes linset with added features

Fluxion, a security‑auditing and social‑engineering research tool that remakes linset, has been released with enhanced functionality and active maintenance.

## 🔍 Overview
- Remake of linset by vk496 with fewer bugs and more functionality.
- Acts as a security auditing and social‑engineering research tool.
- Actively maintained with new features, improvements, and bugfixes.

## 🧩 How it works
- Scans for a target wireless network.
- Captures a WPA/WPA2 handshake (Handshake Snooper attack).
- Launches a Captive Portal attack:
  - Rogue AP imitates the original AP.
  - DNS server redirects all requests to the attacker's host.
  - Web server serves a portal that prompts for the WPA/WPA2 key.
  - Jammer deauthenticates clients from the original AP.
- Authentication attempts are checked against the captured handshake.
- Attack terminates automatically once the correct key is submitted, logs the key, and allows clients to reconnect to the target AP.

## ⚙️ Key details
- Setup is mostly manual; an experimental auto‑mode can handle some parameters.
- Requires a Linux‑based OS; recommended Kali Linux 2025.4.
- External Wi‑Fi card is recommended; some adapters have driver/firmware quirks.
- Not compatible with Windows Subsystem for Linux (WSL/WSL2).
- Use without prior mutual consent is illegal and discouraged by developers.

## 🚀 Availability
- Compatible with the latest Kali rolling release.
- Available in Arch Linux (pacman -S fluxion).
- Installation commands:
  - `git clone https://github.com/FluxionNetwork/fluxion.git`
  - `./fluxion.sh`
  - `./fluxion.sh -i`

## 📦 Versions
| Variant | Description |
|---|---|
| MPX4132 | Fluxion V3 |


#Fluxion #WirelessSecurity #PenTesting

---

*Source: [FluxionNetwork/fluxion](https://github.com/FluxionNetwork/fluxion)*
