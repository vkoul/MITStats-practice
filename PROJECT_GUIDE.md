# MIT 18.6501x Practice Projects — Complete Guide

## Design Philosophy

### How projects were chosen

**Core principle: "Swap the engine, keep the chassis."**

Every project follows the same structure — data generation, boilerplate, visualization, sanity checks — but changes only the statistical core. You spend your time implementing estimators and tests, not wrestling with setup code. The scaffolding stays familiar; the statistics is the new part.

**Why this works:**

1. **Projects-first learning.** You code the estimator or test before fully digesting the theory. The notebook gives you just enough math to implement it, then the simulations reveal *why* the math works. "Asymptotic level 95%" means a lot more after you have watched an interval miss 30% of the time at $n = 20$.

2. **One concept per project.** Each notebook targets one idea. Project 2 is about confidence intervals and coverage, not also about testing. Neighbouring ideas appear in the experiments, not the exercises.

3. **Progressive reuse.** The sample means of P1 become the intervals of P2, which become the tests of P3. The likelihood of P4 gives the Wald and LR tests of P6. The KS statistic of P7 and the tests of P3 and P6 are reused in the capstone. Each project answers a question the previous one raised.

4. **Difficulty through data, not code.** The implementations stay short (1–20 lines per exercise). Difficulty comes from harder situations: bounded → skewed → heavy-tailed data; known → estimated parameters; correct → misspecified models; well-conditioned → collinear designs; separable logistic data.

5. **Simulation over derivation.** Statistics makes probabilistic promises. The only way to *see* a promise is to repeat the experiment thousands of times. Every project has at least one Monte Carlo check of a theoretical claim — coverage, type I error, power, asymptotic variance, or a limiting distribution.

### How exercises within each project were selected

Each notebook has three layers:

- **Core implementation** (must-do): The 3–5 functions marked `### YOUR CODE ###`. These implement the method from the chapter. If you can fill these in, you understood the lecture.

- **Experiments** (should-do): Guided simulations with pre-built plots. Vary $n$, the true parameter, the model; compare methods; observe failure modes. These build intuition about *when* the method works and when it breaks.

- **Reflection questions** (think about): 3 questions that connect implementation to theory. No code required.

The selection rule: **if the course tests it, you implement it.** Statistic, p-value, interval, update rule, Newton step — you compute it. No concept is learned passively.

---

## Project Map

| # | Project | Chapter(s) | Key Concept | Data |
|---|---------|-----------|-------------|------|
| 01 | LLN & CLT by simulation | 1 | Sample means, standardization, Hoeffding | Bernoulli, exponential, uniform, Cauchy |
| 02 | Confidence intervals & coverage | 2–3 | Plug-in / conservative / solve intervals, delta method | Bernoulli ("kiss" data), exponential |
| 03 | Hypothesis tests from scratch | 4, 7 | z, t, Welch, power, p-values | Normal, exponential, two unequal-variance groups |
| 04 | MLE & Fisher information | 5–6 | Newton MLE, observed vs expected information | Cauchy location |
| 05 | MoM vs MLE vs M-estimation | 6 | Efficiency vs robustness | Uniform, Gamma, contaminated normal |
| 06 | Wald vs likelihood-ratio tests | 7 | χ² limits, small-sample behaviour, degrees of freedom | Poisson counts, normal (2 params) |
| 07 | Goodness of fit | 8 | χ², KS, Lilliefors, QQ-plots | Loaded die, normal, t₃, exponential, uniform |
| 08 | Bayesian inference | 9 | Conjugacy, Jeffreys, credible intervals, MAP | Bernoulli, normal with known variance |
| 09 | Linear regression & inference | 10 | OLS, σ̂², t-tests, collinearity, ridge | Correlated Gaussian design |
| 10 | Logistic regression via IRLS | 11 | Newton = IRLS, Wald tests, separation | Synthetic loan defaults |
| 11 | PCA from scratch | 12 | Covariance, spectral decomposition, reconstruction | Ellipse, low-rank, clusters in 20-D |
| 12 | Capstone | All | Model → estimate → test → check fit | Response times of two service versions |

---

## Project Details

### Project 01: LLN & CLT by Simulation
**File:** `01-lln-clt/lln_clt_by_simulation.ipynb` · **Chapter:** 1

**You implement:** `running_mean(x)`, `sample_means(X)`, `standardize(xbar, mu, sigma, n)`, `hoeffding_bound(n, eps, a, b)`, `empirical_tail(xbars, mu, eps)`

**Key ideas:** $\bar X_n \to \mu$; $\sqrt n(\bar X_n - \mu)/\sigma \to \mathcal N(0,1)$; Hoeffding holds for every $n$ but needs bounded variables.

