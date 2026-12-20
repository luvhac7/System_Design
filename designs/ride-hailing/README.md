# Ride-Hailing Dispatch and Trip Tracking

## Workload and goals

Assume 10 million daily riders, 1 million active drivers, 100,000 location updates/s, and several thousand trip requests/s across many cities. Driver position should be fresh within a few seconds. Matching should usually complete within seconds, while trip state changes are strongly consistent per trip. Location history is short-lived and access-controlled.

## Architecture

```mermaid
flowchart LR
  D[Driver apps] --> LOC[Location ingress]
  LOC --> K[Kinesis / Kafka by city]
  K --> GEO[Geo index workers]
  GEO --> R[(Redis / H3 cell index)]
  R --> MATCH[Dispatch service]
  P[Rider apps] --> API[Trip API]
  API --> MATCH
  MATCH --> TRIP[Trip state service]
  TRIP --> DB[(Trip database)]
  TRIP --> EVT[Outbox / event bus]
  EVT --> NOTIFY[Push and socket updates]
  ETA[ETA and pricing services] --> MATCH
```

Each city is a routing and capacity boundary. Driver telemetry flows through a regional stream into a short-lived geospatial index. The trip database is authoritative; the index is advisory and may be stale.

## APIs and data model

* `PUT /v1/drivers/me/location` accepts coordinates, timestamp, accuracy, heading, and monotonically increasing device sequence.
* `POST /v1/trips` accepts pickup/drop-off and an idempotency key.
* `POST /v1/trips/{id}/accept`, `/arrive`, `/start`, `/complete`, and `/cancel` perform guarded state transitions.
* `GET /v1/trips/{id}` returns current state and a privacy-filtered location view.

Store `DriverStatus(driverId, cityId, availability, lastSeen, cellId, version)` in the operational index and `Trip(tripId, riderId, driverId, state, version, timestamps, fareQuoteId)` in a transactional store. A trip's version and expected prior state enforce compare-and-swap transitions. Keep location events in a TTL-limited stream/store; do not make durable trip records depend on GPS samples.

## Dispatch and trip flow

Location updates are authenticated, rate-limited, validated for timestamp/accuracy, and dropped if out of order. Geo workers place available drivers into H3 cells with expiry. A request searches nearby cells, expands radius when needed, estimates ETA, and ranks candidates using pickup time, driver eligibility, and fairness. Dispatch offers are time-bounded; acceptance uses a conditional update so only one driver wins. The losing offer is canceled idempotently.

The trip service owns lifecycle transitions and publishes events through an outbox. Clients receive state updates via WebSocket/push and can recover by polling the trip API. Cancellation, reassignment, and pricing changes are explicit transitions with an audit trail. Only authorized participants see precise location; display precision decreases when a trip ends.

## Scaling, failures, and operations

Partition streams and indexes by city, split hot cells into subcells, and cap candidate scans. Batch low-value telemetry, discard stale updates, and use adaptive update rates based on movement. City-level circuit breakers isolate regional failures. If location data is stale, mark drivers unavailable for new matches rather than dispatching from an expired position. If the geo index fails, use a bounded fallback scan of recently active drivers or temporarily pause matching in that city; never weaken trip-state checks.

If dispatch workers fail after issuing an offer, offer expiry and idempotent transition keys enable recovery. If a rider/driver disconnects, trip state remains durable and notifications retry. A regional outage may require read-only trip status and operator-assisted recovery.

Track location age, geo-index lag, candidate count, dispatch latency, offer acceptance, duplicate transitions, unmatched requests, trip-state errors, and location-access audits. Alert per city on stale-location or dispatch SLO violations.

## Alternatives and tradeoffs

1. A geospatial database offers simpler queries but may struggle with very high update rates; an in-memory cell index is faster but requires rebuild and staleness handling.
2. Global dispatch centralizes supply but adds latency and failure coupling. City partitioning improves locality and isolation while requiring explicit boundary behavior.
3. First-available dispatch is cheap but less fair and may produce poor ETAs; ranking improves outcomes but needs explainability and safe fallback behavior.
