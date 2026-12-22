---
title: "Microhuman.ai and Databricks Link Diagnostics for Cardiovascular Review"
slug: "microhuman-ai-and-databricks-link-diagnostics-for-cardiovascular-review"
description: "Microhuman.ai has built a cardiovascular micro-pilot with Databricks that connects imaging, laboratory results, blood pressure measurements, and medication records to identify clinical signals..."
date: 2026-12-22T12:07:54+05:30
tags: [Databricks, Microhuman, Healthcare, Cardiovascular, AI, DataDiagnostics]
categories: ["AI", "Healthcare", "Data Engineering", "Artificial Intelligence", "Bioinformatics"]
image: "https://www.databricks.com/sites/default/files/2026-12/Screenshot-2026-12-21-at-13.01.18.png"
author: "Shoubhik Banerjee"
draft: false
---

# Microhuman.ai and Databricks Link Diagnostics for Cardiovascular Review

Microhuman.ai has built a cardiovascular micro-pilot with Databricks that connects imaging, laboratory results, blood pressure measurements, and medication records to identify clinical signals difficult to see in a single source. The project aims to make better use of diagnostic information already generated in healthcare by curating data that is typically locked in radiology PACS, laboratory systems, and unstructured reports.

## 🔍 Overview
Microhuman turns radiology, laboratory, and pathology data into curated, specialist-validated, de-identified, longitudinal diagnostic datasets. The platform brings together the diagnostic expertise of KoHealth Labs and Valor Network, which work with diagnostic information from organ to genome. The resulting datasets are designed for pharmaceutical organizations, CROs, large healthcare organizations, federal health programs, and AI developers.

## ⚙️ Key details
The micro-pilot architecture was built in Databricks, using the platform as a foundation rather than just a data storage location. 
*   **Genie** helped generate SQL-backed result tables and visualizations for the team to inspect and refine.
*   **Unity Catalog** served as the Protected Health Information (PHI) boundary, providing access controls, lineage, and auditing.
*   **Pixels** made imaging files and their metadata usable alongside clinical datasets.
*   **Attribute-based access control (ABAC)** masks identifiers for internal users.

Data moves through five layers before use. When data leaves the boundary, each recipient receives its own pseudonymized, versioned product carrying recipient-specific tokens after passing a validation gate of 25 automated checks. Every released copy can be traced to its recipient. Databricks subject-matter experts helped design the de-identification, pseudonymization, and governance layers throughout the process.

## 📊 Evidence and Findings
An exploratory review of 1,000 patient records identified the following:
*   316 records (31.6%) had documented coronary calcium.
*   Among those 316 patients, 53 (16.8%) had no statin treatment identified in available medication records.
*   For 172 patients (54.4% of those with calcium), available measurements did not show elevated LDL cholesterol, diabetic-range blood glucose, or systolic blood pressure of 130 mmHg or higher. Imaging supplied evidence of coronary disease not apparent from those measurements alone.
*   Adding CT chest findings to clinical, laboratory, and medication records increased the proportion of patients identified for cardiovascular review from 70.5% to 89.7%, a 19.2-percentage-point increase.

## 💡 Why it matters
A chest CT obtained for a non-cardiac condition, such as pneumonia, can reveal coronary calcium, a marker of coronary atherosclerosis. Connecting this finding with laboratory results, blood pressure, and treatment history provides clinical context and helps care teams assess what needs review. Coronary artery disease affects about one in 20 U.S. adults aged 20 and older. Additionally, VA runs an existing low-dose CT lung cancer screening program; those scans could support opportunistic coronary calcium review to help track cardiovascular disease over time. For clients, a Microhuman engagement delivers a focused question, a curated set of variables, and a list of specific patients with evidence behind the flag, ready for clinical review, outreach, or trial screening.

#Databricks #Microhuman #Healthcare #Cardiovascular #AI #DataDiagnostics

---

*Source: [Insights Powered by Diagnostics](https://www.databricks.com/blog/insights-powered-diagnostics)*
