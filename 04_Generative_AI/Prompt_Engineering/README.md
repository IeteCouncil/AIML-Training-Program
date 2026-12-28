# Prompt Engineering (15 notebooks)

Module 1 of the Generative AI track. Prompts are programs: this module teaches how to design,
structure, test, secure and industrialise them — with every experiment runnable offline.

## What you will learn

- The anatomy of a prompt and what each component does (02)
- Zero-shot vs few-shot, measured properly — including the k=1 dip (03)
- Roles, personas, context selection, drift detection (04)
- Chain-of-thought, least-to-most, self-verification (05)
- System/developer/user message tiers and conflict resolution (06)
- Structured JSON outputs, schemas, validation and repair loops (07)
- Templates, variables, escaping and second-order injection defence (08)
- Prompt chains, retries, fan-out/fan-in, reliability math (09)
- Self-consistency and Tree-of-Thoughts strategies (10)
- Evaluation harnesses and prompt optimisation (11)
- Prompt injection attacks and defences (12)
- Multimodal (image) prompts and real API payload schemas (13)
- Reusable, versioned prompt libraries (14)
- Five real-world application studies (15)

## Prerequisites

Python basics and notebook 01 of this module; the notebooks build on each other in order.
Libraries: numpy, pandas, matplotlib (all pure CPU).

## Run

```bash
pip install "numpy>=2.0" "pandas>=2.2" "matplotlib>=3.9"
jupyter notebook
```

Optional cells that use Hugging Face models degrade gracefully when `transformers` is not
installed — nothing beyond the three core libraries is required.

Every notebook was tested top-to-bottom on Python 3.12 (CPU-only); all stored outputs come
from real executions.

## Notebook index

1. 01_Introduction_to_Prompt_Engineering
2. 02_Anatomy_and_Structure_of_Prompts
3. 03_Zero_Shot_and_Few_Shot_Prompts
4. 04_Role_Based_and_Contextual_Prompting
5. 05_Chain_of_Thought_and_Reasoning_Prompts
6. 06_Instruction_Following_and_System_Prompts
7. 07_Structured_Outputs_and_JSON_Generation
8. 08_Prompt_Templates_and_Dynamic_Construction
9. 09_Prompt_Chaining_and_Multi_Step_Workflows
10. 10_Advanced_Prompting_Strategies
11. 11_Prompt_Optimization_and_Evaluation
12. 12_Prompt_Injection_and_Adversarial_Prompting
13. 13_Multimodal_Prompt_Engineering
14. 14_Building_Reusable_Prompt_Libraries
15. 15_Real_World_Prompt_Engineering_Applications

Take them in order; later notebooks reuse the mock models and helpers of earlier ones.
