# QSAR Modelling and Bioactivity Prediction of JAK2 Inhibitors

A computational drug discovery pipeline for predicting JAK2 inhibitor bioactivity using QSAR (Quantitative Structure-Activity Relationship) modelling.

## Overview
JAK2 (Janus Kinase 2) is a clinically relevant drug target in myeloproliferative disorders. This project retrieves real bioactivity data from ChEMBL, calculates molecular descriptors, and builds a regression model to predict inhibitor potency.

## Methodology
- **Data collection**: JAK2 inhibitor IC50 data retrieved from ChEMBL via API (~4000 compounds)
- **Preprocessing**: Duplicate removal, IC50 normalization, conversion to pIC50
- **Bioactivity classification**: Active (<1000 nM), Intermediate, Inactive (>10,000 nM)
- **Descriptors**: Lipinski properties (RDKit) and PubChem fingerprints (PaDEL)
- **EDA**: MW vs LogP scatter plots, boxplots, Mann–Whitney U tests across bioactivity classes
- **Feature selection**: Variance Threshold
- **Model**: **Random Forest** and **XGBoost** Regressor, 80/20 train-test split

## Model Performance

Both models were evaluated on the held-out test set (20% split) using PubChem fingerprints after variance thresholding:

* **XGBoost Regressor (Best Model)** 
  * **R² Score:** `0.6876`
  * **MAE:** `0.5212` 
  * **MSE:** `0.5325` 
  * **RMSE:** `0.7297` 

* **Random Forest Regressor** 
  * **R² Score:** `0.6590` 
  * **MAE:** `0.5287` 
  * **MSE:** `0.5812` 
  * **RMSE:** `0.7623` 
- MW, LogP, and NumHAcceptors showed statistically significant differences between active and inactive compounds (Mann–Whitney U, p < 0.05)

## Tools & Libraries
Python, ChEMBL Web Resource Client, RDKit, PaDEL (padelpy), Scikit-learn, Pandas, NumPy, Seaborn, Matplotlib
