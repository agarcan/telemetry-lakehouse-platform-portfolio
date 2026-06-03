# Architecture Summary

This document summarizes the architecture and main engineering decisions behind the Telemetry Lakehouse Platform.

The platform demonstrates production-grade architectural patterns for processing noisy machine and IoT telemetry on Azure Databricks. It focuses on reliable ingestion, explicit trust boundaries, incremental processing, governed lakehouse storage, operational observability, and cost-aware scaling analysis.

---

## Overview

The platform follows a medallion lakehouse architecture:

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

The design focuses on:

- robust ingestion of imperfect telemetry data
- event-level trusted representation in Silver
- quarantine-based containment of invalid records
- incremental processing from Bronze to Silver
- CDF-driven Gold recomputation from trusted Silver data
- Gold output quality checks
- operational observability for the Silver-to-Gold path
- cost-aware scaling analysis
- Unity Catalog governance
- repeatable deployment patterns

---

## Data Flow

### 1. Telemetry generation

The platform uses a synthetic telemetry generator to produce realistic machine and IoT telemetry scenarios.

The generated data includes both clean and anomalous batches:

- normal telemetry
- malformed or incomplete records
- type mismatches
- out-of-range sensor values
- duplicate event identifiers
- schema changes
- late-arriving telemetry
- drift scenarios
- skewed asset distributions
- large scaling batches

This makes it possible to evaluate platform behavior under imperfect telemetry conditions rather than only under ideal input assumptions.

---

### 2. Raw landing zone

Generated telemetry files land in ADLS Gen2 raw storage.

The raw landing zone decouples telemetry generation and upload from Databricks processing. It acts as the ingestion source for Databricks Auto Loader.

The project simulates telemetry ingestion through generated files manually landed in ADLS raw storage. True real-time device streaming through MQTT, Kafka, Event Hubs, or device gateways is intentionally outside the current scope.

---

### 3. Bronze ingestion

Bronze ingests raw telemetry incrementally using Databricks Auto Loader.

Bronze is intentionally permissive. Its responsibilities are:

- discover new telemetry files
- ingest raw records
- preserve source fidelity
- capture ingestion metadata
- support schema evolution or unexpected fields for downstream inspection

Bronze is not the trust boundary. Its purpose is to capture telemetry robustly without prematurely rejecting records that may require later validation or audit.

---

### 4. Silver validation and quarantine

Silver is the platform trust boundary.

It validates incoming telemetry, normalizes records into a consistent trusted schema, and represents telemetry at the finest practical grain: one validated event-level record per telemetry event.

Silver validation covers patterns such as:

- required field validation
- type validation
- range validation
- duplicate detection
- schema-change and rescued-data handling

Valid records are promoted into trusted Silver Delta tables.

Invalid or suspicious records are written to quarantine.

Quarantine has two purposes:

1. **Data-quality protection**: invalid records do not contaminate trusted analytical outputs.
2. **Operational reliability**: malformed input is contained instead of causing the whole pipeline to fail.

This reduces the blast radius of bad telemetry input while preserving auditability and diagnostic value.

---

### 5. Gold CDF incremental aggregations

Gold provides curated analytical outputs derived from trusted Silver data.

Silver Delta tables have Change Data Feed enabled. Gold uses Silver CDF to detect changed records, derive impacted aggregation keys, and recompute only affected outputs.

The Gold layer materializes two analytical views:

| Gold output | Grain | Purpose |
|---|---|---|
| Asset health hourly | `asset_id`, hourly window | Tracks asset-level operating condition, event counts, warning/critical counts, and health-related metrics over time |
| Plant operations daily | `plant_id`, date | Summarizes plant-level operational behavior, including health ratios, telemetry completeness, and bad-record-rate indicators |

Gold processing supports:

- inserts
- updates
- deletes
- grouping-key changes
- time-window boundary changes
- idempotent incremental maintenance

Gold recomputes affected outputs from the current trusted Silver state rather than aggregating only the CDF rows.

This pattern preserves correctness while avoiding full-table rebuilds.

---

## Layer Responsibilities