**Experiments:** running-mean paths with $\pm 2\sigma/\sqrt k$ envelope · CLT histograms on skewed data for $n = 1, 5, 30, 200$ · Hoeffding vs Chebyshev vs CLT vs simulated tail · Cauchy: the LLN fails.

---

### Project 02: Confidence Intervals & Coverage
**File:** `02-confidence-intervals/confidence_intervals_coverage.ipynb` · **Chapters:** 2–3

**You implement:** `ci_plugin`, `ci_conservative`, `ci_solve`, `ci_delta_exponential`, `coverage(ci_fn, X, theta)` — all vectorized over replications.

**Key ideas:** three ways to remove the unknown $p$ from the CLT interval; the delta method; "asymptotic level" is not a finite-sample guarantee.

**Experiments:** 100 intervals, how many miss · coverage across $p$ at $n = 30$ (plug-in collapses near 0 and 1) · delta-method interval: overall coverage vs miss rates on each side.

---

### Project 03: Hypothesis Tests from Scratch
**File:** `03-hypothesis-tests/hypothesis_tests_from_scratch.ipynb` · **Chapters:** 4, 7

**You implement:** `z_test`, `t_test`, `welch_test`, `power_z`

**Key ideas:** level, p-value, power; why $t_{n-1}$; Welch–Satterthwaite degrees of freedom.

**Experiments:** simulated type I error of t, naive z and t on skewed data · analytic vs simulated power curves · distribution of p-values under $H_0$ and $H_1$ · Welch vs pooled-variance test with unequal variances.

---

### Project 04: Maximum Likelihood & Fisher Information
**File:** `04-mle-fisher-information/mle_fisher_information.ipynb` · **Chapters:** 5–6

**You implement:** `log_likelihood`, `score`, `hessian` (Cauchy location model), `newton_mle`, `wald_ci` (observed or expected information)

**Key ideas:** an MLE with no closed form; $\sqrt n(\hat\theta - \theta^*) \to \mathcal N(0, I(\theta^*)^{-1})$; observed information $-\ell_n''(\hat\theta)$.

**Experiments:** sampling distribution vs $\mathcal N(0, 2)$, MLE vs median efficiency · Wald coverage with observed vs expected information · Newton on a multimodal likelihood.

---

### Project 05: Method of Moments vs MLE vs M-Estimation
**File:** `05-mom-mle-m-estimation/mom_mle_m_estimation.ipynb` · **Chapter:** 6

**You implement:** `mom_uniform`, `mle_uniform`, `mom_gamma`, `huber_psi`, `huber_location`

**Key ideas:** consistent estimators can converge at different rates ($1/n$ vs $1/n^2$ MSE); M-estimators trade efficiency for robustness through the shape of $\psi$.

**Experiments:** MSE vs $n$ for $2\bar X_n$ vs $\max X_i$ · mean / median / Huber under contamination · the threshold $k$.

---

### Project 06: Wald vs Likelihood-Ratio Tests
**File:** `06-wald-vs-lrt/wald_vs_likelihood_ratio.ipynb` · **Chapter:** 7

**You implement:** `poisson_loglik`, `wald_stat`, `lrt_stat`, `normal_lrt_joint`, `chi2_pvalue`

**Key ideas:** both statistics are $\chi^2_d$ under $H_0$; they differ at small $n$ and near the boundary; degrees of freedom = number of constraints.

**Experiments:** null histograms vs $\chi^2_1$ at $n = 5$ and $200$ · actual level for a small rate ($\hat\lambda = 0$ breaks Wald) · power on both sides of $\lambda_0$ · joint 2-parameter LRT vs $\chi^2_2$.

---

### Project 07: Goodness of Fit
**File:** `07-goodness-of-fit/goodness_of_fit.ipynb` · **Chapter:** 8

**You implement:** `chi2_gof`, `ks_statistic` (exact $2n$-point formula), `lilliefors_statistic`, `lilliefors_quantile` (Monte Carlo), `qq_points`

**Key ideas:** $K - 1$ degrees of freedom; the KS null law is distribution-free; estimating parameters changes it (Lilliefors).

**Experiments:** power of the χ² test for a loaded die · KS with true vs estimated parameters · Lilliefors power against $t_3$, exponential, uniform · reading QQ-plots.

---

### Project 08: Bayesian Inference
**File:** `08-bayesian-inference/bayesian_inference.ipynb` · **Chapter:** 9

**You implement:** `beta_bernoulli_update`, `jeffreys_posterior`, `normal_normal_update`, `credible_interval`, `map_estimate`

**Key ideas:** posterior ∝ prior × likelihood; conjugacy; priors as pseudo-observations; Jeffreys' prior.

**Experiments:** sequential updating · prior strength at small and large $n$ · frequentist coverage of Jeffreys credible intervals vs Wald intervals · shrinkage in the Normal–Normal model.

