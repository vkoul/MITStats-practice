# Project Strategy & Rationale

A reference doc for updating or extending the practice projects for MIT 18.6501x.

---

## Course-to-Project Mapping

| Course Unit | Topics | Textbook chapters | Projects |
|------------|--------|-------------------|----------|
| Unit 1 — Introduction to statistics | LLN, CLT, Hoeffding, modes of convergence | Ch 1 | P01 |
| Unit 2 — Foundations of inference | Statistical models, estimators, confidence intervals, delta method, tests | Ch 2–4 | P02, P03 |
| Unit 3 — Methods of estimation | Total variation, KL, MLE, Fisher information, method of moments, M-estimation | Ch 5–6 | P04, P05 |
| Unit 4 — Hypothesis testing | t-test, Welch, Wald, likelihood ratio, χ², KS, Lilliefors, QQ-plots | Ch 7–8 | P03, P06, P07 |
| Unit 5 — Bayesian statistics | Priors, posteriors, conjugacy, Jeffreys, credible intervals, MAP | Ch 9 | P08 |
| Unit 6 — Linear regression | Least squares, Gaussian inference, t-tests, regularization | Ch 10 | P09 |
| Unit 7 — Generalized linear models | Exponential families, links, IRLS, Wald tests | Ch 11 | P10 |
| Unit 8 — Principal component analysis | Covariance, spectral decomposition, explained variance | Ch 12 | P11 |
| All units | End-to-end analysis with a model check | All | P12 (Capstone) |

## Design Principles

### 1. "Swap the engine, keep the chassis"
Every notebook follows the same skeleton: setup, synthetic data generation, `### YOUR CODE ###` exercises, sanity checks with asserts, an applied section, experiments, stretch goals, reflection questions. The student only changes the statistical core.

### 2. Projects-first learning
Students implement before fully understanding theory. The recap gives just enough math to code the method. The simulations then reveal *why* it works.

### 3. One concept per project
Each notebook targets one idea. Adjacent ideas (e.g. the score test in P06, Clopper–Pearson in P02) appear as stretch goals or experiments, not core exercises.

### 4. Progressive difficulty through data, not code
Implementation stays short. Difficulty comes from the situation: bounded → skewed → heavy-tailed data; known → estimated parameters; correct → misspecified models; well-conditioned → collinear designs; separable classification data.

### 5. Every promise gets a simulation
A statistical method promises something about repeated sampling (coverage, level, power, a limiting distribution, an asymptotic variance). Every project contains at least one Monte Carlo experiment that checks such a promise — and at least one that shows it failing.

## Scaffolding Pattern

| Layer | What | Student effort |
|-------|------|---------------|
| **Data** | `make_*()` functions generating synthetic data, many returning `(m, n)` replication matrices | None — provided |
| **Helpers** | p-value helper, stable sigmoid, KS statistic in the capstone, plotting | None — provided |
| **Core** | 3–5 functions marked `### YOUR CODE ###` with `raise NotImplementedError` | Must implement |
| **Sanity checks** | Known-answer tests (worked by hand), finite-difference derivative checks, invariances, Monte Carlo checks with tolerances | Run after implementing |
| **Applied section** | The new method on the project's dataset (a regression table, an interval, a p-value) | None — provided |
| **Experiments** | Simulations with pre-built plots | Modify parameters, observe |
| **Reflection** | 3 conceptual questions | Think/write |

The selection rule: **if the course tests it, you implement it.**

## Conventions

- **Notation** follows the interactive textbook: $\bar X_n$, $\bar R_n$, $q_{\alpha/2}$ (the $(1-\alpha/2)$-quantile of $\mathcal N(0,1)$), $T_n$ for test statistics, $\ell_n$ for the log-likelihood, $I(\theta)$ for the Fisher information, $\mathbb X$ / $\mathbf Y$ for design and response, $\gamma_j = [(\mathbb X^\top\mathbb X)^{-1}]_{jj}$, $S = \frac1n\mathbb X^\top H\mathbb X$.
- **Gamma** is parametrized by shape $\alpha$ and **rate** $\beta$ (mean $\alpha/\beta$); NumPy/SciPy use `scale = 1/beta`.
- **Exponential** is parametrized by the rate $\lambda$ (mean $1/\lambda$).
- **Vectorize along the last axis** whenever a function computes a statistic from a sample, so that replication matrices work.

## How to Add a New Project

1. **Identify the gap.** Cross-reference the syllabus and the textbook chapters with the table above.
2. **Choose the right grain.** One project = one concept. Closely related methods (Wald and LRT) can share a notebook; otherwise split.
3. **Follow the skeleton:**
   ```
   # Project N: [Name]
   ## 0. Setup
   ## 1. Generate Data (provided)
   ## 2. [Method] — Your Turn (recap + ### YOUR CODE ###)
   ### Sanity check (asserts)
   ## 3. Apply (provided)
   ## 4. Experiments (guided simulations, with plots)
   ## 5. Stretch Goals (optional)
   ## 6. What You Learned (reflection questions)
   ```
4. **Write sanity checks first.** Prefer known-answer tests computed by hand, then structural checks (shapes, invariances, monotonicity), then loose Monte Carlo checks with fixed seeds.
5. **Provide the infrastructure.** Data generation, plotting, simulation loops — anything that is not the statistical idea.
6. **Add experiments that reveal intuition.** At least one that shows *why* the method exists and at least one where it breaks.
7. **Verify:** fill in a reference solution, execute the notebook top-to-bottom, then remove the solution again.
8. **Update** `PROJECT_GUIDE.md` and `README.md`.

## How to Update an Existing Project

1. Read the notebook and the corresponding textbook chapter.
2. Check that every testable concept has an exercise and every exercise has sanity checks.
3. Keep the `### YOUR CODE ### / raise NotImplementedError` convention and the provided helpers consistent.
4. Add experiments, not exercises, for adjacent concepts.

## Potential Future Additions

- **Bootstrap** — nonparametric bootstrap standard errors and percentile intervals (could extend P02 or P05)
- **Multiple testing** — Bonferroni, Holm, Benjamini–Hochberg (stretch goal in P03; could be its own project)
- **Score (Rao) test** — currently a stretch goal in P06
- **Poisson regression** — stretch goal in P10
- **Kernel density estimation** — not in the course core, but a natural sequel to P07

## Validation Checklist

Before shipping any update, verify:

- [ ] Every `### YOUR CODE ###` block has a matching `raise NotImplementedError`
- [ ] Every exercise has at least 2 assert-based sanity checks
- [ ] All notebooks parse as valid JSON (valid .ipynb)
- [ ] With a reference solution filled in, the notebook executes top-to-bottom without errors
- [ ] Without the solution, the first error is `NotImplementedError` (no other breakage)
- [ ] No imports beyond numpy, matplotlib and `scipy.stats` distribution functions
- [ ] Data generation uses fixed seeds for reproducibility
- [ ] All experiments have pre-built visualization code
- [ ] Reflection questions connect implementation to theory
- [ ] PROJECT_GUIDE.md and README.md are updated
