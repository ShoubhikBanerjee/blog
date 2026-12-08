---
title: "Perpetual Launches Hyperparameter-Free Gradient Boosting Machine Built in Rust"
slug: "perpetual-launches-hyperparameter-free-gradient-boosting-machine-built-in-rust"
description: "Perpetual (also referred to as PerpetualBooster) is a high-performance gradient boosting machine (GBM) that operates without requiring hyperparameter optimization. Built with a native Rust core, the..."
date: 2026-12-08T18:10:43+05:30
tags: [MachineLearning, GradientBoosting, Rust, DataScience, AutoML]
categories: ["AI", "Machine Learning", "Data Science", "Software Engineering"]
image: "https://avatars.githubusercontent.com/u/31016182?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Perpetual Launches Hyperparameter-Free Gradient Boosting Machine Built in Rust

Perpetual (also referred to as PerpetualBooster) is a high-performance gradient boosting machine (GBM) that operates without requiring hyperparameter optimization. Built with a native Rust core, the algorithm allows users to achieve optimal accuracy in a single run using a simple budget parameter.

## 🧩 How it works

Unlike traditional GBMs, Perpetual uses a `budget` parameter similar to AutoML libraries to control model optimization:

- **Budget Adjustment:** Increasing the `budget` parameter enhances the predictive power of the algorithm and delivers better results on unseen data.
- **Recommended Workflow:** Users start with a small budget (e.g., 0.5) and scale up (e.g., to 1.0) once features are finalized.
- **Optimization Check:** If increasing the `budget` yields no further improvements, the algorithm has extracted the maximum predictive power from the dataset.

## ⚙️ Key features and capabilities

| Feature | Details |
| --- | --- |
| **High-Performance Core** | Built in Rust with zero-copy support for Polars/Arrow data, featuring bindings for Python and R. |
| **Supported Tasks** | Supports Binary Classification, Multi-class Classification, Regression, and Ranking tasks. |
| **Advanced Tree Options** | Native handling of categorical variables, learnable missing value splits, monotonic constraints, and feature interaction constraints. |
| **Causal ML** | Built-in support for estimating treatment effects out of the box. |
| **Drift Monitoring** | Built-in data drift and concept drift monitoring without requiring ground truth labels or model retraining. |
| **Continual Learning** | Built-in continual learning capabilities that reduce computational time from O(n²) to O(n). |
| **Native Calibration** | Predicts fully calibrated distributions (marginal coverage) and conditional coverage without model retraining. |
| **Model Explainability** | Includes built-in feature importance, partial dependence plots, and Shapley (SHAP) values. |
| **Interoperability** | Models export directly to standard XGBoost or ONNX formats for production deployment. |

#MachineLearning #GradientBoosting #Rust #DataScience #AutoML

---

*Source: [deadsoul44/perpetual](https://github.com/deadsoul44/perpetual)*
