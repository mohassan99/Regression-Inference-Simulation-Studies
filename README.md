## Regression Inference: Simulation Studies

Three simulation-based studies of linear regression inference in R: hypothesis testing for
significance of regression, RMSE-based model selection, and statistical power. Each study
generates data from a known true model thousands of times, fits regression models to the
simulated data, and compares empirical results against theory.

Full report (code, results, and discussion): **[Regression-Inference-Simulation-Studies.pdf](Regression-Inference-Simulation-Studies.pdf)**

## Study 1 — Significance of Regression (Hypothesis Testing)

Simulates from a "significant" model (nonzero coefficients) and a "non-significant" model
(all coefficients zero except the intercept) across three noise levels (sigma = 1, 5, 10), with
2,000 simulations per model/sigma combination (12,000 simulated response vectors total). For each
simulation, an MLR model is fit and the F-statistic, p-value, and R-squared for the significance-of-
regression test are recorded, building an empirical distribution for each statistic and
comparing it against the theoretical F-distribution.

**Methods:** F-test for significance of regression, p-value distributions, R-squared, Monte Carlo
simulation.

## Study 2 — RMSE-Based Model Selection

Investigates whether selecting a model by minimum test RMSE reliably recovers the true model.
Nine nested models (one to nine predictors) are fit to repeatedly-simulated train/test splits
(1,000 simulations x 3 noise levels), tracking which model size gets selected and how average
train/test RMSE moves as model size grows.

**Methods:** Train/test RMSE, Monte Carlo simulation, model selection under varying noise.

**Finding:** minimum-test-RMSE selection favors the true model more often than not, but its
reliability degrades as noise (sigma) increases -- illustrating why model selection procedures need
to be evaluated under repeated sampling rather than trusted from a single fit.

## Study 3 — Power of the Significance-of-Regression Test

Estimates statistical power (the probability of correctly rejecting a false null) for the
significance-of-regression test in simple linear regression, as a function of three factors
studied jointly: signal strength (beta1 in [-2, 2] in steps of 0.1), noise level (sigma = 1, 2, 4), and
sample size (n = 10, 20, 30) -- 1,000 simulations per combination, with power curves plotted for
each sigma across the range of beta1 and n.

**Methods:** Power analysis, Type I/II error, Monte Carlo simulation, significance level held
at alpha = 0.05.

## Tools

R, base `lm()` / `pf()` / `rnorm()`, Monte Carlo simulation, R Markdown

## Author

Mohammad Hassanpour -- [github.com/mohassan99](https://github.com/mohassan99)
