# globalmarket - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **4150 rows x 20 columns**
- Prediction target: **`Financial_Stress_Index`**
- ML problem type: **Regression**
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
| -0.4021 | 14 |
| 0.5349 | 14 |
| -0.572 | 14 |
| -0.0725 | 14 |
| -0.6747 | 14 |
| -0.19 | 14 |
| -0.53 | 14 |
| -0.2022 | 14 |
| -0.7582 | 14 |
| -0.2952 | 14 |
| -0.6208 | 13 |
| 0.1439 | 7 |
| -0.4555 | 7 |
| -0.4798 | 7 |
| -0.445 | 7 |

### Missing Values (Top Columns)
No missing values after cleaning.

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| Equities_US | 339.648 | 146.177 | 154.981 | 695.49 |
| Equities_Tech | 266.528 | 149.557 | 85.314 | 634.952 |
| Equities_Emerging | 37.658 | 6.934 | 22.63 | 62.62 |
| Bonds_LongTerm | 101.465 | 15.907 | 75.087 | 145.379 |
| Gold | 168.577 | 67.676 | 100.5 | 495.9 |
| Oil | 82.463 | 32.442 | 17.04 | 250.4 |
| Volatility_Index | 18.18 | 6.964 | 9.14 | 82.69 |
| Crypto_Bitcoin | 27768.735 | 32104.432 | 178.103 | 124752.531 |
| Yield_Curve_Spread | 0.505 | 0.646 | -1.08 | 1.88 |
| High_Yield_Spread | 4.217 | 1.192 | 2.59 | 10.87 |
| Financial_Stress_Index | -0.259 | 0.595 | -0.976 | 5.657 |
| SPY_Drawdown | -0.041 | 0.055 | -0.337 | 0.0 |

## 4. Model Performance (Holdout Test Set)
- rmse: 0.2489
- mae: 0.1816
- r2: 0.7319

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Regression on financial stress index using market indicators and date features.
