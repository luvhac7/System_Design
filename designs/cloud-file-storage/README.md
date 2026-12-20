# Cloud File Storage and Sync

## Workload assumptions

Assume 20 million users, 100 million active devices, and hundreds of PB of file bytes. Metadata operations are small and frequent; uploads/downloads are large and bandwidth-heavy. File bytes and metadata use separate paths. Uploads are resumable, each published version is immutable, and sync is eventually consistent across devices.

## Architecture

```mermaid
flowchart LR
  C[Desktop / mobile clients] --> API[Metadata and sync API]
  API --> META[(Metadata database)]
  API --> AUTH[Authorization service]
  C -->|presigned multipart upload| S3[(Versioned object storage)]
  S3 --> EVT[Object completion event]
  EVT --> VERIFY[Checksum and scan workers]
  VERIFY --> META
  META --> K[Change event stream]
  K --> SYNC[Sync notification service]
  SYNC --> C
  C --> CDN[Download CDN]
  CDN --> S3
```

Metadata and permission checks are handled by the control plane; object storage serves encrypted, immutable bytes. Change events notify clients, which reconcile against the authoritative change cursor rather than relying on notification delivery.

## APIs and data model

* `POST /v1/files/uploads` creates a version upload session and returns multipart URLs.
* `POST /v1/uploads/{id}/complete` submits part checksums and commits the upload.
* `GET /v1/files/{id}/download` returns an authorized short-lived download URL.
* `GET /v1/changes?cursor=...` returns changes since a durable cursor.
* `POST /v1/files/{id}/move` and `/share` use `If-Match` metadata versions.

Store `File(fileId, parentId, ownerId, name, currentVersion, metadataVersion, tombstone)`, `FileVersion(fileId, versionId, objectKey, size, checksum, createdBy, createdAt)`, `Permission(resourceId, principalId, role, inherited)`, and `UploadSession(uploadId, expectedParts, completedParts, expiresAt, state)`. Names are unique within a parent by a database constraint. Share links are unguessable, revocable capability records with scope and expiry.

## Upload, download, and sync flows

The client creates an upload session with file size and expected checksum, uploads independent parts directly to private object storage, and resumes only missing parts after interruption. Completion verifies all parts and checksum, scans the object, then atomically publishes a new immutable version and increments metadata version. Incomplete sessions expire and their parts are garbage-collected.

Downloads authorize against current permissions before issuing a short-lived URL; CDN cache keys include immutable version IDs. Sync clients store a cursor, receive a best-effort push notification, and fetch ordered changes; missed notifications are recovered by polling. Concurrent metadata edits use optimistic version checks. Concurrent content uploads create sibling versions or a conflict copy rather than silently overwriting one another. Rename/move operations update metadata transactionally and emit one ordered change event.

## Scaling and failure handling

Shard metadata by account or namespace, keep permission checks close to metadata, and isolate large tenants. Store bytes in regional object storage with lifecycle tiers and optional cross-region replication. Search indexes are derived and never authorize downloads. A deletion first creates a tombstone, revokes links, and then asynchronously removes object versions according to retention policy.

If object upload fails, the client retries parts using the same session. If metadata commit fails after upload completion, a reconciler discovers verified orphan objects and either completes or expires the session. If change notifications fail, cursors preserve correctness. If authorization is unavailable, do not issue new download URLs.

Observe upload resume/completion, checksum mismatch, orphan-object age, sync cursor lag, conflict-copy rate, permission denial, CDN cache hit rate, and deletion propagation. Alert on stale permission indexes and unbounded orphan growth.

## Alternatives and tradeoffs

1. Store bytes in a relational database for transactional simplicity, but this is expensive and poorly suited to large objects.
2. Use mutable object keys for updates, which is simple but makes caching and recovery unsafe; immutable versions cost storage but enable integrity and history.
3. Full client-side peer synchronization reduces server bandwidth but complicates access revocation, conflict resolution, and device availability.
