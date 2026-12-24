# Statistics for Machine Learning: Detailed Roadmap

**Pace:** 16 weeks at 6–8 hours a week.
**Before you start:** school algebra and basic Python (NumPy, pandas, Matplotlib). Basic differentiation and integration are needed from Phase 2.

**How to study each topic:** understand the idea, work a few problems by hand, then simulate it in Python.

| Phase | Weeks | Focus |
|---|---|---|
| 1 | 1–2 | Descriptive statistics |
| 2 | 3–5 | Probability and distributions |
| 3 | 6–7 | Sampling and estimation |
| 4 | 8–9 | Hypothesis testing |
| 5 | 10–12 | Regression |
| 6 | 13–14 | Model evaluation and resampling |
| 7 | 15–16 | Bayesian statistics and information theory |

---

## Phase 1: Descriptive statistics (weeks 1–2)

**Week 1: Summarising one variable**
- [ ] Data types: nominal, ordinal, discrete, continuous
- [ ] Mean, median, mode, and when each misleads
- [ ] Range, variance, standard deviation, interquartile range
- [ ] Percentiles, skewness, kurtosis
- [ ] Histograms and box plots

**Week 2: Relationships between variables**
- [ ] Scatter plots and contingency tables
- [ ] Covariance; Pearson and Spearman correlation
- [ ] Correlation versus causation, confounders, Simpson's paradox
- [ ] Outliers and missing data

**Used in ML for:** exploring data, scaling features, spotting bad inputs.
**Checkpoint:** write a full exploratory analysis of the Titanic dataset.

## Phase 2: Probability and distributions (weeks 3–5)

**Week 3: Probability rules**
- [ ] Sample spaces and events; permutations and combinations
- [ ] Conditional probability and independence
- [ ] Law of total probability and Bayes' theorem

**Week 4: Random variables**
- [ ] Discrete and continuous variables
- [ ] PMF, PDF, CDF
- [ ] Expectation, variance and their properties
- [ ] Joint, marginal and conditional distributions

**Week 5: Common distributions**

| Distribution | Models | Appears in |
|---|---|---|
| Bernoulli | One yes/no outcome | Logistic regression |
| Binomial | Successes in n independent trials | A/B testing |
| Categorical | One of k classes | Multiclass classifiers |
| Poisson | Event counts in an interval | Demand and traffic models |
| Uniform | Equally likely values | Random initialisation |
| Normal | Sums of many small effects | Regression errors, initialisation |
| Exponential | Waiting time between events | Reliability, queues |
| Beta | Uncertainty about a probability | Bayesian A/B testing |

- [ ] Multivariate normal and the covariance matrix

**Used in ML for:** Naive Bayes, probabilistic predictions, generative models.
**Checkpoint:** build a Naive Bayes spam filter from scratch.

## Phase 3: Sampling and estimation (weeks 6–7)

**Week 6: Sampling**
- [ ] Population versus sample
- [ ] Random and stratified sampling; selection bias
- [ ] Law of large numbers
- [ ] Central limit theorem and standard error

**Week 7: Estimation**
- [ ] Bias, variance and mean squared error of an estimator
- [ ] Maximum likelihood estimation (MLE)
- [ ] Maximum a posteriori estimation (MAP)
- [ ] Confidence intervals

**Used in ML for:** loss functions. Squared error follows from MLE with Gaussian noise, and cross-entropy from MLE for classification.
**Checkpoint:** simulate the central limit theorem, then derive the MLE for a coin's bias and a normal mean.

## Phase 4: Hypothesis testing (weeks 8–9)

**Week 8: The framework**
- [ ] Null and alternative hypotheses
- [ ] Test statistics and p-values
- [ ] Type I and Type II errors, significance level, power
- [ ] Effect size versus statistical significance

**Week 9: The tests**
- [ ] z-test and t-tests (one-sample, two-sample, paired)
- [ ] Chi-square tests
- [ ] ANOVA
- [ ] Mann–Whitney U and Wilcoxon signed-rank
- [ ] Multiple comparisons: Bonferroni and false discovery rate

**Used in ML for:** A/B testing, comparing models, selecting features.
**Checkpoint:** design and analyse an A/B test, including the sample size calculation.

## Phase 5: Regression (weeks 10–12)

**Week 10: Simple and multiple linear regression**
- [ ] Ordinary least squares
- [ ] Interpreting coefficients, R² and adjusted R²

**Week 11: Diagnostics**
- [ ] Linearity, independent errors, constant variance, normal residuals
- [ ] Residual plots, multicollinearity (VIF), influential points

**Week 12: Extensions**
- [ ] Logistic regression, odds and log-odds
- [ ] Ridge (L2) and lasso (L1) regularisation
- [ ] Introduction to generalised linear models

**Checkpoint:** implement linear and logistic regression in NumPy and compare your results with scikit-learn.

## Phase 6: Model evaluation and resampling (weeks 13–14)

**Week 13: Generalisation**
- [ ] Bias–variance trade-off
- [ ] Train, validation and test splits
- [ ] k-fold and stratified cross-validation
- [ ] Data leakage

**Week 14: Metrics and uncertainty**
- [ ] Confusion matrix, precision, recall, F1
- [ ] ROC and precision–recall curves
- [ ] Calibration
- [ ] Bootstrap and permutation tests

**Checkpoint:** compare three models on one dataset and report each score with a bootstrap confidence interval.

## Phase 7: Bayesian statistics and information theory (weeks 15–16)

**Week 15: Bayesian thinking**
- [ ] Prior, likelihood, posterior
- [ ] Conjugate priors (Beta–Binomial)
- [ ] Credible intervals
- [ ] Introduction to MCMC

**Week 16: Information theory**
- [ ] Entropy and information gain
- [ ] Cross-entropy and KL divergence

**Used in ML for:** decision trees, classification losses, variational autoencoders.
**Final project:** take a real dataset from question to conclusion: explore it, test a hypothesis, fit a model, and state how uncertain you are.

---

## Resources

| Resource | Best for |
|---|---|
| [Khan Academy: Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) | Phases 1–4, from zero |
| [Seeing Theory](https://seeing-theory.brown.edu/) | Visual intuition |
| StatQuest (YouTube) | Short explanations of any topic |
| [OpenIntro Statistics](https://www.openintro.org/book/os/) | Phases 1–5, free textbook |
| [An Introduction to Statistical Learning](https://www.statlearning.com/) | Phases 5–6, with Python labs |
| *Think Stats* by Allen Downey | Learning through code |
| *Think Bayes* by Allen Downey | Phase 7 |

**Python libraries:** NumPy, pandas, SciPy (`scipy.stats`), statsmodels, scikit-learn, Seaborn.