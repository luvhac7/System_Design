# Search Autocomplete and Suggestions

## Workload assumptions

Assume 50 million daily users, 100,000 queries/s peak, and a corpus of tens of millions of active terms with rapidly changing popularity. P99 suggestion latency target is under 100 ms. Suggestions may be eventually consistent within minutes; privacy and deletion controls are required for personalized signals.

## Architecture

```mermaid
flowchart LR
  C[Client] --> CDN[Edge cache]
  CDN --> API[Autocomplete API]
  API --> STATIC[(Sharded FST / trie)]
  API --> HOT[(Hot-prefix cache)]
  API --> PERSONAL[(Private user signal store)]
  Q[Search query events] --> K[Stream aggregation]
  K --> RANK[Popularity and trend ranker]
  RANK --> O[(Immutable index snapshots)]
  O --> STATIC
  D[Deletion / privacy events] --> K
```

The serving path reads a compact immutable prefix index plus a small mutable popularity overlay. A query service merges candidates with optional user-level personalization. Query telemetry is aggregated separately and must pass privacy thresholds before influencing global suggestions.

## API and index model

* `GET /v1/suggest?q=...&locale=...&limit=...` returns normalized suggestions with type and optional display metadata.
* `POST /v1/suggest/feedback` accepts a suggestion ID and explicit feedback; it does not accept arbitrary profile data.

Build a minimal finite-state transducer (FST) or compressed trie from normalized terms. Each terminal stores top-k candidate IDs and coarse popularity features, not raw query histories. A per-prefix overlay contains recent counts with expiry. Typo tolerance uses a bounded edit-distance lookup or a separate phonetic/token index only when exact-prefix recall is low. Personalization signals are keyed by user, access-controlled, expire quickly, and are excluded from global training unless aggregated above privacy thresholds.

## Indexing and query flow

Ingest query events through a stream, filter bots and sensitive patterns, normalize locale/case, enforce minimum frequency and distinct-user thresholds, then compute decayed popularity and trend scores. Build versioned index snapshots offline, validate size/quality, and atomically swap serving pointers. Deletions and takedown events flow through a high-priority overlay immediately, then are removed from the next full snapshot.

At query time, normalize input, route by locale/prefix shard, consult the cache and static index, retrieve bounded candidates, blend popularity/freshness with optional user affinity, filter blocked/deleted terms, and return a small result set. A fallback returns exact popular-prefix matches without personalization or typo expansion.

## Scaling, safety, and observability

Partition by locale and prefix range; cache frequent prefixes at the edge and split exceptionally hot prefixes by suffix range or replicated read shards. Avoid unbounded trie scans and apply request limits. Backpressure event ingestion separately from serving; if index updates lag, continue serving the last known-good snapshot and expose its version. If personalization is unavailable, return global suggestions.

Do not expose another user's query history. Suppress rare or sensitive terms, expire raw events quickly, and provide deletion workflows that invalidate cache and overlay entries. Track p50/p99 latency, index age, cache hit rate, candidate fanout, typo fallback rate, deletion propagation time, and event lag. Alert on stale snapshots and privacy filter failures.

## Alternatives and tradeoffs

1. A relational `LIKE 'prefix%'` index is simple but struggles with ranking, typo tolerance, and very high QPS.
2. A full search engine supports fuzzy retrieval and rich ranking but costs more latency and memory than an FST optimized for prefixes.
3. A compressed FST is memory-efficient and fast but expensive to update in place; immutable snapshots plus overlays trade freshness for predictable serving.
