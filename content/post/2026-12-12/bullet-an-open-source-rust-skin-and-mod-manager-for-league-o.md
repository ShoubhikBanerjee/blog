---
title: "Bullet: An Open-Source Rust Skin and Mod Manager for League of Legends"
slug: "bullet-an-open-source-rust-skin-and-mod-manager-for-league-of-legends"
description: "Bullet is an open-source League of Legends skin changer and custom mod manager developed in Rust for Windows and macOS. The tool enables players to load skins, chromas, and custom modifications..."
date: 2026-12-12T12:07:58+05:30
tags: [LeagueOfLegends, Rust, OpenSource, GameMods]
categories: ["AI", "Gaming", "Open Source Software", "Game Customization"]
image: "https://avatars.githubusercontent.com/u/109770894?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Bullet: An Open-Source Rust Skin and Mod Manager for League of Legends

Bullet is an open-source League of Legends skin changer and custom mod manager developed in Rust for Windows and macOS. The tool enables players to load skins, chromas, and custom modifications locally at the start of a match without modifying Riot's game files. Currently, Bullet is non-functional following the latest Vanguard Skin update.

## 🔍 Overview
Bullet manages .fantome and .modpkg files, supporting customization across all Riot servers including WeGame/CN and Classic Rift (JADE). The application is available in English, Português (BR), and Español.

## 🧩 How it works
The manager reads installed League of Legends archives (DATA/FINAL/Champions/*.wad.client) to generate and load assets. 

* **Memory Loading:** Overlays are built separately and loaded into memory at the start of a match.
* **Interface:** Users can operate through Bullet's desktop window or a native in-client carousel.
* **No Dependencies:** The tool does not require or use Pengu Loader.
* **Permissions:** On Windows, the application requests Administrator permission once on launch to allow switching between Window and Native In-Client modes without repeated UAC prompts.

## ⚙️ Key details
Bullet supports a comprehensive library of assets, including more than 170 champions and over 9,000 skins. It also provides localized loading-screen names.

| Category | Supported Customizations |
| :--- | :--- |
| Champion Content | Skins, chromas, Exalted forms (Ctrl+5), Ultimate, and Hall of Legends forms |
| Identity | Summoner Icons, Borders, Banners, Titles, and Tokens |
| TFT Cosmetics | Tacticians, Booms, Portals, and Arenas |
| Custom Mods | Imported and repaired skins, maps, HUDs, fonts, and announcers |

## 🚀 Availability
While Bullet primarily functions locally, it includes a "Party Mode" for users who wish to share their customizations with others. 

* **Local Use:** Content is only visible locally by default.
* **Party Mode:** Allows skin and identity synchronization with up to 5 friends.
* **Encryption:** Party Mode utilizes end-to-end encryption (X25519 + ChaCha20-Poly1305).

#LeagueOfLegends #Rust #OpenSource #GameMods

---

*Source: [Isllanrx/Bullet](https://github.com/Isllanrx/Bullet)*
