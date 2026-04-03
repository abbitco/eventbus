# Envelope Definition Specification (v1)

## 1. Purpose

Define canonical envelopes used across admission and core interfaces.

This document is the single source for envelope and payload shape definitions.

Behavior and guarantees remain in:

* [admission-behavior.md](./admission-behavior.md)
* [core-behavior.md](./core-behavior.md)

## 2. Envelope Stages

| Stage | Envelope | Producer | Consumer |
| --- | --- | --- | --- |
| Producer ingress | `ProducerEnvelope` | Producer | Admission |
| Core append call | `CoreAppendRequest` | Admission | Core |
| Durable storage | `StoredEvent` | Core | Core storage/fetch |
| Append response | `AppendAck` | Core | Admission or producer |
| Core fetch call | `FetchRequest` | Relay/client | Core |
| Core fetch response | `FetchResult` | Core | Relay/client |

## 3. ProducerEnvelope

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

Required fields:

* `type` (string)
* `source` (string)
* `payload` (object)

Optional fields:

* `key` (string)
* `trace` (string)
* `caused_by` (string)
* `tx` (string)
* `seq` (integer)
* `occurred_at` (RFC3339 timestamp string)
* `priority` (integer)
* `deadline_at` (RFC3339 timestamp string)
* `ingest_key` (string)

## 4. CoreAppendRequest

`CoreAppendRequest` is the normalized append envelope produced by admission.

Shape:

* same semantic fields as `ProducerEnvelope`
* no producer authority over core-owned fields (`id`, `recorded_at`, `partition`)

## 5. StoredEvent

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

* `id` (ULID)
* `recorded_at` (RFC3339 timestamp string)
* `partition` (string)

## 6. AppendAck

```json
{
  "event_id": "01HZ...",
  "partition": "agents",
  "duplicate": false
}
```

Fields:

* `event_id` (string, canonical event id)
* `partition` (string)
* `duplicate` (boolean)

## 7. FetchRequest

```json
{
  "after_cursor": "01HZ...",
  "filter": {
    "partition": "agents",
    "type_prefix": "agent.task.",
    "source": "dispatcher",
    "key": "agent_42"
  },
  "limit": 100
}
```

Rules:

* `after_cursor` is event-id/ULID based
* `filter` is limited to minimal envelope fields only
* `limit` must respect server maximum

## 8. FetchResult

```json
{
  "events": [],
  "next_cursor": "01HZ..."
}
```

Fields:

* `events` (`StoredEvent[]`)
* `next_cursor` (string, last returned event id)

## 9. Field Ownership Matrix

| Field | Semantic Owner | Checked by Admission | Checked by Core |
| --- | --- | --- | --- |
| `type`, `source` | Producer | yes | yes (shape/invariants) |
| `payload` | Producer | yes (business schema) | yes (size/top-level invariants) |
| `key` | Producer | yes (key semantics) | yes (routing/invariants) |
| `trace`, `caused_by` | Producer | yes (shape) | yes (shape/invariants) |
| `tx`, `seq` | Producer | optional policy checks | optional invariant/observability checks |
| `occurred_at`, `deadline_at` | Producer | timestamp sanity checks | RFC3339 and invariant checks |
| `ingest_key` | Producer | presence/shape policy | dedup truth and invariants |
| `id`, `recorded_at`, `partition` | Core | no | assigned and authoritative |

