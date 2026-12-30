# AIML Training Program

A structured, hands-on path from Python and mathematics to Machine Learning, Deep Learning and Generative AI. It combines notebooks, roadmaps, project requirement documents (PRDs) and a training program where participants build and submit their own projects.

## Start here

1. [Prerequisites](00_Start_Here/Prerequisites.md): check what you need and set up your machine.
2. [Learning Paths](00_Start_Here/Learning%20Paths.md): choose the route that fits your level and goal.
3. [Roadmap](00_Start_Here/Roadmap.md): see the week-by-week plan.
4. [Recommended](00_Start_Here/Recommended.md): extra books, courses and habits.

## Repository structure

| Folder | What is inside |
|---|---|
| `00_Start_Here/` | Orientation documents |
| `01_FOUNDATIONS/` | Roadmaps for Python, Mathematics for ML, Statistics and Data Structures |
| `02-Machine-Learning/` | IETE Machine Learning Fundamentals (19 notebooks) and PyTorch notes (20 notebooks) |
| `03-Deep-Learning/` | Neural Networks, CNN, RNN and Transformers |
| `04_Generative_AI/` | Prompt Engineering, RAG, Fine-Tuning, AI Agents and LLM engineering |
| `05_Projects/` | PRDs for guided projects |
| `06-Practical-Implementation/` | Practical work (coming soon) |
| `07_Training-Programs/` | Batch-wise resources and **project submissions** |
| `08_Resources/` | Books, lectures and research papers |

## Quick start

```bash
git clone https://github.com/IeteCouncil/AIML-Training-Program.git
cd AIML-Training-Program
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook
```

Some modules need extra libraries. Check the module's README before running it.

## Training Program 2026: project submission

**Every participant must upload their project code to:**

```
07_Training-Programs/2026/submission/<FullName_RollNo>/<Project_Name>/
```

Submit through a pull request. Follow the [submission guide](07_Training-Programs/2026/submission/README.md) for the required files, steps and checklist.

## Contributing and community

- [Contributing guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)

## Maintainers

IETE Student Council. Questions: open a GitHub issue or write to `iete.engg@somaiya.edu`.
