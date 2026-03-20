# online+retail - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **530104 rows x 7 columns**
- Prediction target: **`UnitPrice`**
- ML problem type: **Regression**
- Duplicate rows after cleaning: **359005**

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
| 1.25 | 49753 |
| 1.65 | 37498 |
| 0.85 | 28061 |
| 2.95 | 27106 |
| 0.42 | 24302 |
| 4.95 | 18502 |
| 3.75 | 18173 |
| 2.1 | 17407 |
| 2.46 | 17091 |
| 0.83 | 16886 |
| 2.08 | 16805 |
| 4.13 | 15336 |
| 1.95 | 12913 |
| 1.45 | 12778 |
| 1.63 | 12715 |

### Missing Values (Top Columns)
No missing values after cleaning.

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| Quantity | 10.542 | 155.524 | 1.0 | 80995.0 |
| year | 2010.922 | 0.269 | 2010.0 | 2011.0 |
| month | 7.561 | 3.508 | 1.0 | 12.0 |
| dayofweek | 2.437 | 1.851 | 0.0 | 6.0 |
| hour | 13.076 | 2.439 | 6.0 | 20.0 |
| UnitPrice | 3.908 | 35.916 | 0.001 | 13541.33 |

## 4. Model Performance (Holdout Test Set)
- rmse: 20.1474
- mae: 3.1249
- r2: -0.0036

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Removed returns and non-positive prices before training.
