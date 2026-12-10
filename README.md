# Drift Sentinel

Twenty-four stationary trajectories produced no alert openings in the saved run. Their approximate 95% interval still reaches 0.138, so a small experiment with no alerts does not establish zero false-alert risk.

The same experiment detected all 24 feature-mean shifts and all 24 classification-loss increases, with median delays of 255 and 270 request indices. The two are separate signals. A changed input mean says something about incoming data, while worse predictions only show up once outcomes are joined.

## Reproduce the measurements

```bash
python -m pip install -e .
python -m drift_sentinel evaluate --output artifacts/evaluation.json
python -m drift_sentinel demo --output artifacts/demo.json --metrics-output artifacts/metrics.prom
python -m drift_sentinel metrics --output artifacts/metrics.prom
```

The [trajectory record](measurements/evaluation.json) keeps the seeds, sample counts, stream fingerprints, censoring and per-scenario results. Each trajectory has 2,048 predictions, independent historical calibration and labels delayed by 0 to 31 indices. The thresholds were not tuned on those evaluation seeds. The [change-trajectory notes](analysis/change-trajectories.md) give the full setup and limits.

## Joining predictions and delayed labels

```python
from drift_sentinel import Label, Monitor, Prediction
from drift_sentinel.experiments import baseline

# The helper creates a fictional historical cohort. For your own data,
# use calibrate(historical_predictions, historical_labels).
monitor = Monitor(baseline(seed=100017))
monitor.label(Label("request-1", observed_label=1), at=0)
monitor.prediction(Prediction("request-1", 1, 0.45, "a", predicted_label=0))
print(monitor.snapshot()["joined"])  # 1
print(monitor.prometheus())
```

A label can arrive before or after its prediction. The request ID links the two, and the join computes classification error once. An unlabeled prediction contributes its feature value, but the monitor does not guess a quality result for it. Identical duplicates are idempotent. A conflicting duplicate, or running out of pending-state capacity, raises an error.

```mermaid
flowchart TD
    B[Independent historical cohort] --> R[Segment reference means and counts]
    P[Prediction and scalar feature] --> F[Two-sided feature-mean channel]
    P --> J[Request-ID join]
    L[Delayed observed class] --> J
    J --> Q[One-sided classification-loss channel]
    R --> F
    R --> Q
    F --> T[Next alpha-spending look]
    Q --> T
    T --> A[Open resolve cooldown]
    A --> O[JSON state and Prometheus text]
```

## How alerts work and their limits

Each metric/segment gets a fixed part of the monitoring epoch's alpha budget. Look `j` spends that part times `6/(pi² j²)`. The two-sample boundary accounts for uncertainty in the finite historical reference. An alert opens only after consecutive positive looks, resolves inside a narrower exit band, and then enters cooldown. None of those transitions resets the spending clock.

The false-opening bound assumes independent stationary bounded observations, an independent historical cohort, and noninformative label arrival. The bound is unconditional over reference and future sampling, and it does not hold conditionally for every realized reference. If missing labels are informative, observed quality represents a different population.

This monitor tracks mean shifts, so a variance change with the same mean may go undetected. It also keeps its state in memory. A fresh instance starts another epoch, so repeated restarts need a higher-level error budget. The demo's global quality alert opens at index 400 and resolves at 718; segment recovery can take longer.

## Work on the monitor

Needs Python 3.11 or newer. The runtime has no external dependencies.

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
python tools/check_monitor.py --require-lint --wheel
```

The 14 tests include 54 independently enumerated small-sample null checks. They also cover alpha-budget summability, delayed joins, hysteresis/cooldown and finite values in the text exports.

- `src/drift_sentinel/monitor.py` contains the joins, channels and alert state.
- `monitoring/default.json` records the default settings.
- `measurements/` holds JSON and Prometheus output from executed runs.
- [Spending and delay](analysis/spending-and-delay.md) states the statistical assumptions and derives the spending schedule and alert boundaries.
- [Observation path](analysis/observation-path.md) and [null/lifecycle checks](analysis/null-and-lifecycle-checks.md) describe the state transitions and the tests.
