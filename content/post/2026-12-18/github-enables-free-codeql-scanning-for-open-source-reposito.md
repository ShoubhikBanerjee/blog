---
title: "GitHub Enables Free CodeQL Scanning for Open Source Repositories"
slug: "github-enables-free-codeql-scanning-for-open-source-repositories"
description: "GitHub now allows maintainers of open source repositories to enable Code Scanning with CodeQL for free to detect vulnerabilities in their projects. This integration allows static code analysis to be..."
date: 2026-12-18T22:09:11+05:30
tags: [GitHub, CodeQL, OpenSource, Security, StaticAnalysis]
categories: ["AI", "Security", "Open Source", "Developer Tools", "Engineering"]
image: "https://blog.github.com/media/blog/adding-custom-codeql-queries-to-code-scanning/header.png"
author: "Shoubhik Banerjee"
draft: false
---

# GitHub Enables Free CodeQL Scanning for Open Source Repositories

GitHub now allows maintainers of open source repositories to enable Code Scanning with CodeQL for free to detect vulnerabilities in their projects. This integration allows static code analysis to be performed directly within the GitHub ecosystem.

## 🔍 Overview
CodeQL is a static code analysis tool built into GitHub’s Code Scanning that finds vulnerabilities in code. It operates by taking the source code of a project, parsing it into a database of facts known as a CodeQL database, and running specialized queries that spot vulnerable patterns.

## 🧩 How it works
Code Scanning launches a GitHub Actions workflow which runs CodeQL analyses for various vulnerability types and uploads the results to the Code Scanning tab of the repository. Users can configure this setup in three ways:

*   **Default setup**: Automatically chooses the languages to analyze, the query suite to run, and the events that trigger scans.
*   **Advanced setup**: Adds the CodeQL workflow to the repository using an automatically generated file.
*   **External CI system**: Runs the CodeQL CLI directly and uploads results to GitHub.

In the advanced setup, the workflow file includes specific steps such as checking out code with `actions/checkout`, initializing CodeQL with `github/codeql-action/init`, optionally building code with `github/codeql-action/autobuild`, and performing analysis with `github/codeql-action/analyze`.

## ⚙️ Key details
The generated Actions workflow contains a matrix specifying languages and build modes. By default, it includes all CodeQL-supported languages found in the repository at the time of creation. For compiled languages, users may need to use `autobuild` mode, where CodeQL infers build steps, or `manual` mode, where build steps are explicitly listed. The `init` step allows configuration of additional query suites or custom queries.

GitHub provides three query suites for each language:

| Query Suite | Description |
| :--- | :--- |
| Default | Included in the Default setup; contains selected queries with the lowest false positive rates. |
| security-extended | Contains queries from the default suite plus additional security-related queries that may have higher false positive rates. |
| security-and-quality | Contains queries in security-extended plus additional queries that spot issues related to quality. |

Users can also filter out files and paths to ignore using `paths-ignore` to prevent alerts for specific files.

## 🚀 Availability
Maintainers of open source repositories on GitHub can enable this service for free. Examples of code scanning configurations are drawn from projects like `Exiv2/exiv2` and `pypi/warehouse` to visualize available options, such as setup steps for installing Python and dependencies.

![figure](https://blog.github.com/images/categories/security.png)

![figure](https://blog.github.com/images/categories/open-source.png)

#GitHub #CodeQL #OpenSource #Security #StaticAnalysis

---

*Source: [Adding custom CodeQL queries to Code Scanning](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)*
