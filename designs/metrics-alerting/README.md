# Metrics Ingestion and Alerting

## Workload and goals

Assume 100,000 hosts, 10 million active time series, and 5 million samples/s at peak. Ingest and query paths scale independently. Target near-real-time dashboards and alert evaluation within one minute for normal workloads. Bound cardinality, state acceptable loss during outages, and retain raw and downsampled data at different costs.

## Architecture

```mermaid
flowchart LR
  A[Service agents] --> BUF[Local durable buffer]
  BUF --> GW[Regional ingest gateway]
  GW --> K[Kafka / partitioned log]
  K --> VALID[Validation and cardinality controls]
  VALID --> HOT[(Hot TSDB)]
  VALID --> OBJ[(Object storage raw blocks)]
  HOT --> ROLL[Rollup workers]
  OBJ --> ROLL
  ROLL --> COLD[(Long-term downsampled store)]
  Q[Dashboard / query API] --> HOT
  Q --> COLD
  HOT --> ALERT[Alert evaluators]
  ALERT --> NOTIFY[Notification service]
```

Agents batch/compress samples and buffer locally. Regional gateways authenticate tenants, normalize labels, and append to a replicated log. Storage ingesters partition by metric and time window; rollups write immutable lower-resolution blocks. Alert evaluators consume fresh windows independently of dashboard traffic.

## Ingestion, query, and alert APIs

* `POST /api/v1/write` accepts batched samples with tenant, metric, labels, timestamp, and value.
* `POST /api/v1/query` accepts a time range, label selector, and resolution hint.
* `POST /api/v1/rules` registers versioned alert expressions, evaluation interval, and routing policy.

Series identity is a stable hash of tenant, metric, and sorted labels. Enforce per-tenant active-series and label-value quotas; reject or drop samples that exceed configured limits with explicit counters. Avoid unbounded identifiers (user IDs, request IDs) as labels; put them in logs/traces. Blocks carry time range, schema, checksum, and tenant ownership.

## Freshness, retention, and failure handling

Ingest validates timestamps, deduplicates by series/timestamp where configured, and appends before acknowledging. Agents buffer locally for a defined outage window (for example 30 minutes); beyond that, they drop oldest samples with a visible loss counter. Kafka retention is the secondary replay window. Backpressure returns retryable throttling responses with jitter.

Hot TSDB retains high-resolution data (for example 7 days); rollups retain 1-minute data for 30 days and 1-hour aggregates for 13 months. Policies are tenant-configurable within cost limits. Query planning selects the finest available resolution and exposes gaps/downsampling in responses. Alert rules evaluate against hot data with a freshness watermark; if data is stale, state is `no_data`, not falsely healthy. Alert state changes are persisted before notification and deduplicated by rule/label set.

During a storage outage, replicated log buffers writes and the UI reports delayed freshness. During a regional outage, agents fail over to another region with bounded duplicate risk. Cardinality overload is isolated by tenant and may reject new series while keeping existing ones queryable.

## Scaling and observability

Shard by tenant/series hash and time window; isolate large tenants and hot metrics. Use query limits, downsampling, cache, and concurrency budgets to prevent expensive scans from affecting ingestion. Alert evaluation has reserved capacity and bounded rule fanout.

Measure samples accepted/rejected, ingest-to-query freshness, active-series growth, cardinality quota hits, Kafka lag, block upload/compaction failures, query latency/timeout, downsample coverage, alert evaluation lag, and notification delay. Alert on freshness SLO burn, data-loss counters, and cardinality explosions.

## Alternatives and tradeoffs

1. A single relational database is easy to operate at small scale but expensive for high-volume time-range scans.
2. Stream-only storage gives immediate analytics but poor long-term query economics; immutable object blocks plus a hot TSDB balance cost and freshness.
3. Pull-based scraping simplifies discovery but may miss short-lived jobs or fail under network boundaries; push agents improve reach but require buffering, authentication, and cardinality controls.
