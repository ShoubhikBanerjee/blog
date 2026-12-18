---
title: "AWS Quick Adds Multi‑Sheet Analysis Generation via Chat"
slug: "aws-quick-adds-multisheet-analysis-generation-via-chat"
description: "In May 2026, AWS Quick added the ability to generate a multi‑sheet analysis from a natural‑language prompt.\n\n## 🔍 Overview\n- AWS Quick lets users build and refine dashboards through..."
date: 2026-12-18T18:32:31+05:30
tags: [AWSQuick, BusinessIntelligence, ChatGPT, DataAnalytics]
categories: ["AI", "Business Intelligence", "Data Analytics", "Cloud Computing"]
image: "https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/15/ML-22443-featured-image-1121x630.png"
author: "Shoubhik Banerjee"
draft: false
---

# AWS Quick Adds Multi‑Sheet Analysis Generation via Chat

In May 2026, AWS Quick added the ability to generate a multi‑sheet analysis from a natural‑language prompt.\n\n## 🔍 Overview\n- AWS Quick lets users build and refine dashboards through conversation.\n- A natural‑language prompt can produce a first draft of a multi‑sheet analysis.\n\n## 🧩 How it Works\n- Start in AWS Quick chat: describe the review you want, check a proposed plan, and generate the analysis.\n- The panel docks beside the open analysis and knows which sheet and visuals are selected, so you can say “make this horizontal” instead of naming the visual.\n- Quick asks which chart you mean before changing anything and shows the expression it wrote.\n- It also warns when a change hides something you might want to see.\n- After the first draft, you can continue editing in the same chat or in chat beside the analysis editor: change visuals, filters, parameters, calculated fields, or add sheets.\n- Two built‑in skills, Analysis builder and Analysis editor, perform the work; keep them on.\n\n## ⚙️ Key Details\n- Multi‑sheet analysis created from a natural‑language prompt.\n- Supports adding sheets, changing visuals, filters, parameters, and calculated fields.\n- Example use case: create a category‑review analysis from the retail_category_sales dataset.\n  - Sales overview sheet: monthly net sales and units sold.\n  - Category detail sheet: category performance, breakdown by channel, table by category and subcategory.\n  - Add a calculated field named Gross Margin Pct: (total net sales – total cost of goods sold) ÷ total net sales, summing amounts before dividing.\n- Each question is a small analytics job; previously it required sending the manager back into the analysis editor.\n- Dataset: retail_category_sales – one row per sales line from January 2025 to October 2026.\n  Columns: order_date, region, channel, category, subcategory, net_sales, cogs, units_sold.\n\n## 🚀 Availability\n- Requires an AWS account and an AWS Quick Enterprise Edition subscription with at least one Author Pro user.\n- Author Pro users can create content using natural language.\n- Available regions:\n  - US West (Oregon)\n  - Asia Pacific (Mumbai)\n  - Asia Pacific (Singapore)\n  - Asia Pacific (Sydney)\n  - Asia Pacific (Tokyo)\n  - Europe (Frankfurt)\n  - Europe (Ireland)\n  - Europe (London)\n  - Europe (Paris)\n  - South America (São Paulo)\n\n## 📊 Dataset Overview\n- retail_category_sales columns: order_date, region, channel, category, subcategory, net_sales, cogs, units_sold.

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22443-1-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22443-2-1.png)

![figure](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/12/17/ML-22443-3-1.png)

#AWSQuick #BusinessIntelligence #ChatGPT #DataAnalytics

---

*Source: [Build and refine dashboards through conversation in AWS Quick | Amazon Web Services](https://aws.amazon.com/blogs/machine-learning/build-and-refine-dashboards-through-conversation-in-aws-quick/)*
