---
guideline_uuid: e6d27435-2eba-4013-a92f-7f0b8967bd93
guideline_slug: concurrency-control-by-write-origin
title: "Concurrency Control by Write Origin"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 0fe06d77-842f-4306-bfec-0f694168b06c, record_title: "Concurrency control follows the origin of a write"}
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
---

# Concurrency Control by Write Origin

How a design guards each write against concurrent writers, chosen by where the write comes from. Read it before designing any write to a stored resource, and any endpoint through which a person edits one. It applies two rules of `guideline:data-contracts-and-validation`, that writes are race-free by construction (§ Data) and that updates to shared resources carry `ETag` and `If-Match` (§ HTTP contracts), and adds only how a design chooses the guard for each write. The implementation side carries the same rules into code (`software-implementation-convergence-engine:guideline:data-state-and-precision` § State and Concurrency). Why: `decision:2026-12-08-concurrency-control-follows-the-origin-of-a-write`.

## Classify the Write First

Every write is classified by its origin before it is designed, and the design names the class beside the write (`guideline:endpoint-specification` § A Route Entry, item 7).

| Origin | Covers |
| --- | --- |
| User-initiated | A person editing through an interface, or an API call made directly on that person's behalf |
| System-initiated | A workflow, a state machine, an event consumer, a scheduler or a background job |

## User-Initiated Updates: `ETag` and `If-Match`

- Every shared resource a person can update keeps a stored version under the one name `record_version`, an integer that every write to the resource increments, whatever its origin. `record_version` never appears in a request or response body.
- Every `GET` of such a resource returns its `record_version` as a strong `ETag`, and every successful update returns the new one.
- The client sends the `ETag` it read in `If-Match` with every `PATCH`, `PUT` or `DELETE` of the resource.
- The server writes only if the stored `record_version` equals the one sent, as one conditional write that also increments it; a check in the handler before the write never stands in for the condition.
- A stale `If-Match` answers `412 Precondition Failed`, error type `PRECONDITION_ERROR`, and changes nothing (the wire form is the http-apis module's {record_kind: guideline, record_uuid: f05f62a5-8b31-4813-a8cd-54e327a17bf8, record_title: "RESTful Endpoint Structure"} § Concurrency); the client fetches the resource again and shows the person the divergence to reconcile.
- An update of such a resource that carries no `If-Match` answers `428 Precondition Required`, error type `PRECONDITION_ERROR`, and changes nothing. A version mismatch never answers `409`, which is kept for other conflicts of stored state.
- The guard therefore protects a person's edit against every change made since it was read, by another client or by the system.

## System-Initiated Writes: Their Own Guards

System writers never take an `If-Match` and never condition on `record_version`; a write to a resource that keeps one increments it in the same conditional write. Each conditions on the state it depends on:

| System write | Guard |
| --- | --- |
| Driven by an event | A durable idempotency marker for the consumed event |
| By a state machine or a scheduler | A condition on the status it expects, for example `status = reserved AND reservation_expires_at = :expected_expiry` |
| Creating a record | `attribute_not_exists` on the key |
| Deleting under a guard | `attribute_exists`, with any state condition the deletion needs |

A failed guard is a documented outcome of the write: the event is already applied, the status has moved, the record exists or is gone. The design states what the writer does then, under the failure rules of `guideline:data-contracts-and-validation` § Validation (fail loud, never silent loss).
