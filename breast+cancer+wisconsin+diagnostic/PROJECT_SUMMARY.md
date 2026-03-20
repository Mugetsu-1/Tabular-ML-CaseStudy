# breast+cancer+wisconsin+diagnostic - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **569 rows x 31 columns**
- Prediction target: **`diagnosis`**
- ML problem type: **Classification**
- Duplicate rows after cleaning: **0**

## 2. Data Cleaning and Preprocessing
- Converted placeholder missing values (`?`, empty strings) to null.
- Trimmed whitespace in text columns.
- Train/test split: 80/20 with `random_state=42`.
- Pipeline used:
  - Numeric: median imputation + standard scaling
  - Categorical: most-frequent imputation + one-hot encoding

## 3. EDA Highlights
### Target Distribution
| index | count |
| --- | --- |
| B | 357 |
| M | 212 |

### Missing Values (Top Columns)
No missing values after cleaning.

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| feature_1 | 14.127 | 3.524 | 6.981 | 28.11 |
| feature_2 | 19.29 | 4.301 | 9.71 | 39.28 |
| feature_3 | 91.969 | 24.299 | 43.79 | 188.5 |
| feature_4 | 654.889 | 351.914 | 143.5 | 2501.0 |
| feature_5 | 0.096 | 0.014 | 0.053 | 0.163 |
| feature_6 | 0.104 | 0.053 | 0.019 | 0.345 |
| feature_7 | 0.089 | 0.08 | 0.0 | 0.427 |
| feature_8 | 0.049 | 0.039 | 0.0 | 0.201 |
| feature_9 | 0.181 | 0.027 | 0.106 | 0.304 |
| feature_10 | 0.063 | 0.007 | 0.05 | 0.097 |
| feature_11 | 0.405 | 0.277 | 0.112 | 2.873 |
| feature_12 | 1.217 | 0.552 | 0.36 | 4.885 |

## 4. Model Performance (Holdout Test Set)
- accuracy: 0.9737
- f1_weighted: 0.9736
- roc_auc: 0.9960

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Diagnosis classification (`M` vs `B`).
