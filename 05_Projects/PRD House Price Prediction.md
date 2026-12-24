# PRD: House Price Prediction

Nived Shenoy · 25 December 2026 · Draft v1

## Overview

Build an end-to-end regression pipeline that predicts the sale price of a house from its attributes. This is a learning project: the main outcome is a solid, reproducible understanding of data cleaning, feature engineering, regression and cross-validation, not only a low error score.

## Goals and non-goals

**Goals**

- Clean a messy, real-world tabular dataset and justify every decision.
- Engineer features and measure whether each one helps.
- Compare several regression models fairly using cross-validation.
- Produce a saved model that predicts the price for a new input.

**Non-goals**

- Deep learning.
- Live property data scraping or production deployment.
- Valuations intended for real buying or selling decisions.

## Dataset

Proposed: the Ames Housing dataset (Kaggle, *House Prices: Advanced Regression Techniques*). Its training file has 1,460 rows and 79 explanatory features, with numeric and categorical columns and plenty of missing values. The target is `SalePrice`.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR1 | Load the data and report shape, types, missing values and target distribution | Must |
| FR2 | Handle missing values, separating “feature absent” (e.g. no garage) from “value unknown” | Must |
| FR3 | Detect outliers and document whether each is kept or removed | Must |
| FR4 | Encode categorical features (ordinal or one-hot) and scale numeric ones where the model needs it | Must |
| FR5 | Create new features, such as total area, house age and years since remodel | Must |
| FR6 | Train a mean-price baseline, linear, Ridge, Lasso, random forest and gradient boosting models | Must |
| FR7 | Evaluate every model with the same 5-fold cross-validation splits | Must |
| FR8 | Tune hyperparameters on the best two models | Should |
| FR9 | Explain predictions through coefficients or permutation importance | Should |
| FR10 | Small Streamlit app that takes house details and returns a price | Could |

## Technical design

**Stack:** Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter and joblib.

**Pipeline:** raw data → exploration → train/test split → preprocessing → feature engineering → model training with cross-validation → final test → saved model.

All preprocessing that learns from data (imputation values, scaling, encoding) goes inside a scikit-learn `Pipeline` with a `ColumnTransformer`. It is then fitted only on the training folds, which prevents data leakage.

## Evaluation and success criteria

The primary metric is RMSE on log(`SalePrice`), so that errors on cheap and expensive houses are weighted proportionally. MAE in dollars and R² are reported for readability.

Hold out 20% of the labelled data as a test set before any modelling, and use it once at the end.

| Criterion | Target |
| --- | --- |
| Cross-validated RMSE (log scale) | 0.14 or lower |
| Improvement over the mean-price baseline | At least 50% lower RMSE |
| Gap between cross-validation and test RMSE | Within about 0.02 |
| Reproducibility | Notebook runs top to bottom with a fixed random seed |

## Milestones

| Week | Work | Output |
| --- | --- | --- |
| 1 | Exploration and data cleaning | EDA notebook and cleaning notes |
| 2 | Feature engineering and baseline | Preprocessing pipeline |
| 3 | Model comparison and tuning | Cross-validation results table |
| 4 | Final test, interpretation and write-up | Saved model, README and optional app |

## Risks

| Risk | Mitigation |
| --- | --- |
| Data leakage inflates scores | Fit all transforms inside the pipeline |
| Overfitting on a small dataset | Use regularisation and watch the spread across folds |
| Too many sparse columns after encoding | Group rare categories and try Lasso |
| Model reflects only one town and period | State this limitation in the README |

## Deliverables

- A GitHub repository with notebooks, source code and a requirements file.
- The saved model pipeline.
- A README covering the approach, results, limitations and lessons learned.
