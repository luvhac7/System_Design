# E-Commerce Catalog, Cart, and Checkout

## Workload and consistency

Assume 50 million customers, 10 million SKUs, 100,000 catalog reads/s peak, and 5,000 checkout attempts/s peak with seasonal bursts. Catalog/search may be eventually consistent. Price and inventory must be revalidated during checkout. A successful order must have a durable reservation and a single logical payment operation.

## Architecture

```mermaid
flowchart LR
  U[Web / mobile] --> CDN[CloudFront]
  CDN --> API[API Gateway]
  API --> CAT[Catalog and search API]
  CAT --> IDX[(OpenSearch index)]
  CAT --> PROD[(Product database)]
  API --> CART[Cart service]
  CART --> CDB[(Cart store)]
  API --> CO[Checkout orchestrator]
  CO --> PRICE[Pricing / promotions]
  CO --> INV[Inventory reservation service]
  INV --> STOCK[(Inventory ledger)]
  CO --> PAY[Payment provider adapter]
  PAY --> PSP[External PSP]
  CO --> ORD[(Order database)]
  CO --> EVT[Outbox / event bus]
```

Catalog is optimized for read scale; checkout is an independent transactional path. An orchestrated saga coordinates reservation, payment, and order confirmation without holding a database transaction across remote calls.

## APIs and data model

* `GET /v1/products?query=...` and `GET /v1/products/{sku}` serve catalog data.
* `PUT /v1/carts/{id}/items` updates a customer cart with quantity and selected options.
* `POST /v1/checkouts` accepts cart version, shipping choice, and an `Idempotency-Key`.
* `GET /v1/orders/{id}` returns the durable order state.

Store products and denormalized search documents separately. `Cart(ownerId, version, items, updatedAt)` is mutable and can expire. `Stock(sku, locationId, onHand, reserved, version)` is owned by a single inventory partition. `Reservation(reservationId, orderId, sku, quantity, expiresAt, state)` records each hold. `Order(orderId, customerId, state, total, currency, idempotencyKey)` and line items are immutable after confirmation except through explicit adjustments.

## Checkout flow and oversell prevention

At checkout, validate the cart version, price rules, tax/shipping quote, and customer eligibility. Reserve each SKU using an atomic conditional decrement (`available >= requested`) and an idempotent reservation ID. For multi-SKU carts, use a saga: reserve all lines, release successful holds if any line cannot be acquired, and expire abandoned holds. Hold lifetime is short and renewed only while an active checkout progresses.

Authorize payment using a provider token, persist the authorization result, then create the order and confirm reservations. Capture at the business-defined point (for example, fulfillment release). If payment succeeds but order persistence times out, retry with the same provider idempotency key and reconcile by querying the provider. On failure, void authorization and release inventory. Compensation is itself idempotent and recorded.

## Scaling, failure handling, observability

Serve catalog reads from CDN/search replicas and rebuild search indexes from the product database event log. Partition carts by customer. Partition stock by SKU and fulfillment location; hot SKUs receive a serialized reservation queue or a single logical inventory owner to avoid split-brain overselling. Use per-customer checkout limits and queue admission during promotions.

If search is stale, display results but always recheck current price/stock. If inventory is unavailable, fail checkout safely rather than assume stock. If the payment provider is degraded, keep carts and allow retry without duplicating orders. A periodic sweeper expires stale reservations and reconciles stuck saga states from durable records.

Measure search freshness, add-to-cart errors, reservation conflicts, checkout completion and latency, stuck saga age, payment authorization/capture mismatch, and oversell incidents. Alert on reservation backlog and reconciliation drift.

## Alternatives and tradeoffs

1. A single relational database with ACID checkout is straightforward but harder to scale globally and can couple catalog reads to transactions.
2. Fully distributed inventory writes maximize throughput but complicate global stock correctness. A single owner per SKU/location and explicit reservation ledger favor correctness.
3. Two-phase commit across inventory and payment is brittle across network failures; a saga accepts temporary states and requires compensations and reconciliation.
