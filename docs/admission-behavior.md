# Admission Behavior Specification (v1)

## 1. Purpose

Define the behavior and guarantees of the Admission layer as the producer-facing policy and payload-validation boundary.

This file owns only admission behavior. Durable append, idempotency truth, and envelope invariants are defined in [core-behavior.md](./core-behavior.md).
Canonical envelope shapes are defined in [envelope-definition.md](./envelope-definition.md).

## 2. Ownership Boundary

Admission owns:

* producer authentication and authorization
* payload schema validation by event type/version
* producer policy enforcement (quota/rate/tenant policy)
* normalization of transport concerns (headers/context mapping)
* `ingest_key` presence/shape handling policy
* key/partition resolution preparation and key semantics checks
* optional append precondition checks
* optional `tx` / `seq` shape checks
* timestamp sanity checks for producer-owned time fields
* synchronous delegation to core append API
* canonical append request construction for core
* producer-facing error mapping

Admission does not own:

* canonical `event_id` assignment
* durable storage semantics
* dedup truth or dedup index retention policy
* partition assignment truth
* fetch/cursor semantics
* relay scheduling semantics

## 3. Producer-Facing Contract

### 3.1 Available Endpoints (Local)

| Method | Endpoint | Primary Caller | Purpose |
| --- | --- | --- | --- |
| `POST` | `/append` | Producer | Producer-facing ingress that validates payload/policy then synchronously appends |

Core-owned endpoints are listed in [core-behavior.md](./core-behavior.md).

### 3.2 Ingress

```text
POST /append
```

Admission receives producer envelope + payload and applies policy checks before calling core.

### 3.3 Success Semantics

Admission returns success only when core confirms append result.

Response body mirrors core append ack contract:

```json
{
  "event_id": "01HZ...",
  "partition": "agents",
  "duplicate": false
}
```

No admission-only "queued/accepted" status for append.

## 4. Validation and Policy Flow

Admission request flow:

1. authenticate producer identity
2. authorize producer to emit `source` and `type`
3. validate payload schema for declared event type/version
4. validate producer-facing envelope policy (`ingest_key`, optional `tx` / `seq`, timestamp sanity)
5. validate key semantics and prepare routing-relevant append fields
6. run optional precondition checks
7. enforce producer/tenant policy (rate, quota, limits)
8. build canonical append request
9. call core append synchronously
10. return core ack or mapped error class

Notes:

* payload schema validation is admission-owned and not repeated in core
* admission should avoid mutating semantic fields (`type`, `source`, `payload` facts)
* if enrichment is required, it must be explicit and deterministic
* admission policy checks do not replace core envelope invariants

## 5. Unknown-Outcome Handling (Core Call)

When admission sends append to core and gets timeout/connection loss, commit status is unknown.

Required behavior:

* retry using the exact same envelope, including same `ingest_key` when present
* if core responds duplicate/success, return canonical ack to producer
* if outcome remains unknown after retry budget, return explicit retryable error (`commit_status_unknown`)

If producer omits `ingest_key`, admission cannot guarantee safe replay after unknown outcomes.

## 6. Error Model (Admission Surface)

Representative semantic classes:

* `401 unauthenticated`
* `403 unauthorized_source_or_type`
* `422 payload_schema_invalid`
* `429 rate_limited_or_quota_exceeded`
* `503 core_unavailable`
* `503 commit_status_unknown` (after unknown-outcome retry budget exhausted)

Admission may pass through core envelope errors when they indicate malformed producer envelope.

## 7. Schema Governance and Versioning

Admission enforces payload compatibility policy tied to event type versions:

* `type` carries semantic version segment (for example `.v1`, `.v2`)
* incompatible payload changes require a new event type version
* additive-compatible changes may be allowed inside version policy if explicitly declared

Admission rollout rule:

* do not enable producer writes for new type versions before validator deployment

## 8. Failure Domains Covered

| Failure Domain | Coverage Mechanism | Coverage Level | Residual Risk / Gap |
| --- | --- | --- | --- |
| Unauthorized producer attempts | AuthN/AuthZ checks before core call | Covered | Identity provider outages impact admission availability |
| Invalid payload for declared event type | Schema validator by `type` version | Covered | Validator bugs can cause false accept/reject |
| Tenant abuse/spike traffic | Rate limit and quota policy | Covered | Misconfigured limits can throttle legitimate traffic |
| Admission crash before core call | No side effect yet, producer retry safe | Covered | Added latency due to retry |
| Admission crash after core success before response | Producer retry with same `ingest_key` reconciles via core dedup | Covered while core dedup entry exists | Without `ingest_key`, safe reconciliation is weak |
| Core timeout / network drop after request send | Unknown-outcome retry policy with identical envelope | Partially covered | Persistent uncertainty may end in `commit_status_unknown` |
| Core unavailable | Fast failure + retryable `503` | Covered for correctness | Ingestion availability loss until core recovers |
| Schema rollout drift (producer ahead of validators) | Version gate in admission deployment policy | Partially covered | Operational discipline required to enforce rollout order |
| Malformed envelope invariants (bypass or bug) | Not admission truth source | Not covered here | Core must enforce (see [core-behavior.md](./core-behavior.md)) |
| Dedup retention-window edge cases | Not admission-owned | Not covered here | Core dedup policy determines boundary |

## 9. Non-Goals

The following are intentionally out of scope for admission v1:

* assigning canonical event ids
* storing immutable events
* owning dedup index lifecycle
* fetch API and cursor behavior
* scheduler/worker lifecycle
