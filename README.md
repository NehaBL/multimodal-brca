# Breast Cancer Classification using Machine Learning

## Overview
This project demonstrates an end-to-end machine learning pipeline for breast cancer classification
using quantitative tumor morphology features. The focus is on methodological rigor and responsible
modeling, not clinical deployment or biological discovery.

## Dataset
- Breast Cancer Wisconsin (Diagnostic) dataset
- 569 samples, 30 numeric tumor features
- Binary labels: benign vs malignant

## Biological Context
The features represent morphological properties of tumor tissue such as size, shape, texture,
and boundary irregularity. These properties reflect underlying biological processes such as
uncontrolled cell proliferation and loss of normal tissue organization.

## Methods
- Data cleaning and preprocessing
- Variance-based feature filtering
- Feature standardization
- Principal Component Analysis (PCA)
- Classification models:
  - Logistic Regression (baseline)
  - Random Forest (non-linear)

## Evaluation Metrics
- Accuracy
- ROC-AUC
- Confusion Matrix
- ROC Curve

## Results
- Random Forest achieved ROC-AUC ≈ 0.99 on this curated dataset
- Feature importance analysis shows dominance of the first principal component

## Interpretation
Model interpretation reflects model behavior, not biological causality.
No claims of clinical utility are made.

## Limitations
- Small, curated dataset
- Engineered features (not raw genomics or imaging)
- No survival or longitudinal outcomes
- No external validation cohort

## Reproducibility
- Developed in Google Colab
- All code provided as a single executable notebook
- No proprietary data

## Purpose
This project was developed as a methodological prototype suitable for a PhD interview presentation.
