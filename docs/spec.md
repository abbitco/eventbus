# Event Core Architecture Specification

## 1. Purpose

This document defines the architecture, responsibilities, interfaces, event shapes, and key design decisions for a lightweight, durable event core and relay system intended to be implemented by Codex.

The design target is a system that is:

* durable
* replayable
* edge-friendly
* small in core scope
* explicit about time, causality, and ordering
* capable of supporting workers, webhooks, UIs, workflows, and projections

Primary design principle:

```text
Core stores history.
Relay interprets history.
Workers build state.
```

---

## 2. Architectural Overview

The system is split into a few clear layers.

### 2.1 Producers

Producers emit events into the system.

Examples:

* dispatcher
* application backend
* UI gateway
* workflow engine
* scheduler
* webhook ingress adapter

### 2.2 Admission

Admission is a distinct module boundary.

It may live in the same process as the core at first, but it should be designed as a separate module with a clear interface.

Admission is responsible for:

* input validation
* schema validation
* normalization
* payload size checks
* `ingest_key` handling
* optional precondition checks
* partition/key resolution prep
* building a canonical append request for the core

Admission is **not** responsible for:

* persistence
* scheduling
* delivery
* external I/O
* business workflow logic

### 2.3 Event Core

The core is the durable append log.

It is intentionally minimal. It is responsible for:

* durable persistence
* assigning core metadata
* append acknowledgement
* minimal fetch support
* minimal envelope filtering during fetch
* storage/segment concerns
* retention/compaction primitives if implemented

It is **not** responsible for:

* scheduling
* retries
* consumer groups
* worker assignment
* snapshots
* projections
* stateful delivery
* webhook dispatch
* trace fanout

### 2.4 Relay

The relay is a client of the core and a server to workers or subscribers.

It is responsible for:

* cursor ownership
* scheduling
* priority queues
* deadline enforcement
* work claiming
* lease management
* retries
* fanout to subscriber types
* per-key ordering enforcement
* delivery metrics and lag tracking

### 2.5 Workers / Consumers

Workers process events fetched and scheduled by the relay.

Examples:

* task workers
* webhook delivery workers
* projection builders
* analytics consumers
* snapshot generators

### 2.6 Trace Observer

The trace observer is an optional live-observation module that watches committed events and fans them out by `trace`.

It is responsible for:

* indexing events by `trace`
* maintaining live trace sessions
* powering per-trace live streams
* triggering optional trace-scoped hooks such as webhooks

It is **not** part of the core write transaction.

### 2.7 Live Delivery Adapters

Optional adapters can expose committed events in more live forms.

Examples:

* SSE adapter
* webhook adapter
* optional long-poll fetch adapter

### 2.8 External Stores

Large payloads and derived state are stored outside the core.

Examples:

* blob store for artifacts
* snapshot store for materialized checkpoints
* optional projection databases

---

## 3. High-Level Data Flow

```text
Producer
  → Admission
  → Core append
  → Relay fetch
  → Relay schedule / queue
  → Worker claim
  → Worker process
  → Worker ack / fail
  → Projection / snapshot / side effects
```

Related artifact flow:

```text
Producer uploads artifact to blob store
Producer emits event with artifact reference + hash
Worker fetches artifact and verifies hash
```

Related live-observation flow:

```text
Committed event appears in core
  → Trace observer sees event
  → SSE listeners receive it
  → optional webhook adapters are triggered
```

---

## 4. Core Principles and Decisions

### 4.1 Core remains small

The core should stay as close as possible to:

* append
* persist
* fetch
* minimally filter

### 4.2 Admission is a separate module boundary

We decided it is worthwhile to separate admission conceptually from the core, just as relay is separated conceptually from the core.

Recommended approach:

* separate module/library now
* separate deployable service later only if needed

### 4.3 Immutable log

Once an event is written to the log, it must never be mutated.

### 4.4 Client/relay-owned cursors

The core does not own subscriber progress.

Cursors are owned by the relay.

### 4.5 Minimal envelope filtering in the core

We decided the core may implement **minimal envelope filtering** during fetch to reduce data transfer to relays, without taking on subscriber semantics.

That means the core may support fetch filters on envelope fields such as:

* partition
* type prefix
* source
* key

But the core must not know:

* subscriber identities
* delivery policies
* consumer groups
* retries

### 4.6 Priority queues belong in the relay

Priority scheduling is useful, but it belongs in the relay, not in the core.

### 4.7 Deadlines belong to delivery policy, not storage semantics

Events may become too stale to process, but they should still exist in the log. Expiration affects scheduling and delivery, not append behavior.

### 4.8 Idempotent ingestion is required

The system must support ingestion deduplication.

### 4.9 Keep ingest key in the stored event

We decided to rename `idempotency_key` to `ingest_key`, and to **keep it in the stored event** for debugging, auditability, and replay-oriented observability.

Consumers should ignore it.

### 4.10 Do not auto-invent business timestamps

We explicitly decided that enriching `occurred_at` in the core is a foot gun.

The core must never invent business time. If `occurred_at` is not provided, it should remain absent or null.

### 4.11 Use `trace`, not a separate `correlation_id`

We decided not to introduce a separate `correlation_id` field.

Use:

* `trace` for grouping an entire causal/request/workflow chain
* `caused_by` for immediate parent linkage

### 4.12 Synchronous commit callbacks should be narrow and storage-adjacent

We discussed synchronous commit callbacks.

Decision:

