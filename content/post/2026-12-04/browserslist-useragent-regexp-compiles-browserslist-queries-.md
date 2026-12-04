---
title: "browserslist-useragent-regexp compiles Browserslist queries to regex for client‑side UA detection"
slug: "browserslist-useragent-regexp-compiles-browserslist-queries-to-regex-for-clientside-ua-detection"
description: "A new utility, browserslist-useragent-regexp, compiles a Browserslist query into a regular expression that can be used to test browser user‑agent strings on the client."
date: 2026-12-04T22:07:22+05:30
tags: [browserslist, regex, clientside, webperformance]
categories: ["AI", "Web Development", "Front-End Tools", "JavaScript", "Build Tools"]
image: "https://avatars.githubusercontent.com/u/37521022?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# browserslist-useragent-regexp compiles Browserslist queries to regex for client‑side UA detection

A new utility, browserslist-useragent-regexp, compiles a Browserslist query into a regular expression that can be used to test browser user‑agent strings on the client.

## 🔍 Overview
- Compiles a browserslist query to a RegExp for testing browser user‑agent strings.
- Enables client‑side detection of supported browsers (simplest example).

## ⚙️ Installation
- `pnpm add -D browserslist-useragent-regexp`
- `npm i -D browserslist-useragent-regexp`
- `yarn add -D browserslist-useragent-regexp`

## 🛠️ How it works
- Create a `.browserslistrc` configuration file.
- Add a script to `package.json` that runs the compilation step.
- Run the script to generate the regular expression file.
- Import the generated regex from the created file in your client code.

## 🚀 Usage (CLI)
- `pnpm browserslist-useragent-regexp [query] [...options]`
- `npx browserslist-useragent-regexp [query] [...options]`
- `yarn exec -- browserslist-useragent-regexp [query] [...options]`
- Short alias: `pnpm bluare [query] [...options]`
- Provide a browserslist query manually; this overrides any project‑wide browserslist configuration.
- Options include printing the message, printing additional regex info, ignoring differences in patch or minor browser versions.

## 📈 Performance
- Testing user‑agents with the generated regex is faster than using the `matchesUA` method from browserslist‑useragent (see gist).

## 📚 Resources
- Demo: https://browserslist.github.io/browserslist-useragent-regexp/demo.html (sources and build script linked).
- Article: "Smart Bundling: Shipping legacy code to only legacy browsers" – describes server‑side bundle selection with browserslist‑useragent.
- Article: "Speed up with Browserslist" – discusses differential resource loading with this utility.
- Development inspired by a proposal from Mathias Bynens (Twitter link).


#browserslist #regex #client-side #web-performance

---

*Source: [browserslist/browserslist-useragent-regexp](https://github.com/browserslist/browserslist-useragent-regexp)*
