# mrec_final

This directory contains the reproducible analysis notebooks and final thesis for a
machine-learning study of incident cardiovascular and cerebrovascular diagnoses/events
using longitudinal ICD-10 trajectories.

## Contents

- `mrec2.ipynb`: cohort construction, outcome definitions, and ECI feature engineering.
- `mrec3.ipynb`: model training, validation, feature importance, and clinical-utility analysis.
- `謝維家論文.pdf`: final master's thesis (Traditional Chinese).

## Data availability

The study uses electronic health record data governed by hospital privacy and data-use
requirements. Raw data, processed patient-level data, identifiers, and trained models are
**not included** in this repository.

To run the notebooks, authorized researchers must provide the required source files in
their own approved environment and update the local/Google Drive paths in the notebooks.

## Privacy preparation

Before publication, notebook outputs, execution counters, and Colab user metadata were
removed. The notebooks retain analysis code and explanatory Markdown only.

## Important limitation

The models are intended for research into risk stratification and follow-up prioritization.
They are not standalone diagnostic tools and have not been externally validated.