| Layer | Responsibility | Design intent |
|---|---|---|
| Raw storage | Store generated telemetry files before ingestion | Decouple telemetry generation and upload from Databricks processing |
| Bronze | Ingest raw telemetry incrementally | Preserve raw input and ingestion metadata |
| Silver | Normalize, validate, deduplicate, and quarantine records | Establish the event-level trusted telemetry layer |
| Quarantine | Store invalid or suspicious records | Preserve auditability and reduce malformed-data blast radius |
| Gold | Produce curated analytical aggregates | Maintain business-oriented outputs through impacted-key recomputation |
| Observability | Persist Silver-to-Gold operational metrics | Make incremental processing, quality checks, storage, lag, and cost behavior inspectable |

---

## Incremental Processing Model

The platform uses different incremental strategies at different stages.

| Boundary | Incremental strategy |
|---|---|
| Bronze → Silver | Append-incremental validation, deduplication, normalization, and quarantine |
| Silver → Gold | CDF-driven impacted-key recomputation |

Bronze-to-Silver processing handles newly ingested records.

Silver-to-Gold processing uses Delta Change Data Feed to identify which Gold outputs are affected by changes in trusted Silver data.

This distinction is important: Bronze-to-Silver is focused on append-incremental ingestion and trust enforcement, while Silver-to-Gold is update/delete-aware through CDF-driven recomputation.

---

## Gold Recompute Pattern

The Gold recomputation pattern is based on authoritative Silver truth.

At a high level, the process is:

1. Read Silver Change Data Feed.
2. Derive impacted Gold aggregation keys.
3. Reload current trusted Silver records for those keys.
4. Recompute affected Gold aggregates.
5. Merge or remove affected Gold outputs.

This avoids relying only on changed rows as the aggregation input.

Each impacted aggregate is rebuilt from the complete current Silver state for that key. This is useful when updates, deletes, or boundary-crossing changes can affect more than one aggregate output.

---

## Gold Output Quality Checks

Silver validation protects downstream tables from invalid incoming telemetry.

Gold output quality checks serve a different purpose: they protect the analytical layer from transformation-logic defects.

Examples of Gold output checks include:

- uniqueness at the declared aggregate grain
- non-negative aggregate counts
- count relationships that remain logically consistent
- ratio-like metrics remaining within expected bounds

Quality results are written to the observability layer.

This separates two kinds of quality protection:

| Quality layer | Purpose |
|---|---|
| Silver validation | Protects against invalid or malformed incoming telemetry |
| Gold output checks | Protect against incorrect or inconsistent transformation outputs |

---

## Observability Scope

The current observability layer focuses on the Silver-to-Gold CDF processing path.

It captures lightweight operational telemetry for each Gold CDF micro-batch, including:

- pipeline identity and run labels
- run status: `SUCCESS`, `FAILED`, or `EMPTY`
- runtime duration
- input CDF row count
- CDF start and end versions
- impacted asset-hour key counts
- impacted plant-day key counts
- recomputation impact density
- maximum observed event lag
- freshness SLA breach indicators
- freshness SLA delay in minutes
- Gold output quality results
- Gold table storage snapshots

This makes Gold incremental processing explainable after execution.

A reviewer or operator can inspect:

- which CDF versions were processed
- whether a micro-batch was empty, successful, or failed
- how many CDF rows entered the Gold pipeline
- how many asset-hour and plant-day aggregate keys were impacted
- how concentrated or broad the recomputation scope was
- whether event lag exceeded the configured SLA threshold
- whether Gold output quality checks failed
- how Gold table file count and storage footprint changed over time

Storage snapshots are intentionally lightweight. They use Delta table metadata to capture the current table footprint, including file count, storage size, and last-modified timestamp. Snapshot collection is failure-isolated so that an observability metadata issue does not fail the Gold pipeline.

Databricks system tables complement this custom observability layer by providing workflow-level runtime and DBU attribution.

Silver validation and quarantine are implemented in the platform, but current custom observability metrics are not computed directly along the Silver validation path.

---

## Governance and Storage Model

The platform uses Unity Catalog as the governance layer for the lakehouse.

Unity Catalog helps centralize:

- catalogs and schemas
- managed Delta tables
- access control
- storage credentials
- external locations
- data discovery
- lineage and auditability capabilities
- table-level organization and governance boundaries

The architecture separates raw cloud storage from governed lakehouse tables:

