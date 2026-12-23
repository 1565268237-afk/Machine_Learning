# PFAS logECF Prediction — Reproducible Analysis Code

## Software Environment

| Package | Version |
|---|---|
| Python | 3.12.7 |
| numpy | 1.26.4 |
| pandas | 2.2.2 |
| scikit-learn | 1.9.1 |
| xgboost | 1.7.6 |
| matplotlib | 3.9.2 |
| seaborn | 0.13.2 |
| eli5 | 0.16.0 |
| hyperopt | 0.3.0 |

## Supplied Files

| File | Description |
|---|---|
| `Data.xlsx` | Preprocessed dataset (990 rows × 64 columns), including 16 PFAS compounds, 8 non-molecular variables, and the logECF target variable. |
| `Coding.ipynb` | Complete Jupyter notebook containing the full analysis pipeline: feature selection (variance filtering, stratified sampling, collinearity analysis, RFECV), hyperparameter tuning (XGBoost, GBRT, RFR), model evaluation (PFI, ICE, feature interaction analysis), and conformal prediction. |
