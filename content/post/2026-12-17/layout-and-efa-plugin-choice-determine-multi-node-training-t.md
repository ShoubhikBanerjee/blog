---
title: "Layout and EFA plugin choice determine multi-node training throughput"
slug: "layout-and-efa-plugin-choice-determine-multi-node-training-throughput"
description: "Internal tests on two p5en.48xlarge nodes revealed that layout and network configuration decisions have a profound impact on model throughput. One specific layout choice cost the model 47 percent of..."
date: 2026-12-17T22:13:15+05:30
tags: [AmazonEKS, SageMakerHyperPod, EFA, MultiNodeTraining, NVIDIAH200]
categories: ["AI", "Machine Learning", "Cloud Infrastructure", "High-Performance Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part1-featured-image.png"
author: "Shoubhik Banerjee"
draft: false
---

# Layout and EFA plugin choice determine multi-node training throughput

Internal tests on two p5en.48xlarge nodes revealed that layout and network configuration decisions have a profound impact on model throughput. One specific layout choice cost the model 47 percent of its throughput, while a silent fallback from the Elastic Fabric Adapter (EFA) to TCP sockets cost 64 percent. On these nodes, layout decided almost everything, while placement decided almost nothing.

## 🧩 How it works

The workflow operates within a single Availability Zone because EFA traffic does not cross Availability Zones. The architecture relies on specific interconnects:
*   **Intra-node:** NVLink and NVSwitch connect every GPU to every other at 900 GB/s per GPU.
*   **Inter-node:** Traffic goes over EFA, providing 16 network interfaces and 3,200 Gbps per node (400 Gbps per GPU in each direction), which is about a ninth of the internal GPU bandwidth.

The NVIDIA Collective Communications Library (NCCL) runs collective operations, and the `aws-ofi-nccl` plugin carries this traffic between nodes over EFA. If NCCL cannot load the EFA plugin, it silently falls back to TCP sockets, allowing the job to complete but with significantly reduced performance.

## ⚙️ Key details

The `NCCL_NET_PLUGIN` environment variable is critical for performance. A short name like `aws-ofi` causes NCCL to look for `libnccl-net-aws-ofi.so`. If the library is installed as `libnccl-net-ofi.so`, this name mismatch causes the fallback. Setting `FI_PROVIDER=efa` does not prevent this fallback because libfabric does not start without the plugin.

Performance differences between EFA and TCP sockets are substantial:
*   A 256 MiB all-reduce across 16 GPUs reached 392 GB/s of bus bandwidth on EFA.
*   On the TCP fallback, the same operation reached only 4.4 GB/s in Amazon EKS pods and 19 GB/s on Slurm nodes, with no error reported.
*   In a full job test, configuration A in Amazon EKS pods trained 64 percent slower on sockets (27,795 tokens/s vs. 77,635 tokens/s).

## 💡 Why it matters

Because the fallback is silent and does not throw an error, teams may lose significant throughput without realizing it. To prevent this, two AWS samples provide standing checks:
*   `gpu-efa-test`: Confirms that traffic between pods on two nodes crosses the EFA provider and not TCP.
*   `gpu-cluster-healthcheck`: Runs a per-device EFA loopback test on a schedule.

Additionally, exporting EFA hardware counters such as `rdma_read_bytes`, `rdma_write_bytes`, `retrans_pkts`, and `rx_drops` allows for ongoing monitoring of the fleet.

![Diagram illustrating multi-node training architecture](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part1-1.png)

![Diagram illustrating EFA vs TCP fallback performance](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part1-4.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/07/ML-21378-part1-4.png)

#AmazonEKS #SageMakerHyperPod #EFA #MultiNodeTraining #NVIDIAH200

---

*Source: [Where to split large models across GPU nodes, Part 1: Training | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/where-to-split-large-models-across-gpu-nodes-part-1-training/)*
