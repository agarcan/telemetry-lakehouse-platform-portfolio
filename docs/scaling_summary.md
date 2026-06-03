# Scaling Summary

This document summarizes the scaling and cost-efficiency findings from the Telemetry Lakehouse Platform experiments.

The goal is to show how the platform behaves as telemetry batch size increases, and how Databricks system tables can be used to reason about runtime and DBU efficiency.

---

## Purpose

Telemetry platforms must process growing data volumes without losing visibility into cost behavior.

This experiment evaluates how the platform scales across increasing telemetry batch sizes using Serverless Databricks Workflows.

The analysis focuses on:

- workflow runtime
- DBU consumption
- DBUs per million rows
- cost-efficiency changes as batch size increases
- implications for batch size and processing-frequency trade-offs

The results are intended as a portfolio-scale cost and performance analysis, not as a universal benchmark.

---

## Methodology

Synthetic telemetry batches were generated at increasing row volumes and processed through the platform workflow.

Before each scaling run, platform tables and streaming checkpoints were reset. This ensured that each row-volume scenario started from a comparable clean state, so the measured runtime and DBU consumption reflected processing the intended batch size rather than accumulated state, previous incremental progress, or checkpoint history.

The tested row volumes were:

```text
10K
100K
1M
10M
```

Each run used a workflow-level `run_label` parameter so that runtime and DBU usage could be attributed to a specific experiment.

The scaling labels followed a pattern such as:

```text
exp_18_05_scale_rows_10k
exp_18_05_scale_rows_100k
exp_18_05_scale_rows_1m
exp_18_05_scale_rows_10m
```

Runtime and cost metrics were derived from Databricks system tables:

```text
system.lakeflow.job_run_timeline
system.billing.usage
```

Only successful workflow runs were included in the analysis.

Runtime was computed from the Lakeflow job run timeline using the difference between the earliest `period_start_time` and the latest `period_end_time` for each run.

DBU consumption was computed from billing usage records where:

```text
usage_unit = 'DBU'
```

Runtime records and billing records were joined using the workflow run identifier:

```text
system.lakeflow.job_run_timeline.run_id
=
system.billing.usage.usage_metadata.job_run_id
```

Row counts were inferred from the controlled experiment run label. Results were grouped by `run_label`, so each row-volume scenario was summarized independently.

The normalized cost-efficiency metric was calculated as:

```text
DBUs per million rows = average DBUs per run / (rows generated / 1,000,000)
```

The row count represents the controlled generated input size encoded in the experiment label. It was not independently recomputed from output tables during the system-table cost rollup.

---

## Results

| Rows | Runtime | DBUs | DBUs / 1M rows |
|---:|---:|---:|---:|
| 10K | ~3.0 min | ~0.813 | ~81.3 |
| 100K | ~3.2 min | ~0.828 | ~8.28 |
| 1M | ~3.55 min | ~1.062 | ~1.06 |
| 10M | ~5.58 min | ~1.826 | ~0.183 |

![Scaling analysis: workflow runtime and DBU efficiency by data volume](../assets/plots/presentation_cost_efficiency_plot.png)

---

## Metric Definitions

| Metric | Definition |
|---|---|
| Workflow runtime | Difference between workflow start and end time from Lakeflow system tables |
| Total DBUs | Sum of DBU usage records attributed to the workflow run |
| Average DBUs per run | Average DBU usage across runs with the same experiment label |
| Rows generated | Controlled generated input size inferred from the scaling run label |
| Rows per DBU | Rows generated divided by average DBUs per run |
| DBUs / 1M rows | Average DBUs per run normalized by generated row volume |

---

## Main Finding

Across the tested range, data volume increases by three orders of magnitude, from **10K** to **10M** rows.

Runtime increases by less than **2x**, from approximately **3.0 minutes** to **5.6 minutes**.

At the same time, DBUs per million rows decrease from approximately **81.3** to **0.183**, representing a **>400x improvement in per-row compute efficiency**.

This shows that larger batches amortize fixed serverless and orchestration overhead much more effectively than small batches.

---

## Interpretation

