---
title: "unkernel: A Real Linux Kernel Compiled to WebAssembly"
slug: "unkernel-a-real-linux-kernel-compiled-to-webassembly"
description: "A new open-source project called unkernel has emerged, allowing a real Linux kernel to run as a WebAssembly (WASM) application. Created by Pooya Parsa, who is known as the maintainer and creator of..."
date: 2027-01-01T18:07:03+05:30
tags: [WebAssembly, Linux, OpenSource, CloudComputing, Sandboxing]
categories: ["AI", "Systems Programming", "Web Technologies", "Cloud Infrastructure"]
author: "Shoubhik Banerjee"
draft: false
---

# unkernel: A Real Linux Kernel Compiled to WebAssembly

A new open-source project called unkernel has emerged, allowing a real Linux kernel to run as a WebAssembly (WASM) application. Created by Pooya Parsa, who is known as the maintainer and creator of Nitro, H3, and UnJS, the project launched in November and is already seeing significant activity.

## 🔍 Overview

unkernel is distinct from previous browser-based Linux solutions. While v86 is a project that runs Linux in WebAssembly by emulating an entire computer, unkernel offers a smaller and faster mechanism. In unkernel, system calls are handled directly by the kernel running as native WASM.

## 🧩 How it works

The technology enables the execution of Linux micro-VMs in constrained environments. One notable application involves the project "computerplease" by Steve Faulkner, which uses unkernel to run full Linux machines inside Cloudflare's Durable Objects. The system is capable of producing standard Linux output, such as:

`Linux unkernel 7.3.4+ #603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux`

## ⚙️ Key details

- **Developer**: Pooya Parsa, known for maintaining Nitro, H3, and UnJS.
- **Architecture**: The Linux kernel is compiled to WebAssembly.
- **Comparison**: Unlike v86, which emulates a full computer, unkernel handles syscalls directly via the native WASM kernel for improved efficiency.
- **Libraries**: `unkernel-rs` provides Rust and Python packages.
- **Engine**: Uses Wasmtime as the WebAssembly engine.
- **VM Type**: Runs Linux 7.x micro-VMs.

## 🚀 Availability

The project has been active since November. It is currently designed to work effectively in web browsers, but developers are also looking toward its utility in server-side environments.

## 💡 Why it matters

Beyond browser usage, unkernel presents a potential application as a robust sandbox for server-side code. The ability to run isolated, low-overhead Linux instances makes it a relevant tool for secure code execution.

#WebAssembly #Linux #OpenSource #CloudComputing #Sandboxing

---

*Source: [unkernel](https://simonwillison.net/2026/Dec/31/unkernel/)*
