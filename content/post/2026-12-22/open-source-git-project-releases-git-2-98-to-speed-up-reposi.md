---
title: "Open Source Git Project Releases Git 2.98 to Speed Up Repository Pushes"
slug: "open-source-git-project-releases-git-2-98-to-speed-up-repository-pushes"
description: "The open source Git project has released Git 2.98, a new feature release that speeds up pushes into large repositories and improves performance for repositories sharing objects through alternates...."
date: 2026-12-22T06:20:21+05:30
tags: [Git, OpenSource, DevOps, SoftwareEngineering]
categories: ["AI", "Open Source", "Developer Tools", "Software Engineering"]
image: "https://blog.github.com/media/blog/highlights-from-git-2-98/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# Open Source Git Project Releases Git 2.98 to Speed Up Repository Pushes

## 🔍 Overview
The open source Git project has released Git 2.98, a new feature release that speeds up pushes into large repositories and improves performance for repositories sharing objects through alternates. This release includes 707 non-merge commits and credits 161 contributors. After deliberately skipping several version numbers since Git 2.56.1, this release signals that the transition to Git 3.0 is approaching.

## 🧩 Faster Connectivity Checks
Before a server accepts a push, or when a client runs `git fetch`, Git performs a connectivity check to ensure that every commit, directory, and file reachable from the updated branches exists and is complete. 

Historically, this check read the entire directory tree of the existing commits at the edge of the new history. Git 2.98 introduces a new alternative contributed by Kristofer Karlsson, selected via the `transfer.connectivityCheck` setting:

* **Incremental Mode:** Git visits incoming commits from oldest to newest and compares each commit's top-level tree with its parents' trees. It descends only into entries whose object IDs differ, meaning unchanged subdirectories cost a single comparison regardless of their size.
* **Auto Mode:** Automatically chooses the incremental check for up to 1,000 incoming commits (or a custom cutoff defined with `auto=<n>`), and falls back to the full check otherwise.

This optimization brings substantial performance gains:
* **Synthetic Repository Benchmarks:** On a synthetic repository with 200,000 files across 200 directories, pushing a single-file change took just 19 to 20 ms with the incremental check, compared to 68 to 72 ms with the full check.
* **Monorepo Performance:** Across eleven large monorepos, CPU time spent on connectivity checks fell by 68% to 98%, reducing the median time servers spent handling a push by 1.5 to 3.3 seconds.
* **GitHub-wide Impact:** Across all of GitHub, the 95th-percentile connectivity check time fell from 147 ms to 58 ms.

Additionally, Git 2.98 includes three fixes that make borrowing objects through alternates cheaper, reported or written by contributors from Atlassian, GitLab, and Spotify.

## 🚀 The Road to Git 3.0
Jumping directly from Git 2.56.1 to 2.98.0 is a deliberate signal that Git 3.0 is approaching. The project's release plan consists of:

* **Git 2.98.0 & Git 2.99.0:** Regular feature releases.
* **Git 2.99.1:** A bug-fix release that maintains existing defaults.
* **Git 3.0.0:** A major release that includes those same bug fixes but introduces breaking changes for third-party tools by changing key defaults.

These breaking changes will include making SHA-256 the default for object IDs in new repositories, making reftable the default for storing references (branches and tags) in new repositories, and requiring Rust to build Git from source. Tooling maintainers can test against SHA-256 and reftable today, while those who build Git from source should verify that their build environments have a Rust toolchain.

![figure](https://blog.github.com/images/categories/open-source.png)

![figure](https://blog.github.com/images/categories/engineering.png)

#Git #OpenSource #DevOps #SoftwareEngineering

---

*Source: [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)*
