# SRE reliability pipeline

[![Reliability tests](https://github.com/MichealBreedlove/sre-reliability-pipeline/actions/workflows/reliability.yml/badge.svg?branch=main)](https://github.com/MichealBreedlove/sre-reliability-pipeline/actions/workflows/reliability.yml)

**Should a scheduled VM restart go ahead while the API is dropping requests?** I built this Python project for my four-node homelab to make that decision explicit. It evaluates service measurements, recommends whether an action can proceed and keeps an incident record across runs.

[Follow the recovery test](tests/test_integration.py#L178) · [Inspect the decision rules](scripts/slo/slo_gate.py) · [Read the lab case study](https://www.michealbreedlove.com/case-study-sre-pipeline.html)

## Reproduce the decision

The integration test uses synthetic data, a temporary incident file and no live infrastructure. The runner evaluates proposed actions without executing them.

| Stage | Input | Expected behavior |
| --- | --- | --- |
| Baseline | 3,598 of 3,600 API requests succeed | Allow the restart. No incident opens. |
| Degradation | 3,480 of 3,600 requests succeed | Block the restart, allow health checks and open one incident. |
| Runner restart | Reload the incident file and repeat the degraded inputs | Keep the restart blocked and avoid a duplicate incident. |
| Recovery | Restore the baseline readings | Allow the restart again. The incident stays open for review until explicitly resolved and closed. |

Run these commands from the repository root with Python 3.11, 3.12 or 3.13 in a virtual environment.

```bash
python -m pip install -r requirements.txt
python -m pytest tests/test_integration.py::test_recovery_after_runner_restart -v
python -m pytest tests/ -q
```

[GitHub Actions](.github/workflows/reliability.yml) runs the full suite on pull requests to `main` and on pushes to `main`. The linked run history gives the test results for each revision.

## How the pipeline works

1. [Evaluate the readings](scripts/slo/slo_eval.py). The [catalog](config/slo_catalog.json) contains six objectives across five windows from one hour to 30 days. A complete input set produces 30 evaluations.
2. [Check the error budget](scripts/slo/burn_rate.py). The evaluator estimates how far a reading misses its target. The calculator compares the resulting budget consumption with a window-specific allowance.
3. [Decide which actions can proceed](scripts/slo/slo_gate.py). Read-only health checks stay available even when the gate blocks higher-risk changes.
4. [Track the incident](scripts/incident/incident_manager.py). The [runner](scripts/slo/slo_runner.py) opens an incident on a critical alert unless one is already open for that objective. A reviewer can record the cause and follow-up work for the [postmortem](scripts/incident/incident_render.py).

## What the results mean

The test inputs are synthetic. The lab model uses capped target shortfalls as an approximation of budget consumption. Missing service readings are skipped, so a pass count only covers the readings supplied.

The [February lab incident](https://www.michealbreedlove.com/case-study-sre-pipeline.html) took 13 minutes from opening to closure. That figure describes one inference slowdown. The summary-report test separately averages two fictional durations of 10 and 16 minutes. The suite measures software behavior and provides no estimate of live false-positive rates.

[Operations runbook](docs/runbook.md) · [Lab architecture](https://www.michealbreedlove.com/ai-cluster.html) · [Portfolio](https://www.michealbreedlove.com/)
