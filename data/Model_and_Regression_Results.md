# 🧮 Model & Regression Results

Full-sample OLS fit, evaluation metrics, cross-validation, multicollinearity, seed stability, and the mean-baseline comparison.

## OLS Regression Results

Coefficients from the full-sample OLS model.

| Variable | Coef | Std. err | t | p-value |
| --- | --- | --- | --- | --- |
| Intercept | 10.753 | 7.451 | 1.443 | 0.1578 |
| Linguistic capital | 0.31 | 0.066 | 4.716 | 0 |
| Symbolic capital | 0.192 | 0.064 | 3.007 | 0.0049 |
| Social capital | 0.252 | 0.059 | 4.252 | 0.0001 |
| Structural opportunity | 0.067 | 0.074 | 0.914 | 0.3669 |

## OLS Summary

Overall OLS fit statistics.

| Statistic | Value |
| --- | --- |
| R-squared | 0.661 |
| Adjusted R-squared | 0.622 |
| F-statistic | 17.041 |
| F p-value | 7.65e-8 |

## Model Evaluation Metrics

Error and fit metrics for the full-sample model.

| Metric | Value |
| --- | --- |
| R-squared | 0.6607 |
| MAE | 5.1783 |
| MSE | 37.2693 |
| RMSE | 6.1049 |
| MAPE (%) | 8.5439 |

## Five-Fold Cross-Validation

Per-fold MAE and R² (five folds).

| fold | MAE | R2 |
| --- | --- | --- |
| 1 | 5.368046408310076 | 0.5246158331535988 |
| 2 | 6.793731785700143 | 0.4872429382651845 |
| 3 | 5.907240358374082 | 0.4947626008657203 |
| 4 | 7.590872250796173 | 0.3904280397573853 |
| 5 | 4.644855850572493 | 0.6302625270400053 |

## Variance Inflation Factors

Variance inflation factors; all below the conventional threshold.

| Variable | VIF |
| --- | --- |
| linguistic | 1.191 |
| symbolic | 1.015 |
| social | 1.066 |
| structural | 1.159 |

## Model Stability Across Random Seeds

Test-set R² under five data-generation seeds.

| seed | test_R2 |
| --- | --- |
| 5 | 0.69 |
| 10 | 0.601 |
| 17 | 0.067 |
| 21 | 0.797 |
| 42 | 0.637 |

## OLS vs Mean Baseline

OLS model compared with a mean-only baseline.

| Model | MAE | R2 |
| --- | --- | --- |
| OLS (full) | 5.178 | 0.661 |
| Baseline (mean) | 8.296 | 0 |
