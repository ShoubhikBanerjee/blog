---
title: "ijson-pyodide 3.6.0.post1 released for Pyodide"
slug: "ijson-pyodide-3-6-0-post1-released-for-pyodide"
description: "The ijson Python streaming JSON parser library now has a WebAssembly/Pyodide wheel on PyPI, addressing the lack of such a wheel for the library. This release is a stop-gap until the ijson library has..."
date: 2026-12-19T12:07:39+05:30
tags: [ijson, Pyodide, WebAssembly, Python, PyPI]
categories: ["AI", "Python", "Web Development", "Data Processing"]
author: "Shoubhik Banerjee"
draft: false
---

# ijson-pyodide 3.6.0.post1 released for Pyodide

The ijson Python streaming JSON parser library now has a WebAssembly/Pyodide wheel on PyPI, addressing the lack of such a wheel for the library. This release is a stop-gap until the ijson library has its own WebAssembly/Pyodide wheel.

## 🔍 Overview
- ijson-pyodide 3.6.0.post1 is a release of the ijson Python streaming JSON parser library with the YAJL C backend compiled to WebAssembly for Pyodide.
- This release addresses the need for a Pyodide wheel for the ijson library, which didn't have one on PyPI.

## ⚙️ Key details
- The release is available on PyPI and can be used in pyproject.toml like this:
  ```
  dependencies = [
    "ijson; sys_platform != 'emscripten'",
    "ijson-pyodide; sys_platform == 'emscripten'",
  ]
  ```
- This release is a stop-gap until the ijson library has its own WebAssembly/Pyodide wheel.

## 🚀 Availability
- The release is available on PyPI and can be used in Pyodide environments.

## 💡 Why it matters
- This release addresses the need for a Pyodide wheel for the ijson library, which is a popular Python streaming JSON parser library.
- The release is a stop-gap until the ijson library has its own WebAssembly/Pyodide wheel, which will make it easier to use the library in Pyodide environments.

#ijson #Pyodide #WebAssembly #Python #PyPI

---

*Source: [Release: ijson-pyodide 3.6.0.post1](https://simonwillison.net/2026/Dec/18/ijson-pyodide/)*
