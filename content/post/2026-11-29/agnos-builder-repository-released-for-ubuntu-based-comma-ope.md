---
title: "AGNOS Builder Repository Released for Ubuntu-Based Comma Operating System"
slug: "agnos-builder-repository-released-for-ubuntu-based-comma-operating-system"
description: "The AGNOS builder repository has been made available, providing the tools to build the Ubuntu-based operating system used by Comma devices. This repository builds the system and kernel components..."
date: 2026-11-29T18:07:56+05:30
tags: [AGNOS, Comma, openpilot, Ubuntu, OperatingSystem]
categories: ["AI", "Operating Systems", "Open Source Software", "Robotics", "Development Tools"]
image: "https://avatars.githubusercontent.com/u/16128714?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# AGNOS Builder Repository Released for Ubuntu-Based Comma Operating System

The AGNOS builder repository has been made available, providing the tools to build the Ubuntu-based operating system used by Comma devices. This repository builds the system and kernel components required to run the comma 3X and comma four hardware.

## 🧩 How it works
The build process packages the system and kernel into a release image. The setup, reset, and updater UIs are Python zipapps generated from openpilot. Since AGNOS packages dependencies for openpilot, developers can run a specific script to synchronize these dependencies. A smoketest for general AGNOS functionality involves running openpilot itself.

## ⚙️ Key details
- **Hardware Support**: AGNOS runs on comma 3X and comma four devices.
- **Builder Requirements**: Any system supporting a recent Docker version works, specifically requiring `docker buildx version >0.15.0`.
- **Remote Building**: Users can prefix commands with `NS=1` to build using namespace.so remote ARM64 builders.
- **Fallback Flashing**: If flashing from a build fails, a script allows downloading the latest AGNOS version for flashing.
- **Mac Specifics**: Building the kernel on macOS requires the `agnos-builder` to be on a case-sensitive filesystem (usually `disk3` on M-series and `disk1` on Intel Macs). M-series Macs may require installing `libusb` via Homebrew and creating a specific symbolic link if a "No backend available" error occurs.
- **Continuous Integration**: CI ensures kernel and system builds work and pushes images for download.

## 💡 Why it matters
AGNOS's main priority is providing a stable platform for openpilot, with the secondary priority of serving as a good platform for robotics development. While a comma device is helpful for development, significant work can be done without one. Future goals include optimizing build system speed, boot time, and CI; cleaning up the transition from Android kernel to mainline kernel; and replacing proprietary blobs with open-source versions built in the repo. Plans also include updating to Ubuntu 24.04 and reducing the image size for faster updates.

#AGNOS #Comma #openpilot #Ubuntu #OperatingSystem

---

*Source: [commaai/agnos-builder](https://github.com/commaai/agnos-builder)*
