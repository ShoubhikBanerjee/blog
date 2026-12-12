---
title: "Critical orjson Vulnerabilities Remain Unpatched Despite Coordinated Disclosure Attempts"
slug: "critical-orjson-vulnerabilities-remain-unpatched-despite-coordinated-disclosure-attempts"
description: "Multiple critical vulnerabilities in orjson, a popular Python library for processing JSON data, remain unpatched. Researchers warn that attackers could exploit these flaws to escalate privileges,..."
date: 2026-12-12T22:07:44+05:30
tags: [orjson, PythonSecurity, CVE2026111182, TrailOfBits, OpenSource, VulnerabilityDisclosure]
categories: ["AI", "Security", "Programming Languages", "Software Development", "Cybersecurity"]
image: "https://www.bleepstatic.com/content/hl-images/2026/12/11/Python_Package_Pipeline.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Critical orjson Vulnerabilities Remain Unpatched Despite Coordinated Disclosure Attempts

Multiple critical vulnerabilities in orjson, a popular Python library for processing JSON data, remain unpatched. Researchers warn that attackers could exploit these flaws to escalate privileges, access sensitive information, and execute arbitrary code, affecting a wide range of web applications and data processing systems.

## 🔍 Overview
orjson is an open-source Python library designed for high-performance JSON serialization and deserialization. It is commonly used in web applications, APIs, and data processing systems, with more than 238 million monthly downloads. The library's extensive adoption means it has a significant dependency footprint: approximately 3,000 packages depend on it directly, and another 17,000 depend on it indirectly.

## 🧩 Vulnerability Details
Researchers have identified specific Common Vulnerabilities and Exposures (CVEs) affecting various versions of the library. These flaws range from improper validation to heap buffer overflows, posing risks to data integrity and application stability.

| CVE ID | Affected Versions | Description |
| :--- | :--- | :--- |
| CVE-2026-111182 | 2.0.10 – 3.13.0 | Improper validation of hash collisions during JSON deserialization allows attackers to substitute JSON keys, potentially bypassing authorization checks and escalating privileges. |
| CVE-2026-111186 | 3.12.0 – 3.13.0 | Insufficient memory bounds checking when serializing arrays containing strings and numbers can result in application crashes, information disclosure, or arbitrary code execution. |
| Unnamed | 3.5.0 – 3.13.0 | The deserializer fails to check whether a memory buffer has been released before accessing it, potentially causing application crashes or exposing data from other requests. |
| CVE-2026-120505/06 | 3.13.0 | Heap buffer overflow bugs affecting the serialization of nested arrays and NumPy floating-point arrays, potentially leading to denial of service or arbitrary code execution. |

## ⚙️ Disclosure Efforts
Researchers at cybersecurity company Trail of Bits and OpenAI attempted to contact the library’s maintainer for months to coordinate disclosure. The flaws were discovered on July 25, 2026, using GPT-5.6, GPT-6, and GPT-6 Cyber by Trail of Bits, while OpenAI discovered them independently on August 19. The maintainer responded to Seth Larson of the Python Software Foundation in late August but did not confirm the reported vulnerabilities; later follow-ups went unanswered. The CERT Coordination Center (CERT/CC) was involved on October 26 in an effort to reach the maintainer for coordinated public disclosure. Despite these efforts, new releases (3.12.0 and 3.13.0) emerged without fixes, and version 3.13.0 remains the latest official release that does not address the published flaws.

## 💡 Mitigation
Researchers have publicly disclosed the flaws and are warning developers to migrate to Python’s standard `json` module, the `pydantic_core` library, or `meteorjson`. `meteorjson` is a Trail of Bits fork of orjson that contains fixes for the flaws. This forked library preserves the orjson 3.13 API and is intended to be maintained as a temporary solution until May 31, 2027.

#orjson #PythonSecurity #CVE-2026-111182 #TrailOfBits #OpenSource #VulnerabilityDisclosure

---

*Source: [Unpatched critical orjson Python library flaws allow code execution](https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution/)*
