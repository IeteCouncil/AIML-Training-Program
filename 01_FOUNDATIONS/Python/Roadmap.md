# Python for Machine Learning: Roadmap

**Pace:** about 8–10 hours a week for 24 weeks. Move on when you pass the checkpoint, not when the weeks run out.

| Phase | Weeks | Focus |
|---|---|---|
| 1 | 1–4 | Python basics |
| 2 | 5–7 | NumPy, pandas, plotting |
| 3 | 8–10 | Maths for ML |
| 4 | 11–16 | Classical machine learning |
| 5 | 17–21 | Deep learning |
| 6 | 22–24 | Specialise and ship |

## Phase 1: Python basics (weeks 1–4)

- [ ] Variables, data types, operators, strings
- [ ] Conditions and loops
- [ ] Lists, tuples, dictionaries, sets
- [ ] Functions, scope, comprehensions
- [ ] Files, exceptions, modules
- [ ] Classes and objects (enough to read library code)
- [ ] Virtual environments, `pip`, Jupyter, Git

**Resources:** [official Python tutorial](https://docs.python.org/3/tutorial/), [Kaggle Learn: Python](https://www.kaggle.com/learn/python)

**Checkpoint:** build a command-line expense tracker that saves to a CSV file.

## Phase 2: Working with data (weeks 5–7)

- [ ] NumPy: arrays, indexing, broadcasting, vectorised operations
- [ ] pandas: loading, filtering, grouping, merging, missing values
- [ ] Matplotlib and Seaborn: line, bar, histogram, scatter, heatmap

**Resources:** [NumPy quickstart](https://numpy.org/doc/stable/user/quickstart.html), [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html), [Kaggle Learn](https://www.kaggle.com/learn)

**Checkpoint:** clean a messy public dataset and report five findings with charts.

## Phase 3: Maths for ML (weeks 8–10)

- [ ] Linear algebra: vectors, matrices, dot products, eigenvalues
- [ ] Calculus: derivatives, partial derivatives, chain rule, gradients
- [ ] Probability and statistics: distributions, Bayes' theorem, mean, variance, correlation

**Resources:** 3Blue1Brown (linear algebra and calculus series), StatQuest

**Checkpoint:** write linear regression with gradient descent using only NumPy.

## Phase 4: Classical machine learning (weeks 11–16)

- [ ] Train, validation and test splits; cross-validation
- [ ] Linear and logistic regression
- [ ] k-nearest neighbours, decision trees, random forests, gradient boosting
- [ ] k-means clustering, PCA
- [ ] Metrics: accuracy, precision, recall, F1, ROC-AUC, RMSE
- [ ] Overfitting, regularisation, feature engineering, data leakage
- [ ] scikit-learn pipelines and hyperparameter tuning

**Resources:** [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html), [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course), Andrew Ng's Machine Learning Specialization

**Checkpoint:** enter a Kaggle beginner competition (Titanic, then House Prices).

## Phase 5: Deep learning (weeks 17–21)

- [ ] Neural networks, activation functions, loss functions, backpropagation
- [ ] PyTorch: tensors, autograd, datasets, training loops
- [ ] Optimisers, dropout, batch normalisation
- [ ] CNNs for images
- [ ] Transformers and attention
- [ ] Transfer learning and fine-tuning

**Resources:** [PyTorch tutorials](https://pytorch.org/tutorials/), [fast.ai Practical Deep Learning](https://course.fast.ai/)

**Checkpoint:** fine-tune a pretrained model on your own image or text dataset.

## Phase 6: Specialise and ship (weeks 22–24)

Pick **one** track:

| Track | Learn |
|---|---|
| Computer vision | OpenCV, object detection, segmentation |
| NLP and LLMs | Hugging Face, embeddings, RAG, LoRA fine-tuning |
| Data science | SQL, experiment design, dashboards |
| ML engineering | FastAPI, Docker, model monitoring |

**Final project:** solve a real problem from data collection to a working demo (Streamlit or Gradio), and put it on GitHub with a clear README.

## Habits that help

- Type the code yourself instead of copying it.
- Spend more time on projects than on videos.
- Keep one GitHub repository per project.
- Write down each bug and how you fixed it.