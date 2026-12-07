---
title: "Macless-Haystack Enables Self-Hosted FindMy Networks Without Mac Hardware"
slug: "macless-haystack-enables-self-hosted-findmy-networks-without-mac-hardware"
description: "A new open-source project called Macless-Haystack unifies several existing initiatives to create an easy-to-setup custom FindMy network. The primary goal is to allow users to run this network without..."
date: 2026-12-07T22:12:04+05:30
tags: [FindMy, SelfHosting, ESP32, OpenSource, Tracking]
categories: ["AI", "Open Source", "Hardware", "Internet of Things", "Privacy"]
image: "https://avatars.githubusercontent.com/u/2836933?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Macless-Haystack Enables Self-Hosted FindMy Networks Without Mac Hardware

A new open-source project called Macless-Haystack unifies several existing initiatives to create an easy-to-setup custom FindMy network. The primary goal is to allow users to run this network without owning a physical or virtual Mac, and without installing the mail plugin or OpenHaystack itself.

## 🔍 Overview
Macless-Haystack is designed for research purposes, with the responsibility for use falling on the user. It streamlines the process by combining components from various projects to create a standalone solution that requires minimal hardware setup beyond the tracking devices.

## 🧩 How it works
The setup process involves generating cryptographic keys and configuring a server endpoint:
*   **Key Generation:** Users execute the `generate_keys.py` script, which requires the `cryptography` dependency. This generates a keypair, typically providing a Base64-encoded advertisement key stored in a `.keys` file.
*   **Server Setup:** Users must install an Anisette Server (specifically the `anisette-v3-server`) and start the Macless Haystack endpoint in interactive mode.
*   **Authentication:** The endpoint prompts for Apple ID, password, and two-factor authentication (2FA).
*   **Verification:** Successful configuration is indicated by the message `serving at port 6176 over HTTP`.
*   **Device Import:** Users import `PREFIX_devices.json` into their chosen application. If the frontend is not hosted on the same machine as the endpoint, the URL must be manually configured in the settings.

## ⚙️ Key details
The project integrates features from multiple upstream repositories to optimize functionality and power usage:
*   **OpenHaystack:** Stripped down to focus on the mobile application and ESP32 firmware.
*   **FindYou (Positive Security):** Incorporated for a standalone Python webserver that fetches FindMy reports.
*   **Biemster's FindMy:** Used for customizing the keypair generator to output arrays for ESP32 firmware and JSON for the Android app import.
*   **Firmware Optimizations:**
    *   ESP32 firmware includes power usage optimizations.
    *   NRF5x firmware includes battery optimization customizations.
*   **Compatibility:** Any OpenHaystack-compatible device or firmware works with Macless-Haystack, such as the ST17H66.

## 🚀 Availability
Users can download `generate_keys.py` and firmware zip files for ESP32 or NRF5x devices from the releases section of the GitHub repository. The frontend can be used as provided on GitHub, self-hosted, or accessed via an Android application.

#FindMy #SelfHosting #ESP32 #OpenSource #Tracking

---

*Source: [dchristl/macless-haystack](https://github.com/dchristl/macless-haystack)*
