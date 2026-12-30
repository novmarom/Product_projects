# Checkout Conversion — Experiment Report

**Project:** Synthetic A/B test of guest checkout versus mandatory registration  
**Status:** Statistical analysis completed; rollout not approved  
**Data:** Synthetic, generated for a portfolio project; no real customer outcomes  
**Analysis unit:** Randomized user (intent-to-treat)

## Executive summary

In the simulated experiment, guest checkout (B) increased 24-hour payment conversion from **28.6166%** in control (A) to **31.8007%** in treatment (B), an estimated **+3.1841 percentage-point** absolute uplift (**+11.13% relative**). The 95% Newcombe confidence interval for the conversion difference is **[+2.1401, +4.2272] percentage points**. The two-sided two-proportion z-test yielded a p-value below 0.000001 when printed to six decimals (the exact value was not supplied).

The seven-day cancellation incidence was **1.1982%** for A and **1.2117%** for B, a difference of **+0.0135 percentage points** with a 95% confidence interval **[-0.2359, +0.2629] percentage points**. This interval includes zero and also potentially meaningful harm. A predefined non-inferiority margin for cancellation was **not** established, so the available data do **not** demonstrate guardrail safety.

**Decision (simulated case):** Do not recommend unconditional rollout based on the current evidence. Define a business-acceptable cancellation non-inferiority margin, collect sufficient data for that guardrail and assess net revenue/economics before making a rollout decision.

## Business question and experiment setup

- **Control (A):** Registration is required before checkout.
- **Treatment (B):** Guest checkout is available.
- **Primary outcome:** User has at least one `payment_completed` event within 24 hours after checkout entry.
- **Guardrail outcome:** User has an `order_cancelled` event within seven days after checkout entry.
- **Assignment:** 1:1 at the user level.
- **Population:** 29,710 randomized users, 14,855 per group.
- **Planning assumptions:** Baseline conversion 30%, minimum detectable effect +1.5 percentage points, two-sided alpha 0.05, target power 80%.
- **Planned sample size:** 14,855 users in each group, calculated with Cohen's h and `NormalIndPower`.

## Data validation

| Check | Result |
|---|---:|
| User rows / unique users | 29,710 / 29,710 |
| Missing values in users table | 0 |
| Event rows | 39,043 |
| Checkout-start events | 29,710 |
| Payment-completed events | 8,975 |
| Order-cancelled events | 358 |
| Duplicate event IDs | 0 |
| Group A / B counts | 14,855 / 14,855 |
| SRM chi-square statistic | 0.0000 |
| SRM p-value | 1.000000 |
| Python vs SQL primary metric | Match |
| Python vs SQL cancellation metric | Match |

**Caveat:** Group counts were forced to be equal by the synthetic data generator. Therefore an SRM p-value of 1.0 is expected by construction and does not validate a live randomization system. Unique event IDs also do not by themselves rule out business-event duplicates.

## Results

| Metric | Control A | Treatment B | B − A |
|---|---:|---:|---:|
| Randomized users | 14,855 | 14,855 | — |
| Paying users (within 24h) | 4,251 | 4,724 | +473 |
| Payment conversion rate | 28.6166% | 31.8007% | +3.1841 pp |
| Cancellation events/users (within 7d) | 178 | 180 | +2 |
| Cancellation incidence | 1.1982% | 1.2117% | +0.0135 pp |

**Primary metric:** 95% confidence interval for B − A: **[+2.1401, +4.2272] pp**, using the Newcombe method for two independent proportions. The interval excludes zero.

**Guardrail:** 95% confidence interval for B − A: **[-0.2359, +0.2629] pp**. Lack of statistically significant difference does not establish equivalence or non-inferiority. A business-defined maximum tolerable increase in cancellation must be chosen independently of the observed result.

## Statistical validation

Two additional simulation checks assessed the behavior of the two-sided two-proportion z-test:

| Simulation | Design | Observed |
|---|---|---|
| Type I error via A/A | 1,000 null simulations, alpha = 5% | 4.40% significant |
| Empirical power via A/B | 1,000 simulations with pA = 30%, pB = 31.5% | 81.30% detected |
| Mean estimated treatment effect | True difference = +1.5 pp | +1.4939 pp |

These outcomes are consistent with nominal Type I error and the target 80% power, within Monte Carlo variability. The power analysis evaluates the *planned +1.5 pp effect*, not the observed +3.1841 pp estimate.

## Interpretation and limitations

1. **Statistical versus business significance.** The conversion difference is statistically significant and sizable in the synthetic sample, but no actual revenue or margin impact has been measured.
2. **Guardrail uncertainty.** The confidence interval allows an increase in cancellations as large as approximately +0.263 pp. It would be incorrect to say that guest checkout is proven safe.
3. **Synthetic treatment effect.** The data generator sets different payment probabilities for A and B. The observed treatment difference illustrates sampling variability; it is not causal evidence from a production experiment.
4. **Outcome definition.** The cancellation metric uses unique users with a cancellation event within seven days of checkout entry, rather than cancellations divided by completed payments.
5. **Testing limitations.** A/A simulations use independent binomial draws and do not validate real-world tracking, interference, missingness, or assignment infrastructure. SRM was guaranteed by construction.
6. **Pre-registration.** Any operational guardrail threshold and stopping rules should be specified prior to observing treatment outcomes in a real experiment.

## Recommended next steps for a real experiment

1. Define a cancellation non-inferiority margin and power the study accordingly.
2. Validate assignment integrity, exposure logging, payment-event deduplication and observation-window completeness.
3. Measure revenue per randomized user, refunds, gross profit and operational costs.
4. Establish a pre-registered decision rule incorporating primary and guardrail metrics.
5. Only then determine whether to ship, iterate or stop.

## Reproducibility

The exercise uses Python, NumPy, pandas, SciPy, statsmodels and DuckDB. The analysis notebook and SQL source files will be added separately. Results above are taken from the recorded notebook outputs shared during the project; the full notebook was not uploaded and has not been independently executed as part of creating this report.
