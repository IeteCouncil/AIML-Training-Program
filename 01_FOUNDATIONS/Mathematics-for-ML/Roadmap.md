# Mathematics for Machine Learning: Detailed Roadmap

**Pace:** 20 weeks at 6–8 hours a week.
**Before you start:** school algebra and basic Python with NumPy.

**How to study each topic:** picture it, solve problems by hand, then code it in NumPy.

| Phase | Weeks | Focus |
|---|---|---|
| 1 | 1–2 | Foundations |
| 2 | 3–7 | Linear algebra |
| 3 | 8–11 | Calculus |
| 4 | 12–14 | Probability and statistics |
| 5 | 15–17 | Optimisation |
| 6 | 18 | Information theory and numerical computing |
| 7 | 19–20 | Putting it into ML |

---

## Phase 1: Foundations (weeks 1–2)

- [ ] Functions, domain and range, composition, inverses
- [ ] Polynomial, exponential and logarithmic functions; sigmoid
- [ ] Summation and product notation
- [ ] Sets and basic logic
- [ ] Coordinate geometry: lines, planes, distance

**Checkpoint:** plot sigmoid, tanh, ReLU and log, and explain the shape of each.

## Phase 2: Linear algebra (weeks 3–7)

**Week 3: Vectors**
- [ ] Addition, scalar multiplication, dot product
- [ ] L1, L2 and maximum norms
- [ ] Cosine similarity and projections

**Week 4: Matrices**
- [ ] Matrix multiplication, transpose, identity, inverse
- [ ] Matrices as linear transformations
- [ ] Determinant

**Week 5: Systems and spaces**
- [ ] Gaussian elimination
- [ ] Linear independence, span, basis, rank
- [ ] Column space and null space
- [ ] Orthogonality and least squares

**Week 6: Eigen concepts**
- [ ] Eigenvalues and eigenvectors
- [ ] Diagonalisation
- [ ] Symmetric and positive definite matrices

**Week 7: Decompositions**
- [ ] Singular value decomposition (SVD)
- [ ] Principal component analysis (PCA)
- [ ] LU, QR and Cholesky (overview)

**Used in ML for:** data as matrices, neural network layers, embeddings, dimensionality reduction.
**Checkpoint:** compress an image with SVD and implement PCA from scratch.

## Phase 3: Calculus (weeks 8–11)

**Week 8: Single-variable calculus**
- [ ] Limits and continuity
- [ ] Derivatives: product, quotient and chain rules
- [ ] Maxima and minima

**Week 9: Integration and series**
- [ ] Definite and indefinite integrals
- [ ] Area under a curve
- [ ] Taylor series

**Week 10: Multivariable calculus**
- [ ] Partial and directional derivatives
- [ ] Gradient
- [ ] Jacobian and Hessian

**Week 11: Matrix calculus**
- [ ] Derivatives with respect to vectors and matrices
- [ ] Multivariable chain rule
- [ ] Computational graphs and backpropagation

**Used in ML for:** training models by following gradients.
**Checkpoint:** derive backpropagation for a two-layer network and check it against numerical gradients.

## Phase 4: Probability and statistics (weeks 12–14)

This is a short version. Use the statistics roadmap for full depth.

**Week 12:** conditional probability, Bayes' theorem, random variables, expectation, variance
**Week 13:** Bernoulli, binomial, Poisson and normal distributions; covariance matrix; central limit theorem
**Week 14:** MLE, MAP, confidence intervals, hypothesis testing

**Checkpoint:** derive mean squared error and cross-entropy loss from maximum likelihood.

## Phase 5: Optimisation (weeks 15–17)

**Week 15: Basics**
- [ ] Objective and loss functions
- [ ] Convex sets and convex functions
- [ ] Local and global minima, saddle points

**Week 16: Gradient methods**
- [ ] Batch, stochastic and mini-batch gradient descent
- [ ] Learning rate and schedules
- [ ] Momentum, RMSProp, Adam

**Week 17: Constraints and second-order methods**
- [ ] Lagrange multipliers
- [ ] KKT conditions and duality (used in SVMs)
- [ ] L1 and L2 regularisation
- [ ] Newton's method

**Checkpoint:** code SGD, momentum and Adam, then plot their paths on the same surface.

## Phase 6: Information theory and numerical computing (week 18)

- [ ] Entropy, cross-entropy, KL divergence, mutual information
- [ ] Floating-point error, overflow and underflow
- [ ] Numerically stable softmax and log-sum-exp
- [ ] Vectorisation

**Checkpoint:** write a softmax that handles very large inputs without breaking.

## Phase 7: Putting it into ML (weeks 19–20)

Build each from scratch in NumPy:

| Model | Maths it uses |
|---|---|
| Linear regression | Least squares, gradients |
| Logistic regression | Sigmoid, maximum likelihood |
| PCA | Eigenvalues, SVD |
| k-means | Distances, iterative optimisation |
| Neural network | Matrix multiplication, chain rule |

**Final project:** classify MNIST digits with your own neural network, with no deep learning library.

---

## Resources

| Resource | Best for |
|---|---|
| [3Blue1Brown](https://www.3blue1brown.com/) | Visual intuition for linear algebra and calculus |
| [Khan Academy: Math](https://www.khanacademy.org/math) | Foundations and practice |
| [Mathematics for Machine Learning](https://mml-book.github.io/) (Deisenroth, Faisal, Ong) | Main textbook, free PDF |
| [MIT 18.06 Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) (Gilbert Strang) | Depth in linear algebra |
| [Convex Optimization](https://web.stanford.edu/~boyd/cvxbook/) (Boyd and Vandenberghe) | Phase 5, advanced |
| [The Matrix Calculus You Need for Deep Learning](https://explained.ai/matrix-calculus/) | Week 11 |

## If you're short on time

Start with vectors and matrix multiplication, derivatives and the chain rule, basic probability, and gradient descent. Learn the rest as your projects need it.