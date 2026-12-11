---
title: "Hugging Face introduces hf-s3ream for large-scale S3 to Hub data transfer"
slug: "hugging-face-introduces-hf-s3ream-for-large-scale-s3-to-hub-data-transfer"
description: "Hugging Face has introduced hf-s3ream, a tool designed to copy data from AWS S3 buckets into Hugging Face Storage Buckets. The tool is open source and is suggested for partners bringing large..."
date: 2026-12-11T22:18:39+05:30
tags: [HuggingFace, DataTransfer, AWS, OpenSource, Cloud]
categories: ["AI", "Cloud Infrastructure", "Data Engineering", "Open Source", "Machine Learning"]
image: "https://huggingface.co/blog/assets/hf-s3ream/thumbnail.png"
author: "Shoubhik Banerjee"
draft: false
---

# Hugging Face introduces hf-s3ream for large-scale S3 to Hub data transfer

Hugging Face has introduced hf-s3ream, a tool designed to copy data from AWS S3 buckets into Hugging Face Storage Buckets. The tool is open source and is suggested for partners bringing large datasets from S3.

## 🔍 Overview
hf-s3ream is built for large datasets, specifically those spanning many terabytes and containing hundreds of thousands of files. It enables data to move quickly between cloud environments without passing through a user's local laptop or network.

## 🧩 How it works
The copy process runs on HF Jobs, which are billed by the minute. Multiple jobs share the workload to facilitate rapid transfer. The tool writes data using Xet, the Hub's storage system, which uploads only the chunks not already present in storage. This ensures that if a part of the copy fails or restarts, data already stored is not re-uploaded.

- **Terminal Interface:** Users can install hf-s3ream as an extension of the `hf` CLI (version 2.4 or later) and start a copy command.
- **Web Interface:** A Hugging Face Space provides a browser-based interface where users can start the copy without installing anything.
- **Resumable Copies:** If the terminal or browser tab is closed, the copy continues. Users can reattach to the job later using the `hf s3ream attach` command or by reopening the Space with the specific address naming the copy.

## ⚙️ Key details
Before starting, both interfaces display a plan with estimated time and cost. The process involves parallel copy jobs that check the destination upon completion. The tool requires a Hugging Face account with a positive credit balance, which can be funded by pre-paid credits or monthly credits from PRO, Team, or Enterprise plans.

## 📊 Performance
In a large test, hf-s3ream copied more than 1,000 TiB across 11.7 million files in less than 6 hours. The cost was less than $1 of Jobs per TiB. This approach removes the need for local disk space and avoids routing data through user-run machines, unlike methods involving mount-s3, `hf sync`, or rclone.

| Feature | Detail |
| :--- | :--- |
| Billing | Billed by the minute via HF Jobs |
| Storage System | Writes with Xet, uploading only new chunks |
| Test Scale | >1,000 TiB and 11.7 million files in <6 hours |
| Cost | Less than $1 of Jobs per TiB |
| Requirement | Positive credit balance (Pre-paid, PRO, Team, or Enterprise) |

![figure](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/hf-s3ream/terminal-copy.png)

![figure](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/hf-s3ream/space-copy.png)

![figure](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/hf-s3ream/fleet-timeline.png)

#HuggingFace #DataTransfer #AWS #OpenSource #Cloud

---

*Source: [Petabyte-scale streaming copy from Amazon S3 to Hugging Face Buckets](https://huggingface.co/blog/hf-s3ream)*
