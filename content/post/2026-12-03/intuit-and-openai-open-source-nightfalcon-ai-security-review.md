---
title: "Intuit and OpenAI open-source NightFalcon AI security review system"
slug: "intuit-and-openai-open-source-nightfalcon-ai-security-review-system"
description: "Intuit and OpenAI collaborated to build NightFalcon, an AI-powered security-review system that uses Intuit’s business context and OpenAI’s cyber capabilities to automate investigations and guide..."
date: 2026-12-03T22:10:54+05:30
tags: [OpenAI, Intuit, Security, OpenSource, AI]
categories: ["AI", "AI Agents", "Cybersecurity", "Software Development"]
image: "https://images.ctfassets.net/kftzwdyauwt9/2L72uPoBSjK97itM3XrvHr/8c94fd50ce5f79ed125d5791815b46a7/Intuit-NightFalcon-SEO.png?w=1600&h=900&fit=fill"
author: "Shoubhik Banerjee"
draft: false
---

# Intuit and OpenAI open-source NightFalcon AI security review system

Intuit and OpenAI collaborated to build NightFalcon, an AI-powered security-review system that uses Intuit’s business context and OpenAI’s cyber capabilities to automate investigations and guide remediation for complex workflows spanning multiple services and repositories.

## 🧩 How it works
NightFalcon begins by mapping how an application’s services, data, and workflows connect in a code graph. Using supplied policies and authorization rules, agents investigate potential vulnerabilities and follow workflows through the application to look for flaws in business logic. The system reviews how business rules and permissions hold up across services, connecting potential vulnerabilities to the specific workflows they affect.

*   **Adversarial Review:** Higher-severity findings undergo review where separate agents challenge the evidence. This process can reject a finding, narrow its scope, or identify questions for an engineer to resolve.
*   **Reporting:** Results are brought together in reports for security and engineering teams, including affected code, supporting evidence, reproduction steps, and suggested fixes.
*   **Focus Areas:** Beyond approval failures, NightFalcon looks for authorization gaps, excessive permissions, and missing authentication.

## ⚙️ Key details
The system pairs Intuit’s application knowledge with OpenAI models available through Daybreak Red and Daybreak Blue. Intuit built NightFalcon to make security review more routine and provide a clearer path from finding to fix, as AI enables teams to write and change code more quickly.

| Finding Type | Prevalence in Intuit's Use |
| :--- | :--- |
| Authorization gaps | About 3 in 10 |
| Excessive permissions | Nearly 2 in 10 |
| Missing authentication | About 1 in 7 |

In Intuit’s internal use, 87% of NightFalcon findings were confirmed vulnerabilities that were fixed, with the remainder assessed as benign. Engineers use the results to validate issues and spot recurring weaknesses to identify where developers could benefit from additional training.

## 🚀 Availability
Intuit has open-sourced NightFalcon so other security teams can build on its approach to reviewing complex workflows, both before release and as applications evolve.

## 💡 Why it matters
The collaboration tackles the shared challenge of finding security flaws in complex business workflows that span services and repositories. By making it practical to trace business workflows and connect code with the rules it should enforce, NightFalcon helps security teams prioritize what to fix by answering whether a potential vulnerability is exploitable, reachable, and real.

![figure](https://images.ctfassets.net/kftzwdyauwt9/7laookiJiaVim9kTOpvGl3/a547c477a34b582ea9182488b29a5164/intuit-workflow-desktop-light.png?w=3840&q=90&fm=webp)

#OpenAI #Intuit #Security #OpenSource #AI

---

*Source: [Intuit and OpenAI build NightFalcon to secure complex workflows](https://openai.com/business/customer-stories/intuit/)*
