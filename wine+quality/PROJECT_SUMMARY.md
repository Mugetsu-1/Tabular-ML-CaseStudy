# wine+quality - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **6497 rows x 13 columns**
- Prediction target: **`quality`**
- ML problem type: **Regression**
- Duplicate rows after cleaning: **1177**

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
| 6 | 2836 |
| 5 | 2138 |
| 7 | 1079 |
| 4 | 216 |
| 8 | 193 |
| 3 | 30 |
| 9 | 5 |

### Missing Values (Top Columns)
No missing values after cleaning.

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| fixed acidity | 7.215 | 1.296 | 3.8 | 15.9 |
| volatile acidity | 0.34 | 0.165 | 0.08 | 1.58 |
| citric acid | 0.319 | 0.145 | 0.0 | 1.66 |
| residual sugar | 5.443 | 4.758 | 0.6 | 65.8 |
| chlorides | 0.056 | 0.035 | 0.009 | 0.611 |
| free sulfur dioxide | 30.525 | 17.749 | 1.0 | 289.0 |
| total sulfur dioxide | 115.745 | 56.522 | 6.0 | 440.0 |
| density | 0.995 | 0.003 | 0.987 | 1.039 |
| pH | 3.219 | 0.161 | 2.72 | 4.01 |
| sulphates | 0.531 | 0.149 | 0.22 | 2.0 |
| alcohol | 10.492 | 1.193 | 8.0 | 14.9 |
| quality | 5.818 | 0.873 | 3.0 | 9.0 |

## 4. Model Performance (Holdout Test Set)
- rmse: 0.7357
- mae: 0.5644
- r2: 0.2672

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Combined red and white wine datasets with `wine_type` feature.