The scaling pattern suggests that fixed workflow overhead dominates small runs.

For small telemetry batches, startup, orchestration, scheduling, and workflow execution overhead represent a large share of total DBU consumption.

As batch size increases, that fixed overhead is spread over more rows, improving DBU efficiency dramatically.

This result is especially relevant when evaluating:

- batch size
- processing frequency
- batch-versus-real-time trade-offs
- cost predictability
- serverless workflow economics

The result does not mean that larger batches are always better. Smaller batches may still be required when latency, freshness, or operational responsiveness are more important than per-row cost efficiency.

The key point is that the platform makes this trade-off visible and measurable.

---

## Cost-Efficiency View

The most important metric in this analysis is:

```text
DBUs / 1M rows
```

This normalizes compute consumption by generated data volume and makes different batch sizes comparable.

| Rows | DBUs / 1M rows | Interpretation |
|---:|---:|---|
| 10K | ~81.3 | Very high per-row cost because fixed overhead dominates |
| 100K | ~8.28 | Significant improvement as overhead is amortized |
| 1M | ~1.06 | Strong efficiency improvement at medium scale |
| 10M | ~0.183 | Best observed efficiency in the tested range |

The dramatic decrease in DBUs per million rows shows that cost efficiency improves substantially as workload size grows.

---

## Why System Tables Matter

Databricks system tables provide a reliable way to analyze workflow execution and billing behavior without building a custom experiment registry.

In this project, workflow parameters carry a run label, and system tables provide:

- workflow execution records
- runtime information
- job run identifiers
- billing usage
- DBU consumption

This allows experiments to be attributed after execution using platform-native metadata.

The approach supports cost-aware engineering because runtime and DBU behavior can be analyzed from actual workflow runs rather than estimated manually. DBU attribution is retrospective because billing usage records may appear with delay.

---

## Engineering Implications

The scaling results support several engineering conclusions:

| Observation | Implication |
|---|---|
| Small runs have high DBUs per million rows | Fixed serverless and orchestration overhead dominates small workloads |
| Runtime grows slowly relative to data volume | The platform handles larger batches efficiently in the tested range |
| DBU efficiency improves dramatically with larger batches | Batch size is an important cost lever |
| System tables provide run-level attribution | Runtime and retrospective cost analysis can be integrated into platform review and operational reporting |
| Results are workload-specific | Measurements should be repeated when logic, data shape, or execution model changes |

---

## Boundaries and Caveats

These results are specific to the tested workflow, dataset shape, cloud environment, and execution model.

They should not be interpreted as a general Databricks benchmark.

Important boundaries:

- The experiment uses generated telemetry data.
- Telemetry files are manually landed in ADLS raw storage.
- Tables and streaming checkpoints were reset between scaling runs to keep comparisons consistent across row volumes.
- The workflow runs on Serverless Databricks Workflows.
- Only successful workflow runs were included in the scaling rollup.
- Results may differ with different cluster types, regions, table sizes, data skew, query logic, or concurrent workloads.
- The analysis focuses on batch-style lakehouse processing, not true real-time device streaming.
- Cost attribution uses Databricks system tables rather than custom billing instrumentation.
- Billing system tables can update with a delay, sometimes several hours, so DBU and cost attribution should be treated as retrospective analysis rather than real-time cost monitoring.
- Row counts represent the controlled generated input size encoded in the experiment label; stricter benchmarking could add independent row-count reconciliation across raw input, Bronze, Silver, quarantine, and Gold outputs.
- DBU efficiency metrics are based on average DBUs per run for each experiment label.

---

## Summary

The scaling experiment demonstrates that the platform can process significantly larger telemetry batches with modest runtime growth and dramatically improved per-row DBU efficiency.

The key result is:

```text
10K → 10M rows
runtime: ~3.0 → ~5.6 minutes
DBUs / 1M rows: ~81.3 → ~0.183, based on average DBUs per run
per-row compute efficiency: >400x improvement
```

This makes the project more than a functional lakehouse demo: it demonstrates awareness of cloud cost behavior, serverless workflow economics, and batch-size trade-offs in telemetry data engineering.