* the write path may support tiny, storage-adjacent synchronous hooks
* those hooks must not perform business logic or external I/O

Good candidates:

* wake local waiters
* update tiny in-memory indexes
* bump metrics
* notify a local fetch/stream waiter

Bad candidates:

* webhooks
* worker dispatch
* fanout logic
* external API calls

### 4.13 Trace-scoped live observation is useful, but post-commit

We decided that there is value in having a hookable trace observer that can react whenever a given `trace` is seen.

This enables:

* SSE per trace
* optional webhooks per trace
* live debugging of fanout and descendants
* a commit-adjacent observation channel

Important constraint:

* this must happen **after commit**, not as part of the core write transaction

### 4.14 Live delivery should be cursor-resumable

Whether using polling, long-poll, SSE, or another transport, the system should remain fundamentally cursor-based and resumable.

That means live delivery must still be grounded in:

* durable log
* event ids
* resume from last seen id/cursor

### 4.15 SSE is preferred for trace/live follow APIs

We discussed long-polling vs SSE vs webhooks.

Current preference:

* internal relay path can stay fetch-based
* live trace-follow and debugging APIs are best served by SSE
* webhooks remain adapters, not the primary internal live path

---

## 5. Modules, Actors, and Responsibility Split

### 5.1 Feature Responsibility Table

| Feature              | Admission                            | Core                                   | Relay                                                         | Producer                            | Worker / Consumer                    |
| -------------------- | ------------------------------------ | -------------------------------------- | ------------------------------------------------------------- | ----------------------------------- | ------------------------------------ |
| Event append         | validate/prepare append request      | assign `id`, `recorded_at`, persist    | —                                                             | send event                          | —                                    |
| Idempotent ingestion | validate `ingest_key` usage          | enforce dedup via `ingest_key`         | —                                                             | generate stable key                 | —                                    |
| Producer sequencing  | validate optional `tx` / `seq` shape | optional validation / observability    | —                                                             | generate `tx` + `seq`               | —                                    |
| Partition routing    | prepare/validate key semantics       | compute partition from `key`           | —                                                             | optionally provide `key`            | —                                    |
| Envelope filtering   | —                                    | basic filter in `fetch`                | apply subscriber-specific routing and filtering               | —                                   | —                                    |
| Cursoring            | —                                    | support `fetch(after=id)`              | maintain `read_cursor`, `commit_cursor`                       | —                                   | ack progress                         |
| Priority             | —                                    | —                                      | priority queue scheduling                                     | set `priority`                      | process scheduled work               |
| TTL / deadlines      | validate deadline fields             | store metadata only                    | discard expired before scheduling / delivery                  | set `deadline_at` or `ttl`          | ignore or short-circuit expired work |
| Work claiming        | —                                    | —                                      | lease-based claiming, requeue on timeout                      | —                                   | claim, ack, fail                     |
| Per-key ordering     | —                                    | preserve append order inside partition | enforce one in-flight event per key                           | set `key`                           | process sequentially per key         |
| Causality / tracing  | validate fields                      | store fields                           | —                                                             | set `trace`, `caused_by`            | propagate                            |
| External artifacts   | validate ref/hash shape              | store refs and hashes                  | —                                                             | upload blob + include hash/size/ref | verify hash after retrieval          |
| State reconstruction | —                                    | store immutable log                    | drive projections                                             | emit events                         | rebuild state                        |
| Snapshots            | —                                    | —                                      | trigger or coordinate snapshot jobs                           | —                                   | write snapshots                      |
| Retention            | —                                    | prune according to policy              | ensure dependencies are respected                             | —                                   | tolerate pruned old history          |
| Compaction           | —                                    | optional policy support if implemented | manage consumers/projections that depend on compacted history | —                                   | rebuild or consume derived state     |
| Expiration events    | —                                    | store like any other event if emitted  | may emit `system.event.expired`                               | —                                   | observe                              |
| Observability        | admission validation metrics         | basic append/fetch stats               | lag, queue depth, worker state, timeouts, expired work        | emit trace fields                   | report status                        |

### 5.2 Module Summary

* **Admission:** validation, normalization, preconditions, append request construction.
* **Core:** durable append log + minimal fetch/filter.
* **Relay:** scheduling, cursors, claiming, retries, delivery, metrics.
* **Workers:** process events, perform side effects, build projections, create snapshots.
* **Trace Observer:** trace-indexed post-commit fanout and live observation.
* **Blob Store:** large immutable or externally managed artifacts.
* **Snapshot Store:** point-in-time state checkpoints.

### 5.3 Actor Summary

* **Producer:** emits events.
* **Relay:** fetches from core and coordinates delivery.
* **Worker / Consumer:** performs work and builds derived state.

### 5.4 One Table Per Module

#### Admission

| Functionality                  | Description                                         |
| ------------------------------ | --------------------------------------------------- |
| Envelope validation            | Required fields and shape checks                    |
| Schema validation              | Validate event type/version payload                 |
| Normalize input                | Canonical field names/formats                       |
| Enforce size limits            | Soft/hard payload thresholds                        |
| `ingest_key` handling          | Validate presence/format if used                    |
| Partition/key resolution prep  | Ensure routable key semantics                       |
| Preconditions                  | Optional optimistic concurrency checks              |
| `tx` / `seq` checks            | Optional producer transaction validation            |
| Timestamp sanity checks        | Validate `occurred_at` shape/range, never invent it |
| Build canonical append request | Produce storage-ready request for core              |

#### Event Core

