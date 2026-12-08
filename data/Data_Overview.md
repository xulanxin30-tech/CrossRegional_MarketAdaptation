# 🗂️ Data Overview

Variable definitions, descriptive statistics, and the correlation matrix for the demonstration dataset (seed 42, n=40).

## Data Dictionary — Variables

Operationalisation of the four features and the target variable.

| Variable | Type | Description |
| --- | --- | --- |
| linguistic | feature | Target-region language proficiency and cultural fluency (0-100) |
| symbolic | feature | Brand-image portability across regions (0-100) |
| social | feature | Embeddedness in the target-region industry network (0-100) |
| structural | feature | Target-market institutional collaboration index (0-100) |
| adaptation | target | Cross-region market adaptation score (0-100) |

## Descriptive Statistics

pandas `describe()` output; a `statistic` row-label column was added for self-containment.

| statistic | linguistic | symbolic | social | structural | adaptation |
| --- | --- | --- | --- | --- | --- |
| count | 40 | 40 | 40 | 40 | 40 |
| mean | 67.016 | 61.167 | 56.398 | 65.51 | 61.871 |
| std | 17.355 | 16.512 | 18.22 | 15.245 | 10.615 |
| min | 37.628 | 30.479 | 26.476 | 41.189 | 41.04 |
| 25% | 53.071 | 48.628 | 41.25 | 53.358 | 55.561 |
| 50% | 65.909 | 63.302 | 54.417 | 66.878 | 62.093 |
| 75% | 81.504 | 74.651 | 71.64 | 75.873 | 67.99 |
| max | 93.537 | 85.471 | 87.996 | 92.721 | 88.301 |

## Correlation Matrix

Pearson correlation among the five variables; a `variable` row-label column was added.

| variable | linguistic | symbolic | social | structural | adaptation |
| --- | --- | --- | --- | --- | --- |
| linguistic | 1 | 0.006 | 0.206 | 0.328 | 0.629 |
| symbolic | 0.006 | 1 | 0.025 | -0.111 | 0.301 |
| social | 0.206 | 0.025 | 1 | -0.063 | 0.538 |
| structural | 0.328 | -0.111 | -0.063 | 1 | 0.202 |
| adaptation | 0.629 | 0.301 | 0.538 | 0.202 | 1 |
