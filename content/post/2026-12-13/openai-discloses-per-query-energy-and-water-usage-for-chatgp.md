---
title: "OpenAI discloses per-query energy and water usage for ChatGPT"
slug: "openai-discloses-per-query-energy-and-water-usage-for-chatgpt"
description: "OpenAI released a technical report and blog post revealing the median energy and water consumption for a single ChatGPT query. The company reports that one query uses a median of 0.33 watt-hours of..."
date: 2026-12-13T06:07:41+05:30
tags: [OpenAI, DataCenters, Sustainability, EnergyConsumption, AIInfrastructure]
categories: ["AI", "AI Infrastructure", "Sustainability", "Energy Systems", "Corporate Reporting"]
image: "https://platform.theverge.com/wp-content/uploads/sites/2/2026/04/STKS528_DATA_CENTERS_D.jpg?quality=90&strip=all&crop=0%2C10.732984293194%2C100%2C78.534031413613&w=1200"
author: "Shoubhik Banerjee"
draft: false
---

# OpenAI discloses per-query energy and water usage for ChatGPT

OpenAI released a technical report and blog post revealing the median energy and water consumption for a single ChatGPT query. The company reports that one query uses a median of 0.33 watt-hours of energy, equivalent to roughly 15 seconds of television, and 0.002 milliliters of water.

## ⚠️ Important Context and Omissions
The disclosure focuses on individual queries rather than the broader infrastructure supporting them. OpenAI noted that the study does not show the total footprint or how specific data centers affect local water supplies or power grids. Several significant blind spots exist in the self-reported numbers:
*   Excludes electricity used to train AI models.
*   Excludes energy used for manufacturing chips.
*   Excludes energy used for building data centers.

## 🏭 Infrastructure and Power Systems
Hyperscale facilities can demand electricity comparable to several cities and may contain hundreds of thousands of GPUs. These facilities handle varied workloads, with training often accounting for the bulk of aggregate power consumption. 

| Component | Power Characteristic | 
| :--- | :--- |
| Training Workloads | Account for the bulk of aggregate power consumption in hyperscale facilities |
| GPU Oscillation | Rapid fluctuations between high and lower-power phases during training |
| Utility-Grid Mismatch | Typical power plants and renewables struggle to cope with rapid consumption fluctuations |

To manage these fluctuations, the data center industry increasingly uses inefficient gas turbines or reciprocating engines that can ramp up and down quickly. However, this technology is more polluting. At the community level, these generators create noise and air pollution. A recent MIT study found that gas turbines powering xAI’s Colossus 2 data center in Memphis created smog-forming NOx pollution detectable by satellite, leading to a lawsuit by the NAACP.

## 💧 Water Usage and Community Impact
OpenAI’s analysis includes water used to generate electricity for data centers, a figure omitted by other companies despite being a majority of data center water usage. Water issues are hyperlocal; knowing total usage is less useful without knowing the source. 
*   A majority of new data centers are being built in rural areas.
*   These sites can pose specific challenges for small community water systems with low budgets.
*   Drought conditions make water resources particularly precious in certain locations.

## 📊 Training Energy Breakdown
OpenAI separated out the energy used for pretraining "one recent flagship model" in their analysis. By dividing the total pretraining energy by the number of queries the model answered through October 7th, they calculated an electricity use of 2.43 watt-hours per query. OpenAI recommends against adding this figure to headline numbers because it decreases as the model answers more queries.

![figure](https://platform.theverge.com/wp-content/uploads/sites/2/2026/04/STKS528_DATA_CENTERS_D.jpg?quality=90&strip=all&crop=0%2C0%2C100%2C100&w=2400)

#OpenAI #DataCenters #Sustainability #EnergyConsumption #AIInfrastructure

---

*Source: [OpenAI’s new water and power numbers are missing the big picture](https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures)*
