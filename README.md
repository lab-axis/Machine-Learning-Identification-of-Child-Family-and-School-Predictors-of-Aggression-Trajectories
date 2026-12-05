# Machine Learning Identification of Child, Family, and School Predictors of Aggression Trajectories

This repository contains the Python analysis notebook and figure assets for studying child, family, and school predictors of aggression trajectories in the KCYPS 2018 data.

## Overview

The analysis uses seven waves of data collected from 2018 to 2024. It estimates longitudinal aggression trajectory groups and evaluates how baseline characteristics distinguish selected groups.

| Component | Description |
| --- | --- |
| Trajectory estimation | Censored-normal group-based trajectory modeling (GBTM) |
| Prediction | Random Forest models with repeated nested cross-validation |
| Model interpretation | Out-of-fold SHAP explanations |
| Sensitivity analysis | Analyses accounting for uncertainty in trajectory-group assignment |

## Analysis workflow

1. Read the wave-specific survey files and score aggression across waves 1–7.
2. Fit candidate GBTM solutions and assign trajectory groups based on the estimated trajectory shapes.
3. Construct baseline predictors from wave 1 measures.
4. Compare trajectory groups using Random Forest models, including models with and without baseline aggression.
5. Evaluate predictions and interpret them with SHAP; run sensitivity analyses using trajectory-group posterior probabilities.

The notebook evaluates the following group comparisons:

- G4 versus groups 1–3
- G4 versus G3
- G1 versus G2
- G1 versus G3

## Figure assets

| Figure | Description | File |
| --- | --- | --- |
| Figure 1 | Estimated aggression trajectories | [`fig/Figure 1.tiff`](fig/Figure%201.tiff) |
| Figure 2 | SHAP feature-importance summaries | [`fig/Figure 2.tiff`](fig/Figure%202.tiff) |
| Figure 3 | Individual-level SHAP explanations | [`fig/Figure 3.tiff`](fig/Figure%203.tiff) |

The figures are provided as TIFF files.

## Data

Raw survey data are not included in this repository.

- `w1.csv`–`w7.csv` — required wave files.
- `addw1.csv` — optional file for parent socioeconomic variables.

The notebook uses `./data` and `./outputs` by default outside of Drive. These directories can be changed with `KCYPS_DATA_DIR` and `KCYPS_OUT_DIR`.

## Outputs

The notebook saves generated tables and figures to the configured output directory and packages the results as `KCYPS_results.zip`. Outputs include CSV tables, `All_tables.xlsx`, `analysis_summary.json`, and PNG figures.

Review generated files before sharing them. In particular, `Data_trajectory_group_membership.csv` contains participant IDs and assigned trajectory groups; do not publish participant-level data without appropriate authorization.
