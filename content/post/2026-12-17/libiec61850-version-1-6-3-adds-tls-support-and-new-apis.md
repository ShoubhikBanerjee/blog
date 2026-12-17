---
title: "libIEC61850 Version 1.6.3 Adds TLS Support and New APIs"
slug: "libiec61850-version-1-6-3-adds-tls-support-and-new-apis"
description: "This file is part of the documentation of **libIEC61850** (version 1.6.3). The library is an open-source (GPLv3) implementation that provides client and server functionality for IEC 61850 protocols...."
date: 2026-12-17T06:12:31+05:30
tags: [l, i, b, I, E, C, 6, 1, 8, 5, 0, O, p, e, n, S, o, u, r, c, e, I, n, d, u, s, t, r, i, a, l, I, o, T, M, M, S, P, r, o, t, o, c, o, l, G, O, O, S, E, T, L, S, 1, 2, 3]
categories: ["AI", "I", "n", "d", "u", "s", "t", "r", "i", "a", "l", "A", "u", "t", "o", "m", "a", "t", "i", "o", "n", ",", "E", "m", "b", "e", "d", "d", "e", "d", "S", "y", "s", "t", "e", "m", "s", ",", "C", "o", "m", "p", "u", "t", "e", "r", "N", "e", "t", "w", "o", "r", "k", "s", ",", "N", "e", "t", "w", "o", "r", "k", "S", "e", "c", "u", "r", "i", "t", "y"]
image: "https://avatars.githubusercontent.com/u/25686380?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# libIEC61850 Version 1.6.3 Adds TLS Support and New APIs

This file is part of the documentation of **libIEC61850** (version 1.6.3). The library is an open-source (GPLv3) implementation that provides client and server functionality for IEC 61850 protocols. It is written in C (C99 standard) to ensure maximum portability across platforms including Linux, Windows, macOS, and embedded systems.

## 🔍 Overview

The library implements core IEC 61850 protocol features including MMS client/server, GOOSE (IEC 61850-8-1), and Sampled Values (SV - IEC 61850-9-2). It supports report control blocks (buffered and unbuffered), online configuration, data access services, and model discovery.

## ⚙️ Protocol & Feature Support

*   **Communication Protocols:** MMS client/server, GOOSE, SV, R-Session (R-GOOSE/R-SMV), and TLS (IEC 62351-3/4)
*   **Data Services:** All data set services (get, set, browse), log service, setting group handling, dynamic data set creation and deletion
*   **File Services:** MMS file services for browsing, getting, setting, deleting, renaming, and downloading COMTRADE files
*   **Configuration:** Online report control block configuration, data model discovery and browsing

## 🛡️ TLS Support

The documentation specifies several TLS backends to secure communications:

| Feature | Details |
|---|---|
| **mbedtls 2.28 LTS** | Supports TLS versions up to 1.2 |
| **mbedtls 3.6.0** | Supports TLS 1.2 and 1.3 only |
| **OpenSSL 3.5.7** | For MMS TLS support |

For OpenSSL MMS TLS support, the SDK must be placed in the `dependencies/OpenSSL-3.5.7-LTS` directory.

## 🚀 APIs and Build Options

Support is provided for C, C#/.NET, and an experimental Python API. The library supports CMake and make build scripts. Windows examples are built automatically when using CMake.

#l #i #b #I #E #C #6 #1 #8 #5 #0 #, # #O #p #e #n #S #o #u #r #c #e #, # #I #n #d #u #s #t #r #i #a #l #I #o #T #, # #M #M #S #P #r #o #t #o #c #o #l #, # #G #O #O #S #E #, # #T #L #S #1 #2 #3

---

*Source: [mz-automation/libiec61850](https://github.com/mz-automation/libiec61850)*
