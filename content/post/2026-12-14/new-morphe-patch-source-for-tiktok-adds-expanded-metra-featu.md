---
title: "New Morphe Patch Source for TikTok Adds Expanded Metra Features and Color Themes"
slug: "new-morphe-patch-source-for-tiktok-adds-expanded-metra-features-and-color-themes"
description: "A new Morphe patch source for TikTok has been developed, continuing work from earlier community patch sets, including ReVanced. This update adapts existing features and tests them against newer..."
date: 2026-12-14T06:10:39+05:30
tags: [MorphePatcher, TikTokModding, ReVanced, Metra]
categories: ["AI", "Software Development", "Mobile Applications", "Open Source"]
image: "https://avatars.githubusercontent.com/u/131003867?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# New Morphe Patch Source for TikTok Adds Expanded Metra Features and Color Themes

A new Morphe patch source for TikTok has been developed, continuing work from earlier community patch sets, including ReVanced. This update adapts existing features and tests them against newer TikTok builds, introducing a development build for global TikTok releases with an expanded feature set.

## 🔍 Overview

The project bridges previous community work and newer releases to deliver advanced modding capabilities:
- **Current Target**: TikTok 46.2.3.
- **Next Dev Build**: Targets global TikTok 48.1.3 (package `com.zhiliaoapp.musically`) with Morphe Patcher 2.8.2 and the expanded Metra feature set.
- **HushFeed Integration**: Adapts the expanded Metra feature set from HushFeed v0.87.0 (commit `65400ac84d477f995addbd15892d0446cd0446cd26fb18`) to global TikTok 48.1.3 (version code 2024801030).
- **Interface Upgrades**: Uses HushFeed's settings layout, navigation, and category pages, while keeping Metra branding, support and donation links, strict Anti-slop filtering, saved-setting migrations, Balanced download quality, and configurable OLED dimming.

## ⚙️ Key details

This release delivers several distinct feature groups that expand user customization, privacy, and inbox logging:
- **Color Customization**: Users can swap TikTok's main red buttons and red text for blue, green, purple, orange, teal, a typed color code, or the system wallpaper theme on Android 12 and up. Unread dots, counts, feed like hearts, save bookmarks, follow plus icons, and Lynx page text can also be colored. These settings can be changed later in Metra settings > App without repatching.
- **Privacy and Bulk Management**: Adds several one-by-one automated actions to Metra settings > Privacy, including "Remove all reposts", "Remove all likes", "Clear Favorites", "Remove all comments", "Remove selected comments", and "Unfollow accounts that don't follow you back". These execute through TikTok's own requests with a pause between each action and stop on the first encountered error. A switch also enables one-tap video removal from Liked videos, Favorites, or Reposts.
- **Active Status Logging**: Keeps a local log of when people in your inbox were shown as active, which is stored on your phone only. This starts turned off and can be enabled in Metra settings > Inbox for contacts who share their activity status with you.
- **Unfinished Saves Recovery**: If TikTok closes while files are saving, a recovery banner names the unfinished or unconfirmed saves and lists the number of missing files upon the next launch. Saves do not automatically resume, and already saved files in the gallery are left alone. The local recovery record holds no links or tokens. On Android 9 and older, the unfinished file path is displayed and can include the creator and video ID until confirmed.

## 🧩 How it works

The development bundle splits patches and requires precise manager coordination to apply correctly:
- **Patch Selection**: Simple mode in Morphe Manager selects 145 default patches from this bundle, while the remaining 17 patches must be selected separately. Activating a patch enables its corresponding settings, which retain their default configurations.
- **Validation and Testing**: Developers validated the release using strict APK patching with both the 145 default and all 162 patches, the complete Android bundle, 15 exact-APK comment/cache checks, and targeted host regressions. The signed APK was update-installed and emulator-tested for search, settings navigation, launch, and OLED controls.

## 🚀 Availability

To test this development bundle, users must run Morphe Manager 2.10.2 or newer and enable prerelease source updates. Older managers are unsupported as they cannot load the Patcher 2.8 API.

#MorphePatcher #TikTokModding #ReVanced #Metra

---

*Source: [icysymmetra/tiktok-patches-for-morphe](https://github.com/icysymmetra/tiktok-patches-for-morphe)*
