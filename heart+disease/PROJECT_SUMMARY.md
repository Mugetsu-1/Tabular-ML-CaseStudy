# heart+disease - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **303 rows x 14 columns**
- Prediction target: **`target`** derived from **`num > 0`**
- ML problem type: **Classification**
- Duplicate rows after cleaning: **0**

## 2. Data Cleaning and Preprocessing
- Converted placeholder missing values (`?`, empty strings) to null.
- Created a binary target where `0` means no heart disease and `1` means disease present.
- Train/test split: 80/20 with `random_state=42` and stratified target sampling.
- Pipeline used:
  - Numeric: median imputation + standard scaling
  - Categorical: most-frequent imputation + one-hot encoding

## 3. EDA Highlights
### Target Distribution
| target | count |
| --- | --- |
| 0 | 164 |
| 1 | 139 |

### Missing Values (Top Columns)
| index | missing_count |
| --- | --- |
| ca | 4 |
| thal | 2 |

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| age | 54.439 | 9.039 | 29.0 | 77.0 |
| trestbps | 131.690 | 17.600 | 94.0 | 200.0 |
| chol | 246.693 | 51.777 | 126.0 | 564.0 |
| thalach | 149.607 | 22.875 | 71.0 | 202.0 |
| oldpeak | 1.040 | 1.161 | 0.0 | 6.2 |

## 4. Model Performance (Holdout Test Set)
- Best model: `LogisticRegression`
- accuracy: 0.8852
- precision: 0.8387
- recall: 0.9286
- f1: 0.8814
- roc_auc: 0.9665

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted` + `predicted_probability`.

## 6. Notes
- Compared Logistic Regression, Random Forest, and Gradient Boosting; Logistic Regression performed best on the holdout set.
- The original dataset uses `num`; the notebook converts it into a binary classification target for modeling.