| Functionality                | Description                                   |
| ---------------------------- | --------------------------------------------- |
| Append event                 | Persist canonical immutable event             |
| Assign event id              | Generate ULID                                 |
| Assign `recorded_at`         | Core-side append timestamp                    |
| Partition resolution         | Route by key/hash                             |
| Ingestion dedup              | Enforce `(source, ingest_key)` window         |
| Durable storage              | Append-only persistence                       |
| Fetch by cursor              | `after=id`, `limit`                           |
| Minimal envelope filtering   | Filter by partition, type prefix, source, key |
| Segment/retention management | Prune by policy if enabled                    |
| Storage stats                | Basic metrics and health                      |

#### Relay

| Functionality                   | Description                                 |
| ------------------------------- | ------------------------------------------- |
| Fetch loop                      | Pull from core by cursor/filter             |
| Read cursor management          | Track fetched progress                      |
| Commit cursor management        | Track safely processed progress             |
| Priority queue                  | Schedule by priority/deadline/time          |
| Deadline enforcement            | Drop/skip expired work                      |
| Work claiming                   | Lease-based claim API                       |
| Lease tracking                  | Claim timeout / renewal                     |
| Requeue on timeout/fail         | Return work to queue                        |
| Per-key in-flight lock          | Preserve key ordering during processing     |
| Retry policy                    | Backoff / retry rules                       |
| Subscriber routing              | Map events to workers/webhook adapters/etc. |
| Lag metrics                     | Queue depth, cursor lag, worker lag         |
| Optional expired-event emission | Emit `system.event.expired.*`               |

#### Worker / Consumer

| Functionality            | Description                           |
| ------------------------ | ------------------------------------- |
| Claim work               | Request items from relay              |
| Process event            | Execute side effects or state updates |
| Ack success              | Advance safe progress                 |
| Fail work                | Return structured failure             |
| Extend lease / heartbeat | Keep long-running claims alive        |
| Idempotent handling      | Tolerate duplicate delivery           |
| Deadline check           | Optionally re-check before acting     |
| Artifact retrieval       | Fetch external blob if referenced     |
| Hash verification        | Validate artifact integrity           |
| Trace propagation        | Preserve `trace` / `caused_by`        |
| Projection update        | Build materialized state              |
| Snapshot generation hook | Emit/write snapshots when needed      |

#### Trace Observer

| Functionality            | Description                                       |
| ------------------------ | ------------------------------------------------- |
| Trace event subscription | Watch committed events by trace                   |
| Trace session tracking   | First-seen/update lifecycle                       |
| Trace fanout             | Forward trace events to listeners                 |
| Trace indexing           | Lookup by `trace`                                 |
| Root detection           | First event / no `caused_by` / explicit root hint |
| Live listener registry   | Track SSE/webhook listeners                       |
| Resume by cursor         | Reconnect safely without loss                     |
| Trace metrics            | Active traces, event counts, latency              |

#### SSE / Live Stream Adapter

| Functionality                 | Description                        |
| ----------------------------- | ---------------------------------- |
| SSE endpoint                  | Stream events live                 |
| Resume support                | `Last-Event-ID` or explicit cursor |
| Filtered stream setup         | Per trace or envelope filter       |
| Connection keepalive          | Prevent idle disconnect issues     |
| Backpressure handling         | Slow client policy                 |
| Disconnect/reconnect handling | Resume without event loss          |
| Serialization                 | Canonical event-to-SSE framing     |

#### Webhook Adapter

| Functionality               | Description               |
| --------------------------- | ------------------------- |
| Subscription config         | Endpoint, secret, filter  |
| Delivery worker             | POST committed events     |
| Signature generation        | HMAC/signing headers      |
| Retry with backoff          | Resend failed deliveries  |
| Idempotent delivery headers | Event id / trace headers  |
| DLQ / failure handling      | Persist terminal failures |
| Rate limiting               | Protect endpoints         |
| Delivery observability      | Status, latency, failures |

#### Snapshot Store

| Functionality        | Description                        |
| -------------------- | ---------------------------------- |
| Store snapshot       | Persist state checkpoint           |
| Load latest snapshot | Retrieve nearest checkpoint        |
| Integrity metadata   | Save hash and snapshot_event_id    |
| Versioning           | Support snapshot schema changes    |
| Retention            | Expire old snapshots if configured |

#### Blob / Artifact Store

| Functionality                  | Description                        |
| ------------------------------ | ---------------------------------- |
| Store artifact                 | Persist large external payload     |
| Content-addressable refs       | Prefer hash-based location         |
| Metadata storage               | Hash, size, ref                    |
| Retrieval                      | Fetch by ref/hash                  |
| Integrity verification support | Enable size/hash checking          |
| Retention policy               | Expire/archive artifacts if needed |

#### Projection / State Builder

| Functionality                | Description                     |
| ---------------------------- | ------------------------------- |
| Reducer execution            | Apply events to state           |
| Rebuild from snapshot + tail | Fast reconstruction             |
| Full replay mode             | Recompute from log              |
| Projection persistence       | Save materialized state         |
| Projection versioning        | Handle reducer/schema evolution |
| Reconciliation               | Detect divergence/corruption    |

#### Retention / Compaction Manager

| Functionality              | Description                                      |
| -------------------------- | ------------------------------------------------ |
| Retention policy execution | Time/entity based pruning                        |
| Safety checks              | Ensure snapshots/projections can survive pruning |
| Compaction policy          | State-stream-only compaction                     |
| Segment lifecycle          | Archive/delete old segments                      |
| Audit protection           | Prevent compaction on immutable audit streams    |

