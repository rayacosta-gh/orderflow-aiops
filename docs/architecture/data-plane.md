# Data plane: schema and event contracts (Phase 6)

Before any Postgres/Kafka infra or service code exists, this doc fixes the
shapes that all three services must agree on: the `orders` table, the two
Kafka event payloads, delivery semantics, and versioning stance. It exists
so the Go/Python/Java implementations in Phase 6b aren't discovering the
contract independently in three languages — they implement this doc.

## `orders` table (PostgreSQL)

```sql
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    status          TEXT NOT NULL DEFAULT 'received'
                    CHECK (status IN ('received', 'validated', 'fulfilled',
                                       'shipped', 'rejected')),
    customer_name   TEXT NOT NULL,
    customer_email  TEXT NOT NULL,
    address         TEXT NOT NULL,
    phone           TEXT NOT NULL,
    item_sku        TEXT NOT NULL,
    quantity        INTEGER NOT NULL CHECK (quantity > 0),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE order_status_history (
    id              BIGSERIAL PRIMARY KEY,
    order_id        UUID NOT NULL REFERENCES orders(id),
    status          TEXT NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_order_status_history_order_id ON order_status_history(order_id);
```

`order_status_history` exists separately from `orders.status` because the
fulfillment-worker SLIs in `docs/slo/fulfillment-worker.md` measure
*transition timing* (`received`→`fulfilled` under 5s, event processing
success rate) — that requires timestamped rows per transition, not just the
current status on the `orders` row. `orders.updated_at` reflects only the
latest transition; the history table is the source of truth for latency
math and burn-rate queries in Phase 7.

For that to be true, the `received` transition itself must be a row in
this table, not just implied by `orders.created_at`. order-api writes the
initial `order_status_history` row (`status = 'received'`) in the same
transaction as the `orders` insert — it does not defer that to
fulfillment-worker. Without this, latency math would have to fall back to
`orders.created_at` as a second, undeclared source of truth for the start
of the `received`→`fulfilled` window.

## Status machine

The full machine — `received` → `validated` → `fulfilled` → `shipped`,
with `rejected` as an alternate terminal state — is owned entirely by
fulfillment-worker, per `docs/slo/fulfillment-worker.md`. On consuming one
`orders.created` event, fulfillment-worker runs its three simulated steps
in sequence, writing an `order_status_history` row and publishing one
`orders.status-changed` event after each transition that actually happens:

1. Simulated inventory check → `validated`, or → `rejected` (terminal) if
   the simulated check fails. `rejected` is only reachable from this step;
   it is a valid outcome the fulfillment-worker SLI explicitly excludes
   from "processing failure," not an error path.
2. Simulated payment authorization → `fulfilled`.
3. Simulated shipping trigger → `shipped`.

order-api never writes to `order_status_history` beyond the initial
`received` row, and never decides `validated`/`fulfilled`/`shipped`/
`rejected` — those four are entirely fulfillment-worker's call.

### Field classification

Per the project brief's public/internal/restricted scheme:

| Column | Classification | Notes |
|---|---|---|
| `id` | public | Order ID, safe to return to any caller |
| `status` | public | |
| `customer_name` | **restricted** | |
| `customer_email` | **restricted** | Not in original brief's example list, but same sensitivity class as name/address/phone |
| `address` | **restricted** | |
| `phone` | **restricted** | |
| `item_sku` | internal | Not customer-identifying, but not public catalog data either |
| `quantity` | internal | |
| `created_at` / `updated_at` | internal | |
| `order_status_history.status` / `occurred_at` | internal | |

order-api's response-serialization layer must filter `customer_name`,
`customer_email`, `address`, `phone` based on caller role, and emit an
audit log line (`log_type: "audit"`) every time a response actually
includes one of those fields — per
`docs/slo/order-api.md#data-access-compliance-not-error-budgeted`. This is
a pass/fail invariant covered by a test, not an SLO.

### Role model

This project has no authentication phase, so "caller role" is deliberately
minimal rather than a real authn/authz system: order-api reads a
`X-Caller-Role` request header, valued `internal` or `external`, defaulting
to `external` when absent or unrecognized. Only `internal` may receive
`customer_name`/`customer_email`/`address`/`phone` in a response; `external`
never does, regardless of which order it's asking about. Every response to
an `internal` caller that actually includes a restricted field gets the
audit log line described above. This is a scope simplification, not a
placeholder for a "real" role system — same spirit as the unversioned Kafka
payload decision below.

