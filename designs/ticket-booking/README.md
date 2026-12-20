# High-Demand Ticket Booking

## Workload assumptions

Assume a major onsale receives millions of attempts for tens of thousands of seats within minutes. Correctness and fairness take precedence over availability during a hot onsale. Search and seat-map reads can be cached, but a seat is sold only by a durable inventory transition. Payment and ticket issuance are asynchronous and idempotent.

## Architecture

```mermaid
flowchart LR
  U[Buyers] --> WAIT[Virtual waiting room]
  WAIT --> TOKEN[Admission token service]
  TOKEN --> API[Booking API]
  API --> INV[Inventory reservation service]
  INV --> DB[(Seat and hold database)]
  API --> PAY[Payment orchestrator]
  PAY --> PSP[Payment provider]
  PAY --> ORD[(Order state store)]
  ORD --> EVT[Outbox / event bus]
  EVT --> TIX[Ticket issuer]
  TIX --> PASS[Signed ticket / wallet]
```

The waiting room is admission control, not inventory truth. Inventory is serialized per event/section or arbitrated with conditional writes. Payment and ticket issuance are separate saga steps.

## APIs and inventory model

* `GET /v1/events/{id}/seats` returns an explicitly non-guaranteed availability view.
* `POST /v1/holds` accepts event, seat IDs or quantity, and an idempotency key; returns a short hold token and expiry.
* `POST /v1/orders` confirms a hold and payment method; `GET /v1/orders/{id}` returns progress.
* `POST /v1/orders/{id}/cancel` requests cancellation according to event policy.

Store `Seat(eventId, seatId, state, holdId, version)`, `Hold(holdId, buyerId, seats, expiresAt, state)`, and `Order(orderId, holdId, paymentRef, state, version)`. Enforce unique seat ownership and legal transitions (`AVAILABLE -> HELD -> SOLD`, or `HELD -> AVAILABLE`). For general-admission sections, use bounded inventory counters with atomic conditional decrement. Store each hold's expiry and a monotonically increasing fencing/version token.

## Queue, hold, and checkout flow

Buyers enter a rate-limited queue; admission tokens are signed, scoped to an event, short-lived, and bound to a session to limit replay. Admission rate is tuned to checkout capacity. The hold service validates the token and atomically claims every requested seat in deterministic order; if any claim fails, all partial claims are released. A hold is visible with a countdown and cannot be extended without policy limits.

Checkout authorizes payment using a stable idempotency key. On confirmed authorization, a transaction changes held seats to sold and records the order. Ticket issuance consumes the outbox event and creates signed, non-guessable tickets with replay/scanning controls. If payment times out, query the PSP before retrying. If payment succeeds but finalization fails, reconcile and either finalize the hold or void/refund while preserving inventory state. Expiry workers release only holds whose token/version still matches, preventing an old expiry task from freeing a renewed or sold seat.

## Scaling, fairness, and operations

Partition by event and isolate large onsales. Cache seat maps but label them advisory. Use FIFO or lottery-based admission with per-account limits, bot detection, and transparent queue estimates. Apply backpressure at admission, not by accepting unbounded checkout requests. Reserve capacity for retries and accessible purchase flows where policy requires.

If inventory storage is unavailable, stop new holds rather than risk oversell. If payment is degraded, extend only a bounded active checkout window and display pending state. DLQ and operator tooling reconcile stranded holds/orders. Audit all manual inventory adjustments.

Track queue wait and admission rate, hold conflict rate, oversell count (target zero), expiry lag, payment ambiguity, tickets issued per order, bot/rate-limit signals, and cancellation/refund completion.

## Alternatives and tradeoffs

1. Pure optimistic locking is simple but can create retry storms on hot seats; a per-event serialized command queue reduces contention at added latency.
2. First-come FIFO is understandable but vulnerable to latency differences and bots; lottery admission is fairer for extreme demand but less deterministic.
3. Charging before a hold risks payment without inventory; holding before payment temporarily blocks seats. Short-lived holds plus a durable saga balance these risks.
