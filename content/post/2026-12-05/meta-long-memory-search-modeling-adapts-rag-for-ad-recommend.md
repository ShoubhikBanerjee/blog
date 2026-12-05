---
title: "Meta Long Memory Search Modeling Adapts RAG for Ad Recommendations"
slug: "meta-long-memory-search-modeling-adapts-rag-for-ad-recommendations"
description: "Meta has introduced Long Memory Search Modeling, a machine learning technology designed to leverage longer user engagement history to improve ad recommendations. By adapting retrieval-augmented..."
date: 2026-12-05T22:07:35+05:30
tags: [Meta, AdTech, RetrievalAugmentedGeneration, MachineLearning, AdsRecommendation]
categories: ["AI", "Machine Learning", "Advertising Technology", "AI Systems", "Data Engineering"]
image: "https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Long-Memory-Search-Modeling.png"
author: "Shoubhik Banerjee"
draft: false
---

# Meta Long Memory Search Modeling Adapts RAG for Ad Recommendations

Meta has introduced Long Memory Search Modeling, a machine learning technology designed to leverage longer user engagement history to improve ad recommendations. By adapting retrieval-augmented generation (RAG) techniques from large language models, this approach allows the system to select a small subset of relevant context from a user's history, ensuring that long-term preferences are considered without incurring the high computational costs of processing entire histories.

## 🧩 How it works
Meta Long Memory Search Modeling treats history scaling as a retrieval problem, organizing a person's eligible engagement history into retrievable units similar to document chunks in text-based RAG. The system adapts four core parts of a RAG pipeline—query, index, retrieval, and augmentation—to extended user history:

*   **Query:** Each ad request generates a query encoding signals such as recency, user cohort, ad category, and interest topics.
*   **Index:** Engagement history is organized into units that summarize data from one source over a defined time period.
*   **Retrieval:** A model scores index entries against the query, turning sparse and noisy event data into a compact set of relevant signals.
*   **Augmentation:** Retrieved entries serve as additional context for the ranking model, provided as embeddings, training examples, or events for user sequence models and GEM.

## ⚙️ Key details
The system addresses the limitations of traditional approaches like "LastN," which only keeps the last N events or days. Storing and processing full histories grows linearly to quadratically with length, which real-time ranking systems cannot afford. To optimize efficiency:

*   **Diversity Filtering:** To avoid redundancy where recent behavior repeats itself, the system uses Maximal Marginal Relevance (MMR). Candidates that closely duplicate already-selected items are penalized, even if they are relevant.
*   **Data Grouping:** Consecutive days of history are grouped into coarser weekly units to reduce storage and search requirements.
*   **Quantization:** Learned representations are quantized into compact numeric formats to reduce memory and bandwidth needs.

| Component | Function |
| :--- | :--- |
| Query | Encodes signals like recency, user cohort, and ad category |
| Index | Organizes engagement history into retrievable units |
| Retrieval | Scores index entries to create a compact set of signals |
| Augmentation | Provides context to ranking models and GEM |

## 💡 Why it matters
Meta Long Memory Search Modeling has enabled the use of long history while remaining 5-10x more efficient on compute than linear history scaling. The technology has delivered a 1% lift in click-through rate on Facebook Feed and Reels, along with a 1.2% lift in conversion rate. This approach supports Meta's broader scaling of AI in ads recommendations, moving from sequence learning to foundation models such as GEM trained at LLM scale.

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Long-Memory-Search-Modeling-Figure-1.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Long-Memory-Search-Modeling-Figure-2.png)

![figure](https://engineering.fb.com/wp-content/uploads/2026/12/Meta-Long-Memory-Search-Modeling-table.png)

#Meta #AdTech #RetrievalAugmentedGeneration #MachineLearning #AdsRecommendation

---

*Source: [Meta Long Memory Search Modeling: How Meta Is Scaling Extended History Context for Ads Recommendation Modeling](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/)*
