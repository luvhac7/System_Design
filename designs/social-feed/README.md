# Personalized Social Media Feed

## Workload and goals

Assume 100 million daily users, 5 million posts/minute at peak, and a read-heavy home feed with a long tail of creators plus celebrity accounts with tens of millions of followers. Return a ranked, paginated feed quickly while honoring privacy and deletion changes. Feed freshness is eventual (target a few seconds); authorization is not eventual.

## Architecture

```mermaid
flowchart LR
  U[Clients] --> API[Feed and post API]
  API --> POST[(Post store)]
  API --> REL[(Follow graph)]
  POST --> EVT[Transactional outbox]
  EVT --> K[Kafka]
  K --> FAN[Hybrid fan-out workers]
  REL --> FAN
  FAN --> IN[(Inbox/feed cache)]
  API --> RANK[Ranker]
  IN --> RANK
  POST --> RANK
  RANK --> API
  MOD[Privacy and moderation events] --> K
  K --> INV[Feed invalidation workers]
```

The post store is authoritative; feed entries are derived. Kafka-backed workers fan out ordinary creators' posts into follower inboxes, while celebrity posts are fetched at read time or through a small shared candidate cache. The ranker merges candidates with freshness and relevance signals.

## APIs and data model

* `POST /v1/posts` creates a post with visibility and media references.
* `GET /v1/feed?cursor=...&limit=...` returns ranked items and an opaque cursor.
* `POST /v1/follows/{userId}` and `DELETE` update the graph.
* `PATCH /v1/posts/{id}` edits visibility/content; `DELETE` tombstones it.

Store `Post(postId, authorId, createdAt, visibility, contentRef, version, status)`, directed follow edges, and derived `FeedEntry(viewerId, postId, source, scoreFeatures, insertedAt)`. The cursor encodes a stable snapshot boundary and tie-break key; never use offset pagination over a changing list. Media lives in object storage and is served through a CDN after authorization.

## Write and read paths

Post creation validates audience and moderation policy, commits the post plus an outbox record, and returns after durable storage. The event is partitioned by author. Workers page the follower graph and insert inbox entries idempotently; backlogs are prioritized by active followers and age. Very large accounts bypass full fan-out to avoid write amplification.

Feed reads fetch a bounded window of inbox candidates, merge recent celebrity candidates, filter against current post status and viewer authorization, rank, and return a cursor. Ranking can use engagement and affinity features, with a chronological fallback if the model is unavailable. Follow graph changes and privacy transitions emit invalidations; read-time authorization remains the safety check, so stale feed entries never grant access.

## Scaling and failure handling

Shard inboxes by viewer and time bucket; cap stored candidates per viewer and regenerate older windows as needed. Batch graph traversal, apply per-author fan-out quotas, and isolate celebrity/hot-author queues. Stable pagination uses the cursor snapshot and deterministic tie-breaks. Ranking feature freshness is separate from post visibility correctness.

If fan-out is delayed, reads combine existing inbox data with recent followed-author posts for a bounded window. If ranker fails, return chronological results. If the graph is unavailable, serve only candidates whose access can be verified; do not broaden visibility. Deletes and privacy changes propagate through prioritized tombstones and are checked synchronously on reads. Moderation hides are fail-closed.

Track feed latency and freshness, queue lag by author class, fan-out completion, ranker fallback rate, stale-entry filtering, privacy denials, and delete propagation time. Alert on invalidation lag and unexpected feed amplification.

## Alternatives and tradeoffs

1. Fan-out-on-write is fast for reads but explodes for celebrities and follow spikes.
2. Fan-out-on-read minimizes write amplification but makes reads expensive and less predictable.
3. A hybrid gives low-latency reads for normal accounts and bounded work for celebrities, at the cost of more complex candidate merging and consistency management.