---

### Project 09: Linear Regression & Inference
**File:** `09-linear-regression-inference/linear_regression_inference.ipynb` · **Chapter:** 10

**You implement:** `ols`, `sigma2_hat`, `standard_errors`, `t_tests`, `ridge`

**Key ideas:** normal equations; $\hat{\boldsymbol\beta} \sim \mathcal N_p(\boldsymbol\beta^*, \sigma^2(\mathbb X^\top\mathbb X)^{-1})$; $t_{n-p}$ inference; bias–variance through ridge.

**Experiments:** sampling distribution and coverage for $\hat\beta_1$ · type I error for a null coefficient, single and family-wise · collinearity inflating standard errors · ridge path and estimation error vs $\lambda$.

---

### Project 10: Logistic Regression via IRLS
**File:** `10-logistic-regression-irls/logistic_regression_irls.ipynb` · **Chapter:** 11

**You implement:** `log_likelihood`, `gradient`, `fisher_information`, `irls`, `wald_tests`

**Key ideas:** canonical link ⇒ Newton = Fisher scoring = IRLS; Wald tests from $(\mathbb X^\top\hat W\mathbb X)^{-1}$; the MLE may not exist.

**Experiments:** quadratic (Newton) vs linear (gradient ascent) convergence · coverage of Wald intervals at $n = 50$ and $500$ · perfect separation.

**Provided for you:** a numerically stable `sigmoid`.

---

### Project 11: PCA from Scratch
**File:** `11-pca/pca_from_scratch.ipynb` · **Chapter:** 12

**You implement:** `empirical_covariance`, `pca` (sorted `eigh`), `explained_variance_ratio`, `project`, `reconstruct`

**Key ideas:** $S = \frac1n\mathbb X^\top H\mathbb X = PDP^\top$; principal directions maximize $a^\top S a$; reconstruction error = sum of discarded eigenvalues.

**Experiments:** principal axes of an ellipse · scree plots as noise grows · three clusters in 20-D projected onto two PCs · the effect of units and standardization.

---

### Project 12: Capstone — Model → Estimate → Test → Check the Fit
**File:** `12-capstone/statistics_pipeline_capstone.ipynb` · **Chapters:** All

**You implement:** `exp_mle_ci`, `ks_exponential_pvalue` (Lilliefors-type, Monte Carlo), `mom_gamma`, `welch_test` (one-sided), `lrt_exp_two_sample`

**Key ideas:** a test inside a misspecified model can have the wrong level; model checking is part of the analysis; Welch's test is robust to the distribution's shape.

**Experiments:** type I error of the exponential LRT and Welch's test as the true Gamma shape varies · power vs sample size for the real effect · a written report for the "team".

**Provided for you:** `ks_statistic` (from P07) and a Gamma CDF wrapper.

---

## Progression & Dependencies

```
P1 LLN & CLT ──→ P2 Confidence intervals ──→ P3 Hypothesis tests
                                                  │
P4 MLE & Fisher info ──→ P5 MoM / M-estimation    │
        │                                         │
        └──────────────→ P6 Wald vs LRT ←──────────┘
                              │
                              └──→ P7 Goodness of fit

P8 Bayesian inference (uses P2's intervals as the frequentist comparison)

P9 Linear regression ──→ P10 Logistic regression (GLM, uses P4's Newton + P6's Wald)

P11 PCA (standalone — uses P9's matrix notation)

P12 Capstone (P2 + P3 + P5 + P6 + P7 on one dataset)
```

## Technical Notes

- **Libraries:** NumPy and matplotlib; SciPy is used only for distribution functions (`stats.norm`, `stats.t`, `stats.chi2`, `stats.beta`, `stats.gamma`, `stats.kstwobign`: `pdf / cdf / sf / ppf`). No `scipy.stats` tests, `scipy.optimize`, `statsmodels` or `sklearn`.
- **Vectorization:** Many functions take an array of shape `(m, n)` — $m$ replications of a sample of size $n$ — and work along the last axis. That makes Monte Carlo studies one line long and fast.
- **Reproducibility:** every `make_*()` helper takes a `seed` (default `42` in most projects) and uses `np.random.default_rng`.
- **Variance conventions:** $\hat\sigma^2$ with `ddof=1` for $t$-type statistics (P3, P7's Lilliefors, Welch); `ddof=0` (the $1/n$ MLE) for method of moments, the Gaussian likelihood, and $S$ in PCA — exactly as in the textbook.
- **Difficulty:** Projects 1–3 are ~30–45 min each; 4–10 about an hour each; 11 about 45 min; the capstone is open-ended.
- **Runtime:** with solutions filled in, every notebook runs top-to-bottom in under about a minute on a laptop.
