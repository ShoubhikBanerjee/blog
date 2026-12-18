---
title: "PHP team patches two critical Apache module remote code execution flaws"
slug: "php-team-patches-two-critical-apache-module-remote-code-execution-flaws"
description: "The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that allow unauthenticated attackers to remotely execute code on Apache web servers...."
date: 2026-12-18T12:07:47+05:30
tags: [PHP, Apache, Security, Vulnerabilities, CVE]
categories: ["AI", "Web Security", "Programming Languages", "Server Administration"]
image: "https://www.bleepstatic.com/content/hl-images/2026/11/19/php-logo-cyber.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# PHP team patches two critical Apache module remote code execution flaws

The PHP development team has released security updates for multiple vulnerabilities, including two critical flaws that allow unauthenticated attackers to remotely execute code on Apache web servers. These updates address issues in all supported versions of the scripting language.

## ⚙️ Key Details
The two critical vulnerabilities, rated with a CVSS score of 9.2, specifically affect servers running PHP as an Apache module (mod_php). Servers using PHP-FPM or PHP-CGI are not affected by these specific flaws. The PHP security team noted that the critical issues "require either non-default configuration or uncommon setups."

### CVE-2026-151113
This use-after-free flaw occurs when Apache internally redirects a request to another PHP handler while an existing PHP request is still being processed. A malformed HTTP request can trigger memory corruption, allowing an attacker to crash the Apache worker process or potentially execute arbitrary code. Exploitation demonstrated for this vulnerability targets servers configured to use PHP scripts for custom HTTP 400 error pages via the ErrorDocument directive. However, successful exploitation requires bypassing address space layout randomization (ASLR).

### CVE-2026-150630
This memory corruption flaw affects applications using PHP's virtual() function or Apache Server Side Includes (SSI) to execute another PHP script while one is already running. If an attacker can prematurely terminate the included script, the original script may continue executing with corrupted memory, potentially leading to crashes, memory disclosure, or code execution. According to the advisories, this flaw dates back to PHP 4.3.4.

## 🛡️ Additional Vulnerabilities
In addition to the two critical Apache module flaws, the update fixes 13 other vulnerabilities across various components of PHP and its integrations.

| CVE ID | Description |
| :--- | :--- |
| CVE-2024-8928 | Disk exhaustion caused by temporary files not being removed after aborted requests |
| CVE-2026-150739 | Denial of service due to an infinite loop in timezone transition processing |
| CVE-2026-150387 | Cross-site scripting (XSS) in the PHP-FPM sample status page |
| CVE-2026-151070 | Potential SQL injection due to a MySQL string escaping bypass involving the gb18030 character set |
| CVE-2026-151083 | Out-of-bounds memory reads when processing MySQL protocol packets |
| CVE-2026-150691 | JIT memory corruption when a process is terminated during compilation |
| CVE-2026-150690 | OPcache type confusion that can cause PHP worker processes to crash |
| CVE-2026-151112 | Exposure of uninitialized memory when retrieving Firebird database BLOBs |
| CVE-2026-150728 | Disclosure of whether filesystem paths exist through PHP's session file handler in strict mode |
| CVE-2026-151055 | PHP crashes when processing self-referencing SOAP WSDL schema attributes |
| CVE-2026-151056 | PHP crashes due to unrestricted recursion when resolving SOAP WSDL schema groups |

## 💡 Mitigation
Administrators can apply a temporary workaround for CVE-2026-151113 by configuring Apache to use its built-in or static error pages instead of PHP scripts. Both critical vulnerabilities have existed for more than two decades, with CVE-2026-151113 dating back to PHP 4.4.1 and PHP 5.0.5.

#PHP #Apache #Security #Vulnerabilities #CVE

---

*Source: [PHP fixes two critical RCE flaws in Apache mod_php](https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php/)*
