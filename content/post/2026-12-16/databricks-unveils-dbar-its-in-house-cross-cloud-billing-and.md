---
title: "Databricks Unveils DBAR, Its In-House Cross-Cloud Billing and Rating Engine"
slug: "databricks-unveils-dbar-its-in-house-cross-cloud-billing-and-rating-engine"
description: "Databricks has built an in-house billing and rating engine called Databricks Billing and Rating (DBAR) to accurately meter, rate, and bill usage across AWS, Azure, and Google Cloud. The system was..."
date: 2026-12-16T12:08:26+05:30
tags: [Databricks, Billing, CloudComputing, DataEngineering, FinOps]
categories: ["AI", "Cloud Computing", "Data Infrastructure", "Software Engineering", "FinTech"]
image: "https://www.databricks.com/sites/default/files/2026-12/blog-og-Building-Databricks-cross-cloud-billing-and-rating-engine.jpg"
author: "Shoubhik Banerjee"
draft: false
---

# Databricks Unveils DBAR, Its In-House Cross-Cloud Billing and Rating Engine

Databricks has built an in-house billing and rating engine called Databricks Billing and Rating (DBAR) to accurately meter, rate, and bill usage across AWS, Azure, and Google Cloud. The system was developed to handle billions of usage events and ensure financial accuracy at scale.

## 🔍 Overview

Every Databricks customer expects a single bill, even when their usage spans multiple cloud providers. Behind that bill are billions of usage events priced against individually negotiated contracts. The process of turning this usage into dollars is known as rating, which requires that a retry does not charge twice and that post-invoice contract changes remain traceable. Databricks initially used third-party billing software but stopped relying on it because it could not model their requirements cleanly. They needed determinism, exactly-once financial semantics, near-real-time visibility, and headroom for another 10–100x of growth.

## 🧩 How it works

At a high level, DBAR consists of streaming pipelines and service endpoints that convert raw metering data into invoice-ready output. The architecture ensures that raw facts are immutable once persisted. 

The billing process follows a specific flow:
*   **Metering:** A metering event arrives, is deduplicated, and is persisted.
*   **Normalization:** Per-cloud adapters normalize each cloud's metering into one canonical record. This allows the system to treat the cloud as a field on the record rather than a separate code path.
*   **Contract Management:** The system resolves the contract terms applicable to the usage, including the customer’s plan, negotiated rates, discounts, credits, and any active commitment.
*   **Rating:** The Rating Engine calculates price times quantity. It multiplies the applicable rate by the metered quantity, applies discounts and credits, and draws down commitments to produce the amount the customer owes. For example, if a customer uses 100 units at $1 per unit with a 10% discount, the cost is $90. If a $10 credit applies, the customer owes $80. If committed spend is available, that $80 draws down the commitment balance.
*   **Invoice Aggregation:** Rated usage and contract schedules are combined into draft invoices, which are then finalized and pushed to payment.
*   **Correction Pipeline:** When contracts change after usage has been billed, the system records a correction rather than overwriting the original. For instance, if a discount should have been 20% instead of 10% two months earlier, the system reverses the old $80 record and appends the corrected $70 amount. The ledger keeps the original amount, the reversal, the corrected amount, and the reason for the change together.

## ⚙️ Key details

*   **Accuracy:** The system reconciles contracts and usage with 99.999% accuracy.
*   **Data Mutability:** Once a raw fact is persisted, it is immutable. Changes are handled via a governed correction path that retracts and restates records.
*   **Performance:** The engine is fast enough to show usage in near-real time while maintaining strict enough standards to close the books.
*   **Growth:** Traffic had already grown 10x in three years alongside more than 80% year-over-year growth, necessitating the move to an in-house engine.

![figure](https://www.databricks.com/sites/default/files/blog_images/building-databricks-cross-cloud-billing-and-rating-blog-img-1.png)

![figure](https://www.databricks.com/sites/default/files/blog_images/building-databricks-cross-cloud-billing-and-rating-blog-img-2.png)

#Databricks #Billing #CloudComputing #DataEngineering #FinOps

---

*Source: [Building Databricks’ cross-cloud billing and rating engine](https://www.databricks.com/blog/building-databricks-cross-cloud-billing-and-rating-engine)*
