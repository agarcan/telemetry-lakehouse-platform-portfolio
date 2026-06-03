# Engineering Decision Log

This document summarizes selected engineering trade-offs behind the Telemetry Lakehouse Platform.

It does not repeat the full architecture. Instead, it explains why key choices were made, which alternatives were considered, and what trade-offs or boundaries follow from those choices.

For the end-to-end architecture, see:

```text
docs/architecture_summary.md
```

For measured runtime and DBU behavior, see:

```text
docs/scaling_summary.md
```

---

## Decision Matrix

| Decision | Alternatives considered | Why this choice | Trade-off / boundary |
|---|---|---|---|
| Use a medallion lakehouse architecture | Single-stage pipeline; direct raw-to-analytics processing | Separates raw ingestion, trust enforcement, and curated analytical outputs | More layers to operate and document |
| Use Auto Loader for Bronze ingestion | Manual file listing; batch-only reads | Supports incremental file discovery and scalable raw ingestion from object storage | True device streaming is outside the current scope |
| Keep Bronze permissive | Reject malformed records immediately at ingestion | Preserves source fidelity and allows later inspection of imperfect telemetry | Requires downstream validation and quarantine |
| Support Bronze schema evolution handling | Fail ingestion on unexpected fields; enforce schema strictly at raw ingestion | Permissive Bronze ingestion and rescued-data handling reduce the risk that upstream schema drift immediately breaks ingestion | Trusted schema enforcement is deferred to Silver, so validation and quarantine logic must handle incompatible changes |
| Make Silver the trust boundary | Validate only in Bronze; validate only before Gold | Creates a clear point where data becomes trusted, normalized, deduplicated, and event-level | Silver validation logic must be maintained carefully |
| Normalize Silver at event-level grain | Store only pre-aggregated records; keep raw shape downstream | Provides a trusted fine-grained source for recomputation, auditability, and future use cases | More storage and processing than storing only aggregates |
| Use quarantine for invalid records | Drop invalid records; fail the pipeline; let bad records continue | Preserves auditability and reduces malformed-data blast radius | Quarantine review/remediation workflow is not automated in the current scope |
| Use append-incremental Bronze → Silver processing | Full reload; update/delete-aware Silver maintenance | Matches file-based raw landing and validation workflow | Update/delete-aware behavior is handled downstream at Silver → Gold |
| Enable Silver Change Data Feed for Gold | Full Gold rebuild; timestamp-based incremental filters | Provides a reliable change signal from trusted Silver tables and supports update/delete propagation into Gold aggregates | Requires CDF configuration, checkpoint/state management, and additional storage/metadata overhead |
| Use CDF-driven impacted-key Gold recomputation | Aggregate only CDF rows; rebuild all Gold tables every run | Recomputes only affected outputs while preserving correctness for changed keys | More complex than simple append-only aggregation |
| Recompute Gold from current Silver truth | Apply CDF deltas directly to aggregates | Handles updates, deletes, grouping-key changes, and boundary-crossing mutations more safely; supports idempotent replay from trusted Silver state | Current implementation is not snapshot-pinned to the exact Silver commit used when reading CDF; skewed keys can make recomputation expensive |
| Materialize concrete telemetry Gold outputs | Keep Gold abstract; expose only raw trusted data | Demonstrates business-oriented telemetry analytics through asset-hour and plant-day outputs | Outputs are representative, not a complete domain model |
| Add Gold output quality checks | Rely only on Silver validation | Protects against transformation-logic defects in curated outputs | Checks are lightweight sanity checks, not a full semantic testing framework |
| Focus custom observability on Silver → Gold | Attempt full-platform monitoring from the start | Makes the most complex incremental path explainable: CDF bounds, impacted keys, lag, quality, status, and storage footprint | Silver validation/quarantine metrics are not currently computed directly in the custom observability layer |
| Use Databricks system tables for runtime and DBU attribution | Build a custom experiment registry; estimate costs manually | Uses platform-native workflow and billing records for retrospective analysis | Billing tables may update with delay, so cost attribution is not real-time |
| Use Serverless Databricks Workflows | Classic dedicated clusters | Reduces cluster-management overhead and supports repeatable workflow execution | Less control over warm capacity, specialized hardware, and low-level Spark/cluster tuning |
| Use liquid clustering for Gold layout | Static partitioning; Z-Ordering-centered optimization | Better aligned with evolving telemetry access patterns and reduces manual partition-layout maintenance | Relies more on Databricks-managed optimization behavior; high merge/update intensity may require monitoring table maintenance behavior |
| Use predictive optimization where available | Custom maintenance jobs for compaction/statistics | Delegates table maintenance to Databricks-managed optimization capabilities | Availability and behavior depend on workspace/runtime capabilities |
| Use Unity Catalog managed Delta tables | Unmanaged external Delta paths for curated layers | Centralizes governance, access boundaries, lineage-oriented organization, and table management | Requires correct UC setup and storage governance |
| Separate Terraform from Databricks Asset Bundles | One deployment mechanism for everything; manual setup | Keeps infrastructure provisioning separate from workflow/code deployment | Requires understanding two deployment layers |
| Keep implementation repository private | Publish full implementation publicly | Enables portfolio review while protecting reusable implementation and infrastructure details | Reviewers need to request access for code-level inspection |
| Document hardening boundaries explicitly | Omit limitations; imply full production readiness | Shows awareness of enterprise concerns without overclaiming | Some enterprise topics remain future-scope rather than implemented features |

