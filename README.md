# Continuous Telemetry Lakehouse Platform

Production-grade architectural patterns for turning noisy machine and IoT telemetry into trusted, governed, and cost-aware analytical data on Azure Databricks.

Modern factories, energy assets, logistics networks, vehicles, farms, and connected infrastructure are becoming continuously observable. This project demonstrates how telemetry data can be ingested, validated, quarantined, aggregated, governed, and measured with explicit attention to reliability, cost visibility, and EU/German data-platform expectations.

![Continuous Telemetry Lakehouse Platform architecture](assets/architecture.jpg)

---

## Why Telemetry Platforms Matter

Continuous telemetry is becoming a core workload for modern data platforms.

Connected machines, infrastructure, vehicles, agricultural systems, and energy assets increasingly emit sensor signals that must be processed reliably and transformed into trusted operational data.

This matters especially for:

- Industry 4.0
- predictive maintenance
- smart energy
- logistics and fleet monitoring
- automotive telemetry
- precision agriculture
- smart infrastructure and cities
- industrial IoT

In these domains, operational decisions depend on telemetry that is timely, validated, governed, and cost-effective to process.

In the German and EU market, telemetry platforms are also evaluated through a stricter lens: data sovereignty, auditability, governance, cost predictability, and operational resilience are architectural concerns, not afterthoughts.

This portfolio project demonstrates the data-engineering foundations behind those requirements: governed storage, clear trust boundaries, quarantine isolation, incremental recomputation, observability, CI/CD validation, and cost-aware scaling analysis.

---

## Project at a Glance

This project implements a production-style telemetry lakehouse on Azure Databricks using **Serverless Databricks Workflows**.

It simulates machine telemetry, lands raw sensor data in cloud storage, ingests it through a medallion architecture, validates records at the Silver trust boundary, quarantines invalid data, and incrementally maintains Gold analytical aggregates using Delta Change Data Feed.

The project is not limited to a happy-path ingestion flow. The synthetic telemetry generator supports a range of realistic scenarios used to test reliability, validation behavior, and operational characterization:

- clean telemetry batches
- malformed or incomplete records
- type mismatches and out-of-range sensor values
- duplicate event IDs
- schema changes and rescued data
- late-arriving telemetry
- statistical drift
- hot-asset skew
- larger scaling batches for runtime and DBU analysis

These scenarios make it possible to demonstrate how the platform behaves under imperfect data conditions, not only under ideal input assumptions.

```text
Synthetic Telemetry Generator
        ↓
ADLS Gen2 Raw Storage
        ↓
Bronze Auto Loader Ingestion
        ↓
Silver Validation and Quarantine
        ↓
Gold CDF Incremental Aggregations
```

The platform is designed to demonstrate practical data-platform engineering rather than a minimal ingestion demo.

Full architecture decision records and detailed design documentation are available in the repository under:

```text
docs/adr/
docs/architecture.md
docs/decisions.md
```

---

## Cost-Aware Scaling Results

Scaling experiments evaluate runtime and DBU behavior across increasing row volumes.

| Rows | Runtime | DBUs | DBUs / 1M rows |
|---:|---:|---:|---:|
| 10K | ~3.0 min | ~0.813 | ~81.3 |
| 100K | ~3.2 min | ~0.828 | ~8.28 |
| 1M | ~3.55 min | ~1.062 | ~1.06 |
| 10M | ~5.58 min | ~1.826 | ~0.183 |

Across the tested range, data volume increases by three orders of magnitude, while workflow runtime increases by less than 2x. DBUs per million rows decrease dramatically, from ~81.3 to ~0.183, showing that larger batches amortize serverless and orchestration overhead.

![Scaling analysis: workflow runtime and DBU efficiency by data volume](assets/plots/presentation_cost_efficiency_plot.png)

**Main interpretation:** fixed serverless and orchestration overhead dominates small runs, while larger batches achieve vastly better economies of scale — reducing DBU consumption from **~81.3 to ~0.183 DBUs per million rows**, a **>400x improvement in per-row compute efficiency**.

---

## Three Engineering Pillars

| Pillar | Platform evidence |
|---|---|
| **Reliability** | Bronze permissive ingestion, Silver trust boundary, validation, deduplication, quarantine containment, malformed-data blast-radius reduction, Gold output sanity checks |
| **Scale and Cost Awareness** | Serverless Databricks Workflows, CDF-driven impacted-key recomputation, Silver-to-Gold observability, system-table DBU attribution, scaling experiments, batch-size efficiency analysis |
| **Governance and Delivery** | Unity Catalog managed Delta tables, external locations, storage credentials, Terraform infrastructure, Databricks Asset Bundles, GitHub Actions CI/CD, ADR documentation |

---

## Architecture Highlights

### Bronze: robust ingestion

Bronze ingests raw telemetry incrementally and permissively using Databricks Auto Loader.

Its role is to preserve incoming data and ingestion metadata without prematurely rejecting records that may require inspection.

### Silver: trust boundary

Silver validates incoming telemetry and separates trusted records from invalid or suspicious records.

Invalid records are written to quarantine rather than silently dropped or allowed into downstream aggregates.

This protects analytical outputs and improves reliability by preventing malformed input from failing the whole pipeline.

### Gold: CDF-driven incremental recomputation

