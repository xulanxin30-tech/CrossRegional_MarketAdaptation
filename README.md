# Cross-Regional Market Adaptation — Song Yaxuan

A data-driven study of how idols adapt across regional markets in the Greater Bay Area, using cultural-capital features and an OLS predictive model. 基于文化资本特征与 OLS 预测模型，研究偶像在大湾区的跨区域市场适配。

> **Data notice:** `data/sample_data.csv` is a **synthetic demonstration dataset** (seed 42, n=40). Case feature codes are illustrative. Not verified real-world market data.

## Repository structure

| Path | What it is |
|---|---|
| `README.md` | This page — repository overview and index. |
| `report/` | Full paper (`.docx`, **working draft — subject to revision**). Replace the file directly when updated. |
| `data/sample_data.csv` | Raw 40-row demonstration dataset (byte-identical to the source). |
| `data/*.md` | The 15 tables of the original workbook, each rendered as a standalone Markdown file — no `.xlsx` needed. |

## What the study does

- Operationalises cultural capital into four features: `linguistic`, `symbolic`, `social`, plus `structural` opportunity.
- Trains an OLS model to predict `adaptation` (0–100), then checks metrics, 5-fold CV, residual diagnostics, VIF, seed stability and a mean baseline.
- Applies the fitted model to two coded cases: Song Yaxuan (mainland → Hong Kong) and Jiang Tao (Hong Kong benchmark).

**Key results:** R² = 0.661, MAE = 5.18; linguistic (β=0.310) and social (β=0.252) capital are the dominant predictors; predicted scores 81.5 (Song Yaxuan) vs 55.1 (Jiang Tao).

## Data tables (`data/*.md`)

Each sheet of the original workbook is now a Markdown file in `data/`:

| File | Category | Maps to |
|---|---|---|
| [README.md](data/README.md) | Workbook overview & environment | — |
| [Data.md](data/Data.md) | Full dataset (40×5) | Appendix A |
| [DataDictionary.md](data/DataDictionary.md) | Feature / target definitions | Table 1, A1 |
| [Descriptive.md](data/Descriptive.md) | Descriptive statistics | §4.2 |
| [Correlation.md](data/Correlation.md) | Correlation matrix | Figure 3 |
| [OLS_Regression.md](data/OLS_Regression.md) | OLS coefficients | Table 3, Figure 4 |
| [OLS_Summary.md](data/OLS_Summary.md) | R² / F-statistic | §4.3 |
| [Model_Metrics.md](data/Model_Metrics.md) | MAE / MSE / RMSE / MAPE | Table 4 |
| [CrossValidation.md](data/CrossValidation.md) | 5-fold CV results | Table 5, Figure 9 |
| [VIF.md](data/VIF.md) | Multicollinearity | Table 6, Figure 8 |
| [SeedStability.md](data/SeedStability.md) | Test R² across seeds | Table 8, Figure 11 |
| [Baseline.md](data/Baseline.md) | OLS vs mean baseline | Table 7, Figure 10 |
| [CaseCoding.md](data/CaseCoding.md) | Case feature codes | Table 2, Figure 1 |
| [CasePredictions.md](data/CasePredictions.md) | Case predicted scores | §4.9, Figure 6 |
| [ROI.md](data/ROI.md) | Illustrative ROI analysis | Table 10 |

> Rounding differences between the paper text and the workbook (e.g. β 0.068 vs 0.067) follow the workbook values in `data/*.md`.

## Reproduce

See Appendices A–G in `report/`. Environment: Python 3.12, NumPy, Pandas, Matplotlib, Statsmodels, scikit-learn. With `analysis.py` and `sample_data.csv` in the working directory: `python analysis.py charts`.

> The Word manuscript is still being revised. Data files are derived from the workbook and are independent of the draft text, so they stay valid when the paper changes.
