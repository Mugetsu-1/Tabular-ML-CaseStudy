# adult - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **32561 rows x 15 columns**
- Prediction target: **`income`**
- ML problem type: **Classification**
- Duplicate rows after cleaning: **24**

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
| <=50K | 24720 |
| >50K | 7841 |

### Missing Values (Top Columns)
| index | missing_count |
| --- | --- |
| occupation | 1843 |
| workclass | 1836 |
| native_country | 583 |

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| age | 38.582 | 13.64 | 17.0 | 90.0 |
| fnlwgt | 189778.367 | 105549.978 | 12285.0 | 1484705.0 |
| education_num | 10.081 | 2.573 | 1.0 | 16.0 |
| capital_gain | 1077.649 | 7385.292 | 0.0 | 99999.0 |
| capital_loss | 87.304 | 402.96 | 0.0 | 4356.0 |
| hours_per_week | 40.437 | 12.347 | 1.0 | 99.0 |

## 4. Model Performance (Holdout Test Set)
- accuracy: 0.8554
- f1_weighted: 0.8507
- roc_auc: 0.9080

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Binary income classification (`<=50K` vs `>50K`).
