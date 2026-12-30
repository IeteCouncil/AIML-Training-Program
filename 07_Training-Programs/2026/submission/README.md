# Project Submission Guide: Training Program 2026

All participants must upload their project code to this folder through a pull request.

## Folder structure

```
submission/
└── FullName_RollNo/
    └── Project_Name/
        ├── README.md          (required)
        ├── requirements.txt   (required)
        ├── src/ or notebooks/ (required: your code)
        ├── results/           (metrics, plots, screenshots)
        └── data/README.md     (dataset source and download steps)
```

Use underscores instead of spaces. Work only inside your own folder. For a team project, use `TeamName/Project_Name/` and list all members.

## Your project README

```markdown
# Project title
**Name(s):**        **Batch:** 2026

## Problem
## Dataset (source and licence)
## Approach
## How to run
## Results (baseline and final model, with metric)
## Limitations
## References and tools used (including AI assistants)
```

## Steps

1. Fork the repository and clone your fork.
2. `git checkout -b submission/your-name`
3. Add your folder under `07_Training-Programs/2026/submission/`.
4. `git add 07_Training-Programs/2026/submission/FullName_RollNo`
5. `git commit -m "Add submission: Your Name - Project Name"`
6. `git push origin submission/your-name`
7. Open a pull request titled `[Submission 2026] Your Name - Project Name`.

## Checklist

- [ ] Code runs from a fresh environment using your instructions
- [ ] README and requirements.txt included
- [ ] No API keys, passwords or private data
- [ ] No large datasets or model weights (no file over 25 MB)
- [ ] Results are real and reproducible
- [ ] Only your own folder is changed

## Evaluation

| Criterion | Weight |
|---|---|
| Problem understanding and data handling | 20% |
| Model and implementation | 30% |
| Evaluation and results | 20% |
| Code quality and reproducibility | 15% |
| Documentation and presentation | 15% |

**Deadline:** `<date and time>`
