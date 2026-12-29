---
title: "Meta Astryx Design System Reaches 36K Stars and Gains Mobile and AI Agent Support"
slug: "meta-astryx-design-system-reaches-36k-stars-and-gains-mobile-and-ai-agent-support"
description: "In June 2026, Meta open-sourced Astryx, a design system built from eight years of lessons learned from internal usage at Meta, and it has since seen significant growth in community adoption and..."
date: 2026-12-29T06:11:37+05:30
tags: [Meta, OpenSource, DesignSystems, Astryx, FrontEnd]
categories: ["AI", "Open Source", "Front End Development", "Design Systems", "AI Agents"]
image: "https://engineering.fb.com/wp-content/uploads/2026/12/Astryx-Building-a-Design-System-With-the-Community-hero.png"
author: "Shoubhik Banerjee"
draft: false
---

# Meta Astryx Design System Reaches 36K Stars and Gains Mobile and AI Agent Support

In June 2026, Meta open-sourced Astryx, a design system built from eight years of lessons learned from internal usage at Meta, and it has since seen significant growth in community adoption and feature development. As of December 15, 2026, the repository had attracted over 36,000 GitHub stars and over 2,800 forks.

## 🧩 How it works
- Astryx builds on StyleX, an open-source styling system that compiles authored styles to atomic CSS.
- It adds component conventions, themes, and patterns to help teams assemble complete interfaces.
- The official library relies on React for the component model, though community members have adapted the visual language to other frameworks like Vue and Svelte.
- An AI agent can use the Astryx CLI to find components, inspect APIs, and start from templates for the project's installed version.
- The design system acts as a skill, providing developers with guidance, components, examples, and templates.

## ⚙️ Key details
- A community-shared improvement, initiated by a developer building an Arabic- and Kurdish-language application, triggered a broader internationalization effort including message catalogs, locale-aware text, and right-to-left layout checks.
- RichText, a Lexical-based editing field, was announced as a stable package.
- Astryx became available in v0, an AI tool for building web apps and interfaces.
- Version 0.6.0 made the library responsive on the web, allowing components to adapt to narrow screens.
- Version 0.7.0 improved mobile behavior for menus, sheets, dialogs, and toasts, adding gesture support for common touch interactions.
- Components follow WAI-ARIA keyboard patterns, and automated accessibility tests were included in release checks.

## 🚀 Availability
- The project’s main website recorded over 808,000 visitors since launch.
- Between June 18 and December 15, 2026, the @astryxdesign/core package recorded over 7.7 million npm downloads, and @astryxdesign/cli recorded over 4.3 million downloads, totaling over 12 million.
- By December 15, 2026, 176 external contributors had opened 974 community-labeled pull requests, with 615 merged.

## 💡 Why it matters
- Feedback from agents on the need for machine-readable guidance, version-matched examples, and predictable APIs shaped the Astryx CLI, templates, documentation, and vibe-test approach.
- Recent work has shifted toward hardening real workflows, including validation timing in forms, mobile state and focus, rich-text and table behavior, and more efficient tooling.

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-1b.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-2.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Astryx-image-3b.png)

#Meta #OpenSource #DesignSystems #Astryx #FrontEnd

---

*Source: [Astryx: Building a Design System With the Community](https://engineering.fb.com/2026/12/28/open-source/astryx-building-a-design-system-with-the-community/)*
