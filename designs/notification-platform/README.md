# Multi-Channel Notification Platform

## Workload and goals

Assume product teams submit tens of millions of notifications/day across email, SMS, and push, with unpredictable bursts. Submission acceptance means the event is durably queued, not delivered. Respect user preferences, quiet hours, consent, provider quotas, and audit requirements. Delivery is at-least-once across external providers; duplicate suppression is best-effort and based on a stable notification key.

## Architecture

```mermaid
flowchart LR
  S[Product services] --> API[Notification API]
  API --> K[Durable event bus]
  K --> ORCH[Policy and scheduling workers]
  ORCH --> PREF[(Preferences and templates)]
  ORCH --> DEDUP[(Idempotency / state store)]
  ORCH --> Q[Channel priority queues]
  Q --> SEND[Provider adapter workers]
  SEND --> EMAIL[Email provider]
  SEND --> SMS[SMS provider]
  SEND --> PUSH[APNs / FCM]
  EMAIL --> CB[Callback receiver]
  SMS --> CB
  PUSH --> CB
  CB --> STATE[(Delivery event history)]
```

The event bus separates acceptance from delivery. Policy workers render a versioned template, apply preferences and quiet hours, then enqueue eligible channel attempts. Provider adapters isolate rate limits and callback formats.

## API, events, and state model

* `POST /v1/notifications` accepts `notificationKey`, recipient, template/version, variables, channels, priority, and optional expiry.
* `GET /v1/notifications/{id}` returns status and attempt history for authorized callers.
* Event types include `accepted`, `scheduled`, `attempted`, `provider_accepted`, `delivered`, `bounced`, `failed`, `suppressed`, and `expired`.

Store `Notification(id, tenantId, notificationKey, recipientId, templateVersion, state, createdAt, expiresAt)` with a unique `(tenantId, notificationKey)`, plus append-only `Attempt(notificationId, channel, provider, attemptNo, providerMessageId, outcome, nextAttemptAt)`. Keep preferences, consent, quiet-hour timezone, templates, and provider credentials in separate access-controlled stores. Never log rendered secrets or full message content unnecessarily.

## Submission and delivery flow

Validate tenant, recipient, template, and idempotency key; persist the accepted event before returning `202`. Retries with the same key return the same notification; a different payload under the same key returns conflict. Workers recheck consent and preferences at send time, apply quiet hours using the user's timezone, then select channel/provider based on policy and cost.

Use exponential backoff with jitter for transient provider errors, bounded by expiry and channel-specific retry policy. Permanent errors (invalid address, opt-out, hard bounce) stop retries. Provider failover occurs only for retryable failures and avoids sending through a second provider when the first may already have accepted the message; query status or wait for a bounded ambiguity window. Callback events are signature-verified and deduplicated. Delivery reports distinguish internal accepted, queued, attempted, provider-accepted, and provider-confirmed delivered states; provider acceptance is not equivalent to recipient reading.

## Scaling, failure handling, and observability

Partition by tenant/recipient, isolate queues by channel and priority, and enforce per-tenant, per-recipient, and provider token-bucket limits. Low priority can be delayed or shed before transactional messages. Quiet-hour scheduling uses delayed queues or a time-indexed scheduler; preference changes are rechecked before send. A provider outage pauses its queue and routes only eligible traffic to healthy providers.

If policy or preference storage is unavailable, defer sends rather than bypass consent. If callbacks are delayed, expose `provider_accepted` as an intermediate state and reconcile provider reports. Dead-letter exhausted tasks with replay controls that preserve original idempotency keys.

Measure acceptance latency, queue age, suppression reasons, send attempts, provider acceptance/delivery/bounce rates, retry volume, callback lag, quota throttles, and dead-letter age. Alert on queue growth, provider degradation, and consent-check failures.

## Alternatives and tradeoffs

1. Direct provider calls from product services are easy initially but duplicate policy, rate limiting, retry, and audit logic across teams.
2. A single shared queue is operationally simple but lets bulk traffic starve urgent messages; channel/priority queues provide isolation with more scheduling complexity.
3. Exactly-once external delivery cannot be guaranteed when provider outcomes are ambiguous. Stable idempotency, provider status queries, and explicit intermediate states limit duplicate storms.
