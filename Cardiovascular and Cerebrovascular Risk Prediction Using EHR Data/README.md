# Cardiovascular and Cerebrovascular Risk Prediction Using EHR Data

This repository contains Python notebooks for a machine-learning study using longitudinal ICD-10 trajectories and structured electronic health record features to predict newly observed cardiovascular and cerebrovascular diagnoses/events.

## Notebooks

- `01_cohort_and_feature_engineering.ipynb`: Cohort construction, outcome definitions, preprocessing, and feature engineering.
- `02_model_training_and_evaluation.ipynb`: Model training, cross-validation, performance evaluation, feature importance, and clinical utility analysis.

## Methods

The study compares Logistic Regression, Random Forest, AdaBoost, and XGBoost using stratified cross-validation.

Evaluation metrics include ROC AUC, AUPRC, sensitivity, specificity, positive predictive value, and number needed to screen.

## Data availability

Raw and processed patient-level data are not included because the study uses electronic health record data subject to hospital privacy and data-use requirements.

Authorized users must provide the required source files in an approved environment and update the file paths in the notebooks.

## Privacy

Public notebook copies should contain code and explanatory Markdown only. Patient identifiers, data previews, notebook outputs, credentials, and sensitive file paths must not be included.

## Limitations

The models are intended for research on risk stratification and follow-up prioritization. They are not standalone diagnostic tools and have not been externally validated.
