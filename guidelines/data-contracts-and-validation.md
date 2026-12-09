---
guideline_uuid: 9022c13c-4412-4bc8-9104-3262bd1ad27c
guideline_slug: data-contracts-and-validation
title: "Data, Contracts and Validation"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
  - {record_kind: decision, record_uuid: 433ae0f9-8d3c-4734-96d8-887cace9b3e7, record_title: "Validation runs in its fixed order and reports every failure it can determine"}
  - {record_kind: decision, record_uuid: 0edd8e1e-a58d-49d6-930c-a0c1b3ee079c, record_title: "An HTTP path carries its version from the first release"}
  - {record_kind: decision, record_uuid: 917b6201-88fd-4935-93bd-f2c84601b146, record_title: "A paged list uses cursor pagination or limit and offset, each under its own condition"}
  - {record_kind: decision, record_uuid: 444c98b2-000f-4d22-8b09-f1d9308fccac, record_title: "A request that conflicts with the target's current state answers 409, and an unexpected failure 500 with no internal detail"}
---

# Data, Contracts and Validation

How every boundary of a design validates its input, how its data is modelled and kept, how numbers keep their precision, and how its HTTP contracts and events are shaped. Read it before designing a record, a contract, an event or a validation rule. Why: `decision:2026-11-27-data-contracts-and-validation`, `decision:2026-12-08-validation-reports-every-failure-it-can`, `decision:2026-12-08-paths-carry-a-version-from-the-first-release`, `decision:2026-12-08-a-list-is-paged-by-cursor-or-by-limit-and-offset` and `decision:2026-12-08-a-state-conflict-answers-409-and-an-unexpected-failure-500`.

## Validation

- Validate at the boundary (handler, consumer, loader); interior code trusts validated values.
- Fixed order: presence → type → format → domain → cross-field → business rules.
- Every failure it can determine is reported, in one response; validation does not stop at the first. A check that depends on an earlier one passing is skipped for that field when the earlier one fails, and a cross-field or business rule is skipped when a field it reads has failed.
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

Full precision internally, rounded once at an output or storage boundary with half-even rounding; never binary floating point for money or equality-sensitive figures; decimals cross every boundary without loss of precision; tolerances for measured quantities defined once as named constants.

## HTTP contracts

- Resource-oriented paths and verbs; ask whether the resource already exists before adding an endpoint.
- Contract first: the API description is written before the handler.
- Paths carry their major version from the first release (`/v1`): the http-apis module's {record_kind: guideline, record_uuid: f05f62a5-8b31-4813-a8cd-54e327a17bf8, record_title: "RESTful Endpoint Structure"} § Versioning.
- `409` for a conflict with the target's current state, `500` for an unexpected failure with no internal detail: the http-apis module's {record_kind: registry, record_uuid: 8f800b1d-5a39-4f32-926c-6236fbdcbd4f, record_title: "HTTP Status Codes"}.
- `422` for every validation failure, field by field, in one documented error envelope: the http-apis module's {record_kind: registry, record_uuid: 8f800b1d-5a39-4f32-926c-6236fbdcbd4f, record_title: "HTTP Status Codes"}.
- `404` instead of `403` where a resource's existence is sensitive, as in a public app.
- Idempotency keys for retried unsafe operations; `ETag`/`If-Match` for updates to shared resources; ISO-8601 times with offset.
- A list that is paged uses one of the two facets of the facet type `paging-style`, chosen per list and stated in its contract: `paging-style-cursor` (§ When a List Is Paged by Cursor) or `paging-style-limit-offset` (§ When a List Is Paged by Limit and Offset). A list that is not paged states its bound.
- Authorization gated in the handler and failing closed; a new audience reuses an endpoint with an audience-aware gate until needs diverge.

## When the Payload Format Is JSON

This section holds only where the facet `payload-format-json` is in force for the contract; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`).

- Decimals cross JSON as strings at full precision, never as JSON numbers.

## When a List Is Paged by Cursor

This section holds only where the facet `paging-style-cursor` is in force for the list; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`).

- The response carries an opaque cursor to the next page, absent on the last page; the client sends it back unchanged and never builds or reads one.
- A page's contents do not shift when items are added or removed between requests.

## When a List Is Paged by Limit and Offset

This section holds only where the facet `paging-style-limit-offset` is in force for the list; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`).

- The request carries a `limit` and an `offset`, each validated (non-negative, `limit` at most the list's stated maximum); the response states the values applied.
- The list has a stable, total sort order, so the same `limit` and `offset` return the same items while the list is unchanged; the contract states what a client sees when items are added or removed between requests.

## Events and messages

- Ingestion, processing infrastructure and orchestration are three separate decisions.
- Events are facts in the past tense named for the domain; one type per meaning; payloads are explicit and typed with a schema version, an event id, an occurrence time and the values the event fixes.
- Every consumer subscribes itself; no service relays work on a peer's behalf.
- At-least-once and out-of-order delivery assumed; poison messages go to a dead-letter queue with an alarm; retries live in the use-case layer or infrastructure configuration, never inside atomic units.
