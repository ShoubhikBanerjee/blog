---
title: "Red Giant Keying Suite 2026.2 Update Adds Matte Refine Panel and Performance Enhancements"
slug: "red-giant-keying-suite-2026-2-update-adds-matte-refine-panel-and-performance-enhancements"
description: "The Red Giant Keying Suite for Windows desktop compositing hosts has been updated to version 2026.2. The release introduces new matte refinement features, fixes color pipeline and spill suppression..."
date: 2026-12-18T22:09:11+05:30
tags: [RedGiant, KeyingSuite, VisualEffects, VFX, OFX]
categories: ["AI", "Visual Effects", "Software Updates", "Video Production"]
image: "https://avatars.githubusercontent.com/u/369389134?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Red Giant Keying Suite 2026.2 Update Adds Matte Refine Panel and Performance Enhancements

The Red Giant Keying Suite for Windows desktop compositing hosts has been updated to version 2026.2. The release introduces new matte refinement features, fixes color pipeline and spill suppression issues, and modifies how legacy plug-ins are handled.

## 🔍 What's New in Version 2026.2

- **Matte Refine Panel**: Adds per-channel edge contraction and feather controls designed for detailed hair and motion-blur matte extraction.
- **Legacy Plug-in Removal**: The standalone Key Correct plug-in has been removed from the installer and folded into the Keying Suite panel. Existing projects load Key Correct via a compatibility shim.
- **Spill Suppression Fix**: Resolved an issue where spill suppression shifted skin tones toward magenta on green screens lit with mixed LED and tungsten sources.
- **Render Queue Optimization**: Improved throughput on 4K and 6K compositions by caching keyed alpha between frames during preview.
- **Multi-Monitor Bridge Update**: Updated the bundled OFX host bridge to ensure keying results match the host color pipeline on multi-monitor setups.
- **Directory Updates**: Plug-ins install to the standard Red Giant directory, and the 32-bit legacy folder is no longer created. The bundle manager displays the path under the plug-in details panel.

## ⚙️ Core Capabilities

- Keys green, blue, and mixed backgrounds with adjustable tolerance, softness, and gain controls.
- Suppresses background spill while preserving foreground color on skin and fabric.
- Extracts and refines mattes using edge shrink, blur, and per-channel correction controls.
- Cleans key noise and isolated holes using masked cleanup and garbage matte tools.
- Preserves semi-transparent edges for subjects such as hair, glass, smoke, and motion blur.
- Exposes all keying parameters to host keyframe animation and expression controls.
- Stores background color, tolerance, and spill settings independently per instance, allowing green and blue shots to exist in the same composition without preset switching.
- Ships as OFX plug-ins that load directly into supported Windows compositing hosts, displaying standard parameter groups across hosts listed in the manifest (including Freeform).
- Includes a built-in preset browser to save key and refine setups per project.

## 🔄 Migration and Installation

Before installing version 2026.2, users must take specific steps to preserve custom presets:

1. Back up the Red Giant preset folder under your Windows user profile.
2. Export any project-level keying presets you want to keep.
3. Run the 2026.2 installer over your existing installation.
4. Restart the compositing host and open a project using legacy Key Correct effects to confirm the compatibility shim loads.
5. Custom Key Correct presets stored in the old user presets folder are not read by the shim; rebuild them once in the new Matte Refine panel and save them to the preset browser.

Version 2026.2 reads the 2025.x project format and automatically converts settings on first load. Red Giant and Keying Suite are trademarks of Maxon Computer GmbH. This documentation is independent and is not endorsed by the vendor.

#RedGiant #KeyingSuite #VisualEffects #VFX #OFX

---

*Source: [East-app-light/red-giant-keying-suite](https://github.com/East-app-light/red-giant-keying-suite)*
