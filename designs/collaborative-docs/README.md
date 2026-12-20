# Collaborative Document Editing

## Goals and assumptions

Support many concurrent editors with low perceived latency, durable history, offline reconnect, presence, and permissions. Assume 10 million daily editors and a long tail of documents with occasional hot documents. Edits should converge despite concurrent arrival order. This design chooses a sequence CRDT (Yjs-style) for rich text and structured blocks; the server remains the authorization and persistence authority.

## Architecture

```mermaid
flowchart LR
  C[Browser / mobile clients] --> WS[Regional WebSocket gateway]
  WS --> AUTH[Document authorization]
  WS --> DOC[Document session workers]
  DOC --> LOG[(Durable operation log)]
  DOC --> SNAP[(Snapshot object store)]
  LOG --> REPLAY[Replay and compaction workers]
  REPLAY --> SNAP
  DOC --> PRES[Ephemeral presence store]
  DOC --> EVT[Permission and lifecycle events]
  EVT --> DOC
```

Clients optimistically apply CRDT updates locally and exchange compact updates through a document session. Session workers batch and append updates before acknowledging durability; presence is ephemeral and not part of document content.

## APIs and document model

* `POST /v1/documents` creates a document and grants initial permissions.
* `GET /v1/documents/{id}/sync?stateVector=...` returns missing CRDT updates or a snapshot.
* WebSocket `join`, `update`, `ack`, `presence`, and `leave` events carry document ID, client ID, and update ID.
* `GET /v1/documents/{id}/versions` lists named snapshots/history; restore creates a new revision.

Store `Document(id, ownerId, permissionEpoch, schemaVersion, currentSnapshot, status)`, append-only `Update(documentId, updateId, actorId, permissionEpoch, payload, receivedAt)`, and snapshots containing a CRDT state vector plus compacted state. De-duplicate by `(documentId, updateId)`. Preserve provenance and retention metadata separately from content. Large binary attachments are external immutable objects referenced by document nodes.

## Edit, reconnect, and authorization flows

On join, authenticate the user and check document permission at the current epoch. The worker sends a snapshot or updates missing from the client's state vector. The client applies local changes immediately and streams CRDT updates. Updates merge deterministically using stable element IDs and causal metadata, so concurrent inserts/deletes converge regardless of delivery order. The server validates schema, size, update rate, and permission epoch, appends the update, then acknowledges.

After reconnect, the client presents a state vector and local pending updates. The server exchanges missing updates; retries are idempotent. Periodic snapshots compact old updates, while retained checkpoints support history and recovery. Permission revocation increments `permissionEpoch`, closes active sessions, and rejects updates created under an obsolete epoch; already accepted updates remain in the audit/history policy.

## Scaling, failures, and operations

Partition by document ID and keep one logical writer/session owner per hot document while allowing multiple front-end gateways. Batch small updates, cap update size/rate, and move very hot documents to dedicated workers. Presence has leases and can be dropped under load without affecting edits. Large documents use incremental snapshots, lazy sections, and bounded replay.

If a worker fails, clients reconnect elsewhere and replay from the durable log/snapshot. Do not acknowledge an update before durable append. If persistence is unavailable, keep bounded client-local pending edits and report that they are not yet synced. If authorization is uncertain, fail closed. Compaction is retryable and never deletes the last valid snapshot.

Track edit-to-ack latency, reconnect convergence time, log lag, snapshot age, duplicate suppression, hot-document load, permission revocation latency, and rejected update rates. Alert on documents whose replay or compaction exceeds operational limits.

## Alternatives and tradeoffs

1. Operational Transformation centralizes transformation at a sequencer and can use less per-character metadata, but offline multi-master merging is more involved.
2. CRDTs support offline convergence and multi-region merge, at the cost of metadata overhead and more careful garbage collection.
3. A single global sequencer simplifies order but raises latency and creates a bottleneck; per-document session ownership keeps ordering local and can fail over through durable replay.
