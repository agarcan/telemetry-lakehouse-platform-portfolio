# Industrial Telemetry Lakehouse Platform

**Production-grade architectural patterns for turning noisy machine and IoT telemetry into trusted, governed, and cost-aware analytical data on Azure Databricks.**

Industrial and connected systems are becoming continuously observable. Machines, vehicles, energy assets, logistics fleets, agricultural equipment, and smart infrastructure all emit telemetry that must be processed reliably before it can support operational or analytical decisions.

This portfolio project presents a reference blueprint for transforming raw telemetry signals into high-value analytical data: aggregated, governed, observable, and ready to support analytics, decision-making, and advanced ML or automation use cases.

By design, the platform must be cost-aware, resilient to defective source data, structured for end-to-end governance, and observable enough to detect failures, bottlenecks, and improvement opportunities.

These foundations are especially relevant in the German and EU market, where data platforms are evaluated through a stricter lens across domains such as:

- Industry 4.0
- Predictive maintenance
- Smart energy
- Logistics and fleet monitoring
- Cybersecurity
- Healthcare and medical devices
- Automotive telemetry
- Precision agriculture
- Smart infrastructure and cities
- Industrial IoT

This repository gives an overview of the platform architecture, key engineering decisions, scaling results, and hardening boundary. The private implementation repository is available on request for technical review, interview discussion, or architecture walkthrough.

![Continuous Telemetry Lakehouse Platform architecture](assets/architecture.jpg)

---

## Contents