---

## 6. Mermaid Diagrams

### 6.1 Who Talks to Whom

```mermaid
flowchart LR

subgraph Producers
P[Producer]
end

subgraph Ingress
A[Admission]
C[Event Core
append + fetch + minimal filter]
end

subgraph Delivery
R[Relay
cursors + scheduling + priority queue]
W[Worker / Consumer]
T[Trace Observer]
SSE[SSE / Live Stream Adapter]
H[Webhook Adapter]
end

subgraph Storage
B[Blob Store]
S[Snapshot Store]
end

P -->|append request| A
A -->|validated canonical event| C
C -->|append ack| P

R -->|fetch(after, filter)| C
C -->|events| R

R -->|claim work| W
W -->|ack / fail| R

P -->|upload artifact| B
W -->|download + verify| B

W -->|write snapshot| S
R -->|trigger rebuild / projection work| W

T -->|observe committed events| C
T -->|live trace events| SSE
T -->|trace webhooks| H
```

### 6.2 Modules and Main Interaction Paths

```mermaid
flowchart LR

subgraph Producers
  P[Producer]
end

subgraph Ingress
  A[Admission]
  C[Event Core]
end

subgraph Delivery
  R[Relay]
  W[Worker / Consumer]
  T[Trace Observer]
  S[SSE / Live Stream Adapter]
  H[Webhook Adapter]
end

subgraph State
  PR[Projection / State Builder]
  SS[Snapshot Store]
end

subgraph Artifacts
  B[Blob / Artifact Store]
end

subgraph Lifecycle
  RC[Retention / Compaction Manager]
end

P -->|append request| A
A -->|validated canonical event| C
C -->|append ack| P

P -->|upload artifact| B

R -->|fetch(after, filter)| C
C -->|committed events| R

R -->|claim / dispatch work| W
W -->|ack / fail / heartbeat| R

W -->|download + verify artifact| B

W -->|apply events / update state| PR
PR -->|write snapshot| SS
PR -->|load snapshot for rebuild| SS

T -->|observe committed events| C
T -->|events by trace| S
T -->|trace webhooks| H

RC -->|retention / compaction actions| C
RC -->|snapshot safety checks| SS
RC -->|projection coordination| PR
```

---

## 7. Event Lifecycle

### 7.1 Stages

1. Producer creates event envelope.
2. Admission validates and normalizes it.
3. Core assigns core-owned metadata.
4. Core persists immutable stored event.
5. Relay fetches matching events.
6. Relay schedules work according to priority/deadline rules.
7. Worker claims work.
8. Worker processes the event.
9. Worker acks or fails.
10. Worker may update projections, snapshots, or external systems.
11. Trace observer and live adapters may observe the committed event post-commit.

### 7.2 Event Lifecycle Summary

```text
Producer Envelope
  → Admission
  → Stored Event
  → Relay Fetch
  → Queue / Claim
  → Processing
  → ACK / FAIL
  → Projection / Snapshot / Side Effects
  → Optional Trace Observation / SSE / Webhooks
```

---

## 8. Envelope Shapes

We agreed to define multiple event shapes, each with a specific purpose. The shapes are monotonic: later stages add or preserve information; they should not rewrite meaning.

### 8.1 Producer Envelope

This is what the producer sends to admission/core.

```json
{
  "type": "agent.task.created.v1",
  "source": "dispatcher",
  "key": "agent_42",

  "payload": {},

  "trace": "req_42",
  "caused_by": "01HX...",

  "tx": "tx_abc",
  "seq": 1,

  "occurred_at": "2026-03-15T12:00:00Z",

  "priority": 5,
  "deadline_at": "2026-03-15T12:00:05Z",

  "ingest_key": "task_123_create"
}
```

#### Required minimum

At minimum, producers should send:

* `type`
* `source`
* `payload`

#### Optional but recommended

* `key`
* `trace`
* `caused_by`
* `occurred_at`
* `priority`
* `deadline_at`
* `tx`
* `seq`
* `ingest_key`

### 8.2 Accepted / Append Acknowledgement Envelope

This is what the core returns after successful admission and append.

```json
{
  "event_id": "01HZ...",
  "partition": "agents",
  "duplicate": false
}
```

If the event is a duplicate due to ingestion dedup:

```json
{
  "event_id": "01HZ...",
  "partition": "agents",
  "duplicate": true
}
```

Purpose:

* tell producer whether append succeeded
* return canonical event id
* make retries safe

### 8.3 Stored Event Envelope

This is the immutable canonical event stored in the core log.

```json
{
  "id": "01HZ...",
  "recorded_at": "2026-03-15T12:00:02Z",

  "partition": "agents",
  "key": "agent_42",

  "type": "agent.task.created.v1",
  "source": "dispatcher",

  "trace": "req_42",
  "caused_by": "01HX...",

  "tx": "tx_abc",
  "seq": 1,

  "occurred_at": "2026-03-15T12:00:00Z",

  "priority": 5,
  "deadline_at": "2026-03-15T12:00:05Z",

  "ingest_key": "task_123_create",

  "payload": {}
}
```

Core-owned fields:

* `id`
* `recorded_at`
* `partition`

Producer-owned semantic fields:

* `type`
* `source`
* `key`
* `payload`
* `trace`
* `caused_by`
* `occurred_at`
* `priority`
* `deadline_at`
* `tx`
* `seq`
* `ingest_key`

