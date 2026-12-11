---
title: "New Gaussian Process Method Handles Ordinal Mixed Inputs"
slug: "new-gaussian-process-method-handles-ordinal-mixed-inputs"
description: "A new paper submitted to arXiv on 10 December 2026 introduces an errors-in-variables Gaussian process (EIV-GP) for regression with both quantitative and ordinal categorical predictors. The method..."
date: 2026-12-11T22:18:39+05:30
tags: [GaussianProcess, OrdinalRegression, MixedInputs, EIVGP, MachineLearning, Statistics]
categories: ["AI", "Machine Learning", "Statistics", "Data Science", "Scientific Computing"]
author: "Shoubhik Banerjee"
draft: false
---

# New Gaussian Process Method Handles Ordinal Mixed Inputs

A new paper submitted to arXiv on 10 December 2026 introduces an errors-in-variables Gaussian process (EIV-GP) for regression with both quantitative and ordinal categorical predictors. The method addresses the challenge of ordinal levels concealing continuous variation within categories.

## 🔍 Overview
- Paper title: "Gaussian Process Regression with Ordinal Mixed Inputs"
- Submitted on 10 Dec 2026
- Addresses regression problems in science and engineering involving both quantitative and categorical predictors
- Proposes EIV-GP to link ordinal measurements to underlying continuous inputs

## 🧩 How It Works
- EIV-GP models the mean response as a function of continuous inputs (linked to ordinal levels) and quantitative covariates
- Exact measurements from a subset of individuals calibrate ordinal levels to the physical scale of underlying inputs
- The method simultaneously:
  - Estimates the mixed-input response function
  - Estimates the response surface on the physical input scale
  - Imputes missing continuous inputs from ordinal measurements and training responses

## ⚙️ Key Details
- In simulations with identical grade means, EIV-GP estimated those means most accurately when the response varied smoothly within and across grades
- Applications with withheld continuous measurements for some individuals demonstrate:
  - Improved response prediction
  - Quantification of uncertainty about missing inputs

## 💡 Why It Matters
- Solves the problem of ordinal levels concealing continuous input variation within categories
- Enables calibration of ordinal measurements to physical scales using subset data
- Provides uncertainty quantification for imputed continuous inputs
- Applicable to scientific and engineering regression with mixed predictor types

#GaussianProcess #OrdinalRegression #MixedInputs #EIVGP #MachineLearning #Statistics

---

*Source: [Gaussian Process Regression with Ordinal Mixed Inputs](https://arxiv.org/abs/2612.17297v1)*
