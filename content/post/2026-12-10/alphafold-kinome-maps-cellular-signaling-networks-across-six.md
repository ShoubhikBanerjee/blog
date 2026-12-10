---
title: "AlphaFold Kinome Maps Cellular Signaling Networks Across Six Species"
slug: "alphafold-kinome-maps-cellular-signaling-networks-across-six-species"
description: "AlphaFold Kinome is a new molecular biology model that predicts how a cell's signaling enzymes — called kinases, collectively known as the kinome — attach phosphate tags to target proteins,..."
date: 2026-12-10T22:09:02+05:30
tags: [AlphaFold, Kinome, ProteinInteractions, MolecularBiology, DeepMind]
categories: ["AI", "Bioinformatics", "Protein Structure Prediction", "Machine Learning", "Computational Biology"]
image: "https://lh3.googleusercontent.com/LRLxiEEuPLUDi2M9RN3Q4FlHLiiT5Fkopb62MESMICuaWPtGDEUdUjohML21wO36hzHdNdfTA8vxArYGFdCyhapMLVnrc-hiOB4Eu9Xzs0WsHeIdOaE=w1200-h630-n-nu-rw"
author: "Shoubhik Banerjee"
draft: false
---

# AlphaFold Kinome Maps Cellular Signaling Networks Across Six Species

AlphaFold Kinome is a new molecular biology model that predicts how a cell's signaling enzymes — called kinases, collectively known as the kinome — attach phosphate tags to target proteins, coordinating the cell's responses. Built on AlphaFold 3, the model moves from static protein structures into network biology by mapping how kinases regulate proteins across organisms with confidence scores for each short-lived interaction.

## 🔍 Overview

For more than 95% of known protein phosphate sites across species, scientists have not known which kinase flips the switch. Definitively confirming which kinase modifies a given protein currently requires a complex, time-consuming wet-lab assay. AlphaFold Kinome addresses this gap by predicting kinase–substrate interactions that peptide screening and sequence-based methods miss.

## 🧩 How it works

- The model leverages AlphaFold 3 to jointly model the kinase, the full-length target protein, and essential chemical cofactors as a single interacting unit in 3D space.
- Because it treats these components together, it captures physical effects that short peptide screening misses, including distant docking interactions between the kinase and its protein substrate.
- For each target site, the model ranks all candidate kinases from most to least likely.
- Two scoring metrics are provided:
  - **Pairwise interaction probability** — scores how strongly each individual kinase matches a given target site.
  - **Site trust score** — estimates how many true kinase partners appear in a site's top-10 most likely kinases, sorting the site into five tiers from Very Low to Very High.

## ⚙️ Key details

- Evaluated on unseen human sites against all 372 active human serine and threonine kinases (the enzymes that add more than 90% of the cell's phosphate tags).
- Outperforms wet-lab peptide screens, leading sequence-based models, and general-purpose AlphaFold 3.
- A known kinase typically appears in the **top 12** predictions for tested sites, compared to the **top 33** for wet-lab peptide screens — cutting the typical candidate shortlist by nearly two-thirds.
- The top four trusted tiers contain roughly 80% of catalogued human protein sites.
- In the Very High trust tier, the true kinase reaches a median rank of 5.
- On Very Low trust sites, the tier flags predictions for abstention rather than pushing scientists to rely on a weak guess.

## 🚀 Availability

- Released in collaboration with EMBBL's European Bioinformatics Institute (EMBL-EBI).
- More than 150 million kinase signaling predictions across six species (humans and five model organisms) are available in the AlphaFold Database.
- An AlphaFold Kinome Science Skill is available for Google Antigravity.

## 💡 Why it matters

- AlphaFold Kinome was trained only on human and mouse data, yet it learns the shared 3D physics of how kinases recognize their targets, allowing it to predict signaling in species it has never seen.
- As a demonstration, the model was used to predict signaling in the fission yeast *Schizosaccharomyces pombe*, an organism that diverged from mammals more than 1 billion years ago and shares little protein sequence similarity with mammals.

#AlphaFold #Kinome #ProteinInteractions #MolecularBiology #DeepMind

---

*Source: [AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)*
