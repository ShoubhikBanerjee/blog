---
title: "New Project Released Under Unlicense With CI/CD Pipeline"
slug: "new-project-released-under-unlicense-with-ci-cd-pipeline"
description: "A new software project has been released under the Unlicense, embracing the unrestricted sharing principles of early hacker culture and early UNIX. The project includes a GitHub Actions workflow to..."
date: 2026-12-11T12:10:48+05:30
tags: [Unlicense, OpenSource, HackerCulture, IOS, CICD, BuildAutomation]
categories: ["AI", "Software Development", "Open Source", "iOS Development", "DevOps"]
image: "https://avatars.githubusercontent.com/u/111606963?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Project Released Under Unlicense With CI/CD Pipeline

A new software project has been released under the Unlicense, embracing the unrestricted sharing principles of early hacker culture and early UNIX. The project includes a GitHub Actions workflow to automatically build an iOS application (IPA) on macOS 15.

## 🔍 Overview
- The project follows the Unlicense license, allowing use, modification, sale, and renaming without restriction.
- It explicitly references early hacker culture and early UNIX as models of unrestricted software sharing.
- The project is currently described as "not the final version" and "to be continued."

## 📜 Licensing Philosophy
- The Unlicense is chosen to avoid restrictive terms that discourage sharing.
- The philosophy prioritizes code usability and improvement over content attribution.
- This approach aligns with the "unrestricted" nature of early hacker culture and early UNIX.

## ⚙️ Build Configuration
- The project uses GitHub Actions for continuous integration.
- Build trigger: pushes to the "main" branch, with manual workflow dispatch option.
- Runner: macOS 15 (macos-15).
- Build steps:
  - Checkout code using actions/checkout@v3.
  - Compile using `make`.
  - Upload artifact using actions/upload-artifact@v4, output file: APP.ipa.

Build settings (from Makefile):
| Setting | Value |
|---|---|
| Build directory | $(BASEDIR)/build |
| Install directory | $(BUILD_DIR)/install |
| Xcode project | APP.xcodeproj |
| Scheme | APP |
| Configuration | Release |
| SDK | iphoneos |
| Derived data path | $(BUILD_DIR) |

## 🚧 Current Status
- The project is labeled "未完待续" (to be continued) and "不是最终版本" (not the final version), indicating ongoing development.

## 💡 Why It Matters
- The project's licensing choice is motivated by the belief that restrictive code terms discourage sharing.
- It emphasizes that code being usable and improvable is more important than ownership or attribution.
- By adopting the Unlicense, the project aims to lower barriers for contribution and reuse.

#Unlicense #OpenSource #HackerCulture #IOS #CICD #BuildAutomation

---

*Source: [pxx917144686/APP](https://github.com/pxx917144686/APP)*
