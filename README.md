# Tabular ML Case Studies

A notebook-first portfolio of seven supervised learning projects built on real tabular datasets. Each dataset folder includes the source data, exploratory analysis, a baseline model, and exported predictions.

## Overview

- 7 independent case studies across healthcare, finance, e-commerce, music, demographics, and food quality
- A consistent workflow centered on cleaning, EDA, preprocessing, model training, and holdout evaluation
- Mixed problem types: binary classification and regression
- Outputs such as `PROJECT_SUMMARY.md`, charts, and `predictions.csv` stored alongside each dataset

## Project Index

| Folder | Domain | Problem | Target | Dataset Shape | Best Reported Result |
| --- | --- | --- | --- | --- | --- |
| `adult/` | Census income | Classification | `income` | 32,561 x 15 | Accuracy `0.8554`, ROC-AUC `0.9080` |
| `breast+cancer+wisconsin+diagnostic/` | Medical diagnosis | Classification | `diagnosis` | 569 x 31 | Accuracy `0.9737`, ROC-AUC `0.9960` |
| `heart+disease/` | Cardiology risk | Classification | `target` from `num > 0` | 303 x 14 | Accuracy `0.8852`, F1 `0.8814`, ROC-AUC `0.9665` |
| `globalmarket/` | Market stress | Regression | `Financial_Stress_Index` | 4,150 x 20 | RMSE `0.2489`, R2 `0.7319` |
| `itunes/` | Music pricing | Regression | `track_price` | 4,540 x 9 | RMSE `0.1651`, R2 `0.2420` |
| `online+retail/` | Retail pricing | Regression | `UnitPrice` | 530,104 x 7 | RMSE `20.1474`, R2 `-0.0036` |
| `wine+quality/` | Beverage quality | Regression | `quality` | 6,497 x 13 | RMSE `0.7357`, R2 `0.2672` |

## Repository Structure

```text
MachineLearning/
|-- README.md
|-- .gitignore
|-- adult/
|-- breast+cancer+wisconsin+diagnostic/
|-- globalmarket/
|-- heart+disease/
|-- itunes/
|-- online+retail/
`-- wine+quality/
```

Most folders follow the same pattern:

- source dataset in CSV format
- one main analysis notebook
- `PROJECT_SUMMARY.md` with dataset and model notes
- `predictions.csv` containing holdout predictions
- one or more generated plots such as `target_distribution.png` or `missing_values.png`

The `heart+disease/` folder is slightly different because it is split into separate EDA and modeling notebooks.

## Common Workflow

1. Load and inspect the dataset.
2. Standardize missing values such as `?` and blank strings.
3. Run exploratory data analysis and inspect the target distribution.
4. Split the data into train and test sets, typically `80/20` with `random_state=42`.
5. Build preprocessing pipelines for numeric and categorical features.
6. Train baseline scikit-learn models and evaluate on the holdout set.
7. Export predictions for downstream inspection.

## Tools Used

- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Running The Notebooks

This repo does not currently include a pinned environment file, so the quickest setup is:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Then open the notebook you want to explore:

- `adult/project_analysis.ipynb`
- `breast+cancer+wisconsin+diagnostic/project_analysis.ipynb`
- `heart+disease/01_eda_heart_disease.ipynb`
- `heart+disease/02_model_heart_disease.ipynb`
- `globalmarket/project_analysis.ipynb`
- `itunes/project_analysis.ipynb`
- `online+retail/project_analysis.ipynb`
- `wine+quality/project_analysis.ipynb`

## Notes

- This is a portfolio-style repository, not a packaged Python library or production ML system.
- The current results should be read as baseline benchmarks, especially for the regression projects.
- `online+retail/` and `itunes/` would likely benefit from stronger feature engineering, outlier handling, and model tuning.
- Folder names with `+` appear to mirror source dataset naming; you can rename them later if you want cleaner URLs or paths.
