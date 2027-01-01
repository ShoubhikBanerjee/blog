---
title: "Simuk Library Enables Simulation-Based Calibration for Python Bayesian Models"
slug: "simuk-library-enables-simulation-based-calibration-for-python-bayesian-models"
description: "Simuk is a Python library introduced for simulation-based calibration (SBC) and the generation of synthetic data. It supports two primary validation methods: Prior Simulation-Based Calibration (Prior..."
date: 2027-01-01T22:07:17+05:30
tags: [BayesianInference, Python, Simuk, PyMC, NumPyro, Calibration]
categories: ["AI", "Bayesian Statistics", "Python Libraries", "Data Science", "Algorithmic Validation"]
image: "https://avatars.githubusercontent.com/u/13554846?v=4"
author: "Shoubhik Banerjee"
draft: false
---

# Simuk Library Enables Simulation-Based Calibration for Python Bayesian Models

Simuk is a Python library introduced for simulation-based calibration (SBC) and the generation of synthetic data. It supports two primary validation methods: Prior Simulation-Based Calibration (Prior SBC) and Posterior Simulation-Based Calibration (Posterior SBC).

## 🔍 Overview
Prior SBC validates Bayesian inference by checking whether posterior distributions align with expected theoretical results derived from the prior. Posterior SBC evaluates validity locally, conditional on observed data, by checking whether posterior distributions conditioned on augmented data (original + posterior predictive) align with expected theoretical results derived from the posterior.

## 🧩 How it works
- **Prior SBC:** Simuk works with PyMC, Bambi, and NumPyro models.
- **Posterior SBC:** Simuk works only with PyMC and NumPyro models.
- The workflow involves defining a PyMC or Bambi model, passing it to the `SBC` class to run simulations, and plotting the empirical CDF for the difference between prior and posterior.
- For Posterior SBC, the process requires storing observed data in `pm.Data` containers, using `dims` instead of static shapes, and resizing covariates and coords in an `update_data` callback to match the augmented data.

## ⚙️ Key details
- **Diagnostic Plots:** Users can plot the empirical CDF to identify calibration issues. For instance, in the eight schools model, a "funnel neck" indicates that the inference algorithm is not well-calibrated, as shown by red dots in the plot.
- **Parameter Recovery:** Parameter recovery plots indicate if the inference algorithm is struggling to sample the posterior, such as low coverage for the parameter $\tau$.
- **Local Validity:** Posterior SBC can reveal that while the funnel neck might be avoided and the algorithm better calibrated locally for observed data, it may still struggle to sample the posterior overall.
- **Reference:** The method is grounded in the work of Talts et al. (2018) on validating Bayesian inference algorithms with simulation-based calibration.

## 🚀 Availability
- Simuk can be pip installed from GitHub.
- The latest development version is also available for installation.

#BayesianInference #Python #Simuk #PyMC #NumPyro #Calibration

---

*Source: [arviz-devs/simuk](https://github.com/arviz-devs/simuk)*
