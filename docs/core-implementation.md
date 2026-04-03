# Core Implementation Architecture (v1)

## 1. Purpose

Define how to implement the core so semantics stay stable while durability backends remain replaceable.

This document focuses on implementation architecture for the core.
Behavioral contracts are defined in:

* [core-behavior.md](./core-behavior.md)
* [envelope-definition.md](./envelope-definition.md)

## 2. Design Goal

Core semantics must be backend-agnostic.

We should be able to swap durability implementations without changing:

* canonical event shape
* append/fetch semantics
* cursor semantics
* idempotency contract
* error class semantics

## 3. Layering

## 3.1 Core Semantics Layer

Owns:

* envelope invariant validation
* id generation policy
* timestamp policy
* append/fetch semantics
* public error classes

Does not own:

* storage engine APIs
* platform-specific transactions
* provider-specific observability APIs

## 3.2 Durability Adapter Layer

Owns:

* physical persistence
* atomic dedup + append mechanics
* physical ordering and fetch pagination
* backend-specific maintenance mechanics

Must expose a backend-neutral contract to the semantics layer.

## 3.3 Wiring Layer

Maps transport/runtime to semantics API:

* Workers HTTP handlers
* internal relay clients
* auth/rate limits (outside core semantics)

## 4. Required Adapter Contract

```ts
interface CoreDurabilityAdapter {
  appendIfNotDuplicate(input: AppendInput): Promise<AppendOutcome>;
  fetch(input: FetchInput): Promise<FetchOutput>;
  health(): Promise<AdapterHealth>;
  capabilities(): AdapterCapabilities;
}
```

### 4.1 `appendIfNotDuplicate` invariants

Must be atomic from caller perspective:

* dedup key check `(source, ingest_key)` (when present)
* append immutable event on first write
* return prior `event_id` on duplicate

No API success before durable commit.

### 4.2 `fetch` invariants

* cursor-based (`after_cursor`, `limit`)
* minimal envelope filtering only
* stable ordering according to core contract

### 4.3 Adapter capability flags

```ts
type AdapterCapabilities = {
  retention: boolean;
  compaction: boolean;
  multiPartition: boolean;
  maxFetchLimit?: number;
};
```

Capabilities avoid leaking provider details into semantics while still exposing operational limits.

## 5. Cloudflare Workers v1 Architecture

## 5.1 First backend

Use a Durable Object (DO) backed adapter as v1.
DO persistence must use SQL storage.

Recommended mapping:

* one DO instance per partition (or partition family shard)
* DO SQL tables hold event log records + dedup index metadata
* append path executes inside DO serialized execution model

Recommended DO SQL tables:

* `events` (`id`, `recorded_at`, `partition`, envelope fields, serialized payload)
* `dedup` (`source`, `ingest_key`, `event_id`, `expires_at`)
* optional `meta` for adapter schema/version state

## 5.2 Why DO fits v1

* strong single-writer behavior per DO instance
* natural fit for append ordering per partition
* straightforward idempotent append implementation

## 5.3 Caveats to design around

* hot partitions can bottleneck
* SQL table growth and scan cost require indexing + retention strategy
* request time limits require bounded fetch windows

Mitigations:

* partition key discipline
* strict fetch limits and pagination
* SQL indexes for cursor and filter fields
* retention/archival strategy behind adapter boundary

## 5.4 DO SQL invariants

The DO adapter must guarantee:

* append + dedup decision is atomic in one SQL transaction
* `events.id` uniqueness and deterministic fetch ordering by cursor semantics
* dedup uniqueness on `(source, ingest_key)` while dedup row is retained
* indexes that support `after_cursor` paging and minimal filter dimensions

## 6. Flexibility Guardrails (Important)

To keep core portable, implement these now:

1. Keep DTOs provider-neutral.
2. Keep ULID/event cursor semantics independent of physical offsets.
3. Do not expose DO ids, keys, or storage layout in public contracts.
4. Keep adapter errors mapped to stable core error classes.
5. Add adapter contract tests that every backend must pass.
6. Add deterministic replay tests across backends.
7. Use canonical serialization rules for stored events.
8. Keep optional features behind capability flags, not backend conditionals in core semantics.
9. Separate configuration from code (partition count, limits, retention).
10. Add at least one non-DO backend early to prove abstraction quality.

## 7. Testing and Conformance

## 7.1 Contract test suite (required)

Every adapter must pass the same tests for:

* append success
* duplicate append behavior
* crash/timeout retry semantics
* cursor paging correctness
* filter behavior correctness
* ordering guarantees

## 7.2 Reference adapters

Implement in this order:

1. in-memory adapter for fast tests
2. Cloudflare DO adapter for production v1
3. second persistent adapter (for example SQLite or Postgres) to validate portability

## 8. Implementation Plan

## Phase 1: Core Semantics Package

* define backend-neutral types (`AppendInput`, `AppendOutcome`, `FetchInput`, `FetchOutput`)
* implement invariant validation
* implement error mapping
* write adapter contract tests

## Phase 2: In-Memory Adapter

* implement full adapter contract
* run conformance tests
* use as local deterministic harness

## Phase 3: Cloudflare DO Adapter

* implement atomic dedup + append
* implement fetch pagination + filter
* instrument metrics and health checks
* run same conformance suite

## Phase 4: Portability Proof

* implement second persistent adapter
* run replay parity tests between DO and second backend
* fix abstraction leaks found during parity tests

## 9. Non-Goals (v1)

* backend-specific optimization in semantics layer
* exposing physical offsets in public API
* global total ordering across partitions
* distributed cross-partition transactions
