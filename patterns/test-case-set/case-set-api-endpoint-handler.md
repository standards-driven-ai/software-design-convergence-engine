---
pattern_uuid: 9caa0996-cde1-4b5f-a67d-32cc78125e81
pattern_slug: case-set-api-endpoint-handler
title: "Case Set: API Endpoint Handler"
record_schema_version: 1
scope: repository
standing: active
pattern_type: test-case-set
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Case Set: API Endpoint Handler

## Applies To

The test cases every API endpoint handler must be given: the endpoint's own logic and its handler configuration (the map from errors to status codes, its validators). The shared handler factory's formatting is tested once, in its own package. Cases that hold only where a gateway authenticates the route are in § When a Gateway Authorizer Authenticates the Route. Cited by the design's test specifications (`guideline:test-specifications`) and applied through `pattern:deriving-required-test-cases`. Case identifiers: `pattern:test-case-identifiers`. Why: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Shape

### Authentication Declaration

The route's test specification declares its authentication, and the declaration agrees with the route's entry in its semantics document (`guideline:endpoint-specification`):

| Declaration | When | Effect on the cases |
| --- | --- | --- |
| `authentication: unauthenticated` | The route has no authentication of any kind | The specification states that visibility gates and validation negatives carry all of the route's protection |

The value is the route's value of `registry:route-authentication-requirements`, as its semantics document gives it. Any other declaration is escalated until it is added here or in a facet section.

A status code in a case stands for the whole outcome: the typed error raised and the mapping that renders it. Tests may go through the wired handler or test the two halves apart, but both halves are covered.

### Base Cases

| Identifier | UUID | Case |
| --- | --- | --- |
| `api-endpoint-handler#produces-each-documented-error` | `3803500a-ff07-49fd-ad4b-8f418289efb0` | Each documented error is produced, asserting its two-tier code and that state is unchanged |
| `api-endpoint-handler#hides-missing-or-invisible-resource` | `7912a2d9-c71e-4254-87c6-97914fc2348d` | For a route scoped to a resource: a resource that does not exist is `404`; on a public or low-privilege surface, each state that is not visible is `404` or missing from lists, indistinguishable from one that does not exist |
| `api-endpoint-handler#hides-internal-failure` | `f56daf4e-bbb2-4448-8ca4-59513f356fa9` | An unexpected failure answers `500` typed `INTERNAL_ERROR`, with a `message` that says no more than that and no `details`; no internal detail reaches the response, and the cause goes to the logs |
| `api-endpoint-handler#returns-documented-success` | `12c96af4-dc65-4b94-a06a-cce2dd2e8a2a` | Each documented success, with status, envelope and fields matching the contract |
| `api-endpoint-handler#emits-effects-only-on-success` | `159310c9-92a9-410a-b42f-2a11ac9bdff3` | Where documented: each event, schedule or downstream write happens on success with the contract's payload, and never on a failure path |
| `api-endpoint-handler#rejects-invalid-input-reporting-every-failure` | `16f8ef64-9d39-403f-b3a4-3823ccd33362` | Each input's validation negatives, by the design's validation rules for the request (to be a typed reference to them), asserting the code and that nothing changed; a request that breaks several rules reports every failure the rules can determine, in one response (`guideline:data-contracts-and-validation` § Validation) |
| `api-endpoint-handler#reads-and-writes-documented-keys-and-conditions` | `f0465682-e712-43d5-ac64-4463ed5413e2` | The documented reads and writes with their keys; condition expressions are asserted literally, bindings to the principal included, and a check in the handler before the write never stands in for one |
| `api-endpoint-handler#refuses-domain-state-with-own-code` | `60c8b523-1a10-4d0b-94cc-dfce9bcbac36` | Where documented: a request refused because a condition of the domain holds in the target's current state answers `409`, `CONFLICT_ERROR`, with the API's own state-refusal code the operation lists, whether or not the condition can clear, and changes nothing |

`api-endpoint-handler#enforces-permission-grants` and `api-endpoint-handler#rejects-missing-trusted-context` hold only in the facet section below (§ When a Gateway Authorizer Authenticates the Route).

### Variants

Select `mutating` for POST, PUT, PATCH or DELETE; otherwise `read`.

