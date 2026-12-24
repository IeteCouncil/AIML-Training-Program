# PRD: MNIST Digit Recognition with minigrad

Nived Shenoy · 25 December 2026 · Draft v1

## Overview

Train a handwritten digit classifier using minigrad, a from-scratch Python neural network library, then build the same model in PyTorch and compare the two. The project tests whether minigrad is correct and usable on a real dataset, and shows where it differs from a mature framework.

## Goals and non-goals

**Goals**

- Classify MNIST digits end to end with minigrad.
- Confirm that minigrad’s forward pass and gradients agree with PyTorch.
- Compare accuracy, training speed and memory use fairly.
- Find and record the library’s gaps and bottlenecks.

**Non-goals**

- Matching PyTorch’s speed.
- GPU support in minigrad.
- State-of-the-art accuracy or convolutional networks in the first version.

## Dataset

MNIST has 60,000 training and 10,000 test images of handwritten digits, each 28×28 grayscale, across 10 classes. Split the training set into 50,000 for training and 10,000 for validation. Scale pixels to the range 0 to 1 and flatten each image to 784 values. Keep the test set for the final evaluation.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR1 | Confirm that `Tensor` supports batched, vectorised matrix operations and gradients, and add them if missing | Must |
| FR2 | Provide ReLU and a numerically stable softmax cross-entropy with gradients | Must |
| FR3 | Gradient-check every operation the model uses | Must |
| FR4 | Load MNIST and batch it with `DataLoader` | Must |
| FR5 | Train the model with minigrad’s `Trainer`, using early stopping | Must |
| FR6 | Build the equivalent model and training loop in PyTorch | Must |
| FR7 | Load identical initial weights into both and compare outputs, loss and gradients on one batch | Must |
| FR8 | Log loss, accuracy and time per epoch for both | Must |
| FR9 | Show the confusion matrix and misclassified digits | Should |
| FR10 | Save and reload the trained model | Should |
| FR11 | Profile minigrad and speed up the slowest operations | Could |

## Technical design

**Model:** a multilayer perceptron, 784 → 128 → 64 → 10, with ReLU on the hidden layers. It has 109,386 trainable parameters.

**Training:** Adam, learning rate 0.001, batch size 64, up to 20 epochs.

**Stack:** Python, NumPy, minigrad, PyTorch (CPU) and matplotlib.

A scalar autodiff engine would be too slow at this size, so training depends on the vectorised operations in FR1.

## Comparison method

Both versions use the same data split, preprocessing, architecture, initial weights, batch order, hyperparameters and machine. Both run on CPU with the same data type and thread count. Check that PyTorch’s Adam settings match minigrad’s.

Repeat full training with three random seeds and report the mean and spread.

| Measure | How |
| --- | --- |
| Correctness | Difference in outputs and gradients on one fixed batch |
| Quality | Test accuracy and loss |
| Speed | Average seconds per epoch |
| Memory | Peak process memory |
| Usability | Notes on missing features and lines of code |

## Success criteria

| Criterion | Target |
| --- | --- |
| minigrad test accuracy | 97% or higher |
| Accuracy gap to PyTorch | Within 0.5 percentage points |
| Gradient agreement with PyTorch | Relative difference below 0.00001 in double precision |
| Speed | Measured and explained, with no pass or fail target |

## Milestones

| Week | Work | Output |
| --- | --- | --- |
| 1 | Add missing operations and gradient checks | Passing tests |
| 2 | Data loading and minigrad training | Trained model |
| 3 | PyTorch version, comparison and report | Results tables, plots and README |

## Risks

| Risk | Mitigation |
| --- | --- |
| Training is too slow | Use NumPy-backed operations and test on a small subset first |
| Numerical overflow in softmax | Compute it in log space |
| Silent gradient bugs | Gradient-check before training |
| Unfair comparison | Fix every setting listed in the comparison method |

## Deliverables

- Updated minigrad code with tests.
- Training scripts for both versions.
- A README with the comparison results and lessons learned.
