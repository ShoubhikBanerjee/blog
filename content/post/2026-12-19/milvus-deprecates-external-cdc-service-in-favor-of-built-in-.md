---
title: "Milvus deprecates external CDC service in favor of built-in native replication"
slug: "milvus-deprecates-external-cdc-service-in-favor-of-built-in-native-replication"
description: "The standalone milvus-cdc service has been deprecated in the milvus-io/milvus project in favor of built-in Change Data Capture (CDC) features available in Milvus 2.6 and later."
date: 2026-12-19T22:07:48+05:30
tags: [Milvus, VectorDatabase, CDC, DataReplication, WAL]
categories: ["AI", "Database", "Data Engineering", "Infrastructure"]
image: "https://avatars.githubusercontent.com/u/18416694?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Milvus deprecates external CDC service in favor of built-in native replication

The standalone milvus-cdc service has been deprecated in the milvus-io/milvus project in favor of built-in Change Data Capture (CDC) features available in Milvus 2.6 and later.

## 🔍 Overview

* CDC stands for Change Data Capture.
* Milvus-CDC is a tool designed to capture changes from upstream Milvus collections and sink them to downstream Milvus.
* Starting from Milvus 2.6, cross-cluster replication is built directly into the core as native WAL-based primary/standby replication.
* As a result, a standalone milvus-cdc service is no longer required for clusters running version 2.6 or higher.

## 🧩 How it works

For versions prior to 2.6, the standalone CDC tool operated using two main components: an HTTP server and a core library.

* **HTTP Server**: Responsible for accepting user-side requests, controlling task execution, and maintaining meta-information.
* **Corelib**: Responsible for synchronizing task execution through a reader and a writer.
  * The reader extracts relevant information from the source Milvus's etcd and message queue (MQ).
  * The writer converts messages from the MQ into Milvus API parameters and sends requests to the target Milvus.

The execution flow involved users creating CDC tasks via an HTTP interface. The system then obtained collection-related meta-information, such as channel and checkpoint details, from the source etcd. After retrieving this metadata, the system connected to the MQ to subscribe to data, read and parse that data, and forwarded it using the go-sdk to perform operations matching the source.

## ⚙️ Key details

| Milvus Version | CDC Approach |
| :--- | :--- |
| Milvus 2.6+ (Source and Target) | Use built-in Milvus CDC. |
| Milvus 2.5 and below | The repository remains available but is frozen; no new features or bug fixes will be released. |

* The built-in CDC does not replicate data across clusters running version 2.5 and 2.6.
* For such mixed-version scenarios, users must use rolling upgrades or milvus-backup instead of CDC.

#Milvus #VectorDatabase #CDC #DataReplication #WAL

---

*Source: [zilliztech/milvus-cdc](https://github.com/zilliztech/milvus-cdc)*
