---
title: "Lakebase Postgres Introduces Safekeeper Live Migration for Zero-Downtime Storage Redundancy"
slug: "lakebase-postgres-introduces-safekeeper-live-migration-for-zero-downtime-storage-redundancy"
description: "Lakebase Postgres has introduced a live migration system for its safekeepers, allowing the system to replace missing storage nodes while the database continues to serve writes. This feature ensures..."
date: 2026-12-18T12:07:47+05:30
tags: [Lakebase, ServerlessPostgres, DatabaseStorage, PaxosProtocol, WAL, HighAvailability]
categories: ["AI", "Databases", "Cloud Computing", "Storage Architecture"]
image: "https://www.databricks.com/sites/default/files/2026-12/paxos-quorum-cover.png"
author: "Shoubhik Banerjee"
draft: false
---

# Lakebase Postgres Introduces Safekeeper Live Migration for Zero-Downtime Storage Redundancy

Lakebase Postgres has introduced a live migration system for its safekeepers, allowing the system to replace missing storage nodes while the database continues to serve writes. This feature ensures that storage redundancy is restored without interrupting active workloads or requiring compute restarts.

## 🏗️ Architecture Overview

Lakebase Postgres is a serverless database built on an architecture that separates compute from storage. Key characteristics include:

- **Compute Independence:** Compute nodes hold no persistent local state; all necessary data resides in long-term cloud object storage.
- **WAL-Centric Design:** The core principle is that Postgres's write-ahead log (WAL) defines the database.
- **Scaling to Zero:** Because compute stateless, database instances can scale to zero.
- **Zone Redundancy:** Storage is zone-redundant by default, regardless of compute high-availability settings.

## 🔄 The Write Path and Safekeepers

Durability is achieved through a component called "safekeepers," which are storage nodes holding the WAL. The process works as follows:

1. A component within compute, the **WAL proposer**, streams each new WAL record to a set of safekeepers.
2. The safekeepers, spread across different availability zones, persist the WAL.
3. A **Paxos protocol** is used to agree on which records are committed.
4. A transaction is reported as committed only after a majority quorum (typically two out of three) has persisted the record.

This quorum mechanism ensures data durability even if one safekeeper is down, allowing the database to keep committing.

## 🚀 Live Migration Process

When a safekeeper is lost, the system must replace it to restore redundancy. This is handled by the **Storage Controller**, a separate service that acts as the scheduler for storage.

- **Coordination:** The Storage Controller decides which safekeepers host each timeline (a database's WAL history) and coordinates changes to that set.
- **Continuous Operation:** A running database follows the migration along without restarting.
- **Zero-Scale State:** If a database has scaled to zero, it remains asleep while its WAL moves to a new set of safeackers.

## ⚙️ Consistency Mechanisms

The system relies on strict leadership protocols to maintain integrity during migrations:

- **Paxos Leadership:** One WAL proposer is elected for a specific leadership epoch, known as a "term."
- **Monotonic Terms:** These terms only increase, preventing split-brain scenarios or conflicting writes during node replacement. 
- **Timeline Isolation:** Each timeline (representing a specific database branch) is assigned its own unique set of safekeepers.

![figure](https://www.databricks.com/sites/default/files/inline-images/databricks-diagram-migration-steps.png?v=1797545767)

![figure](https://www.databricks.com/sites/default/files/inline-images/databricks-diagram-write-path.png?v=1797545767)

#Lakebase #ServerlessPostgres #DatabaseStorage #PaxosProtocol #WAL #HighAvailability

---

*Source: [How we swap the Paxos quorum behind every Lakebase Postgres commit](https://www.databricks.com/blog/how-we-swap-paxos-quorum-behind-every-lakebase-postgres-commit)*
