# Core Behavior Specification (v1)

## 1. Purpose

Define the behavior and guarantees of the Event Core as a durable append log.

This file owns only core behavior. Producer-facing auth/payload policy is defined in [admission-behavior.md](./admission-behavior.md).
Canonical envelope shapes are defined in [envelope-definition.md](./envelope-definition.md).

## 2. Ownership Boundary

Core owns:

* append admission at envelope/invariant level
* canonical metadata assignment (`id`, `recorded_at`, `partition`)
* durable immutable persistence
* ingestion idempotency truth via `(source, ingest_key)`
* fetch with minimal envelope filtering
* partition routing from `key`

Core does not own:

* payload business schema validation
* producer authentication/authorization
* tenant quotas/rate policy
* scheduling, retries, claiming, worker assignment
* relay cursor state (`read_cursor`, `commit_cursor`)

## 3. Canonical Contracts

### 3.1 Append

```text
append(event: ProducerEnvelope) -> AppendAck
```

`AppendAck`:

```json
{
  "event_id": "01HZ...",
  "partition": "agents",
  "duplicate": false
}
```

Contract:

* success means event is durably committed or identified as an existing duplicate
* no asynchronous "accepted for later append" mode
* duplicate detection returns canonical existing `event_id`

### 3.2 Fetch

```text
fetch(after_cursor, filter, limit) -> FetchResult
```

`FetchResult`:

```json
{
  "events": [],
  "next_cursor": "01HZ..."
}
```

Contract:

* returns immutable stored events ordered by append order
* `next_cursor` is the `id` of the last returned event
* minimal filter fields only: `partition`, `type_prefix`, `source`, `key`
* caller must keep filter criteria stable across pages

### 3.3 Available Endpoints (Local)

| Method | Endpoint | Primary Caller | Purpose |
| --- | --- | --- | --- |
| `POST` | `/core/append` | Admission | Internal append endpoint returning canonical `AppendAck` |
| `POST` | `/core/fetch` | Relay or internal clients | Internal fetch endpoint using cursor + minimal envelope filter |

Admission-owned endpoints are listed in [admission-behavior.md](./admission-behavior.md).

## 4. Envelope Validation (Core-Owned)

Core validates storage invariants regardless of admission checks.

Mandatory envelope checks:

* request is valid JSON object
* required fields present: `type`, `source`, `payload`
* field type checks for top-level envelope fields
* `occurred_at` and `deadline_at` are valid RFC3339 timestamps when present
* reserved core-owned fields are not producer-specified as authoritative (`id`, `recorded_at`, `partition`)
* payload size policy: soft target 16 KiB, hard reject 64 KiB

Core may reject envelopes with invalid top-level shape even if payload schema is valid.

Core must not perform payload business-schema decisions (owned by admission).

## 5. Idempotency and Dedup

Authoritative dedup key:

```text
(source, ingest_key) -> event_id
```

Behavior:

* when `ingest_key` is present, duplicate append returns existing `event_id` with `duplicate=true`
* dedup lookup and first append commit are atomic from the API perspective
* dedup index retention window is configurable and may be shorter than event retention
* `ingest_key` remains in stored events for audit/trace even after dedup index GC

Guarantee boundary:

* strong dedup guarantee exists only while dedup index entry exists
* if producer omits `ingest_key`, core provides no dedup guarantee for retries

## 6. Ordering and Partitioning

Routing:

```text
partition = hash(key) % N
```

Rules:

* same key routes to same partition for fixed `N`
* append order is preserved within a partition
* no strict global ordering guarantee across partitions
* if `key` is absent, event is routed by default partition policy and does not carry per-key ordering semantics

## 7. Time and Identity Semantics

Core-assigned:

* `id` (ULID)
* `recorded_at` (core append time)

Producer-owned semantics:

* `occurred_at` remains absent if not provided
* core never invents business time

## 8. Error Model (Core Surface)

Representative outcomes:

* `200` append success with `duplicate=false`
* `200` duplicate append with `duplicate=true`
* `400` malformed envelope
* `413` payload too large
* `422` invalid envelope field/type/timestamp semantics
* `503` core unavailable/transient write path failure

Status codes may map to transport choices; semantic classes above are normative.

## 9. Commit-Adjacent Hooks (Constraint Only)

If commit-adjacent hooks are implemented, they are optional and strictly bounded.

Allowed:

* wake local waiters
* bump metrics
* update tiny in-memory indexes
* notify local fetch/stream waiters

Not allowed:

* webhooks
* worker dispatch
* external API/network calls
* business workflow side effects

Rules:

* hooks run only after durable commit
* hooks must be tiny and storage-adjacent
* hook failure must not mutate already committed events

## 10. Failure Domains Covered

| Failure Domain | Coverage Mechanism | Coverage Level | Residual Risk / Gap |
| --- | --- | --- | --- |
| Producer retries due to timeout/network flap | `(source, ingest_key)` dedup mapping | Covered while dedup entry exists | Outside dedup retention window, duplicates may be appended |
| Duplicate append races | Atomic dedup+commit behavior | Covered | Requires durable dedup state consistency |
| Core crash before durable commit | Append ack emitted only after durable commit | Covered | Availability loss until recovery |
| Core crash after commit before response | Retry with same `ingest_key` returns canonical `event_id` | Covered while dedup entry exists | If retry occurs after dedup GC, duplicate risk |
| Malformed envelope bypassing admission | Core invariant validation on every append | Covered | None for defined invariant set |
| Invalid payload business schema | Not owned by core | Not covered | Admission must reject (see [admission-behavior.md](./admission-behavior.md)) |
| Disk full / write path saturation | Append failure (`503`) without false success | Covered for correctness | Throughput/availability degradation |
| Clock skew from producers | `recorded_at` owned by core clock; producer `occurred_at` is optional data | Covered for storage-time semantics | Business-time skew remains producer responsibility |
| Cross-partition strict ordering expectations | Explicitly not guaranteed | Not covered by design | Relay/consumer must not assume global total order |
| Dedup index compaction or GC bugs | Operational controls and consistency checks | Partially covered | Can cause false misses/duplicates if integrity checks are weak |
| Hook misuse that could slow/taint write path | Explicit hook boundary (post-commit, tiny, no external I/O) | Covered by contract | Enforcement depends on implementation discipline |

## 11. Non-Goals

The following are intentionally out of scope for core v1:

* payload schema registry decisions
* producer authN/authZ policy
* tenant-level throttling/quota policy
* scheduling or worker delivery lifecycle
* rich hook/plugin framework design
