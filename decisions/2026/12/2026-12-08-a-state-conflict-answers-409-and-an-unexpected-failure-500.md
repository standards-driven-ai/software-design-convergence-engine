---
decision_uuid: 444c98b2-000f-4d22-8b09-f1d9308fccac
decision_slug: 2026-12-08-a-state-conflict-answers-409-and-an-unexpected-failure-500
title: "A request that conflicts with the target's current state answers 409, and an unexpected failure 500 with no internal detail"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [vocabulary]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
extends:
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary", section: Decision}
---

# A request that conflicts with the target's current state answers 409, and an unexpected failure 500 with no internal detail

## Challenge Statement

`decision:2026-11-27-data-contracts-and-validation` set one error envelope for every HTTP contract but named no status for a request refused because of the target's current state, nor what an unexpected failure may say. Without a rule, one design answers a state refusal with `422`, another with `400` and a third with a retryable status, and a client cannot tell a request it must change from one the resource's state refuses; an unexpected failure that carries its cause leaks internal detail to any caller.

## Decision

A request that conflicts with the target's current state answers `409`, whether or not time or other work could clear the conflict, with the API's own state-refusal code where a condition of the domain refuses it; a validation failure stays `422`. An unexpected failure answers `500` and carries no internal detail; the cause goes to the logs. The rule: `guideline:data-contracts-and-validation` § HTTP contracts.

## Rationale

The status says what the client must change, as HTTP defines the two (IETF, RFC 9110 "HTTP Semantics" § 15.5.10 and § 15.5.21, https://www.rfc-editor.org/rfc/rfc9110). A validation failure (`422`) is in the request itself, and resending it unchanged always fails; a state conflict (`409`) is in the target, and the same request may succeed once the state moves. Keeping the two apart lets a client decide, from the status alone, whether to correct its input or to show the person the state that refused it, and the API's own state-refusal code names which condition did. Using `409` whether or not the conflict can clear keeps one answer for one kind of refusal, rather than a guess, made per route, at whether a condition is lasting. An unexpected failure is not the client's to act on; detail in it helps an attacker more than a caller, so it goes to the logs, where the operator reads it.

**When to revisit:** when a client needs to tell a conflict that will clear by itself from one that will not, which would add a field to the state-refusal code rather than a new status.

## Options Considered

### `409` for every state conflict with the API's own code; `500` with no detail (chosen)

**Advantages**

- A client tells a request to correct (`422`) from a state that refuses it (`409`) by status alone.
- One answer for every state refusal, with the specific condition in the API's own code.
- No internal detail reaches a caller.

**Disadvantages**

- A conflict that will clear by itself looks the same, by status, as one that will not.

### `422` for state refusals as well as invalid input

**Advantages**

- One status for every refused request.

**Disadvantages**

- A client cannot tell whether to change its input or wait for the state to change.

### A retryable status for conflicts that time could clear

**Advantages**

- Tells a client it may simply retry.

**Disadvantages**

- Each route must judge whether a condition is lasting, and two designs judge the same condition differently.

## Consequences

- A design's contract lists each state-refusal code an operation may answer with `409`.
- The endpoint handler case set holds a case for a domain-state refusal and one for an unexpected failure (`pattern:case-set-api-endpoint-handler`).

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
