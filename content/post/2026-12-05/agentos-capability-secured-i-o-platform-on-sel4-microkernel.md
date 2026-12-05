---
title: "agentOS: Capability-Secured I/O Platform on seL4 Microkernel"
slug: "agentos-capability-secured-i-o-platform-on-sel4-microkernel"
description: "agentOS is a bootable, capability-secured I/O and isolation platform built on the seL4 microkernel. It owns devices in user mode and hosts Linux and FreeBSD as virtio guests. QEMU serves as the..."
date: 2026-12-05T22:07:35+05:30
tags: [agentOS, seL4, Microkernel, Virtualization, SystemSecurity]
categories: ["AI", "Operating Systems", "Virtualization", "System Security", "Embedded Systems"]
image: "https://avatars.githubusercontent.com/u/5066252?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# agentOS: Capability-Secured I/O Platform on seL4 Microkernel

agentOS is a bootable, capability-secured I/O and isolation platform built on the seL4 microkernel. It owns devices in user mode and hosts Linux and FreeBSD as virtio guests. QEMU serves as the hardware emulator for prototyping, with the same driver protection domains (PDs) that own QEMU's virtio devices intended to own real devices on a board.

## 🔍 Overview
- **seL4** is the only kernel-mode code (EL2 on AArch64) and is never modified.
- The platform uses a **root task** that distributes untyped memory, CSpaces, VSpaces, and initial capabilities to a fixed set of PDs before parking; it enforces no policy after spawn.
- **Driver PDs** own exactly one device class each (a device frame plus its IRQ).
- **Virtualizer PDs** own no device; they are the only multiplexer for a class, moving data between clients over sDDF-shaped shared-memory queues with seL4 notifications.
- **VMM PDs** run a vCPU and vGIC and emulate virtio-mmio net, block, and console devices for a guest using `libvmm`. Guests run unmodified in-tree virtio drivers and never see host MMIO.
- **Native agents** are clients of the virtualizers and are not in the trusted computing base.

## ⚙️ Key details
The default AArch64 image boots 15 PDs. The list of these PDs is checked in two places that must agree: `kernel/agentos-root-task/src/system_desc_aarch64.c` (what the root task spawns) and `kernel/agentos-root-task/agentos.toml` (what is bundled into the image).

| Name | Function |
| :--- | :--- |
| `nameserver` | Service name registry; spawned first |
| `log_drain` | Log ring drain |
| `serial_pd` | Owns the PL011 UART frame + IRQ |
| `virtio_blk` | Owns QEMU virtio-blk (bus.8) and the bounded DMA window |
| `block_pd` | Block service |
| `net_pd` | Owns QEMU virtio-net (bus.16) |
| `net_virt` | Network virtualizer; no device, no IRQ |
| `blk_virt` | Block virtualizer; no device, no IRQ |
| `serial_virt` | Serial queue virtualizer; no device, no IRQ |
| `operator_session` | Read-only native serial client |
| `guest_vmm_primary` | vCPU, vGIC, emulated virtio for the primary guest |
| `vm_manager` | Guest lifecycle control (create, bind, status) |
| `cc_pd` | Owns QEMU virtio-serial (bus.2); prints `agentOS boot complete` |
| `fault_handler` | Fault endpoint for the other PDs |

Additional PDs including `guest_vmm_secondary`, `fault_inject`, `test_runner`, and `event_bus` are added only to the image variants that use them (dual-guest, fault-injection, and TAP test images).

#agentOS #seL4 #Microkernel #Virtualization #SystemSecurity

---

*Source: [jordanhubbard/agentos](https://github.com/jordanhubbard/agentos)*
