---
title: "Speaker-Level Re-Evaluation Exposes Accuracy Inflation and Gender Bias in Parkinson's Detection"
slug: "speaker-level-re-evaluation-exposes-accuracy-inflation-and-gender-bias-in-parkinson-s-detection"
description: "Speech changes serve as an early indicator of Parkinson's disease (PD), with acoustic features of sustained vowels frequently used for automated detection. A re-evaluation of an award-winning study..."
date: 2026-12-11T12:10:48+05:30
tags: [MachineLearning, ParkinsonsDisease, HealthcareAI, ModelEvaluation, AIBias]
categories: ["AI", "Machine Learning", "Healthcare AI", "AI Ethics"]
author: "Shoubhik Banerjee"
draft: false
---

# Speaker-Level Re-Evaluation Exposes Accuracy Inflation and Gender Bias in Parkinson's Detection

Speech changes serve as an early indicator of Parkinson's disease (PD), with acoustic features of sustained vowels frequently used for automated detection. A re-evaluation of an award-winning study on the 252-speaker UCI dataset reveals that data splitting practices previously inflated model performance and obscured significant disparities between male and female subjects.

## ⚙️ Speaker-Level vs. Recording-Level Splitting

The prior study reported an accuracy of 0.885 using XGBoost, with less than one percentage point of difference in accuracy between men and women. However, that evaluation split individual recordings rather than speakers, causing 85.5% of test recordings to originate from speakers present in the training set.

A re-evaluation across 100 random splits showed the impact of this setup:

- The original pipeline averaged 0.885 accuracy under recording-level splits, but dropped to 0.829 when split at the speaker level.
- All ten evaluated model families exhibited the same performance inflation.
- Under nested speaker-level cross-validation, XGBoost and LightGBM achieved the highest performance, both reaching an AUC of 0.877 (95% CI 0.833–0.916).

## ⚖️ Performance Disparities Across Sex

While the original study reported negligible accuracy differences between genders, speaker-level evaluation uncovered systemic imbalances across all ten model families:

- Acoustic features predicted speaker sex with an AUC of 0.962.
- Healthy men systematically received higher PD scores than healthy women.
- Healthy men were misclassified as having PD substantially more often than healthy women; for XGBoost, specificity was 0.657 for men compared to 0.827 for women.
- Conversely, PD was missed more frequently in women.

## 🛠️ Mitigation Strategies and Feature Attribution

The authors tested eleven gender-aware and mitigation strategies to address these imbalances:

- **Sex-conditional feature standardisation**: Lowered the equalized-odds difference from 0.170 to 0.075 without decreasing AUC or balanced accuracy, though this reduction carries statistical uncertainty due to a sample size of 23 healthy men.
- **Post-processing**: Equalised error rates further, but resulted in lower sensitivity for men.

Analysis using out-of-fold SHAP attributions showed that models stably relied on three feature groups: energy-dynamics, Mel-frequency cepstral coefficients (MFCC), and tunable Q-factor wavelet transform (TQWT) features.

## 🚀 Availability

The code, cross-validation folds, and model predictions from this re-evaluation have been released.

#MachineLearning #ParkinsonsDisease #HealthcareAI #ModelEvaluation #AIBias

---

*Source: [Gender-Aware Explainable AI for Parkinson's Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation](https://arxiv.org/abs/2612.16370v1)*
