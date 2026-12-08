# 🌐 Cross-Regional Market Adaptation — Song Yaxuan

A data-driven study of how idols adapt across regional markets in the Greater Bay Area, using cultural-capital features and an OLS predictive model. 基于文化资本特征与 OLS 预测模型，研究偶像在大湾区的跨区域市场适配。

> ⚠️ **Data notice:** `data/sample_data.csv` is a **synthetic demonstration dataset** (seed 42, n=40). Case feature codes are illustrative. Not verified real-world market data.

## 📂 Repository structure

| Path | What it is |
|---|---|
| `README.md` | This page — repository overview and index. |
| `report/` | Full paper (`.docx`, **working draft — subject to revision**). Replace the file directly when updated. |
| `data/sample_data.csv` | Raw 40-row demonstration dataset (byte-identical to the source). |
| `data/*.md` | The workbook's 15 tables, consolidated into 5 Markdown files (Data + 4 grouped tables) — no `.xlsx` needed. |

## 🔍 What the study does

- Operationalises cultural capital into four features: `linguistic`, `symbolic`, `social`, plus `structural` opportunity.
- Trains an OLS model to predict `adaptation` (0–100), then checks metrics, 5-fold CV, residual diagnostics, VIF, seed stability and a mean baseline.
- Applies the fitted model to two coded cases: Song Yaxuan (mainland → Hong Kong) and Jiang Tao (Hong Kong benchmark).

**Key results:** 📈 R² = 0.661, MAE = 5.18; linguistic (β=0.310) and social (β=0.252) capital are the dominant predictors; predicted scores 81.5 (Song Yaxuan) vs 55.1 (Jiang Tao).

## 📊 Data tables (`data/*.md`)

The workbook's 15 tables are consolidated into 5 Markdown files in `data/` to keep the file list tidy:

| File | Category | Maps to |
|---|---|---|
| [README.md](data/README.md) | 📋 Workbook overview & environment | — |
| [Data.md](data/Data.md) | 🗂️ Full dataset (40×5) | Appendix A |
| [Data_Overview.md](data/Data_Overview.md) | 🧾 Data Dictionary, Descriptive statistics, Correlation matrix | Table 1/A1, §4.2, Figure 3 |
| [Model_and_Regression_Results.md](data/Model_and_Regression_Results.md) | 🧮 OLS coefficients, R²/F, metrics, 5-fold CV, VIF, seed stability, baseline | Tables 3–8, Figures 4, 8–11 |
| [Case_Analysis.md](data/Case_Analysis.md) | 🎯 Case coding, predicted scores, ROI | Table 2/10, Figures 1, 6 |

> ℹ️ Rounding differences between the paper text and the workbook (e.g. β 0.068 vs 0.067) follow the workbook values in `data/*.md`.

## 🚀 Reproduce

See Appendices A–G in `report/`. Environment: Python 3.12, NumPy, Pandas, Matplotlib, Statsmodels, scikit-learn. With `analysis.py` and `sample_data.csv` in the working directory:

```bash
# 1) 直接浏览数据表：打开 data/ 下的 Markdown 文件即可，无需运行
# 2) 复现图表与结果
python analysis.py charts
```

> 📝 The Word manuscript is still being revised. Data files are derived from the workbook and are independent of the draft text, so they stay valid when the paper changes.
