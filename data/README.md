# 📋 README — Workbook Overview

Overview sheet of the original workbook, rendered as Markdown. Synthetic data, seed 42.

| Item | Detail |
| --- | --- |
| Purpose | Data summary tables for the research paper on cross-regional idol market adaptation. |
| Data type | SYNTHETIC demonstration dataset (fixed seed 42); not verified real-world market data. |
| Cases | Song Yaxuan and Jiang Tao feature codes are illustrative inputs. |
| Files | The workbook's 15 tables are consolidated into 5 Markdown files (see index below). |
| Reproduce | Run `analysis.py` with the provided `sample_data.csv`; Python 3.12.13, NumPy 2.3.5, Pandas 3.0.1, Matplotlib 3.11.2, Statsmodels 0.15.0, scikit-learn 1.9.1. |

## 📁 File index

| File | Contains |
| --- | --- |
| [Data.md](Data.md) | 🗂️ Full 40×5 demonstration dataset |
| [Data_Overview.md](Data_Overview.md) | 🧾 Data Dictionary, Descriptive Statistics, Correlation Matrix |
| [Model_and_Regression_Results.md](Model_and_Regression_Results.md) | 🧮 OLS Regression, OLS Summary, Model Metrics, Cross-Validation, VIF, Seed Stability, Baseline |
| [Case_Analysis.md](Case_Analysis.md) | 🎯 Case Feature Coding, Case Predicted Scores, ROI Analysis |
