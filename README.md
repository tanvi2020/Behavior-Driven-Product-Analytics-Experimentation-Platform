# Product Analytics & A/B Experimentation Platform

**Python · Pandas · NumPy · SciPy · Streamlit · GitHub Actions**

A portfolio project for evaluating product changes using **synthetic user-event data**. It combines event validation, product metrics, a two-group experiment analysis, statistical uncertainty, experiment-health checks, and decision support.

**Core question:** If treatment conversion increases, is that difference meaningful—and is the experiment reliable enough to interpret?

> **Scope:** This is a simulated, batch-oriented product analytics project, **not** an experiment run with real customers or a production-deployed experimentation service.

## What the project implements

| Component | Implementation |
| --- | --- |
| Behavioral events | Synthetic events for `app_open`, `search`, `click`, `add_to_cart`, and `purchase` |
| Data validation | Required fields and values, unique event IDs, permitted event names/groups, event ordering, and purchase/cart checks |
| Product analytics | User/session/event counts, search-to-click ratio, user conversion, revenue, average order value, session-based funnel summaries, and segment summaries |
| A/B analysis | User-level conversion by control/treatment, absolute and relative treatment lift |
| Statistical inference | Two-sided pooled two-proportion z-test and an approximate normal 95% confidence interval for absolute lift |
| Experiment health | Sample-ratio mismatch (chi-square), missing assignments, users appearing in both groups |
| Guardrails | Control/treatment click-to-search ratio and average order value, with configurable relative-decline checks |
| Decision support | Rule-based interpretation incorporating experiment-health flags, guardrails, significance, and direction of lift |
| Diagnostics and insights | EDA scripts and rule-based insight generation from processed data |
| User interface | Streamlit dashboard in `src/dashboard/app.py`, reading generated CSV outputs |
| Automation | Local sequential pipeline with fail-fast subprocess execution; GitHub Actions workflow running that pipeline |

All features above describe code present in the repository; **they do not imply production validation**.

## Architecture

```text
Synthetic event generation
          |
          v
Raw-event validation
          |
          v
Product metrics + funnel + segment summaries
          |
          v
Metrics validation
          |
          v
User-level A/B experiment analysis
  | conversion and treatment lift
  | z-test and confidence interval
  | SRM and assignment validation
  | CTR / AOV guardrails
          |
          v
Experiment-output validation
          |
          v
EDA diagnostics + validation
          |
          v
Rule-based insights + validation
          |
          v
CSV artifacts under data/processed/
          |
          +--> Streamlit dashboard
```

The pipeline is coordinated by `src/pipeline/run_pipeline.py`. It stops on a failed subprocess/validation step. The dashboard reads generated outputs; it does not compute experiment metrics itself.

## Experimentation methodology

**Unit of analysis.** A user is treated as converted if the user has at least one `purchase` event. The analysis aggregates event rows at `(user_id, experiment_group)` before calculating per-group conversion rates.

**Treatment effect.**
- Absolute lift = treatment conversion rate − control conversion rate (**percentage points** when formatted as a percentage).
- Relative lift = absolute lift / control conversion rate (undefined when control conversion is zero).

**Statistical test.** The code performs a two-sided *pooled* two-proportion z-test for equality of conversion probabilities. The confidence interval uses the *unpooled* normal-approximation standard error of the difference. Both are large-sample approximations and rely on valid observations and experiment assignment.

**Experiment validity.**
- The SRM check compares observed group counts with a configured expected control share (default 50%) using a chi-square goodness-of-fit test; the code flags SRM at `p < 0.01`.
- Assignment checks identify missing experiment groups and users present in both control and treatment.
- The decision function checks SRM and assignment flags before interpreting observed lift.

**Guardrails.** The implementation compares treatment and control click/search counts and average order value (total purchase-event revenue divided by distinct orders). A relative drop greater than the configured threshold (default 5%) is flagged.

**Important:** The decision labels are **rule-based guidance**, not automatic launch approvals. In particular, data-quality problems or invalid assignments can make statistical conclusions unreliable.

### Example output files

The implementation writes the following files in `data/processed/` when the corresponding stages run:

```text
core_metrics.csv
funnel_metrics.csv
experiment_metrics.csv
experiment_group_statistics.csv
experiment_summary.csv
experiment_guardrails.csv
product_insights.csv
```

It also creates segment-level metrics and diagnostics outputs. These are generated from **simulated** events; numerical results are not presented as evidence of real commercial uplift.

## Run locally

**Prerequisites:** Python 3.11 and an environment able to install dependencies from `requirements.txt`.

```bash
git clone https://github.com/tanvi2020/Behavior-Driven-Product-Analytics-Experimentation-Platform.git
cd Behavior-Driven-Product-Analytics-Experimentation-Platform
python -m venv .venv
```

Activate the virtual environment using your operating system's normal command, then:

```bash
python -m pip install -r requirements.txt
python src/pipeline/run_pipeline.py
```

The pipeline generates synthetic events and runs validation, analytics, experimentation, diagnostics, and insights in sequence.

To inspect the dashboard after generating processed outputs:

```bash
streamlit run src/dashboard/app.py
```

To run the experiment analysis separately, **after raw events have been generated**:

```bash
python src/experimentation/experiment_analysis.py
python src/experimentation/validate_experiment.py
```

### Repository map

```text
src/
  data_generation/   # synthetic events and event validation
  analytics/         # metrics, funnel, segmentation, metrics validation
  experimentation/   # treatment effect, statistical tests, SRM, guardrails
  diagnostics/       # EDA and checks
  insights/          # rule-based product insights and checks
  dashboard/         # Streamlit interface
  config/            # shared settings
  pipeline/          # sequential local runner
data/
  raw/               # generated event data
  processed/         # generated outputs
.github/workflows/
  ci.yml             # GitHub Actions pipeline
requirements.txt
Dockerfile
```

## Known limitations and next steps

1. **Synthetic-only data.** The event generator provides controlled test data, not proof of performance on live customer behavior. Any observed uplift is illustrative.
2. **Experiment assumptions need stronger tests.** Group assignment, independence, sample sufficiency, event instrumentation, and metric definitions require careful checks before relying on inference. The current implementation does not establish causal validity on its own.
3. **Funnel interpretation.** The current funnel summarizes session counts per event type. It does not fully enforce a user's ordered, stage-by-stage journey in the metric calculation.
4. **Decision guardrails are simplified.** They use fixed relative-decline thresholds and do not themselves establish statistical significance for CTR/AOV changes. Zero-valued denominators and sparse groups merit explicit handling.
5. **Local batch scope.** This repository contains no `src/api/`, Airflow DAG, S3 storage module, or MLflow tracking implementation. Those features should not be presented as completed work for the version published here.
6. **No trained ML model.** This is a statistical experimentation and product-analytics project, not a predictive ML training pipeline.

**Priorities for further work:** strengthen tests for invalid/missing assignments and edge cases; verify metric definitions and statistical assumptions; add reproducible example runs and checks; then consider variance reduction, multiple-testing corrections, or richer experimental designs where justified.

## Why this matters

A larger treatment conversion rate alone is not enough to justify a rollout. A credible product decision requires **reliable measurement, valid assignment, appropriate statistical inference, and awareness of guardrail trade-offs**.

This repository demonstrates those ideas in a controlled learning environment and documents where the current implementation still falls short.
