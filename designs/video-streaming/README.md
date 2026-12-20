# Global Video Streaming Platform

## Workload assumptions

Assume 20 million daily viewers, 1 million concurrent streams at peak, and 100,000 uploads/day with source files from hundreds of MB to tens of GB. Optimize playback startup and rebuffer rate globally; uploads and transcoding may be asynchronous. A title is playable once at least one approved rendition and its manifest are ready.

## Architecture

```mermaid
flowchart LR
  C[Creator client] --> UP[Upload API]
  UP -->|multipart URLs| SRC[(S3 source bucket)]
  SRC --> EVT[S3 event / queue]
  EVT --> WF[Step Functions]
  WF --> ENC[MediaConvert workers]
  ENC --> OUT[(S3 HLS / DASH renditions)]
  WF --> META[(Catalog and processing state)]
  V[Viewer] --> CDN[CloudFront CDN]
  CDN --> OUT
  V --> PLAY[Playback API]
  PLAY --> META
  PLAY --> DRM[Entitlement / license service]
  CDN --> LOG[Playback telemetry]
  LOG --> K[Kinesis]
  K --> WH[(Analytics lake)]
```

The control plane manages catalog, entitlements, and processing state; the media data plane serves immutable segments from object storage through a CDN. Step Functions coordinates retryable encoding stages. The diagram depicts AWS services as concrete equivalents; any managed encoder and CDN with the same durability and geographic coverage can be substituted.

## APIs and media model

* `POST /v1/uploads` creates an upload session and returns multipart URLs plus required checksums.
* `POST /v1/uploads/{id}/complete` verifies parts and starts processing.
* `GET /v1/videos/{id}/playback` returns a short-lived manifest URL and authorization token.
* `GET /v1/videos/{id}` returns catalog and processing state.

Store `Video(videoId, ownerId, sourceKey, status, metadata, policyVersion)`, `Rendition(videoId, codec, resolution, bitrate, manifestKey, checksum, state)`, and entitlement records separately. Keep source and rendition objects private and immutable; manifests reference versioned segment keys. Use HLS/DASH adaptive bitrate ladders and record codec/device compatibility.

## Upload and playback flows

The client uploads parts directly to object storage, retries failed parts, and completes with a checksum. The completion API validates object size and checksum before creating one idempotent processing job. The workflow probes media, validates policy, transcodes prioritized renditions, verifies output manifests, and atomically marks playback-ready. Each stage uses an idempotency key based on video version and profile; retries do not publish partial output.

Playback checks entitlement and geographic/device policy, returns a signed short-lived manifest URL, then the player selects renditions based on throughput and buffer. The CDN caches immutable segments by versioned URL. Token validation and origin access control prevent direct bucket access. Playback events are sampled/aggregated asynchronously and never block segment delivery.

## Scaling, failures, and observability

Use queue depth and age to autoscale encoding; prioritize newly uploaded and popular content, and cap per-tenant concurrency. Keep the origin private behind CDN origin access and use regional replication for high-demand assets. Cold content may be stored in lower-cost tiers with restore semantics stated to users.

If one rendition fails, publish only available renditions and let the manifest omit failed profiles. If processing stalls, expose status and resume from the last successful stage. If a region or CDN is unhealthy, route to another origin/CDN region; if all delivery paths fail, return a player-visible retryable error. A broken manifest must never be published as ready.

Monitor upload completion, checksum failures, processing queue age, per-stage retries, time-to-first-playable, playback startup/rebuffer rates, CDN hit ratio, origin errors, and regional availability. Alert on rising rebuffer rates and stalled workflows.

## Alternatives and tradeoffs

1. Transcoding on upload machines is operationally simple at low scale but couples uploads to CPU-heavy work and makes retries hard.
2. A single rendition saves storage but performs poorly across devices and network conditions.
3. Managed transcoding reduces fleet operations; self-managed encoders may lower unit cost and provide codec control but require capacity planning and patching.
