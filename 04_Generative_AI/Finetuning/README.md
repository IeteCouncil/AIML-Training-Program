# Fine-Tuning (15 notebooks)

Module 3 of the Generative AI track. How to adapt a pretrained language model to your task
on ordinary hardware: data, SFT, full-parameter vs PEFT (LoRA/QLoRA), the Hugging Face
pipeline, hyperparameters, evaluation, forgetting, quantisation, and a full capstone.

## What you will learn

- When fine-tuning beats prompting and when it does not (01-02)
- Dataset preparation: duplicates, leakage, grouped splits (03)
- Instruction formatting, chat templates, label masking (04)
- Supervised fine-tuning and the shift-aligned loss (05)
- Full-parameter fine-tuning and the 16-bytes/parameter memory law (06)
- PEFT family: adapters, soft prompts, IA3, prefix tuning (07)
- LoRA: the low-rank update, rank choice, gradients (08)
- QLoRA: NF4 quantisation, double quantisation, memory accounting (09)
- The Hugging Face Trainer pipeline end-to-end (10)
- Hyperparameters: sweeps, schedules, validation-based selection (11)
- Evaluation: held-out sets, baselines, confidence intervals, error analysis (12)
- Catastrophic forgetting and overfitting, with mitigations (13)
- Inference quantisation (int8/int4) and deployment budgets (14)
- A complete end-to-end project on CPU (15)

## Prerequisites

The Prompt Engineering and RAG modules (recommended order), Python, basic calculus.

## Run

```bash
pip install "numpy>=2.0" "pandas>=2.2" "matplotlib>=3.9" "torch>=2.5" "transformers>=5.0"
# notebook 10 additionally:
pip install datasets accelerate
jupyter notebook
```

Tested with torch 2.16.0+cpu, transformers 5.27.1, datasets 5.2.0, accelerate 1.16.0 on
Python 3.12 (CPU-only). All models are tiny from-scratch networks (100K parameters or
fewer): every notebook runs on a laptop CPU in seconds to minutes. Every stored output
comes from a real top-to-bottom execution.

## Notebook index

1. 01_Introduction_to_Fine_Tuning
2. 02_Pretraining_vs_Fine_Tuning_vs_In_Context_Learning
3. 03_Dataset_Preparation_for_Fine_Tuning
4. 04_Data_Formatting_and_Instruction_Datasets
5. 05_Supervised_Fine_Tuning_SFT
6. 06_Full_Parameter_Fine_Tuning
7. 07_Parameter_Efficient_Fine_Tuning_PEFT
8. 08_Low_Rank_Adaptation_LoRA
9. 09_Quantized_LoRA_QLoRA
10. 10_Hugging_Face_Fine_Tuning_Pipeline
11. 11_Training_Configuration_and_Hyperparameter_Optimization
12. 12_Fine_Tuning_Evaluation_and_Model_Comparison
13. 13_Catastrophic_Forgetting_and_Overfitting
14. 14_Model_Quantization_and_Efficient_Deployment
15. 15_End_to_End_Fine_Tuning_Project

Follow the order: 07-09 build on 06's memory law; 13-15 reuse 12's evaluation harness.