### 8.4 Consumer Fetch Envelope

This is what relay or consumers receive when fetching from the core.

```json
{
  "events": [
    {
      "id": "01HZ...",
      "recorded_at": "2026-03-15T12:00:02Z",
      "partition": "agents",
      "key": "agent_42",
      "type": "agent.task.created.v1",
      "source": "dispatcher",
      "trace": "req_42",
      "caused_by": "01HX...",
      "tx": "tx_abc",
      "seq": 1,
      "occurred_at": "2026-03-15T12:00:00Z",
      "priority": 5,
      "deadline_at": "2026-03-15T12:00:05Z",
      "ingest_key": "task_123_create",
      "payload": {}
    }
  ],
  "next_cursor": "01HZ..."
}
```

The fetch cursor is the last event id seen.

### 8.5 Internal Core Metadata

The core may maintain internal structures that are not part of the event envelope, such as:

* dedup index
* partition state
* storage offsets
* sequence tracking index
* segment metadata

These should not leak into the canonical event shape.

---

## 9. Time Semantics

### 9.1 `recorded_at`

This is assigned by the core at append time.

Meaning:

* when the event was recorded into the durable log
* authoritative core-side storage time

### 9.2 `occurred_at`

This is supplied by the producer if the producer knows when the event actually happened.

Meaning:

* business/event origin time
* producer-side notion of when the event occurred

### 9.3 Important decision: do not auto-fill `occurred_at`

We explicitly decided that the core must **not** invent `occurred_at`.

If absent, it remains absent or null.

Reason:

* prevents incorrect analytics
* preserves distinction between observed time and business time
* avoids silently rewriting meaning

### 9.4 ULID and timestamp fields

We discussed whether `ts` is needed if using ULID.

Decision:

* use ULID for id and cursor ordering
* still keep explicit `recorded_at`

Reason:

* easier querying
* no need to decode ULID
* clearer semantics

### 9.5 Offset field

We discussed whether to keep an explicit `offset`.

Decision:

* drop explicit offset from the public event model
* use event id / ULID as cursor

Reason:

* simpler API
* ULID already gives monotonic ordering for our purposes
* physical offsets are an internal storage concern, not a public interface concern

---

## 10. Identity, Trace, and Causality

### 10.1 Event id

`id` is the canonical event identity assigned by the core.

Recommended format:

* ULID

Used for:

* immutable identity
* cursoring
* ordering
* replay anchors

### 10.2 Trace

We decided to use `trace` rather than a separate `correlation_id`.

`trace` groups an entire request/workflow/causal chain.

Example:

```text
trace = req_42
```

All events caused by the same original workflow or request can share this trace.

### 10.3 `caused_by`

`caused_by` points to the immediate parent event.

This is how causal chains are expressed.

Example:

```text
request.received
 └ agent.task.created
    └ agent.task.started
       └ agent.task.completed
```

### 10.4 Final decision on grouping fields

Use:

* `id` for event identity
* `trace` for chain/workflow/request grouping
* `caused_by` for immediate parent linkage

Do not add `correlation_id`.

---

## 11. Ingestion Idempotency

### 11.1 Purpose

Producers may retry appends due to timeouts, network faults, or crash recovery. The core must support idempotent ingestion.

### 11.2 Field name decision

We decided to rename `idempotency_key` to:

* `ingest_key`

### 11.3 Dedup scope

Recommended dedup scope:

```text
(source, ingest_key) → event_id
```

### 11.4 Core behavior

On append:

1. look up `(source, ingest_key)`
2. if already present, return existing `event_id` and `duplicate = true`
3. else persist event and store mapping

### 11.5 Keep `ingest_key` in stored events

We explicitly decided to **keep `ingest_key` in the stored event**.

Reason:

* debugging
* auditability
* replay analysis
* tracing ingestion decisions later

### 11.6 Consumer behavior

Consumers ignore `ingest_key`.

It is informational after ingestion.

### 11.7 Retention of dedup index

The dedup index may be retained for a configurable window.

Example windows:

* 5 minutes
* 1 hour
* 24 hours

The stored event may keep `ingest_key` much longer, independent of dedup index lifetime.

---

## 12. Producer Transactions and Sequencing

### 12.1 Why sequencing exists

Producer retries and network timing can reorder arrival.

We want sequencing information for:

* duplicate detection
* anomaly detection
* transaction-local ordering

### 12.2 Fields

* `tx`
* `seq`

`tx` = ephemeral producer transaction id.

`seq` = monotonic sequence inside that transaction.

### 12.3 Important decision: avoid strict global sequencing

We discussed head-of-line blocking if a producer crashes and a sequence number is never delivered.

Decision:

* do not enforce strict global sequencing that blocks ingestion
* use transaction-local sequence info for observability and optional validation

### 12.4 Recommended behavior

The core may maintain lightweight state per transaction:

```text
last_seq[tx]
```

And treat:

* `seq <= last_seq` as duplicate or stale
* `seq > last_seq + 1` as gap/anomaly

But must not block the whole stream forever waiting for missing sequence numbers.

### 12.5 Optional gap observability

The system may emit a system event such as:

* `system.sequence_gap.v1`

when a gap is observed.

---

## 13. Partitioning, Keys, and Ordering

### 13.1 Key purpose

We clarified that `key` and `partition` are different.

* `partition` = physical log shard
* `key` = routing hint used to consistently choose the shard

### 13.2 Why key matters

The key gives state locality and per-key ordering.

