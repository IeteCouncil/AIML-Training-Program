# PRD: Keyword Spotting for Voice Commands

Nived Shenoy · 25 December 2026 · Draft v1

## Overview

Build a system that recognises short spoken commands by turning audio into spectrograms or MFCCs and classifying them with a small convolutional neural network (CNN). The project covers audio signal processing, CNN training and designing a model small enough for embedded hardware.

## Goals and non-goals

**Goals**

- Convert audio into time-frequency features.
- Compare log-mel spectrograms with MFCCs.
- Train a small, accurate CNN.
- Reject background noise and words that are not commands.

**Non-goals**

- Full speech-to-text.
- Identifying who is speaking.
- Languages other than English in the first version.

## Dataset

Proposed: Google Speech Commands v2, with about 105,000 one-second clips of 35 words sampled at 16 kHz. Use 12 classes: yes, no, up, down, left, right, on, off, stop, go, unknown and silence. Use the provided training, validation and test lists, which keep each speaker in only one split.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR1 | Load audio and pad or trim each clip to 1 second | Must |
| FR2 | Build the unknown and silence classes and balance them with the commands | Must |
| FR3 | Compute log-mel spectrograms and MFCCs | Must |
| FR4 | Augment training audio with background noise and time shifts | Must |
| FR5 | Train a small CNN and compare both feature types | Must |
| FR6 | Report accuracy, per-class precision and recall, and a confusion matrix | Must |
| FR7 | Record model size, parameter count and inference time | Must |
| FR8 | Run live detection from a laptop microphone with a confidence threshold | Should |
| FR9 | Quantise the model to 8-bit | Should |
| FR10 | Deploy on an ESP32 with an I2S microphone | Could |

## Technical design

**Stack:** Python, PyTorch or TensorFlow, librosa, NumPy and matplotlib. Use TensorFlow if ESP32 deployment is planned, since it converts directly to TensorFlow Lite.

**Pipeline:** audio → 30 ms frames with a 10 ms step → log-mel or MFCC features → CNN → confidence threshold → command.

**Model:** start with two or three convolution layers, then try a depthwise separable CNN to reduce size. Features for live or on-device use must be computed exactly as they were in training.

## Success criteria

| Criterion | Target |
| --- | --- |
| 12-class test accuracy | 90% or higher |
| Parameters | Under 250,000 |
| Quantised model size | Under 300 KB |
| Accuracy lost through quantisation | 2 percentage points or less |
| Live demo | At least 8 of 10 commands recognised in a quiet room |

## Milestones

| Week | Work | Output |
| --- | --- | --- |
| 1 | Data preparation and feature extraction | Spectrogram and MFCC plots |
| 2 | CNN training and feature comparison | Baseline model |
| 3 | Augmentation, tuning and error analysis | Final model |
| 4 | Live demo, quantisation and write-up | Demo and README |

## Risks

| Risk | Mitigation |
| --- | --- |
| Poor accuracy on a real microphone | Add noise augmentation and test with new speakers |
| Frequent false triggers | Improve the unknown class, raise the threshold and smooth predictions |
| Similar words confused, such as no and go | Review the confusion matrix and tune features |
| Model or features too large for the ESP32 | Reduce layers or feature size and measure memory early |

## Deliverables

- Feature extraction and training code.
- Trained and quantised models.
- A live demo script.
- A README with results and limitations.
