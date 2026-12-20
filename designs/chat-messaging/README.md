# Real-Time Chat and Messaging

## Requirements and assumptions

Support one-to-one and group conversations, multiple devices, online delivery, offline synchronization, receipts, and attachment sharing. Assume 50 million daily users, 5 million concurrent WebSockets, 100,000 messages/s peak, and groups up to 10,000 members. Messages are durable once acknowledged. Delivery is at-least-once; clients deduplicate by message ID. Ordering is strict within a conversation, not across conversations.

## Architecture

```mermaid
flowchart LR
  C[Mobile / web clients] --> GW[Regional WebSocket gateways]
  GW --> AUTH[Auth and connection registry]
  GW --> API[Message API]
  API --> K[Kafka, partitioned by conversation]
  K --> P[Persistence consumers]
  P --> DB[(Partitioned message store)]
  P --> OUT[Fan-out and receipt service]
  OUT --> GW
  OUT --> PUSH[Push notification workers]
  PUSH --> APNS[APNs / FCM]
  C --> UP[Presigned attachment upload]
  UP --> S3[(Encrypted object storage)]
```

Gateways maintain transient connections and presence; they do not own message history. Kafka provides per-conversation ordering and absorbs bursts. Consumers persist before dispatch. Push notifications carry a wake-up and opaque conversation reference, not message content by default.

## APIs and storage model

* `POST /v1/conversations/{id}/messages` accepts `clientMessageId`, body or attachment references, and a per-conversation client sequence.
* `GET /v1/conversations/{id}/messages?after={cursor}&limit=...` resumes history.
* `POST /v1/conversations/{id}/receipts` advances delivered/read cursors.
* WebSocket events: `message`, `ack`, `receipt`, `presence`, and `sync_required`.

Store `Conversation(id, memberVersion, nextSequence)`, `Message(conversationId, sequence, messageId, senderId, createdAt, payloadRef, expiry)`, and per-user/device delivery cursors. Use `(conversationId, sequence)` as the ordering key and a unique constraint on `(senderId, clientMessageId)` for retry deduplication. Keep attachment bytes in S3, encrypted with customer-managed keys where required; metadata and access grants remain in the message service.

## Send, fan-out, and reconnect flows

The sender submits an authenticated message with an idempotency key. The API verifies membership and payload limits, appends to the conversation partition, persists the assigned sequence, and acknowledges only after durable replication. Consumers fan out to currently connected member devices, update delivery cursors, and enqueue push notifications for offline users. Large groups use a per-conversation stream and bounded fan-out batches; clients can fetch history rather than requiring every device to receive every socket event.

On reconnect, a client authenticates, presents its last acknowledged sequence per conversation, and pages missing messages. Duplicate socket delivery is harmless because `messageId` and sequence are stable. Receipts are monotonic cursors and can be coalesced. Membership changes increment `memberVersion`; authorization is checked on every history fetch and again before dispatch to avoid leaking messages to removed members.

## Scaling, failures, and observability

Shard conversations by stable hash; isolate very hot groups onto dedicated partitions or hierarchical fan-out workers. Enforce quotas on connection count, message size, send rate, and group membership. Presence is ephemeral with leases and can be approximate. Attachment downloads use short-lived authorized URLs.

If a gateway fails, clients reconnect to another region and resume from cursors. If Kafka is unavailable, reject new messages with retryable errors rather than acknowledging unpersisted data. If push providers fail, retain retryable notification tasks; message delivery and history remain available. Replication lag and retention policy define recovery-point objectives. Data deletion and legal retention follow explicit per-product policy.

Measure accepted-to-durable latency, per-conversation queue age, duplicate suppression, reconnect success, offline backlog, push outcomes, storage lag, and authorization denials. Alert on growing consumer lag, hot partitions, and elevated send failures.

## Alternatives and tradeoffs

1. Direct gateway-to-database writes are simpler but make burst handling, ordering, and replay more difficult. A partitioned log adds operational cost in exchange for buffering and deterministic replay.
2. Global ordering is expensive and unnecessary for independent conversations; ordering by conversation preserves user expectations with horizontal partitioning.
3. Fan-out-on-write gives fast small-group delivery but is costly for huge groups. Hybrid fan-out plus history pull bounds work while preserving fast delivery for ordinary conversations.
