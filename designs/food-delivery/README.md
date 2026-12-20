# Food Delivery Order Coordination

## Workload assumptions

Assume 5 million daily customers, 100,000 active couriers at peak, and tens of thousands of concurrent orders across cities. Order state and payment records must be durable; courier location and ETA can be approximate. Events may be delayed or duplicated, and restaurant, courier, and payment dependencies can fail independently.

## Architecture

```mermaid
flowchart LR
  C[Customer app] --> API[Order API]
  R[Restaurant app] --> API
  API --> ORCH[Order orchestrator]
  ORCH --> DB[(Order database)]
  ORCH --> OUT[Transactional outbox]
  OUT --> K[Event bus]
  K --> REST[Restaurant dispatch]
  K --> COURIER[Courier matcher]
  LOC[Courier location ingress] --> GEO[(City geo index)]
  COURIER --> GEO
  K --> PAY[Payment and refund service]
  K --> N[Notification workers]
  N --> C
  N --> R
```

The order database is the source of truth. The event bus fans committed transitions to restaurants, courier matching, payment, and notifications. Consumers are idempotent and rebuildable.

## APIs and state model

* `POST /v1/orders` accepts restaurant, items, delivery address, quote ID, and idempotency key.
* `POST /v1/orders/{id}/restaurant-decision` records accept/reject with an event ID.
* `POST /v1/orders/{id}/courier` records assignment/acceptance.
* `POST /v1/orders/{id}/transition` applies guarded transitions; `GET` returns current state and timeline.

A representative state machine is `CREATED -> PAYMENT_AUTHORIZED -> RESTAURANT_PENDING -> ACCEPTED -> PREPARING -> READY -> PICKED_UP -> DELIVERED`, with explicit `REJECTED`, `CANCEL_PENDING`, `CANCELED`, and `REFUND_PENDING/REFUNDED` branches. Enforce allowed transitions and expected version in a transaction. Store `Order`, `OrderItem`, `StateEvent(orderId, sequence, eventId, actor, state, time)`, and outbox records. Prices are snapshotted at order acceptance.

## End-to-end flow

The API validates menu version, availability, delivery area, and quote; it creates an idempotent order and payment authorization. Restaurant notification is asynchronous. A restaurant acceptance advances state and triggers courier search. Matching considers pickup ETA, vehicle, capacity, and current workload; offers expire and can be reassigned. Location updates are short-lived and are not the order ledger. At delivery, proof-of-delivery and state update are persisted before final capture/settlement according to policy.

Every event carries `orderId`, `eventId`, and aggregate version. Consumers store processed IDs and reject stale versions. Outbox publication prevents a database commit without a corresponding event. Customer and restaurant clients can reconnect and fetch the authoritative order timeline.

## Failures, scaling, and observability

Partition event streams by order ID; city-level partitioning limits courier matching and outage blast radius. Cache menus but revalidate item availability before authorization. If a restaurant does not respond before timeout, cancel and void/refund as appropriate. If courier matching fails, keep the order in a visible waiting state, retry with bounded backoff, then offer cancellation. If a payment provider is unavailable, do not claim confirmed payment; retain an idempotent pending step and reconcile.

Compensation is state-driven: cancellation releases capacity, payment void/refund is retried, and duplicate callbacks cannot reopen a terminal order. Manual recovery tools must be audited and use the same transition guards.

Track order-state age, restaurant acceptance, courier assignment latency, location freshness, event lag, duplicate/stale events, cancel/refund completion, and payment/order mismatches. Alert on orders stuck in intermediate states and city-specific match degradation.

## Alternatives and tradeoffs

1. Synchronous orchestration across restaurant, courier, and PSP has simple control flow but couples latency and availability. An event-backed saga tolerates partial outages at the cost of visible intermediate states.
2. Polling partners is easy to integrate but wastes capacity and delays updates; webhooks plus polling fallback offer timeliness with recovery.
3. A single global matcher sees more supply but adds latency and failure coupling; city-scoped matching provides locality and independent operations.
