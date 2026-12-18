---
title: "Databricks SLAyer AI Factory Automates Postgres Availability Investigation"
slug: "databricks-slayer-ai-factory-automates-postgres-availability-investigation"
description: "Databricks has introduced SLAyer, an AI-driven 'reliability factory' that automates the investigation and fixing of service availability dips for Lakebase Postgres. Working on stages 4 and 5 of a..."
date: 2026-12-18T22:09:11+05:30
tags: [Databricks, SLAyer, AIAgents, Reliability, Automation]
categories: ["AI", "AI Agents", "Reliability Engineering", "Automation", "Data Engineering"]
image: "https://www.databricks.com/sites/default/files/2026-12/reliability-factory.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks SLAyer AI Factory Automates Postgres Availability Investigation

Databricks has introduced SLAyer, an AI-driven "reliability factory" that automates the investigation and fixing of service availability dips for Lakebase Postgres. Working on stages 4 and 5 of a six-stage reliability automation roadmap, the system operates across both Databricks and Neon environments, identifying failures, executing fixes via tested pull requests, and learning from previous incidents to improve future performance.

## 🧩 How it works
The factory operates through a structured pipeline that turns transient failures into durable, learnable records:
*   **Scheduled Orchestration:** An orchestrator runs hourly, reading settled telemetry from Lakehouse (the data warehouse) and filing each availability dip as a "case" in Lakebase Postgres.
*   **Case Management:** Each dip becomes a record in Postgres that holds everything the factory and engineers learn about it. This ensures work outlives the agents, as sessions and workers are disposable and can be reclaimed from the database if they crash.
*   **Investigation Agents:** The orchestrator hands cases to investigation agents. These agents execute bounded reasoning steps and can only write to the factory's state through a CLI that validates every write. The CLI rebuilds its view from the database on every command, ensuring data integrity.
*   **Mutual Verification:** Agents check each other's work before opening tested pull requests when the evidence supports a fix.

## 📈 Learning and Efficiency
The system is designed to get better over time, where every investigated dip teaches it something for the next one. To prevent agents from rediscovering the same answers to repetitive issues (such as a bad node pool causing multiple dips), the factory uses a role called the "Librarian."

*   **Signatures:** When three or more cases share the same root cause and have no reviewer rejections, the Librarian turns that cause into a signature (a few code-checked conditions plus up to six evidence-backed checks).
*   **Fast-Track Review:** A new dip that passes every check in a signature goes directly to an engineer for review.
*   **Full Investigation:** A dip that fails any check undergoes a full investigation.
*   **Queue Priority:** Issues marked fixed but returning will jump to the front of the queue. If an engineer rejects a finding, a later run picks the case back up with that feedback.

## ⚙️ Key details
| Component | Function |
| :--- | :--- |
| **SLAyer** | Identifies availability dips on its own and opens tested pull requests. |
| **Postgres State** | Stores all durable data (case records, ruled-out hypotheses, test results) so agents can crash and resume without losing history. |
| **Librarian** | Converts recurring root causes into "signatures" to streamline future reviews. |
| **CLI** | The only interface agents can use to write to the factory's state; validates every write. |

## 💡 Why it matters
Prior to this factory, per-endpoint connection availability indicators against a 99.99% target were already defined and wired into weekly service health reviews. However, the resulting reports only made it easier to find something worth fixing; an engineer still had to manually figure out what happened. By using code to own the rules and keeping state in a database rather than in agent memory or local files, Databricks addresses predictable failure modes of long-running agents (like sessions dying mid-run or losing state), creating a system where agents are just workers in a larger, more reliable infrastructure.

![figure](https://www.databricks.com/sites/default/files/inline-images/databricks-diagram-factory-loop.png?v=1797605809)

![figure](https://www.databricks.com/sites/default/files/inline-images/databricks-diagram-investigation-agents.png?v=1797605809)

![figure](https://www.databricks.com/sites/default/files/inline-images/databricks-diagram-fix-decisions.png?v=1797605809)

#Databricks #SLAyer #AIAgents #Reliability #Automation

---

*Source: [Using Lakebase to make Lakebase more reliable](https://www.databricks.com/blog/using-lakebase-make-lakebase-more-reliable)*