Example:

```text
key = agent_42
partition = hash(key) % N
```

All events for `agent_42` go to the same partition, preserving relative order for that key.

### 13.3 Partition routing

Recommended approach:

```text
partition = hash(key) % N
```

For systems with named partition groups, that can translate into partition families such as:

* `agents`
* `workflows`
* `system`
* `ui`

and then an internal shard count per family if needed.

### 13.4 Throughput without sharding

We discussed whether a single partition might already be enough.

Decision:

* start unsharded if throughput allows
* still keep `key` in the envelope from day one

Reason:

* simpler implementation and debugging
* easier future sharding without changing event schema

### 13.5 Per-key ordering guarantee

Guarantee:

* same key → same partition → ordered append order

### 13.6 Relay responsibility for in-flight ordering

The relay must ensure that at most one event per key is actively in flight when ordering matters.

---

## 14. Topics vs Partitions

We discussed topics vs partitions and simplified the model.

Decision:

* prefer a simpler model centered on partitions/shards and event types
* avoid overcomplicating the public model with both logical topics and physical partitions unless needed

Practical model:

* `partition` = storage/sharding unit
* `type` = semantic classification
* `key` = state locality and routing hint

This is sufficient for the current architecture.

---

## 15. Core Filtering and Routing

### 15.1 Why not put full subscriber routing in the core

We discussed putting filtering in relay vs core.

Decision:

* the core may support minimal envelope filtering during fetch
* the core must remain subscriber-agnostic

### 15.2 Allowed core filter fields

Good filter dimensions:

* `partition`
* `type_prefix`
* `source`
* `key`

Potentially simple equality or set membership on these fields.

### 15.3 Avoid complex filter languages

Do not add to the core:

* SQL-like filters
* payload filtering
* regex-heavy filters
* subscriber identity awareness
* boolean query language explosion

### 15.4 Relay routing

The relay may apply richer delivery policies and consumer-specific logic using the fetched events.

---

## 16. Event Types and Schema Evolution

### 16.1 Event type versioning decision

We decided to use **versioned event types**.

Examples:

* `agent.task.created.v1`
* `agent.task.created.v2`

### 16.2 Why this was chosen

Benefits:

* immutable old events remain valid
* consumers can explicitly handle version differences
* routing remains straightforward
* logs remain self-describing

### 16.3 Avoid hidden schema evolution

Do not rely on silently changing payload meaning under the same event type if semantics materially change.

### 16.4 Additive change guidance

Small additive changes can still be used within a version if fully backward compatible, but the default recommended strategy is:

* explicit type versioning when in doubt

### 16.5 Self-describing logs

The event log should remain interpretable far in the future without relying on mutable external schema registries to understand meaning.

---

## 17. Payload Strategy and Event Size Limits

### 17.1 Design principle

Events should be small.

We agreed on the general idea:

> Event = receipt, not package.

### 17.2 Recommended size targets

* typical: 1–4 KB
* preferred soft maximum: 16 KB
* hard reject threshold: 64 KB

### 17.3 What belongs in payloads

Good candidates:

* identifiers
* facts
* deltas
* small metadata
* external references

Bad candidates:

* large documents
* images
* binary blobs
* huge transcripts
* full mutable state snapshots as standard events

### 17.4 External artifacts

Large content should live outside the log.

---

## 18. External Artifact References and Hashes

### 18.1 Decision

We explicitly decided that external artifact references should include hashes.

### 18.2 Why

Hashes provide:

* integrity verification
* immutability support
* deduplication opportunities
* replay safety

### 18.3 Recommended reference shape

```json
{
  "artifact": {
    "hash": "sha256:abc123",
    "size": 182331,
    "ref": "r2://blobs/sha256/abc123"
  }
}
```

### 18.4 Content-addressed storage preference

We discussed that content-addressed references are ideal when possible.

This aligns well with:

* immutable artifacts
* deduplication
* verification on retrieval

### 18.5 Producer flow

Recommended producer sequence:

1. create artifact
2. hash artifact
3. upload artifact
4. emit event with `hash`, `size`, and `ref`

### 18.6 Consumer flow

Recommended consumer sequence:

1. fetch event
2. retrieve artifact from `ref`
3. verify `size`
4. verify `hash`
5. use artifact

---

## 19. Relay Scheduling, Priority, and Deadlines

### 19.1 Priority decision

We decided that priority queues are a good addition, but belong in the relay.

### 19.2 Priority field

Events may include:

* `priority`

Suggested range:

* 0 = background
* 5 = normal
* 10 = urgent

### 19.3 Deadline field

Events may include:

* `deadline_at`

We also discussed a possible `ttl_ms` representation, but `deadline_at` is clearer at delivery time.

### 19.4 Important decision on deadlines

The log stores deadline metadata, but expiration is enforced during scheduling/delivery.

The core does not refuse append just because something may later become stale.

### 19.5 Relay scheduling order

Recommended scheduling order:

1. higher `priority`
2. earlier `deadline_at`
3. earlier `recorded_at`

### 19.6 Expired events

Before scheduling or delivering work, the relay should check:

```text
if now > deadline_at → expired
```

and then either:

* drop from active scheduling
* optionally emit `system.event.expired.v1`

### 19.7 Replay note

Expired events should still exist in the log. Replay consumers may choose whether to respect expiry or ignore it depending on purpose.

---

## 20. Work Claiming, Leases, and Optional Work Stealing

### 20.1 Decision

We decided to use **work claiming** first.

