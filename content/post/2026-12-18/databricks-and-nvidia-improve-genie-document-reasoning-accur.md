---
title: "Databricks and NVIDIA Improve Genie Document Reasoning Accuracy"
slug: "databricks-and-nvidia-improve-genie-document-reasoning-accuracy"
description: "Databricks partnered with NVIDIA to improve the document reasoning capabilities of Genie One, Databricks’ AI coworker that provides teams with instant access to governed data and AI with business..."
date: 2026-12-18T22:09:11+05:30
tags: [Databricks, NVIDIA, GenieOne, AIResearch, DocumentReasoning]
categories: ["AI", "AI Agents", "Search and Retrieval", "Data Engineering", "Benchmarking"]
image: "https://www.databricks.com/sites/default/files/blog_images/beyond-retrieval-improving-document-reasoning-with-databricks-blog-img-og.png"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks and NVIDIA Improve Genie Document Reasoning Accuracy

Databricks partnered with NVIDIA to improve the document reasoning capabilities of Genie One, Databricks’ AI coworker that provides teams with instant access to governed data and AI with business context. By integrating NVIDIA’s reference agent techniques into Genie, the team achieved a new state-of-the-art accuracy of 79% on the OfficeQA Pro V2 benchmark, an increase of 11.2 percentage points from the baseline of 67.8%.

## 🧩 How It Works
The improvement stems from a joint approach where NVIDIA developed a reference agent using NVIDIA Object-Oriented Agents (NOOA) and NVIDIA Nemotron™ Embed, built on documents parsed by Databricks’ Parse API.

*   **Structured Parsing:** The Databricks Parse API extracts structured elements such as section headings, HTML tables, paragraphs, footnotes, and captions from the source documents.
*   **Contextual Indexing:** NVIDIA indexed these individual elements, creating approximately 225,000 text and table blocks across the OfficeQA corpus. Before embedding, each block was enriched with contextual information, including the report name, title, and relevant section headings.
*   **Hybrid Search:** The reference agent supports semantic search via NVIDIA Nemotron 3.5 Embed 1B, complemented by keyword search to locate exact terms like account names. It also allows filtering searches by year, document name, and block type, as well as retrieving the most relevant block from each document.

## ⚙️ Key Details
OfficeQA Pro V2 is a benchmark consisting of 90 quantitative reasoning questions grounded in approximately 120,000 pages of U.S. Treasury reports spanning more than two centuries. The integration of these techniques into the Databricks Genie harness yielded the following performance metrics:

| Component / Change | Impact on Accuracy |
| :--- | :--- |
| Genie Baseline | 67.8% |
| Genie with Improvements | 79.0% |
| Without contextual indexing | −3 pp |
| Without domain-specific document instructions | −7 pp |
| Swapping out NVIDIA Nemotron 3.5 Embed 1B | −1 pp |
| Before Python reasoning improvements | −3 pp |

Ablation studies confirmed that both contextual block enrichment and the NVIDIA Nemotron 3.5 Embed 1B embedding model contributed to the retrieval accuracy gain. The system also handles data revisions; for instance, while the FY 1990 Combined Statement reported Medicare outlays as $97,717 million, the FY 1991 report revised that figure to $98,102 million, indicated by an “r” in the later report.

## 💡 Why It Matters
By adapting techniques from the NVIDIA approach via an internal autoresearch loop, Databricks was able to significantly enhance the accuracy of its AI coworker. This advancement allows Genie One to better reason over complex, governed data, providing more reliable insights from large-scale document sets like U.S. Treasury reports.

![figure](https://www.databricks.com/sites/default/files/inline-images/OfficeQA-Figure-3-Nemotron-Contextual-Indexing-1.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/beyond-retrieval-improving-document-reasoning-with-databricks-blog-img-2.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/beyond-retrieval-improving-document-reasoning-with-databricks-blog-img-3.png)

#Databricks #NVIDIA #GenieOne #AIResearch #DocumentReasoning

---

*Source: [Beyond retrieval: Improving document reasoning with Databricks and NVIDIA](https://www.databricks.com/blog/beyond-retrieval-improving-document-reasoning-databricks-and-nvidia)*
