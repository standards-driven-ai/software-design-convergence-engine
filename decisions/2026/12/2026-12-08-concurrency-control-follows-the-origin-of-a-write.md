---
decision_uuid: 0fe06d77-842f-4306-bfec-0f694168b06c
decision_slug: 2026-12-08-concurrency-control-follows-the-origin-of-a-write
title: "Concurrency control follows the origin of a write"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
---

# Concurrency control follows the origin of a write

## Challenge Statement

Writes are race-free by construction (`guideline:data-contracts-and-validation` § Data), and updates to shared resources carry `ETag` and `If-Match` (§ HTTP contracts), but nothing said which guard a given write takes. A person editing a record and a workflow moving its status write the same item for different reasons: the person's edit is based on what they saw and must not overwrite a change they never saw, while a workflow's write depends on one condition of its own, such as the status it expects. Guarding every write with the person's entity tag makes system writes fail whenever a person has just edited, and guarding none leaves edits to overwrite each other. Two designers left to choose produce different contracts and different failures.

## Decision

Every write is classified by its origin, user-initiated or system-initiated, before it is designed. A shared resource a person can update keeps a stored version, `record_version`, that every write increments; a `GET` returns it as a strong `ETag`; each `PATCH`, `PUT` or `DELETE` carries it in `If-Match`; the server writes only if it is current, as one conditional write; a stale tag answers `412` and a missing one `428`, changing nothing. System writers never take `If-Match` and never condition on the version, though each increments it: each conditions on the state it depends on, an idempotency marker for an event, an expected status for a state machine or scheduler, the key's absence for a create and the record's presence for a guarded delete. The rules: `guideline:concurrency-control-by-write-origin`.

## Rationale

The origin of a write decides what it depends on, so it decides the guard. A person's edit depends on the whole of what they read, which an entity tag captures; a system write depends on one known condition, which its own conditional expression captures exactly. Conditioning a system write on the person's tag would make it fail for a change it does not care about, and give it nothing to do but retry.

The mechanism for edits is the one the existing rules already set: `ETag` and `If-Match`, the standard HTTP form, which clients, proxies and tools already understand and which keeps the token out of the resource's body. A strong entity tag changes value whenever the resource's representation data changes (IETF, RFC 9110 "HTTP Semantics" § 8.8.1 and § 8.8.3, https://www.rfc-editor.org/rfc/rfc9110), so the stored version is incremented by every write, system writes included, without any system write conditioning on it. The consequence is deliberate: a person's edit that crosses a system change is refused with `412`, and the client shows the person the newer state to reconcile, rather than saving an edit made against a state that no longer exists. A missing `If-Match` is refused with `428`, so a client cannot skip the guard by leaving the header out.

**When to revisit:** when system writes to user-edited resources are frequent enough that people's edits are refused often; that would argue for a version counting user edits alone, carried in the body, which the existing HTTP contract rules would then need to allow.

## Options Considered

### Classify by origin; `ETag` and `If-Match` for user edits, own guards for system writes (chosen)

**Advantages**

- Each write is guarded by exactly what it depends on.
- User edits use the HTTP standard form the existing rules require; the token stays out of bodies.
- A person never saves over a change they did not see, whatever made it.

**Disadvantages**

- A person's edit is refused when a system write has crossed it, even one that touched other fields.
- Every write to a user-edited resource must remember to increment `record_version`.

### One entity-tag guard on every write, whatever its origin

**Advantages**

- One mechanism to design and test.

**Disadvantages**

- System writes fail whenever a person has just edited, and must read again and retry for a change they do not depend on.

### A version counting user edits only, carried in the body

**Advantages**

- System writes never cause a person's edit to be refused.

**Disadvantages**

- Departs from the existing rule that shared resources take `ETag` and `If-Match`.
- A person can save over a system change they never saw.

## Consequences

- A design names the origin and the guard beside each write (`guideline:endpoint-specification` § A Route Entry, item 5).
- The mutating endpoint case set tests a current, a stale and a missing `If-Match`, and conditional writes take the concurrency extension (`pattern:case-set-api-endpoint-handler`, `pattern:test-extension-concurrency`).
- The http-apis standard module gives the wire form: the status codes and the error type of a refused precondition.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