Stealing is optional and should come later only if needed.

### 20.2 Work claiming model

Worker asks relay for work.

Relay returns a claim with a lease.

### 20.3 Lease fields

Relay should track:

* `claimed_by`
* `claimed_until`

### 20.4 Why leases are required

If a worker crashes, work must become available again after lease expiry.

### 20.5 Recommended worker API concepts

* `claim(worker_id, limit=1)`
* `ack(worker_id, event_id)`
* `fail(worker_id, event_id)`
* `extend_lease(claim_id)`
* optional `heartbeat(worker_id, claim_id)`

### 20.6 Work stealing

We discussed work stealing and concluded:

* do not make it part of v1
* if added later, only steal unclaimed or expired-lease work

### 20.7 Per-key in-flight lock

Very important:

If ordering for a key matters, relay must not hand out the next event for the same key before the previous one is committed or released.

This means the relay needs some per-key in-flight tracking.

---

## 21. Cursors

### 21.1 Decision

We settled on a design where the relay owns cursors, while the core remains stateless with respect to subscriber progress.

### 21.2 Cursor type

Use event id / ULID as cursor.

### 21.3 Dual cursor model

We discussed dual cursors and liked the model.

Relay should maintain:

* `read_cursor` = how far it has fetched/looked
* `commit_cursor` = how far it has safely processed/committed

### 21.4 Why dual cursors matter

This helps with:

* batch processing
* crash recovery
* partial failure handling
* replay from the last safe point

### 21.5 Core fetch shape

Core supports fetch by `after_cursor`.

The relay decides how to manage read vs commit state.

---

## 22. State Reconstruction

### 22.1 Principle

State is reconstructed by replaying events through deterministic reducers/projections.

### 22.2 Flow

Basic model:

```text
initial state
  + event stream
  → reducer
  → derived state
```

### 22.3 Worker responsibility

Workers or projection consumers rebuild and maintain state, not the core.

### 22.4 Core role

The core provides immutable event history to make reconstruction possible.

---

## 23. Snapshots

### 23.1 Why snapshots exist

Full replay gets slower as history grows.

Snapshots are performance checkpoints.

### 23.2 What a snapshot contains

A snapshot should record:

* which entity or projection it belongs to
* which event it is current through
* a reference to the stored snapshot state
* a hash for integrity

Example:

```json
{
  "entity": "agent_42",
  "snapshot_event_id": "01HZ...",
  "state_hash": "sha256:...",
  "state_ref": "r2://snapshots/agent_42"
}
```

### 23.3 Snapshot placement decision

Snapshots should **not** be stored inside the core event log as the main snapshot storage mechanism.

Instead:

* event log = immutable history
* snapshot store = derived checkpoint state

### 23.4 Snapshot creation cadence

Possible strategies:

* every N events
* every T minutes
* when state crosses size/complexity thresholds

Recommended starting point:

* every 500–2000 events for hot entities or projections

### 23.5 Rebuild algorithm

Rebuild state by:

1. load latest snapshot
2. fetch events after `snapshot_event_id`
3. replay remaining events

---

## 24. Retention

### 24.1 Why retention matters

Infinite retention is ideal for auditability, but storage grows forever.

### 24.2 Retention policy options

* infinite retention
* time-based retention
* entity/workflow lifecycle-based retention

### 24.3 Important retention rule

Do not prune history that is still required for rebuilding state unless snapshots or equivalent derived state make that safe.

### 24.4 Division of responsibility

The core can enforce storage retention policies, but projection/snapshot dependencies must be respected by higher-level operational logic.

---

## 25. Compaction

### 25.1 What compaction means

Compaction reduces historical redundancy.

### 25.2 When compaction is safe

Compaction is appropriate for streams where only the latest state matters.

Example:

```text
user.name_changed → A
user.name_changed → B
user.name_changed → C
```

Compacted result could preserve only the latest state-relevant event.

### 25.3 When compaction is unsafe

Compaction is generally unsafe for:

* audits
* ledgers
* payments
* any legal/financial history
* causal debugging streams where every transition matters

### 25.4 Practical guidance

Treat compaction as optional and stream-specific, not as a default behavior of the whole system.

---

## 26. Replay Semantics

### 26.1 Replay is first-class

A major purpose of the architecture is deterministic replay.

### 26.2 Replay consumers may differ from live consumers

Examples:

* live workers respect deadlines
* analytics replayers may ignore deadlines
* audit tools may replay all historical events regardless of expiry

### 26.3 Immutable events make replay trustworthy

Because the stored event envelope is immutable, historical replay can be relied upon to reproduce prior facts and derive state.

---

## 27. Observability

### 27.1 Core observability

Core can expose simple metrics such as:

* append counts
* fetch counts
* storage size
* partition counts
* segment metadata

### 27.2 Relay observability

Relay should expose richer runtime metrics such as:

* queue depth
* consumer lag
* read vs commit cursor distance
* expired event counts
* claim timeouts
* worker failures
* processing latency
* per-priority backlog

### 27.3 System events

The system may emit events such as:

* `system.sequence_gap.v1`
* `system.event.expired.v1`
* `system.worker.timeout.v1`
* `system.snapshot.created.v1`

---

## 28. Core Interfaces

These are logical interfaces, not final transport-specific contracts.

### 28.1 Append

```text
append(event: ProducerEnvelope) -> AppendAck
```

### 28.2 Fetch

```text
fetch(after_cursor, filter, limit) -> FetchResult
```

Where `filter` is restricted to minimal envelope fields.