- [Project at a Glance](#project-at-a-glance)
- [Three Engineering Pillars](#three-engineering-pillars)
- [Cost-Aware Scaling Results](#cost-aware-scaling-results)
- [Architecture Highlights](#architecture-highlights)
- [German and EU Market Alignment](#german-and-eu-market-alignment)
- [Technology Stack](#technology-stack)
- [Production-Grade Patterns and Hardening Boundary](#production-grade-patterns-and-hardening-boundary)
- [Repository Access](#repository-access)
- [Supporting Documentation](#supporting-documentation)
- [Availability](#availability)

---

## Project at a Glance

The platform follows a medallion lakehouse pattern on **Azure Databricks** using **Serverless Databricks Workflows**.

It simulates machine telemetry, lands raw data in cloud storage, ingests it through Bronze, validates it at the Silver trust boundary, quarantines invalid records, and incrementally maintains Gold analytical aggregates using Delta Change Data Feed.

```text
Synthetic telemetry
        ↓
Raw cloud storage
        ↓
Bronze ingestion
        ↓
Silver validation ──→ Quarantine
        ↓
Gold incremental aggregates
        ↓
Observability and cost attribution
```

The project is not limited to a happy-path ingestion flow. The synthetic telemetry generator supports scenarios such as:

- clean telemetry batches
- malformed or incomplete records
- type mismatches and out-of-range sensor values
- duplicate event IDs
- schema changes and rescued data
- late-arriving telemetry
- statistical drift
- hot-asset skew
- larger scaling batches for runtime and DBU analysis

These scenarios make it possible to evaluate how the platform behaves under imperfect input conditions, not only under ideal assumptions.

For a deeper architecture overview, see the [Architecture Summary](docs/architecture_summary.md). For implementation trade-offs, see the [Engineering Decisions](docs/engineering_decisions.md).

---

## Three Engineering Pillars

| Pillar | What the platform demonstrates |
|---|---|
| **Reliability** | Bronze permissive ingestion, Silver validation, quarantine containment, deduplication, malformed-data isolation, and Gold output sanity checks |
| **Scale and Cost Awareness** | Serverless Databricks Workflows, Delta Change Data Feed, impacted-key recomputation, system-table DBU attribution, scaling experiments, and batch-size efficiency analysis |
| **Governance and Delivery Discipline** | Unity Catalog managed tables, external locations, storage credentials, Terraform infrastructure, Databricks Asset Bundles, GitHub Actions CI/CD, and a summary of architecture decision records (ADRs) |

These pillars shape the project: reliability defines how untrusted input is contained, scale and cost awareness define how processing behavior is measured, and governance and delivery discipline define how the platform is structured for controlled, reviewable, and repeatable delivery.

Related documentation: [Architecture Summary](docs/architecture_summary.md), [Scaling Summary](docs/scaling_summary.md), [Engineering Decisions](docs/engineering_decisions.md), and [Hardening Boundary](docs/hardening_boundary.md).

---

## Cost-Aware Scaling Results

Telemetry platforms must process data correctly, but they also need predictable cost behavior as data volume grows.

Consequently, scaling experiments were carried out where the same platform workflow was executed against increasingly large synthetic telemetry batches to measure:

- workflow runtime
- DBU consumption
- DBUs per million rows
- the effect of fixed serverless and orchestration overhead at different batch sizes

Each experiment run used a controlled generated input size: 10K, 100K, 1M, and 10M rows. In these runs, varying the number of raw input files did not show a clear effect on the measured scaling pattern.

Before each scaling run, the relevant platform tables and streaming checkpoints were reset so that each scenario started from a comparable clean state.

Runtime was derived from Lakeflow job run timeline records, while DBU consumption was derived from Databricks billing usage records. Individual experiments were identified using a workflow-level `run_label` parameter, which made it possible to attribute Databricks system-table runtime and billing records back to the corresponding experiment.

### Results

| Rows | Runtime | DBUs | DBUs / 1M rows |
|---:|---:|---:|---:|
| 10K | ~3.0 min | ~0.813 | ~81.3 |
| 100K | ~3.2 min | ~0.828 | ~8.28 |
| 1M | ~3.55 min | ~1.062 | ~1.06 |
| 10M | ~5.58 min | ~1.826 | ~0.183 |

Across the tested range, data volume increases by three orders of magnitude while workflow runtime increases by less than 2x.

DBUs per million rows decrease from **~81.3 to ~0.183**, showing that larger batches amortize fixed serverless and orchestration overhead much more efficiently.

![Scaling analysis: workflow runtime and DBU efficiency by data volume](assets/plots/presentation_cost_efficiency_plot.png)

The main takeaway is that small telemetry batches are dominated by fixed platform overhead, while larger batches achieve substantially better per-row compute efficiency.

This is a portfolio-scale cost and performance analysis, not a universal Databricks benchmark. The detailed methodology, metric definitions, caveats, and interpretation are documented in the [Scaling Summary](docs/scaling_summary.md).


---

## Architecture Highlights

The architecture diagram above shows the end-to-end platform flow. This section summarizes the main responsibilities of each layer.

For the complete architecture overview, see the [Architecture Summary](docs/architecture_summary.md).

### Bronze: preserve first, interpret later

Bronze ingests raw telemetry incrementally and permissively using Databricks Auto Loader.

Its role is to preserve incoming records, ingestion metadata, and source context before making strict assumptions about analytical validity. Metadata columns such as `_source_file` help trace records back to their landing files, while rescued-data handling, such as `_rescued_data`, keeps unexpected or schema-drifted fields available for later inspection instead of losing them during ingestion.

This makes Bronze a robust landing layer: it captures what arrived, where it came from, and what could not yet be cleanly interpreted.

### Silver: establish the trust boundary

Silver is where telemetry becomes trusted analytical input.

Records are validated, standardized, and deduplicated. Invalid or suspicious records are routed to quarantine instead of being silently dropped or allowed into downstream aggregates.

This protects analytical outputs and improves operational resilience by preventing source defects from propagating into curated tables or causing downstream processing failures. Quarantine also preserves a traceable record of rejected or suspicious telemetry, which supports auditability, diagnostics, and future remediation workflows.

### Gold: recompute only what changed

Gold uses Delta Change Data Feed from trusted Silver tables to identify impacted aggregation keys.

For those keys, Gold recomputes aggregates from the current Silver state rather than simply aggregating the incoming change rows.

This supports inserts, updates, deletes, grouping-key changes, and idempotent incremental maintenance.

Idempotency matters because the same change range can be replayed without creating duplicate or inconsistent Gold outputs. That makes recovery, correction workflows, and operational reruns safer.

A simplified view of the Gold recomputation pattern:

```text
Silver changes detected by CDF
        ↓
Find impacted asset/time aggregation keys
        ↓
Re-read current trusted Silver records for those keys
        ↓
Recompute Gold aggregates
        ↓
Merge corrected results into Gold tables
```

The design trade-off behind this pattern is discussed in the [Engineering Decisions](docs/engineering_decisions.md), especially the choice to recompute Gold from trusted Silver state instead of applying CDF deltas directly to aggregates.

### Gold quality checks: validate the outputs too

Input validation is not enough. Transformation logic can also introduce defects.

Gold sanity checks look for issues such as duplicate aggregate keys, impossible count relationships, or ratio metrics outside expected bounds. The results are persisted through the observability layer.

### Observability: make platform behavior reviewable

Observability turns pipeline execution from a black box into something that can be reviewed, debugged, and improved.

The observability layer captures platform-specific run metrics, including:

- Silver-to-Gold run status
- runtime
- CDF version bounds
- impacted-key counts
- recomputation impact density
- event-lag and SLA indicators
- Gold quality-check results
- Gold table storage snapshots

Making this operational data available helps reviewers and operators understand whether the platform is healthy, which change ranges were processed, how much data was recomputed, whether freshness expectations were breached, and where cost or reliability improvements may be needed.

Databricks system tables complement these custom metrics with workflow-level runtime and DBU attribution.

The observability scope and its current boundaries are described in more detail in the [Architecture Summary](docs/architecture_summary.md), [Scaling Summary](docs/scaling_summary.md), and [Hardening Boundary](docs/hardening_boundary.md).

---

## German and EU Market Alignment

This project is aligned with data-platform concerns commonly relevant in the German and EU industrial, infrastructure, and regulated-market context.

| Market concern | Platform-oriented response |
|---|---|
| Data sovereignty, residency, and governance | Unity Catalog, managed Delta tables, external locations, storage credentials, explicit storage boundaries, and deployment alignment with approved Azure regions |
| Auditability | Quarantine retention, documented decisions, setup documentation, workflow metrics, CDF version bounds, and quality-result tables |
| Operational resilience | Malformed-data containment, Silver trust boundary, Gold output sanity checks, failed-run metrics, and controlled reprocessing design |
| Cost predictability | Databricks system-table DBU attribution, run-label-based experiment tracking, and scaling analysis |
| Operational accountability | Run metrics, quality results, CDF version bounds, and documented design decisions for troubleshooting and review |
| Industrial scalability | Batch-size and serverless cost-efficiency analysis over increasing telemetry volumes |

The project intentionally stops short of claiming full production security or compliance certification. Enterprise hardening topics are documented separately as future production-scope concerns.

See the [Hardening Boundary](docs/hardening_boundary.md) for the detailed boundary between implemented portfolio scope and future enterprise hardening topics.

---

## Technology Stack

| Area | Technology |
|---|---|
| Cloud | Azure |
| Data platform | Azure Databricks with Serverless Workflows |
| Storage | ADLS Gen2 |
| Lakehouse format | Delta Lake |
| Governance | Unity Catalog |
| Ingestion | Databricks Auto Loader |
| Processing | PySpark / Databricks Workflows |
| Incrementality | Delta Change Data Feed |
| Table optimization | Liquid clustering, predictive optimization where available |
| Deployment | Databricks Asset Bundles |
| Infrastructure | Terraform |
| CI/CD | GitHub Actions |
| Testing | pytest |
| Experiment analysis | Databricks system tables, Python, matplotlib |

---

## Production-Grade Patterns and Hardening Boundary

This project demonstrates **production-grade architectural patterns** for telemetry lakehouse engineering.

It does not claim to be a fully production-hardened enterprise deployment.

The implementation focuses on:

- medallion lakehouse architecture
- data-quality enforcement
- quarantine isolation
- incremental Bronze-to-Silver processing
- CDF-driven Gold recomputation
- Gold output sanity checks
- Silver-to-Gold operational observability
- Databricks system-table cost attribution
- Unity Catalog governance patterns
- CI/CD validation
- infrastructure-as-code and bundle-based deployment patterns

Enterprise topics such as private networking, full IAM design, enterprise secrets management, incident response, automated alerting, compliance validation, disaster recovery automation, and real-time device streaming are intentionally documented as outside the current portfolio implementation.

This boundary is intentional: the project focuses on demonstrating the data-platform mechanics that are most relevant for portfolio review while avoiding claims of full enterprise production readiness.

See the [Hardening Boundary](docs/hardening_boundary.md) for the detailed boundary between implemented portfolio scope and future enterprise hardening topics.

---

## Repository Access

This public repository is intended for initial portfolio review.

The private implementation repository contains the full project implementation, including Databricks workflows, PySpark modules, Unity Catalog setup scripts, Terraform configuration, architecture decision records, experiment code, tests, and deployment configuration.

Access can be provided on request for:

- technical interview discussion
- architecture walkthroughs
- freelance or consulting evaluation
- data engineering and platform engineering review

To request access, please connect and send a message via LinkedIn:

**[Request Access via LinkedIn](https://shorturl.at/5IBVy)**

See the [Access Note](docs/access_note.md) for the public/private repository split and review model.

---

## Supporting Documentation

| Document | Purpose |
|---|---|
| [Access Note](docs/access_note.md) | Explains the public/private repository split, access-on-request model, and suggested review path |
| [Architecture Summary](docs/architecture_summary.md) | Describes the medallion architecture, data flow, layer responsibilities, governance model, deployment model, and design boundaries |
| [Scaling Summary](docs/scaling_summary.md) | Documents the scaling methodology, runtime and DBU results, metric definitions, interpretation, and caveats |
| [Engineering Decisions](docs/engineering_decisions.md) | Summarizes selected engineering decisions, alternatives considered, and trade-offs behind the implementation |
| [Hardening Boundary](docs/hardening_boundary.md) | Distinguishes production-grade patterns demonstrated in the portfolio from future enterprise hardening topics |

---

## Availability

Available for data engineering, platform engineering, analytics engineering, and data-platform consulting opportunities.
