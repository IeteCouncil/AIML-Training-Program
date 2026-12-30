# Prerequisites

You do not need previous ML experience. You do need regular practice time.

## Knowledge

| Area | Minimum to start | Helpful to have |
|---|---|---|
| Programming | Variables, loops, functions in any language | Python, classes |
| Mathematics | School algebra, functions, graphs | Vectors, matrices, derivatives |
| Statistics | Mean, median, basic probability | Distributions, hypothesis testing |
| Tools | Installing software, managing files | Git, GitHub, command line |

## Self-check

Can you:
- Write a function that returns the largest number in a list?
- Read and plot a straight line such as `y = mx + c`?
- Find the mean of a set of numbers and the chance of rolling an even number?

If not, begin with [`01_FOUNDATIONS`](../01_FOUNDATIONS/).

## Hardware

- Any 64-bit laptop, 8 GB RAM recommended
- About 10 GB of free storage
- A GPU is optional. Use Google Colab or Kaggle Notebooks for heavier training.

## Software setup

1. Install [Python 3.12](https://www.python.org/downloads/).
2. Install [Git](https://git-scm.com/downloads) and create a [GitHub](https://github.com/) account.
3. Install [VS Code](https://code.visualstudio.com/) with the Python and Jupyter extensions.
4. Create an environment:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib scikit-learn jupyter
```

5. Install [PyTorch](https://pytorch.org/get-started/locally/) before the deep learning modules.
6. Check it works:

```bash
python -c "import numpy, pandas, sklearn; print('Ready')"
```

Generative AI modules list their own extra packages in each folder's README.

## Time commitment

Plan for 8 to 10 hours a week, mostly writing code.