| Area | Model |
|---|---|
| Raw telemetry files | External ADLS Gen2 landing zone |
| Bronze tables | Unity Catalog managed Delta tables |
| Silver tables | Unity Catalog managed Delta tables |
| Gold tables | Unity Catalog managed Delta tables |
| Quarantine tables | Unity Catalog managed Delta tables |
| Operational tables | Unity Catalog managed Delta tables |
| Access boundaries | Storage credentials and external locations |

This separation supports a cleaner governance model:

- raw telemetry remains externalized
- curated tables are governed through Unity Catalog
- managed Delta tables provide a consistent lakehouse storage model
- external locations and storage credentials define access boundaries
- lineage, discovery, and access management can be handled through the Databricks governance layer

For EU and German data-platform contexts, this model is also relevant to data residency and sovereignty discussions: storage, workspace, managed tables, and access governance can be aligned with approved Azure regions and organizational access policies.

---

## Compute and Table Optimization

The platform uses Serverless Databricks Workflows for pipeline execution.

Serverless simplifies operational management by reducing the need to provision, size, start, stop, and tune dedicated clusters.

The table optimization strategy follows from this managed execution model.

Gold tables use liquid clustering as the primary table-layout strategy. Liquid clustering replaces the need to design a rigid static partitioning or Z-Ordering-centered layout strategy for this workload.

Where available, predictive optimization complements this design by delegating table maintenance operations to Databricks-managed optimization features.

Manual file-count tuning is not a core architectural dependency. In a serverless execution model, adaptive execution and runtime-managed optimization capabilities should handle many low-level execution and file-sizing concerns more naturally than manual `coalesce` or `repartition` tuning.

| Concern | Architectural choice |
|---|---|
| Runtime execution | Serverless Databricks Workflows |
| Curated table format | Unity Catalog managed Delta tables |
| Gold table layout | Liquid clustering |
| Table maintenance | Predictive optimization where available |
| File sizing and low-level execution behavior | Delegated to Databricks/serverless runtime capabilities where applicable |
| Manual partitioning or Z-Ordering-centered design | Replaced by liquid clustering as the primary layout strategy |

---

## Deployment Model

The platform separates infrastructure provisioning from Databricks platform deployment.

| Concern | Tooling |
|---|---|
| Cloud infrastructure | Terraform |
| Governance setup | Unity Catalog setup scripts |
| Workflows and code assets | Databricks Asset Bundles |
| CI validation | GitHub Actions |
| Runtime execution | Serverless Databricks Workflows |

This separation demonstrates a practical deployment model:

- Terraform provisions infrastructure.
- Unity Catalog setup defines governance objects.
- Databricks Asset Bundles deploy workflows and code.
- GitHub Actions validates formatting, linting, tests, and bundle configuration.
- Serverless Databricks Workflows execute the platform tasks.

---

## Design Boundaries

This architecture demonstrates production-grade data-platform patterns, not a fully production-hardened enterprise deployment.

Out-of-scope hardening areas include:

- real-time device streaming ingestion
- private networking and secure workspace isolation
- enterprise secrets management
- full identity and access management design
- automated alerting and incident response
- formal compliance certification
- disaster recovery automation
- snapshot-pinned consistency between CDF read and Silver reread

These boundaries are intentional.

The project focuses on lakehouse data-platform mechanics: file-based incremental ingestion, trust boundaries, normalization, quarantine containment, incremental recomputation, observability, governance, deployment structure, and cost attribution.

---

## Summary

The Telemetry Lakehouse Platform demonstrates how noisy machine and IoT telemetry can be processed through a governed Databricks lakehouse architecture.

The design combines:

- robust raw ingestion
- event-level trusted Silver representation
- explicit Silver trust enforcement
- quarantine-based reliability
- CDF-driven Gold recomputation
- concrete telemetry Gold outputs
- Gold output quality checks
- Silver-to-Gold observability
- system-table cost attribution
- Unity Catalog governance, access control, and lineage-oriented organization
- serverless workflow execution
- liquid clustering and managed optimization capabilities
- cost-aware scaling analysis

The result is a compact architecture that demonstrates reliable, governed, incremental, and cost-aware telemetry data engineering on Azure Databricks.