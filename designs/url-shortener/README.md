# Scalable URL Shortener

## Requirements and assumptions

Support link creation and management plus a highly available redirect path. Assume 100 million monthly active users, 2 billion active links, 10,000 create requests/s at peak, and 100,000 redirects/s at peak. A link record averages 1 KB; redirects should be served from a nearby cache when possible. A redirect may be eventually consistent with a just-completed edit, but a successful create must never return a code assigned to a different link.

Non-goals are clickstream reporting in the synchronous redirect path and guaranteeing that every click is counted during an analytics outage.

## Architecture

```mermaid
flowchart LR
  U[User / browser] --> CF[CloudFront]
  CF --> API[API Gateway]
  API --> C[Create and management service]
  C --> D[(DynamoDB links)]
  C --> R[(Code range allocator)]
  CF --> RED[Redirect service]
  RED -->|cache miss| D
  RED -->|asynchronous click event| K[Kinesis stream]
  K --> S3[(S3 data lake)]
  S3 --> BI[Analytics / Athena]
  A[Abuse and safety checks] --> C
```

CloudFront absorbs hot-link reads and terminates TLS. API Gateway routes authenticated writes separately from public redirects. The redirect service is stateless and reads a DynamoDB global table or regional replica. Kinesis buffers analytics independently of redirect availability; S3 is the durable analytical store.

## APIs and data model

* `POST /v1/links` accepts `url`, optional `alias`, and optional `expiresAt`; it requires an `Idempotency-Key` and returns `code`, `shortUrl`, and `createdAt`.
* `GET /{code}` returns `302 Found` with `Location`; invalid, disabled, or expired codes return `404` or `410`.
* `PATCH /v1/links/{code}` updates destination or expiry; `DELETE` disables a link.

`Link(code PK, ownerId, destination, createdAt, expiresAt, status, version)` is the authoritative record. Store a normalized destination and its hash for abuse checks, but never trust a client-supplied redirect target after creation. `CreateRequest(ownerId, idempotencyKey, code)` makes retries return the original result. Analytics events include code, time bucket, coarse region, and a privacy-reviewed client classification; avoid retaining raw IP addresses.

## Code allocation and request flows

For generated codes, allocate ranges of monotonically increasing 64-bit IDs to independent writers, encode IDs as base62, and use DynamoDB conditional writes as the final uniqueness check. Gaps are harmless; collision retries are bounded and alert if unexpectedly frequent. Range allocation is not required for custom aliases: reserve the alias with a conditional put, scoped globally or to a documented namespace. Reject reserved words and enforce ownership and rate limits.

On create, authenticate, validate scheme/host and destination policy, check abuse controls, reserve the idempotency key, allocate or reserve a code, and conditionally write the link. Return only after the record is durable. On redirect, check edge cache, consult the authoritative/replicated record on a miss, validate status and expiry, emit an analytics event without waiting for it, then return a `302`. Disable/delete writes invalidate edge entries; use short cache TTLs for mutable links and cache negative results only briefly.

## Scaling, failures, and operations

Partition by code hash to distribute reads. Provision/adapt capacity based on traffic and use edge caching for hot codes; a single viral code must not overload the database. Per-owner quotas, destination reputation checks, phishing/malware review, and emergency blocklists protect users. Expiry is enforced on reads, not by relying on TTL deletion timing; TTL is only storage cleanup.

If DynamoDB is unavailable, serve unexpired cached redirects and return a clear `503` on misses rather than guessing. Analytics backpressure must not delay redirects; drop or sample events only under a bounded, observable policy. Regional failover uses replicated records, explicit conflict rules for concurrent edits, and a runbook for cache invalidation.

Track create success/error and collision rates, redirect p50/p99, cache-hit ratio, lookup throttling, expired-link responses, stream lag, dropped events, and abuse blocks. Alert on redirect error budget burn and inability to persist creates.

## Alternatives and tradeoffs

1. A relational database with a unique index is simpler and offers transactions, but concentrated redirect traffic and global low-latency reads require careful sharding and replicas.
2. Pre-generated random codes avoid revealing creation volume but need collision retries and a larger namespace. Sequential IDs are compact and collision-free with range allocation, but can reveal approximate volume; signing/obfuscating IDs mitigates enumeration.
3. `301` redirects can be cached aggressively but clients may retain stale destinations after edits. Use `302` by default; offer immutable links only if product semantics explicitly permit permanent caching.
