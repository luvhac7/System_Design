# Payment Processing and Ledger

## Goals and trust boundaries

Assume millions of payment intents/day with bursts during sales. Process authorization, capture, partial/full refunds, provider callbacks, and reconciliation while preserving an auditable financial record. The application stores provider tokens and references, never raw card numbers or security codes. Card entry is handled by a PCI-compliant hosted field/SDK; the PSP tokenizes sensitive data.

```mermaid
flowchart LR
  C[Customer] --> UI[Hosted payment fields]
  UI --> PSP[PCI-compliant PSP]
  C --> API[Payment API]
  API --> ORCH[Payment orchestrator]
  ORCH --> DB[(Intent and idempotency DB)]
  ORCH --> PSP
  PSP -->|signed webhook| WH[Webhook receiver]
  WH --> K[Durable event queue]
  K --> ORCH
  ORCH --> LEDGER[(Append-only double-entry ledger)]
  ORCH --> OUT[Outbox]
  OUT --> ORD[Merchant order service]
  REC[Reconciliation jobs] --> PSP
  REC --> LEDGER
```

Only the browser-to-PSP hosted fields and the PSP itself handle card entry. Internal services exchange opaque PSP tokens and payment references. Webhooks are untrusted until signature, timestamp, and replay checks pass.

## APIs and ledger model

* `POST /v1/payment-intents` creates an intent with amount, currency, merchant, and idempotency key.
* `POST /v1/payment-intents/{id}/confirm` requests authorization/capture using a tokenized payment method.
* `POST /v1/payment-intents/{id}/capture` captures an authorized amount; `POST .../refunds` creates a full/partial refund.
* Provider webhooks are accepted only on a dedicated signed endpoint.

`PaymentIntent(id, merchantId, amount, currency, state, providerRef, version)` holds workflow state. `Idempotency(merchantId, key, requestHash, resultRef)` prevents duplicate operations and rejects key reuse with a different payload. The append-only ledger records balanced debit/credit entries with currency, source event, and posting time. For each journal transaction, total debits equal total credits per currency; posted entries are never edited, only reversed by compensating entries. Available balances are derived from ledger entries or verified materialized views.

## Processing and callback flow

Create the intent and idempotency record transactionally. Call the PSP with a stable provider idempotency key derived from the internal operation. Persist the provider response and append ledger entries only for confirmed financial events. If the call times out, mark `UNKNOWN` and query/reconcile with the PSP before retrying; never create a new logical charge with a fresh key.

Webhook processing verifies signature and timestamp, deduplicates provider event ID, then stores the event durably before acknowledging. Events may arrive late or out of order: apply transitions only if valid for the current state and use provider lookup to resolve ambiguity. Refunds have their own idempotency keys and ledger transactions. Downstream order notifications publish through an outbox after the state and ledger commit.

## Scaling, failure handling, and observability

Partition by merchant/payment intent, encrypt sensitive references, restrict access, and retain only data required for audit and disputes. Apply per-merchant rate limits and circuit breakers per PSP. If a PSP is unavailable, preserve intent state and return pending/retryable status. If the ledger is unavailable, do not report financial success until its durable transaction can be committed. A reconciliation job compares internal intents and ledger totals to PSP settlement files and reports mismatches for controlled repair.

Track authorization/capture/refund latency and outcomes, `UNKNOWN` age, webhook signature failures, duplicate/out-of-order callbacks, ledger imbalance (must remain zero), reconciliation drift, and PSP-specific error rates. Alert on any imbalance, stuck unknown payment, or sustained settlement mismatch.

## Alternatives and tradeoffs

1. A mutable balance table is fast but hard to audit and repair. An append-only double-entry ledger costs more storage and write discipline but provides explainability.
2. Synchronous provider calls simplify the API response but are fragile under timeouts. Durable asynchronous intents expose pending state but recover safely.
3. One PSP is simpler; multiple providers improve resilience and routing economics but require token portability decisions, per-provider idempotency, and reconciliation adapters.
