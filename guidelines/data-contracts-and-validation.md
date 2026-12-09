---
guideline_uuid: 9022c13c-4412-4bc8-9104-3262bd1ad27c
guideline_slug: data-contracts-and-validation
title: "Data, Contracts and Validation"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
---

# Data, Contracts and Validation

How every boundary of a design validates its input, how its data is modelled and kept, how numbers keep their precision, and how its HTTP contracts and events are shaped. Read it before designing a record, a contract, an event or a validation rule. Why: `decision:2026-11-27-data-contracts-and-validation`.

## Validation

- Validate at the boundary (handler, consumer, loader); interior code trusts validated values.
- Fixed order, stopping at the first failure: presence → type → format → domain → cross-field → business rules.
- A request field is absent when its key is missing or its value is null; any other value is present, an empty string included, and is judged by the type, format and domain rules that follow.
- Allow-lists over deny-lists. Reject, don't coerce: contradictory input is rejected naming what was wrong; silent coercion needs a documented justification.
- The server resolves what it already knows: routing, money, identity and legal fields come from its own records.
- Fail closed by default; fail loud, never silent loss; internal error details go to logs, never to clients.
- Every rule implies a negative test in the design's test specifications.

## Data

- Model the domain, not today's interface; derive classifications rather than store hand-set type fields.
- Absence is not zero: missing data is absent, never a sentinel.
- Snapshot at the boundary: point-in-time records copy the values the lifecycle event fixes.
- Retain history: soft delete with restore, append-only logs, inactivation over removal.
- Race-free by construction (atomic conditional writes, transactional locks), never read-check-write.
- Duplicate-safe consumption: every consumer is idempotent through a durable marker.
- Storage records carry no authorization and no presentation.
- Every persisted or generated file carries a schema version; readers reject unknown versions loudly.

## Numeric precision

Full precision internally, rounded once at an output or storage boundary with half-even rounding; never binary floating point for money or equality-sensitive figures; decimals cross JSON as strings; tolerances for measured quantities defined once as named constants.

## HTTP contracts

- Resource-oriented paths and verbs; ask whether the resource already exists before adding an endpoint.
- Contract first: the API description is written before the handler.
- Versioned in the path only on breaking changes.
- `422` naming the field and rule for validation failures; `400` only for unparseable requests; one documented error envelope.
- `404` instead of `403` where a resource's existence is sensitive, as in a public app.
- Idempotency keys for retried unsafe operations; `ETag`/`If-Match` for updates to shared resources; cursor pagination; ISO-8601 times with offset.
- Authorization gated in the handler and failing closed; a new audience reuses an endpoint with an audience-aware gate until needs diverge.

## Events and messages

- Ingestion, processing infrastructure and orchestration are three separate decisions.
- Events are facts in the past tense named for the domain; one type per meaning; payloads are explicit and typed with a schema version, an event id, an occurrence time and the values the event fixes.
- Every consumer subscribes itself; no service relays work on a peer's behalf.
- At-least-once and out-of-order delivery assumed; poison messages go to a dead-letter queue with an alarm; retries live in the use-case layer or infrastructure configuration, never inside atomic units.
