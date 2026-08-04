# Cardiovascular and Cerebrovascular Risk Prediction Using EHR Data

This repository contains Python notebooks for a machine-learning study using longitudinal ICD-10 trajectories and structured electronic health record features to predict newly observed cardiovascular and cerebrovascular diagnoses/events.

## Notebooks

- `01_cohort_and_feature_engineering.ipynb`: Cohort construction, outcome definitions, preprocessing, and feature engineering.
- `02_model_training_and_evaluation.ipynb`: Model training, cross-validation, performance evaluation, feature importance, and clinical utility analysis.

## Methods

The study compares Logistic Regression, Random Forest, AdaBoost, and XGBoost using stratified cross-validation.

Evaluation metrics include ROC AUC, AUPRC, sensitivity, specificity, positive predictive value, and number needed to screen.

## Results overview

The final analytic cohort included **49,494 patients**, of whom **1,702 (3.439%)** had a newly observed target cardiovascular or cerebrovascular diagnosis/event during the outcome period.

Adding Elixhauser Comorbidity Index (ECI) features increased ROC AUC from **0.5874 to 0.6326**, representing the clearest incremental improvement among the evaluated feature groups. BMD provided no clear additional predictive benefit in this modeling framework, while high-frequency ICD-10 trajectory features produced limited improvement in overall discrimination.

AdaBoost achieved the strongest relative performance across the evaluated outcomes. Selected out-of-fold results from stratified five-fold cross-validation are shown below.

| Outcome | Positive cases | ROC AUC | Bootstrap 95% CI |
|---|---:|---:|---:|
| Carotid artery stenosis/occlusion-related diagnosis (I65) | 157 | **0.6941** | 0.6549-0.7337 |
| Transient ischemic attack (G45) | 704 | **0.6786** | 0.6578-0.6980 |
| Composite cardiovascular/cerebrovascular outcome | 1,702 | **0.6474** | 0.6340-0.6610 |

For G45 at the T4 decision threshold, the model achieved a **PPV of 3.75%** and a **number needed to screen of 26.70**, compared with approximately 70.3 under random screening. These results indicate improved prioritization efficiency but do not establish clinical effectiveness.

> Results are based on internal cross-validation in a single healthcare system. External validation has not been performed.

## Data availability

Raw and processed patient-level data are not included because the study uses electronic health record data subject to hospital privacy and data-use requirements.

Authorized users must provide the required source files in an approved environment and update the file paths in the notebooks.

## Privacy

Public notebook copies should contain code and explanatory Markdown only. Patient identifiers, data previews, notebook outputs, credentials, and sensitive file paths must not be included.

## Limitations

The models are intended for research on risk stratification and follow-up prioritization. They are not standalone diagnostic tools and have not been externally validated.
