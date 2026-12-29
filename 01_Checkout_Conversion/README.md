# Checkout Conversion A/B Test

**Status:** In development  
**Domain:** E-commerce · Product Analytics · Experimentation  
**Tools:** Python, pandas, NumPy, SciPy, statsmodels, SQL (DuckDB), Jupyter

## Business problem

An e-commerce platform currently requires account registration before checkout. This step may discourage customers from completing a purchase. The product team proposes allowing guest checkout and wants to measure whether this change improves paid-order conversion without an unacceptable increase in cancellations.

## Experiment design

| Setting | Specification |
|---|---|
| Control (A) | Mandatory registration before checkout |
| Treatment (B) | Checkout without mandatory registration |
| Randomization unit | User |
| Traffic allocation | 50% / 50% |
| Analysis population | All users randomized at checkout entry (intent-to-treat) |
| Primary metric window | Payment completed within 24 hours of checkout entry |
| Guardrail window | Cancellation within 7 days |
| Alpha | 0.05 (two-sided) |
| Target power | 0.80 |
| Baseline conversion | 30% (assumption) |
| Minimum detectable effect | +1.5 percentage points (+5% relative) |
| Planned sample | 14,855 users per group; 29,710 total |

All conversion assumptions and sample-size targets are **synthetic planning parameters**, not observations from a real business. The sample size was computed using Cohen's h and `statsmodels.stats.power.NormalIndPower`.

### Hypotheses

- **Null (H0):** The payment conversion rates are equal, `p_B - p_A = 0`.
- **Alternative (H1):** The payment conversion rates differ, `p_B - p_A != 0`.

A statistically significant increase in the treatment group is relevant only if cancellation behavior also satisfies a **predefined** guardrail threshold. That threshold will be selected before examining simulated treatment outcomes.

## Metrics

- **Primary — 24-hour payment conversion:** Unique randomized checkout users with at least one successful payment within 24 hours / all randomized checkout users.
- **Guardrail — 7-day user cancellation incidence:** Unique randomized checkout users with at least one cancellation within 7 days / all randomized checkout users.
- **Secondary — revenue per randomized user:** Paid revenue per user, accounting for refunds when available.
- **Secondary — time to payment:** Elapsed time between checkout entry and successful payment.
- **Diagnostics:** Sample ratio mismatch (SRM), missing events, duplicates, group assignment integrity and exposure tracking.

Metrics will be calculated at the **user** level; multiple sessions or orders must not duplicate a user in the denominator.

## Data

The project will generate reproducible **synthetic** checkout event logs, including:

- `users`: user ID, experiment assignment, assignment timestamp, device, traffic source, returning-user flag.
- `events`: event ID, user ID, event type, event timestamp, order ID and amount (when applicable).

Events may include `checkout_started`, `payment_completed` and `order_cancelled`. Payment and cancellation windows will be anchored to checkout entry. The event generator should allow realistic random variation instead of forcing exactly the expected number of conversions.

## Planned analysis

1. Validate experiment assignment and perform SRM diagnostics.
2. Run repeated A/A simulations to verify false-positive behavior.
3. Generate user-level and event-level checkout data with a fixed random seed.
4. Calculate metrics in SQL and independently verify them in Python.
5. Estimate the difference in conversion rates, a confidence interval and a two-sided hypothesis test.
6. Evaluate guardrails and segment-level robustness without post-hoc cherry-picking.
7. Translate the statistical results into a product decision: ship, iterate or stop.

## Repository layout (planned)

```text
01_Checkout_Conversion/
├── README.md
├── checkout_ab_test.ipynb       # To be added
├── src/
│   └── generate_data.py         # To be added
├── sql/
│   └── metrics.sql              # To be added
├── figures/                     # To be added
└── business_report.md           # To be added
```

## Current progress

- [x] Define the checkout business problem and experiment variants.
- [x] Specify core metrics, null hypothesis, baseline, MDE, alpha and power.
- [x] Calculate initial sample size: 14,855 per group.
- [ ] Generate synthetic user and event data.
- [ ] Validate randomization and run A/A checks.
- [ ] Implement SQL metrics and statistical analysis.
- [ ] Produce graphs, results and the final product recommendation.

## Limitations

This is an educational portfolio project based on simulated data. A randomized simulation can demonstrate experimental methodology but cannot establish a real-world effect of guest checkout. Conclusions will be conditional on the assumptions of the data-generating process, and no treatment effect will be claimed until the analysis is completed.