---

## Notes on Key Trade-offs

### Reliability versus simplicity

The platform could have been implemented as a simpler happy-path ingestion and aggregation pipeline.

Instead, it includes malformed-data handling, duplicate detection, quarantine, schema-change handling, and Gold output sanity checks.

This increases design complexity but better reflects realistic telemetry conditions, where data can be incomplete, delayed, malformed, duplicated, or structurally inconsistent.

---

### Schema flexibility versus trusted schema enforcement

Bronze is intentionally permissive so that unexpected fields or schema drift do not immediately break ingestion.

This is useful for telemetry scenarios where upstream producers may change payloads because of device firmware updates, sensor changes, or new application versions.

The trade-off is that permissive ingestion alone does not make data trusted.

Silver must still validate whether newly observed or rescued fields are compatible with the trusted schema. Incompatible records are isolated in quarantine rather than being promoted downstream.

---

### Incrementality versus correctness

A simple incremental design might aggregate only newly changed rows.

The platform instead uses CDF to identify impacted Gold keys and recomputes affected aggregates from current trusted Silver data.

This is more complex, but it is safer for updates, deletes, grouping-key changes, and time-window boundary changes.

The current implementation accepts eventual consistency with the current Silver state. Snapshot-pinned consistency between CDF reads and Silver rereads is documented as a future hardening topic.

---

### Replayability and correction workflows

The Gold layer is designed so affected aggregates can be recomputed from trusted Silver state.

This makes the pipeline more replayable and easier to correct than a design that only mutates aggregates directly from incoming deltas.

If transformation logic changes or trusted Silver records are corrected, impacted Gold outputs can be rebuilt from Silver truth.

This supports governance-sensitive correction and deletion propagation into Gold aggregates, without claiming full regulatory deletion compliance across every storage layer, backup system, and downstream consumer.

---

### Data skew versus recomputation efficiency

The Gold recompute pattern identifies impacted keys and rebuilds affected aggregates from current Silver truth.

This improves correctness for updates, deletes, and boundary-crossing changes, but it can become expensive when data is highly skewed.

For example, if one `asset_id` or `plant_id` accounts for a disproportionate share of telemetry records, then a single update for that key may require rereading and recomputing a large Silver scope.

The design accepts this trade-off for correctness and idempotency, while recognizing that high-skew production workloads may require additional strategies such as salting, finer-grained keys, workload-specific clustering, or separate handling of heavy-hitter entities.

---

### CDF correctness versus storage overhead

Delta Change Data Feed gives Gold a reliable signal for changed Silver records.

This supports update/delete-aware downstream maintenance and avoids full Gold rebuilds.

The trade-off is that CDF introduces additional storage and metadata overhead for change tracking, as well as checkpoint/state management in the consuming pipeline.

For this project, that overhead is accepted because the CDF signal is central to maintaining Gold aggregates incrementally and correctly.

---

### Serverless simplicity versus low-level tuning

Serverless Databricks Workflows reduce cluster-management overhead and support repeatable workflow execution.

The trade-off is reduced control over warm capacity, specialized hardware, cluster sizing, Spark configuration, and some manual tuning patterns compared with classic dedicated clusters.

This trade-off is intentional because the project focuses on data-platform architecture, deployment repeatability, observability, and cost analysis rather than cluster-level performance engineering.

---

### Managed layout optimization versus manual table tuning

Gold tables use liquid clustering as the primary layout strategy.

This avoids designing a rigid static partitioning or Z-Ordering-centered layout for telemetry access patterns that may evolve over time.

The trade-off is that table-layout performance relies more on Databricks-managed optimization behavior. Where available, predictive optimization complements this choice by delegating maintenance operations to Databricks-managed features.

High merge/update intensity or highly skewed workloads may still require monitoring table maintenance behavior and revisiting clustering choices.

---

### Cost visibility versus real-time cost monitoring

The project uses Databricks system tables to attribute runtime and DBU consumption to labeled workflow runs.

This supports cost-aware engineering and scaling analysis based on actual workflow and billing records.

However, billing usage records can appear with delay. Therefore, this should be understood as retrospective cost attribution, not real-time cost monitoring.

---

### Public portfolio value versus implementation exposure

The public repository is designed to show architecture, engineering judgment, measured results, and professional documentation.

The full implementation repository remains private to avoid exposing reusable project code, infrastructure configuration, Databricks workflow details, and private ADRs.

This creates a balanced review model:

- public overview for HR/recruiters and initial technical screening
- private implementation access on request for deeper review

---

## Summary

The main engineering decisions behind this platform prioritize:

- robust ingestion over premature rejection
- schema flexibility at Bronze with trusted enforcement at Silver
- Silver as event-level trust boundary
- quarantine as both data-quality and reliability control
- CDF-driven Gold recomputation from trusted Silver data
- idempotent and replayable Gold maintenance patterns
- concrete telemetry Gold outputs
- Gold quality checks as transformation safeguards
- lightweight Silver-to-Gold observability
- system-table-based retrospective cost attribution
- Unity Catalog governance
- serverless workflow execution
- liquid clustering and managed optimization
- clear separation between infrastructure and platform deployment
- honest production-grade boundaries

Together, these choices demonstrate reliable, governed, incremental, and cost-aware telemetry lakehouse engineering on Azure Databricks.