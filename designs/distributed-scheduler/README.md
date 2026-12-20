# Distributed Job Scheduler

## Workload assumptions

Assume 100 million registered jobs, 10,000 submissions/s, and 100,000 due executions/s at peak, with bursts at minute boundaries. Jobs can be immediate, delayed, or recurring by cron expression with an explicit IANA timezone and daylight-saving policy. The scheduler provides at-least-once execution; exactly-once side effects are the responsibility of an idempotent job handler.

## Architecture

```mermaid
flowchart LR
  C[Client / scheduler API] --> API[Job API]
  API --> DB[(Job definitions and run ledger)]
  DB --> OUT[Transactional outbox]
  OUT --> K[Change stream]
  K --> IDX[Schedule index builders]
  IDX --> DUE[(Sharded time buckets)]
  T[Partitioned timer pollers] --> DUE
  T --> Q[Priority execution queues]
  Q --> W[Worker fleet]
  W --> LEASE[(Lease and attempt store)]
  W --> EVT[Run events / dead-letter queue]
  EVT --> DB
```

The authoritative job definition and run ledger are separate from the derived due-time index. Time buckets are sharded by job ID and time range; pollers claim due entries with conditional writes and enqueue them idempotently. Workers own short leases with fencing tokens.

## APIs and data model

* `POST /v1/jobs` accepts schedule, timezone, payload reference, priority, retry policy, and client idempotency key.
* `PATCH /v1/jobs/{id}` updates or pauses a job using `If-Match` version.
* `DELETE /v1/jobs/{id}` cancels future runs; `GET /v1/jobs/{id}/runs` returns status and history.

Store `Job(id, ownerId, scheduleType, nextFireAt, cron, timezone, dstPolicy, priority, state, version, retryPolicy, payloadRef)`, `Run(jobId, scheduledAt, runId, state, attempt, leaseOwner, leaseUntil, fencingToken, idempotencyKey)`, and append-only attempt events. Define a unique run key from `(jobId, scheduledAt)` for recurring jobs. Use UTC instants for execution while preserving the original local schedule and timezone for future recurrence calculation.

## Scheduling and execution flow

On create/update, validate schedule and timezone, calculate the next fire time, and atomically store the definition plus an outbox event. Index builders place the next occurrence into a sharded time bucket. Pollers scan only a short horizon, claim due items with compare-and-swap, then enqueue with a deterministic run ID. For recurring jobs, calculate the following local occurrence after materializing the current run; explicitly define behavior for nonexistent DST times (skip or shift) and repeated times (run once or twice).

Workers claim queued runs with a lease and increasing fencing token. Heartbeats extend the lease conditionally. If a worker crashes, the lease expires and a reaper requeues the run; an old worker's completion with an obsolete token is rejected. Retries use capped exponential backoff with jitter and respect a job deadline. Permanent failures or exhausted attempts enter a dead-letter state. Cancellation is checked before execution and at safe handler checkpoints; it cannot roll back an already completed side effect.

## Scaling, fairness, and operations

Partition due buckets by time and hash, spread minute-boundary work with deterministic jitter, and autoscale pollers/workers on oldest-due age and queue depth. Priority queues use weighted fair scheduling with per-tenant quotas, so low-priority work progresses while urgent work remains responsive. Apply admission control when downstream capacity is saturated; avoid unbounded queue growth. Hot schedules are split across shards and rate-limited per tenant.

At-least-once delivery means handlers must use `runId` as an idempotency key for external effects. For a database side effect, commit the effect and run completion in the same transaction when possible. A regional outage leaves due entries durable; recovery catches up under a configured maximum dispatch rate to avoid a thundering herd. Operators can replay dead-letter runs or skip a scheduled occurrence with an audited command.

Monitor schedule-index lag, due-job lateness, queue age by priority/tenant, lease expirations, duplicate claims, retry and dead-letter rates, worker saturation, and recurrence drift. Alert on oldest-due SLO breach and prolonged backlog after recovery.

## Alternatives and tradeoffs

1. A single cron server is easy to understand but creates a bottleneck and single failure domain.
2. Scanning every job row is simple but scales poorly; sharded time buckets bound work but add index repair and duplicate-suppression logic.
3. A managed queue's delayed delivery is operationally convenient but often has delay/recurrence limits and may not provide the required scheduling horizon; use it for execution while retaining a durable schedule ledger.