| Variant | Identifier | UUID | Case |
| --- | --- | --- | --- |
| `read` | `api-endpoint-handler#returns-empty-result-when-nothing-matches` | `49e7c800-6d2c-43da-a1ec-535302e804c2` | A request that matches nothing succeeds with an empty payload |
| `read` | `api-endpoint-handler#applies-documented-query-semantics` | `57d788cc-d3c6-496e-9848-7033ef95a465` | The returned set matches the documented query semantics: every filter applies, and included related data is exactly what was requested |
| `mutating` | `api-endpoint-handler#leaves-documented-resulting-state` | `630fe3a2-7940-46be-9b7e-27f3467f1492` | The effect is asserted by reading the resulting state, not only the response |
| `mutating` | `api-endpoint-handler#decides-conditional-write-and-preconditions` | `6a900f53-8d99-451d-91af-cdcf6fb8c2ca` | A conditional write that succeeds and one whose condition fails, the failure mapping to the documented 4xx with state untouched; for a user-initiated update, a current `If-Match`, a stale one (`412`) and a missing one (`428`) (`guideline:concurrency-control-by-write-origin`) |
| `mutating` | `api-endpoint-handler#rejects-colliding-unique-value` | `628ef65c-4e28-4638-be21-43412fbb342c` | Where a value must be unique within a scope: a value that collides with one already stored answers `409`, `CONFLICT_ERROR`, with the detail code `NOT_UNIQUE`, and writes nothing, neither the resource nor the item that holds the value's uniqueness |
| `mutating` | `api-endpoint-handler#ignores-forged-server-resolved-fields` | `4485edd6-6440-4a24-9465-3c780c257c20` | For each field the server resolves, a forged value sent by the caller is absent from the output, which is derived from stored state |

### Extensions

`pattern:test-extension-concurrency` where conditional writes guard against races; `pattern:test-extension-idempotency` where retry semantics are documented. A list route that returns its result in pages takes an extension not yet written, and is escalated (`pattern:deriving-required-test-cases`).

### Acceptable Survivors

Configuration constants (allowed origins and other cross-origin settings) and message formatting. A survivor in a condition, a set of permission grants or a status code is never acceptable.

## When a Gateway Authorizer Authenticates the Route

This section holds only where the facet `api-front-door-aws-api-gateway` is in force and an authorizer at that front door authenticates the caller before the service is reached; it becomes a conditional part keyed to that facet once this engine holds conditional parts (`backlog:condition-sections-become-conditional-parts`). The authorizer's own cases, each refusal it returns included, belong to its own case set, not yet written (`backlog:case-sets-not-yet-written`).

| Declaration | When | Effect on the cases |
| --- | --- | --- |
| `authentication: authenticated`, `authentication_method: gateway_authorizer` | A gateway authorizer authenticates the caller | `api-endpoint-handler#enforces-permission-grants` and `api-endpoint-handler#rejects-missing-trusted-context` apply |

| Identifier | UUID | Case |
| --- | --- | --- |
| `api-endpoint-handler#rejects-missing-trusted-context` | `0117640b-f632-47db-96b7-407d349806ef` | An event that lacks the trusted context raises the authentication error, mapped to `401`, before any logic, read or write |
| `api-endpoint-handler#enforces-permission-grants` | `4b036c9e-3c19-4409-bf71-856f4da89d65` | One positive case for each permission grant that permits the operation and one `403` for each grant that does not, taken from the trusted context; a refusal returns no data and writes nothing |

## Example

Illustrative only: the YAML shows which cases the rules select for one unit, and is not a format this pattern prescribes for recording that selection.

A library's route that renews a loan, with no authentication:

```yaml
unit: renew-loan
case_set: case-set-api-endpoint-handler
authentication: unauthenticated
variant: mutating
required_cases:
  - api-endpoint-handler#returns-documented-success
  - api-endpoint-handler#hides-internal-failure
  - api-endpoint-handler#rejects-invalid-input-reporting-every-failure
  - api-endpoint-handler#hides-missing-or-invisible-resource
  - api-endpoint-handler#reads-and-writes-documented-keys-and-conditions
  - api-endpoint-handler#emits-effects-only-on-success
  - api-endpoint-handler#produces-each-documented-error
  - api-endpoint-handler#decides-conditional-write-and-preconditions
  - api-endpoint-handler#ignores-forged-server-resolved-fields
  - api-endpoint-handler#leaves-documented-resulting-state
extensions: [test-extension-concurrency, test-extension-idempotency]
```

The same route behind a gateway authorizer declares `authentication: authenticated` and `authentication_method: gateway_authorizer`, and adds `api-endpoint-handler#enforces-permission-grants` and `api-endpoint-handler#rejects-missing-trusted-context`.

## Conformance Question

> Does the route's test specification declare its authentication in agreement with the route's document, and hold the base cases that declaration admits, the cases of any facet section that applies, the cases of the one variant the selection rule picks, and each extension whose trigger the route meets?
