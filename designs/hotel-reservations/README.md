# Hotel Search and Reservation

## Workload and consistency

Assume 10 million searches/day, large seasonal peaks, and inventory synchronized from both first-party and external property systems. Search results are advisory and may be stale; booking must atomically secure every night and requested room count. Stay dates are local calendar dates at the property's timezone, with checkout exclusive.

## Architecture

```mermaid
flowchart LR
  G[Guest clients] --> API[Search and booking API]
  API --> SEARCH[Search service]
  SEARCH --> IDX[(Search index)]
  SEARCH --> CACHE[(Availability cache)]
  API --> BOOK[Reservation service]
  BOOK --> INV[(Property-date inventory)]
  BOOK --> PAY[Payment adapter]
  PAY --> PSP[Payment provider]
  BOOK --> DB[(Reservation database)]
  PARTNER[Property management systems] <--> CONN[Partner connectors]
  CONN --> INV
  CONN --> EVT[Inventory change stream]
  EVT --> IDX
```

The search index is a denormalized discovery view. The reservation service owns atomic inventory holds and booking state; partner connectors reconcile external inventory without treating search availability as a guarantee.

## APIs and data model

* `GET /v1/properties?checkIn=YYYY-MM-DD&checkOut=YYYY-MM-DD&guests=...` returns ranked, approximate availability and a quote expiry.
* `POST /v1/holds` accepts property, room type, local date range, quantity, guests, quote ID, and idempotency key.
* `POST /v1/reservations` confirms a hold and payment method; `POST /v1/reservations/{id}/cancel` applies cancellation terms.

Store `Inventory(propertyId, roomTypeId, stayDate, total, held, booked, version)` for each local night, `Hold(holdId, dates, quantity, expiresAt, state, version)`, `Reservation(id, guestId, propertyId, roomTypeId, checkIn, checkOut, timezone, state, policySnapshot, partnerRef)`, and append-only reservation events. Convert the property's local dates once at API boundaries; do not infer nights by adding 24-hour UTC intervals across daylight-saving transitions.

## Search, booking, and partner flow

Search filters the index by location, dates, amenities, and price, then checks a short-lived availability cache and returns a quote with freshness metadata. It is not a promise of inventory. On hold, the service validates quote and policy, then transactionally claims capacity for every night using conditional writes. If any night cannot be acquired, the entire hold is rolled back. Hold expiry is bounded and represented in the database; a sweeper releases only matching hold versions.

Confirmation uses a stable payment idempotency key and transitions the hold to a reservation after payment authorization. A partner-confirmed booking is an asynchronous state when the external system is authoritative. Duplicate partner confirmations map to the same reservation ID. Partner timeouts remain `PENDING_PARTNER`; retry with the partner request key, query status before retrying, and compensate payment only after resolving ambiguity. Cancellation snapshots the applicable policy, releases inventory when permitted, and creates a separate idempotent refund operation.

## Scaling and failure handling

Shard inventory by property or property/date; keep the multi-night reservation transaction within a bounded partition. Use cached/indexed search for read scale, but revalidate on hold. Reconcile partner inventory through versioned events and periodic snapshots; conflicts have an explicit source-of-truth policy per property. If a partner is unavailable, accept only inventory the platform is authorized to guarantee, otherwise show unavailable/pending. If inventory storage fails, fail closed for bookings.

Track search freshness, quote-to-hold conversion, per-night hold conflicts, partner sync lag, pending partner age, duplicate confirmations, payment/refund mismatches, and cancellations. Alert on inventory drift and reservations stuck in partner confirmation.

## Alternatives and tradeoffs

1. A centralized property-management system remains authoritative but increases booking latency and makes outages user-visible.
2. Cached inventory provides fast search but cannot safely guarantee a room; local transactional holds improve checkout reliability while requiring reconciliation.
3. Reserving one aggregate count is compact, but per-date inventory is needed to prevent overselling across overlapping stays.
