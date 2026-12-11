---
title: "Critical Unpatched Vulnerabilities Discovered in Python orjson Library"
slug: "critical-unpatched-vulnerabilities-discovered-in-python-orjson-library"
description: "Critical vulnerabilities have been found in the orjson Python/C JSON parsing library, and no patched version is currently available."
date: 2026-12-11T18:15:43+05:30
tags: [orjson, Python, Security, OpenSource]
categories: ["AI", "Software Security", "Open Source", "Python"]
author: "Shoubhik Banerjee"
draft: false
---

# Critical Unpatched Vulnerabilities Discovered in Python orjson Library

Critical vulnerabilities have been found in the orjson Python/C JSON parsing library, and no patched version is currently available.

## 🔍 Overview
- Unpatched critical vulnerabilities exist in orjson.
- The vulnerabilities affect handling JSON from untrusted sources.

## ⚙️ Details
- Trail of Bits found critical vulnerabilities in the orjson library.
- The maintainer has not released a patched version.

## 📊 Impact
- Using orjson to handle JSON from untrusted sources is a very common use case.
- You should act now if you rely on this library.
- According to gitranks, orjson is the 155th most popular package on PyPI with 227 million monthly downloads.

## 🛠️ Mitigation
- Remove orjson entirely, or switch to the new meteorjson fork.
- Check that none of the software or libraries you use depend on orjson.

## 📈 Popularity
- Rank: 155th on PyPI (gitranks).
- Monthly downloads: 227 million.

## 📦 Dependents
- vLLM
- AutoGPT
- Streamlit
- DSPy
- many more

#orjson #Python #Security #OpenSource

---

*Source: [Unpatched critical vulnerabilities in orjson](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/)*
