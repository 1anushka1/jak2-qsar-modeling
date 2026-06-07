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
- **Model**: Random Forest Regressor (100 estimators), 80/20 train-test split

## Results
- **R² = 0.64** on test set
- MW, LogP, and NumHAcceptors showed statistically significant differences between active and inactive compounds (Mann–Whitney U, p < 0.05)

## Tools & Libraries
Python, ChEMBL Web Resource Client, RDKit, PaDEL (padelpy), Scikit-learn, Pandas, NumPy, Seaborn, Matplotlib
