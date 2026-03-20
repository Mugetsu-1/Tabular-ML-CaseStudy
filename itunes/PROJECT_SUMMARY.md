# itunes - Data Science and ML Project Summary

## 1. Dataset Overview
- Cleaned shape used for EDA: **4540 rows x 9 columns**
- Prediction target: **`track_price`**
- ML problem type: **Regression**
- Duplicate rows after cleaning: **111**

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
| 1.29 | 3463 |
| 0.99 | 950 |
| 0.69 | 93 |
| -1.0 | 34 |

### Missing Values (Top Columns)
| index | missing_count |
| --- | --- |
| release_month | 46 |
| release_year | 46 |
| collection_price | 1 |

### Numeric Snapshot (mean/std/min/max)
| index | mean | std | min | max |
| --- | --- | --- | --- | --- |
| track_time_millis | 239910.927 | 124045.07 | 30503.0 | 4676058.0 |
| collection_price | 8.623 | 5.749 | -1.0 | 119.99 |
| release_year | 2009.427 | 16.942 | 1940.0 | 2026.0 |
| release_month | 6.633 | 3.576 | 1.0 | 12.0 |
| track_price | 1.198 | 0.239 | -1.0 | 1.29 |

## 4. Model Performance (Holdout Test Set)
- rmse: 0.1651
- mae: 0.1009
- r2: 0.2420

## 5. Prediction Output
- `predictions.csv` includes test features + `actual` + `predicted`.

## 6. Notes
- Track price regression from metadata and release timing features.
