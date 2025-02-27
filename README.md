# ASrisk

**Overview**

This repository contains the codes needed to develop artificial intelligence models for three-year prediction of aortic stenosis using routine medical records. The code supports data preprocessing, model training, validation, and calculation of ASrisk in healthcare systems using the OMOP Common Data Model. The goal of this repository is to facilitate internal development and implementation of ASrisk. Importantly, healthcare systems need to calibrate ASrisk to their target population for deployment, as described in our manuscript (see Citation).

**What you’ll find**
1. Preprocessing scripts: Functions to clean, impute, and transform lab measurements and vital signs from raw EHR data.
2. Model training and validation: Gradient Boosted Trees code for predicting AS risk, along with parameter tuning and cross-validation routines.
3. Evaluation metrics: Scripts that compute AUROC, calibration curves, and odds ratios for clinical associations.

**How to use**
1. Download scripts and data:

   https://doi.org/10.5281/zenodo.14941609
   
2. Install dependencies:

   R (version 4.0+)

   R packages: caret, stringr, pROC, etc. (see requirements.txt)

3. Run the pipeline:

   Adjust file paths and parameters in the scripts, then execute the scripts in the following order: 1) create_diagnosis_file.R, 2)          create_exclusion_file.R, 3) create_tables.R, 4) train_models.R, 5) compute_ASrisk.R.

**Citation**

If you use this code or our models in your research, please cite the associated manuscript:

Petrazzini BO, Malick WA, et al. Three-year risk prediction of aortic stenosis using routine medical records: Derivation and validation in 919,954 individuals from two cohorts. Under review.