## Kafka event payloads

Two topics: `orders.created`, `orders.status-changed`. JSON payloads,
one event per Kafka message, order ID as the partition key on both topics
(guarantees per-order ordering without requiring a single partition).

### `orders.created`

Published once, by order-api, immediately after the DB write succeeds.

```json
{
  "event_type": "order.created",
  "order_id": "018f...-uuid",
  "item_sku": "WIDGET-42",
  "quantity": 3,
  "created_at": "2026-07-16T14:32:00Z"
}
```

No restricted fields (`customer_name`, `customer_email`, `address`,
`phone`). fulfillment-worker only needs `item_sku`/`quantity` to simulate
inventory/payment/shipping — it never needs to see who the customer is.
If a future consumer genuinely needs customer PII, it should look it up
from Postgres directly (where access is audited), not receive it
passively over Kafka where every consumer of the topic would get it
whether it needs it or not.

### `orders.status-changed`

Published once per transition, by fulfillment-worker, after both the
Postgres write (`orders.status` + `order_status_history` insert) succeeds.

```json
{
  "event_type": "order.status_changed",
  "order_id": "018f...-uuid",
  "status": "fulfilled",
  "occurred_at": "2026-07-16T14:32:03Z"
}
```

No restricted fields — same reasoning as above. notification-service logs
"order X changed to status Y"; it doesn't need name/address/phone to do
that.

## Idempotency / delivery semantics

Kafka's default is at-least-once delivery (no exactly-once/transactional
producer/consumer setup at this project's scale) — so a consumer may see
the same event twice on redelivery (e.g. after a consumer restart before
offset commit).

- **fulfillment-worker**, consuming `orders.created`: re-processing the
  same `order_id` must not double-run the inventory/payment/shipping
  simulation. Guard by checking the order's current `status` in Postgres
  before acting — if it's already past `received`, treat the event as
  already handled and skip (log it, don't error). This check-then-act is
  only safe with a single fulfillment-worker instance; it's a genuine
  TOCTOU race under concurrent instances. That's fine through Phase 8 —
  this project runs one instance — but Phase 9 (EKS) implies horizontal
  scaling, so a multi-instance deployment must first change this to a
  conditional update (`UPDATE orders SET status = ... WHERE id = ... AND
  status = 'received'`, checking rows-affected) or a `SELECT ... FOR
  UPDATE`, not the current check-then-act.
- **notification-service**, consuming `orders.status-changed`: logging the
  same notification twice for the same `(order_id, status)` pair is
  low-stakes (per `docs/slo/notification-service.md`, this is explicitly
  the lowest-stakes service) but should still dedupe on
  `(order_id, status)` if convenient, to keep notification counts from
  Phase 7's `notifications_sent_total` metric meaningful.
- **order-api**, producing `orders.created`: if the Kafka publish fails
  after the Postgres write succeeds, the order still exists with status
  `received` — that's an acceptable stuck state, recoverable by Phase 7/8
  remediation tooling later, not something order-api retries synchronously
  in the request path (retrying a publish inside the HTTP handler would
  blow past the 300ms latency SLO).
- **order-api**, receiving the initial creation request itself: a client
  retrying a timed-out or dropped request can create two `orders` rows for
  what the customer considers one order. There is no idempotency key
  (client-supplied or otherwise) to collapse this. Out of scope by
  deliberate choice for this portfolio project's scale, not an oversight —
  flagged here rather than silently assumed away.

## Versioning stance

Payload schemas are **unversioned** for now: no `schema_version` field, no
schema registry, single consumer group per topic. This is a deliberate
scope decision, not an oversight — a portfolio project running one
producer and one consumer per topic locally has no rolling-deploy
schema-compatibility problem to solve. Revisit only if Phase 9 (EKS) or
Phase 10 introduces multiple producer/consumer versions running
concurrently.

## What Phase 6b implements against this doc

- order-api: `orders` table write + initial `order_status_history`
  (`received`) row in one transaction, `orders.created` publish,
  role-based restricted-field filtering + audit logging.
- fulfillment-worker: `orders.created` consume (idempotent, single-instance
  assumption), full status-machine simulation (`validated`/`fulfilled`/
  `shipped`/`rejected`), `order_status_history` writes and
  `orders.status-changed` publish per transition.
- notification-service: `orders.status-changed` consume, mock notification
  log line.
