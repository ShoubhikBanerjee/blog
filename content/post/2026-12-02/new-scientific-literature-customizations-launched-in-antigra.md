---
title: "New scientific literature customizations launched in Antigravity"
slug: "new-scientific-literature-customizations-launched-in-antigravity"
description: "Researchers face a bottleneck in scientific discovery due to the time-consuming task of working with millions of papers published each year. To help them spend less time combing through documents,..."
date: 2026-12-02T18:13:21+05:30
tags: [Antigravity, ScientificLiterature, AIAgents, DataCuration, Gemini4]
categories: ["AI", "AI Agents", "Scientific Computing", "Data Extraction", "Machine Learning"]
image: "https://lh3.googleusercontent.com/ekkQ6Btl85pQ3igeIjWSa4QxXw_zZDmP_UCzT1wPNQvevAb7eyrgl2BEeUK31HvN0ElX1H8kiDADcz26CslS_kvoa3t30JLB9fGhxL3eOk5wQ7pV3g=w1200-h630-n-nu-rw"
author: "Shoubhik Banerjee"
draft: false
---

# New scientific literature customizations launched in Antigravity

Researchers face a bottleneck in scientific discovery due to the time-consuming task of working with millions of papers published each year. To help them spend less time combing through documents, new Scientific Literature customizations have been introduced in Antigravity, an agentic science workbench.

## 🔍 Overview
The new features are part of the Scientific Literature plugin, a suite of skills and visualizers for interacting with papers and preprints. Two primary customizations address common challenges in literature-based research:

*   **Dataset Curator:** Extracts and combines quantitative and qualitative data across PDFs, figures, and supplementary materials. It condenses weeks of manual spreadsheet curation into hours while linking extracted data points directly to their sources for provenance tracking.
*   **Citation Checker:** Audits scientific papers by verifying bibliography entries against authoritative databases and checking whether cited work logically supports in-text claims. It helps catch potentially hallucinated references and ungrounded attributions.

## 🧩 How it works
To support these and other literature-based journeys, the system improves agentic capabilities to retrieve open-access PDFs, XMLs, figures, and supplements across open repositories using the **Paper Finder** skill. This programmatic retrieval cascade consistently and efficiently retrieves necessary context while respecting rate limits.

The **Curated Dataset Viewer** provides an interactive workspace where scientists can inspect the curated dataset as rows stream in, track the live stage of curation, and review details about the papers used before refining via chat or exporting to CSV or Excel (.xlsx). Built-in verification deterministically checks that every curated item matches its assigned source text or figure. Users can validate extracted data quality by clicking any cell to jump to its highlighted bounding box in the source paper.

## 📊 Performance and Evaluation
To rigorously evaluate agentic systems in reproducing expert-curated datasets without LLM auto-raters, models and agent harnesses were benchmarked across 12 manually curated benchmarks comprising 1,036 papers from natural, physical, and social sciences. Each benchmark programmatically scores precision, recall, and F1 on quantitative and categorical ground-truth fields.

The most recent Gemini 4 models showed massive improvements in multi-paper curation accuracy:

| Model | F1 Score | Cost per Paper | Notes |
| :--- | :--- | :--- | :--- |
| Carbon | 0.65 | ~$1.05 | Maximizes accuracy |
| Neon | 0.63 | ~$0.38 | Provides excellent and economical performance |

Both models more thoroughly parse full texts and supplements, filter non-target records, and address earlier models' frequent omissions of .cif or .xlsx files.

## 💡 Why it matters
Scientific credibility relies on accurate citations. As publication volume grows and generative AI enters writing workflows, authors, peer reviewers, and readers face increasing risks of bibliographic hallucinations (non-existent or mismatched references) and ungrounded claim attributions (citing a real paper that does not logically support the stated claim).

#Antigravity #ScientificLiterature #AIAgents #DataCuration #Gemini4

---

*Source: [Google Antigravity: Agentic Scientific Literature Workflows](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)*
