# Cross-Regional Market Adaptation — Song Yaxuan

A data-driven study of how idols adapt across regional markets in the Greater Bay Area, using cultural-capital features and an OLS predictive model. 基于文化资本特征与 OLS 预测模型，研究偶像在大湾区的跨区域市场适配。

> **Data notice:** `sample_data.csv` is a **synthetic demonstration dataset** (seed 42, n=40). Case feature codes are illustrative. Not verified real-world market data.

## Repository structure

| Path | What it is |
|---|---|
| `report/` | Full paper (`.docx`, **working draft — subject to revision**). Replace the file directly when updated. |
| `data/sample_data.csv` | Raw 40-row demonstration dataset (byte-identical to the source). |
| `data/CrossRegional_MarketAdaptation_Data_Summary.xlsx` | Original 15-sheet summary workbook. |
| `data/summary/` | The 15 sheets exported as individual CSVs, classified as below. |

## What the study does

- Operationalises cultural capital into four features: `linguistic`, `symbolic`, `social`, plus `structural` opportunity.
- Trains an OLS model to predict `adaptation` (0–100), then checks metrics, 5-fold CV, residual diagnostics, VIF, seed stability and a mean baseline.
- Applies the fitted model to two coded cases: Song Yaxuan (mainland → Hong Kong) and Jiang Tao (Hong Kong benchmark).

**Key results:** R² = 0.661, MAE = 5.18; linguistic (β=0.310) and social (β=0.252) capital are the dominant predictors; predicted scores 81.5 (Song Yaxuan) vs 55.1 (Jiang Tao).

## Data categories (`data/summary/`)

| File | Category | Maps to |
|---|---|---|
| `README.csv` | Workbook overview & environment | — |
| `Data.csv` | Full dataset (40×5) | Appendix A |
| `DataDictionary.csv` | Feature / target definitions | Table 1, A1 |
| `Descriptive.csv` | Descriptive statistics | §4.2 |
| `Correlation.csv` | Correlation matrix | Figure 3 |
| `OLS_Regression.csv` | OLS coefficients | Table 3, Figure 4 |
| `OLS_Summary.csv` | R² / F-statistic | §4.3 |
| `Model_Metrics.csv` | MAE / MSE / RMSE / MAPE | Table 4 |
| `CrossValidation.csv` | 5-fold CV results | Table 5, Figure 9 |
| `VIF.csv` | Multicollinearity | Table 6, Figure 8 |
| `SeedStability.csv` | Test R² across seeds | Table 8, Figure 11 |
| `Baseline.csv` | OLS vs mean baseline | Table 7, Figure 10 |
| `CaseCoding.csv` | Case feature codes | Table 2, Figure 1 |
| `CasePredictions.csv` | Case predicted scores | §4.9, Figure 6 |
| `ROI.csv` | Illustrative ROI analysis | Table 10 |

> Rounding differences between the paper text and the workbook (e.g. β 0.068 vs 0.067) follow the workbook values in `data/summary/`.

## Reproduce

See Appendices A–G in `report/`. Environment: Python 3.12, NumPy, Pandas, Matplotlib, Statsmodels, scikit-learn. With `analysis.py` and `sample_data.csv` in the working directory: `python analysis.py charts`.

> The Word manuscript is still being revised. Data files are derived from the workbook and are independent of the draft text, so they stay valid when the paper changes.
