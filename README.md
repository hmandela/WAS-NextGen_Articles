# WAS-NextGen: Next Generation of Seasonal Forecasting for West Africa and the Sahel (PAPER reproducibility)

This repository contains the implementation, data processing workflows, and analysis code for **WAS-NextGen** (Next Generation of Seasonal Forecasting for West Africa and the Sahel).

WAS-NextGen is an **objective, automated, and multi-method** seasonal forecasting framework designed to provide a **reproducible alternative** to traditional consensus-based climate outlooks. Developed in alignment with **World Meteorological Organization (WMO)** guidelines, the system modernizes regional climate services by integrating dynamical model guidance with statistical and machine learning post-processing.

---

## Project Overview

Operational seasonal forecasts in West Africa have traditionally relied on subjective consensus processes. WAS-NextGen replaces this subjectivity with a rigorous, data-driven architecture that combines four independent lines of evidence:

- **SV-ML-CMME (Skill-Verified, Machine Learning-Calibrated Multi-Model Ensemble)**  
  A multi-model ensemble of 18 Global Climate Models (GCMs) from **C3S** and **NMME**, screened for local skill and calibrated using lightweight machine learning (e.g., Random Forest, XGBoost, MLP).

- **CCA-Based (Statistical-Dynamical Calibration)**  
  Hybrid calibration using **Canonical Correlation Analysis (CCA)** to relate large-scale dynamical fields (e.g., SST, winds) to surface rainfall.

- **Obs-Lag (Observation-Based Lagged Predictors)**  
  Purely empirical forecasting leveraging historical teleconnections between antecedent **Sea Surface Temperatures (ERSST)** and Sahelian rainfall.

- **Analogue-Based Forecasting**  
  A pattern-matching approach identifying historical years with similar ocean–atmosphere precursor states.

---

## Repository Structure

- **`/code`**: Jupyter notebooks for article reproducibility.
