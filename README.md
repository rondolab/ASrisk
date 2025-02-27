# ASrisk

**Overview**
This repository contains the code used to develop our AI-driven tool for predicting aortic stenosis (AS) three years in advance using routine medical records. The code supports data preprocessing, model training, and validation, as described in our manuscript (attached in this repository). The ultimate goal is to facilitate early detection of AS within a general population by leveraging basic clinical measurements (e.g., serum biomarkers, blood pressure) that are commonly available in electronic health records (EHRs).

**What you’ll find**
1. Preprocessing scripts: Functions to clean, impute, and transform lab measurements and vital signs from raw EHR data.
2. Model training and validation: Gradient Boosted Trees code for predicting AS risk, along with parameter tuning and cross-validation routines.
3. Evaluation metrics: Scripts that compute AUROC, calibration curves, and odds ratios for clinical associations.

**How to use**
1. Clone this repo:
   git clone https://github.com/your-username/AS-prediction.git
2. Install dependencies:
   R (version 4.0+)
   R packages: caret, stringr, pROC, etc. (see requirements.txt)
3. Run the pipeline:
   Adjust file paths and parameters in the scripts, then execute the scripts in the following order: 1) create_diagnosis_file.R, 2)          create_exclusion_file.R, 3) create_tables.R, 4) train_models.R, 5) compute_ASrisk.R.

Citation
If you use this code or our models in your research, please cite the associated manuscript:
Petrazzini BO, Malick WA, et al. Three-year risk prediction of aortic stenosis using routine medical records: Derivation and validation in 919,954 individuals from two cohorts. Under review.
