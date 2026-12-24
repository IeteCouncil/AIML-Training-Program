# PRD: Spam SMS Classifier

Nived Shenoy · 25 December 2026 · Draft v1

## Overview

Build a text classification pipeline that labels an SMS message as spam or ham (not spam), using TF-IDF features with Naive Bayes or logistic regression. This is a learning project: the main outcome is understanding precision, recall and the trade-off between them.

## Goals and non-goals

**Goals**

- Turn raw text into TF-IDF features.
- Compare Naive Bayes and logistic regression fairly.
- Explain precision, recall, F1 and the confusion matrix using the project’s own results.
- Choose a decision threshold and justify it.

**Non-goals**

- Deep learning or transformer models.
- A mobile app that reads or blocks real SMS messages.
- Support for languages other than English.

## Dataset

Proposed: the UCI SMS Spam Collection, with 5,574 labelled messages, of which 747 (about 13%) are spam. The classes are imbalanced, so accuracy alone is misleading: predicting ham for every message already scores about 87%.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR1 | Load the data and report class balance, duplicates and message lengths | Must |
| FR2 | Remove duplicate messages before splitting | Must |
| FR3 | Create a stratified 80/20 train/test split | Must |
| FR4 | Vectorise text with TF-IDF, fitted on training data only | Must |
| FR5 | Train an always-ham baseline, Multinomial Naive Bayes and logistic regression | Must |
| FR6 | Compare models with stratified 5-fold cross-validation | Must |
| FR7 | Report precision, recall, F1 and the confusion matrix | Must |
| FR8 | Plot the precision-recall curve and select a threshold | Must |
| FR9 | Tune n-gram range, minimum document frequency, smoothing and regularisation | Should |
| FR10 | Review false positives and false negatives by hand | Should |
| FR11 | Small Streamlit app that classifies a typed message | Could |

## Technical design

**Stack:** Python, pandas, scikit-learn, matplotlib, Jupyter and joblib.

**Pipeline:** raw messages → de-duplication → train/test split → TF-IDF → classifier → threshold → spam or ham.

TF-IDF and the classifier sit in one scikit-learn `Pipeline`, so each cross-validation fold learns its vocabulary from its own training portion only. Start with minimal text cleaning (lowercasing). Test any further step, such as removing digits or punctuation, before keeping it, because these can be useful spam signals.

## Precision and recall

| Metric | Question it answers | Cost when low |
| --- | --- | --- |
| Precision | Of the messages flagged as spam, how many really are spam? | Genuine messages get hidden |
| Recall | Of all spam messages, how much was caught? | Spam reaches the inbox |

Precision matters more here, because losing a genuine message such as a bank alert is worse than seeing one spam message.

## Success criteria

| Criterion | Target |
| --- | --- |
| Spam precision on the test set | 0.97 or higher |
| Spam recall on the test set | 0.90 or higher |
| Threshold | Chosen from cross-validation results, never from the test set |
| Reproducibility | Notebook runs top to bottom with a fixed random seed |

## Milestones

| Week | Work | Output |
| --- | --- | --- |
| 1 | Data exploration, cleaning and baseline | EDA notebook |
| 2 | TF-IDF and both models with cross-validation | Comparison table |
| 3 | Threshold selection, tuning, error analysis and write-up | Saved model, README and optional app |

## Risks and limitations

| Risk | Mitigation |
| --- | --- |
| Data leakage from duplicates or early vectorising | De-duplicate first and keep TF-IDF inside the pipeline |
| Small number of spam examples gives unstable scores | Report the mean and spread across folds |
| Dataset is old and does not reflect current Indian SMS scams | State this in the README and test a few recent examples separately |

## Deliverables

- A GitHub repository with the notebook, source code and a requirements file.
- The saved model pipeline.
- A README covering results, the chosen threshold, errors and limitations.