Gold uses Delta Change Data Feed from trusted Silver tables to identify impacted aggregation keys.

For impacted keys, Gold recomputes aggregates from the current Silver state rather than aggregating only CDF rows.

This supports inserts, updates, deletes, grouping-key changes, and idempotent incremental maintenance.

### Gold output quality checks

Silver validation protects against invalid incoming telemetry.

Gold output sanity checks protect against transformation-logic defects, such as duplicate aggregate keys, impossible count relationships, or ratio metrics outside expected bounds.

The resulting quality records are persisted through the observability layer.

### Observability layer

The observability layer records Silver-to-Gold run status, runtime, CDF version bounds, impacted-key counts, recomputation impact density, event-lag/SLA indicators, and Gold table storage snapshots. Gold quality-check results are also persisted there, while Databricks system tables complement the custom metrics with workflow-level runtime and DBU attribution.

### Serverless-aligned table optimization

Gold table layout uses liquid clustering instead of static partitioning or Z-Ordering and, where available, predictive optimization.

This aligns the project with Unity Catalog managed tables, Serverless Databricks Workflows, and Databricks-managed optimization capabilities.

---

## German and EU Market Alignment

This project is aligned with data-platform concerns commonly relevant in the German and EU industrial and infrastructure market.

| Market requirement | Platform-oriented response |
|---|---|
| Data sovereignty and governance | Unity Catalog, managed Delta tables, external locations, explicit storage boundaries, and explicit alignment with data residency boundaries through Azure regional pinning |
| EU data residency | Architecture can be deployed with storage, workspace, managed tables, and access governance constrained to approved Azure regions |
| Auditability and documentation | Quarantine retention, ADRs, setup documentation, workflow metrics, CDF version bounds, and quality result tables |
| Operational resilience | Malformed-data containment, Silver trust boundary, Gold output sanity checks, failed-run metrics, and controlled reprocessing design |
| Cost predictability | System-table DBU attribution, run-label-based experiment tracking, and scaling analysis |
| Operational accountability | Run metrics, quality results, CDF version bounds, and documented design decisions support technical review and troubleshooting |
| Industrial scalability | Batch-size and serverless cost-efficiency analysis over increasing telemetry volumes |

The project intentionally stops short of claiming full production security or compliance certification. Private networking, sovereign-cloud deployment, enterprise secrets management, full IAM design, incident response, and formal compliance validation are documented as future enterprise-scope concerns rather than implemented portfolio features.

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

This project demonstrates production-grade architectural patterns for telemetry lakehouse engineering.

It does not claim to be a fully production-hardened enterprise deployment.

The implementation focuses on:

- medallion lakehouse architecture
- data-quality enforcement
- quarantine isolation
- incremental processing from Bronze to Silver, followed by CDF-driven Gold recomputation
- Gold output sanity checks
- Silver-to-Gold operational observability
- Databricks system-table cost attribution
- Unity Catalog governance
- CI/CD validation
- infrastructure-as-code and bundle-based deployment patterns

The following areas are intentionally outside the current portfolio implementation:

| Hardening area | Why it is out of scope here |
|---|---|
| Private networking and secure workspace isolation | Requires enterprise network design, private endpoints, firewall policy, and organization-specific cloud controls |
| Bastion or private access patterns | Depends on target enterprise access model and security operations requirements |
| Enterprise-grade secrets management | Requires integration with organization-approved vaults, rotation policies, and access workflows |
| Full identity and access management design | Requires real user groups, service principals, least-privilege matrices, and enterprise identity-provider integration |
| Environment promotion across dev, test, and production | Requires multi-environment account structure, release governance, and promotion controls |
| Production incident response workflows | Requires organizational on-call processes, alert routing, runbooks, and incident ownership |
| Automated alerting and notification workflows | Requires threshold design, escalation policies, notification channels, and operational ownership |
| Automated security scanning and compliance controls | Requires security baseline definitions, compliance tooling, and formal risk acceptance |
| Disaster recovery automation beyond documented design considerations | Requires RPO/RTO targets, backup policy, cross-region design, and failover testing |
| Snapshot-pinned consistency between CDF read and Silver reread | Left as a hardening topic to keep the implementation focused on core eventual-consistency mechanics rather than high-frequency concurrent-write isolation |
| Real-time device streaming ingestion | Out of scope because telemetry is simulated through generated files manually landed in ADLS raw; the project focuses on lakehouse ingestion, validation, quarantine, CDF recomputation, observability, and cost analysis rather than MQTT, Kafka, Event Hubs, or device-gateway integration |

This boundary is intentional. The project focuses on demonstrating the data-platform mechanics that are most relevant for portfolio review: ingestion reliability, trust boundaries, incremental recomputation, observability, deployment structure, governance, and cost attribution.

---

## Access and Review

This landing page is intended for initial portfolio review before granting access to the private implementation repository.

The full repository contains implementation details, including Databricks workflows, PySpark modules, Unity Catalog setup scripts, Terraform infrastructure configuration, architecture decision records, experiment code, tests, and deployment configuration.

Repository access can be provided on request for technical review, interview discussion, freelance evaluation, or architecture walkthrough.

Available for data engineering, platform engineering, analytics engineering, and data-platform consulting opportunities.