### 28.3 Append acknowledgement

```text
AppendAck {
  event_id,
  partition,
  duplicate
}
```

### 28.4 Fetch result

```text
FetchResult {
  events: StoredEvent[],
  next_cursor
}
```

### 28.5 Commit-adjacent hooks

If supported, synchronous post-commit hooks must remain storage-adjacent and tiny.

Suitable examples:

* wake waiters
* bump metrics
* update tiny in-memory indexes

Unsuitable examples:

* webhooks
* external fanout
* worker dispatch
* business side effects

---

## 29. Relay Interfaces

Logical API concepts:

### 29.1 Claim work

```text
claim(worker_id, limit?) -> claimed items
```

### 29.2 Ack work

```text
ack(worker_id, event_id)
```

### 29.3 Fail work

```text
fail(worker_id, event_id, reason?)
```

### 29.4 Extend lease

```text
extend_lease(claim_id)
```

### 29.5 Cursor persistence

Relay maintains progress such as:

* `read_cursor`
* `commit_cursor`

possibly scoped by partition and consumer/worker group.

### 29.6 Live delivery preferences

Current preferred live-delivery split:

* relay/core path remains fundamentally fetch/cursor based
* SSE is preferred for per-trace live follow APIs
* webhooks remain adapters
* long-poll may exist, but the important property is resumability by cursor

---

## 30. Suggested Stored Event Shape (Canonical)

This is the current recommended canonical event shape based on the decisions made.

```json
{
  "id": "01HZ...",
  "recorded_at": "2026-03-15T12:00:02Z",

  "partition": "agents",
  "key": "agent_42",

  "type": "agent.task.created.v1",
  "source": "dispatcher",

  "trace": "req_42",
  "caused_by": "01HX...",

  "tx": "tx_abc",
  "seq": 1,

  "occurred_at": "2026-03-15T12:00:00Z",

  "priority": 5,
  "deadline_at": "2026-03-15T12:00:05Z",

  "ingest_key": "task_123_create",

  "payload": {}
}
```

Notes:

* `occurred_at` is optional and producer-owned.
* `recorded_at` is mandatory and core-owned.
* `ingest_key` is stored for observability but ignored by consumers.
* `id` is the canonical cursor.

---

## 31. Recommended Initial Scope for Implementation

### 31.1 Admission v1

Implement:

* envelope validation
* schema validation hooks
* payload size checks
* `ingest_key` validation
* timestamp sanity checks
* canonical append request construction

### 31.2 Core v1

Implement:

* append-only durable storage
* ULID ids
* `recorded_at`
* partition routing by key
* stored canonical envelope
* ingestion dedup with `ingest_key`
* minimal fetch API
* minimal fetch filtering on envelope fields
* tiny storage-adjacent post-commit hooks only if needed

### 31.3 Relay v1

Implement:

* fetch loop from core
* relay-owned read and commit cursors
* priority queue
* deadline checks
* lease-based work claiming
* per-key in-flight lock
* ack/fail handling
* basic retry/requeue

### 31.4 Worker v1

Implement:

* claim work
* process event
* ack/fail
* artifact verification
* projection hooks
* snapshot writing hooks

### 31.5 Trace observer / live API v1

Implement if needed early:

* trace-indexed committed-event observation
* SSE per trace with resume by event id/cursor
* optional webhook adapter for trace events

### 31.6 Defer unless needed

* work stealing
* complex compaction strategies
* multi-dimensional boolean query filtering in core
* global strict sequencing enforcement
* heavy business enrichment at admission
* making admission a separate service/process

---

## 32. Final Summary of Key Decisions

1. **Core stays minimal.**
2. **Admission is a separate module boundary.**
3. **Relay owns scheduling, claiming, and progress.**
4. **Core may support minimal envelope filtering during fetch.**
5. **Use ULID event ids and event-id cursors.**
6. **Drop public offset field.**
7. **Keep explicit `recorded_at`.**
8. **Do not invent `occurred_at`.**
9. **Rename idempotency key to `ingest_key`.**
10. **Keep `ingest_key` in stored events.**
11. **Use `trace` and `caused_by`; do not add `correlation_id`.**
12. **Use transaction-local sequencing metadata (`tx`, `seq`) without strict global blocking.**
13. **Keep events small; use external artifacts for large data.**
14. **External artifact refs must include hash and size.**
15. **Priority queues and deadlines belong in relay.**
16. **Use work claiming with leases; work stealing is optional later.**
17. **Enforce per-key in-flight ordering in relay.**
18. **State reconstruction is done by projections/workers, not by the core.**
19. **Snapshots live outside the core log.**
20. **Retention and compaction are policy concerns and must preserve replayability where needed.**
21. **Canonical stored events are immutable forever.**
22. **Synchronous commit callbacks, if any, must be tiny and storage-adjacent.**
23. **Trace-scoped live observation should happen post-commit, via observers/adapters.**
24. **SSE is the preferred live-follow API for traces; all live delivery should remain cursor-resumable.**

---

## 33. Hand-off Note for Codex

When implementing, optimize for:

* explicitness over magic
* small core surface area
* immutable canonical event records
* easy replay and inspection
* easy local development first
* clean separation between storage concerns and scheduling concerns

The intended implementation style is modular and incremental:

* build admission + core append/fetch first
* then add relay scheduling and claiming
* then add projection/snapshot flows
* then add trace observer / live APIs if needed
* only then consider optional scaling features such as sharding or work stealing
