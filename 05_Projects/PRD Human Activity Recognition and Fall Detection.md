# PRD: Human Activity Recognition and Fall Detection

Nived Shenoy · 25 December 2026 · Draft v1

## Overview

Build a model that classifies short windows of accelerometer and gyroscope data as walking, sitting or a fall. The project covers sensor signal processing, time-series features and honest evaluation across different people.

## Goals and non-goals

**Goals**

- Clean and segment inertial sensor signals.
- Compare classical models with a small neural network.
- Detect falls reliably while keeping false alarms low.
- Test on people the model has never seen.

**Non-goals**

- A certified medical or safety device.
- Predicting falls before they happen.
- Recognising many other activities in the first version.

## Dataset

Proposed: the UP-Fall Detection dataset, which includes walking, sitting and several types of fall recorded with wearable accelerometers and gyroscopes. Use one sensor position, at the waist. Merge all fall types into one `fall` class.

The common UCI HAR dataset is not suitable on its own because it contains no falls. Falls in research datasets are acted, usually by young volunteers, so results may not carry over to real falls.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR1 | Load the data, keep the three classes and report samples per class and person | Must |
| FR2 | Handle gaps and resample to a fixed rate | Must |
| FR3 | Split signals into overlapping windows of about 2 seconds, with 50% overlap | Must |
| FR4 | Extract features: mean, spread, range, energy, acceleration magnitude and frequency content | Must |
| FR5 | Train a simple threshold baseline, random forest and SVM | Must |
| FR6 | Split by person, so no one appears in both training and testing | Must |
| FR7 | Report precision, recall and F1 per class, with a confusion matrix | Must |
| FR8 | Train a small 1D CNN on the raw windows and compare | Should |
| FR9 | Analyse missed falls and false alarms | Should |
| FR10 | Run the model live with an ESP32 and MPU6050 worn at the waist | Could |

## Technical design

**Stack:** Python, NumPy, pandas, SciPy, scikit-learn, PyTorch and matplotlib.

**Pipeline:** sensor signals → resampling → windowing → features → classifier → walking, sitting or fall.

A fall is brief, so label a window as `fall` only if it contains the impact. Choose the window length using validation results. Fit any scaling on training data only.

## Success criteria

Measured with cross-validation grouped by person.

| Criterion | Target |
| --- | --- |
| Fall recall | 95% or higher |
| Fall precision | 90% or higher |
| Macro F1 across the three classes | 0.90 or higher |

Fall recall comes first, because a missed fall is more serious than a false alarm. Overall accuracy is not used as a target, since falls are rare compared with other activities.

## Milestones

| Week | Work | Output |
| --- | --- | --- |
| 1 | Data exploration and preprocessing | Signal plots and windowed dataset |
| 2 | Features and classical models | Baseline results |
| 3 | 1D CNN and error analysis | Model comparison |
| 4 | Write-up and optional hardware demo | README and demo |

## Risks

| Risk | Mitigation |
| --- | --- |
| Too few fall windows | Use class weights and more overlap on training falls only |
| Sitting down quickly looks like a fall | Include orientation after impact and review these errors |
| Scores inflated by overlapping windows | Split by person before training |
| Own sensor differs from the dataset | Match units, range, rate and mounting direction, then test on new recordings |

Do not collect your own fall data without padding, a soft landing surface and someone supervising.

## Deliverables

- Preprocessing and training code.
- The saved model.
- A README with results, limitations and error analysis.
