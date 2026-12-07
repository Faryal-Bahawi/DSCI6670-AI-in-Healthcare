# When Missing Data Looks Like Good News

**Missingness, Calibration, and Selective Prediction in 30-Day Readmission Models**

Faryal Bahawi, DSCI 6670 AI in Healthcare, University of New Haven (Fall 2026)

## Research question

How does missing clinical information affect model performance and confidence, and can rejecting
uncertain predictions reduce errors among the predictions the model keeps?

## What the notebook does

All analysis is in one notebook, `AI_in_Health_Care_Project_Code___Faryal_Bahawi.ipynb`, organized in sections:

| Section | Content |
|---|---|
| 1–3 | Data download, exploration of existing missingness, cleaning |
| 4 | Patient-level 70/15/15 train/validation/test split (no patient in more than one set); rare medical specialties grouped using training data only |
| 5–7 | Logistic regression and gradient boosting, validation-based tuning and thresholds, baseline results, calibration, permutation importance |
| 8 | Random and targeted missingness (10/30/50%, 5 repeats) |
| 9 | Models trained with missing data (missing indicators; augmented training) |
| 10 | Selective prediction: confidence, missing-information and random review rules |
| 11 | Patient-level bootstrap 95% confidence intervals and paired comparisons |
| 12 | Figures for the paper (Figs. 1–2; Figs. 3–4 are extra figures not used in the final paper) |
| 13 | Subgroup analysis by age, gender and race (paper Section VI-A, Table V) |
| 14 | Failure-case analysis, aggregate only (paper Section VI-B) |

## Data

Diabetes 130-US Hospitals for Years 1999–2008, UCI Machine Learning Repository
(doi: [10.24432/C5230J](https://doi.org/10.24432/C5230J)), CC BY 4.0 license.

The data are **not included** in this repository. The notebook downloads them automatically from UCI
on first run. To download manually, get the zip from the dataset page
(https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)
and place `diabetic_data.csv` in the same folder as the notebook.

## How to run

**Google Colab (recommended)**
1. Open the notebook in Colab.
2. Choose *Runtime → Run all*. The data download is automatic.

**Locally**
```bash
pip install -r requirements.txt
jupyter notebook AI_in_Health_Care_Project_Code___Faryal_Bahawi.ipynb
```
The automatic download uses `wget` and `unzip`. If they are not available, download the data manually (see above).

A full run takes about 4 minutes. Most of the time is the bootstrap in Section 11; set `N_BOOT = 200` there for a faster run.

## Reproducibility

- All random steps use `SEED = 42` (data split, model training, missingness draws, bootstrap).
- Learned preprocessing steps (imputation, scaling, encoding, and the grouping of rare medical specialties) use the training set only. Fixed rules that need no fitting (exclusions, label definition, ICD-9 grouping, age midpoints, dropping two medication columns that have a single value) are applied to all data before the split.
- Hyperparameters and decision thresholds are chosen on the validation set; the test set is used only for evaluation.
- Counts in the paper and outputs are encounters unless stated otherwise.
- Every table and figure in the paper is produced by the notebook and saved to `results/`:

| Paper | Output file |
|---|---|
| Table I | `results/metrics_with_95ci.csv` (Complete rows) |
| Table II | `results/missingness_results.csv` |
| Table III | `results/metrics_with_95ci.csv` |
| Table IV | `results/rejection_results.csv` (Coverage = 0.8) |
| Confidence intervals in the text | `results/key_differences_95ci.csv` |
| Table V and Section VI-A | `results/subgroup_changes.csv` (changes), `results/subgroup_results.csv` (all metrics and AUROC intervals) |
| Section VI-B | `results/failure_cases.csv`, `results/failure_feature_restore.csv`, `results/failure_confidence_rule.csv` |
| Fig. 1 | `results/paper/fig1_missingness.png` |
| Fig. 2 | `results/paper/fig2_calibration.png` |

Tested with Python 3, scikit-learn 1.9, pandas 3.0 and in Google Colab; small differences in the last decimal place are possible with other library versions.

## Privacy

The dataset is a public, de-identified research dataset. This repository contains no patient data, and the
notebook only reports group-level counts and metrics; no individual records are printed or saved.

## Intended use

This is a research project for a course. The models are not clinically validated and must not be used for
patient care.

## AI use

An AI assistant (Claude, Anthropic) was used to write the analysis code; see the AI-use statement in the paper.
