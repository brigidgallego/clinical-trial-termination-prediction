# Predicting Early Clinical Trial Termination Using Machine Learning

DSP 556 final project, University of Rhode Island, Fall 2026
Team: Shannon McMullin, Brigid Gallego, Beth Carlton

We predict whether an interventional drug or biologic clinical trial will be completed or terminated early, using only information available when the trial is registered on ClinicalTrials.gov. We compare regularized logistic regression with random forest, and test class weighting and SMOTENC for the class imbalance (15.5% of trials were terminated).

**Best model:** tuned random forest, test ROC-AUC 0.717 and PR-AUC 0.314 (random guessing: 0.155).

## Repository contents

| File | What it does |
| --- | --- |
| `01_build_dataset.ipynb` | Reads the AACT flat files, filters the cohort, builds 37 registration-time features, and saves `data/trials_model_data.csv` |
| `02_exploratory_analysis.ipynb` | Descriptive statistics, termination rates by phase, sponsor, and therapeutic area, and missing data |
| `03_modeling.ipynb` | Preprocessing pipeline, logistic regression and random forest tuning, class weighting and SMOTENC, test-set evaluation, and feature importance |
| `data/trials_model_data.csv` | The processed modeling table: 66,378 trials, one row per trial |
| `data/cohort_flow.csv`, `data/missing_summary.csv`, `data/feature_list.csv` | Cohort counts, missing-data summary, and feature types |

## Data

The raw data are the public AACT pipe-delimited flat files (Clinical Trials Transformation Initiative), snapshot of December 10, 2026: https://aact.ctti-clinicaltrials.org/. The raw files are several GB and are not included here. To rebuild the dataset, sign in to AACT (free), download the flat files, put these nine files in a folder named `AACT` next to the first notebook, and run it top to bottom:

`studies`, `eligibilities`, `browse_conditions`, `interventions`, `designs`, `conditions`, `sponsors`, `calculated_values`, `countries` (all `.txt`).

## Cohort

615,405 registered studies → 469,650 interventional → 183,296 Phase 1 to 3 → 123,004 completed or terminated → 73,586 started 2008 to 2020 → **66,378 with a drug or biologic intervention** (56,087 completed, 10,291 terminated).

Enrollment is excluded from the features because AACT stores the actual enrollment for 97.7% of finished trials, which would leak the outcome.

## Software

Python 3 with pandas, NumPy, scikit-learn, imbalanced-learn, and matplotlib. The notebooks were run on Google Colab and the URI Jupyter server. The modeling notebooks read the processed CSV from Google Drive; update the file path in their first cells to `data/trials_model_data.csv` to run them from this repository.
