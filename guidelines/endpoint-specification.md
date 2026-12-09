---
guideline_uuid: 28ec4ed6-5951-4b93-9ff7-bced5f238cf8
guideline_slug: endpoint-specification
title: "Endpoint Specification: Contract File and Semantics Document"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: 7da50089-2f78-4fec-8dba-2012e5e4e4a3, record_title: "A design specifies its endpoints in a contract file and a semantics document"}
  - {record_kind: decision, record_uuid: 3bc33f3a-68b4-433c-b6f0-f9a3b34557b8, record_title: "Data, contracts and validation follow one set of rules at every boundary"}
---

# Endpoint Specification: Contract File and Semantics Document

How a design specifies its HTTP endpoints, the contracts of `pattern:technical-design-parts` § Shape, part 7: which two artifacts it writes for each group of resources, what each holds, and in what order. Read it when a design adds or changes an endpoint. Each artifact is the one home of its part: the wire contract lives only in the contract file, and the meaning, storage and effects live only in the semantics document, so a person or an agent reads any service's endpoints without reorienting. The rules every contract follows are `guideline:data-contracts-and-validation` § HTTP contracts, and the structure each endpoint takes is the http-apis module's {record_kind: guideline, record_uuid: f05f62a5-8b31-4813-a8cd-54e327a17bf8, record_title: "RESTful Endpoint Structure"}; why this form: `decision:2026-12-08-endpoints-are-specified-in-a-contract-file-and-a-semantics-document`.

## The Contract File

One API description fragment (OpenAPI) per group of resources, written before the handler.

- Every route of the group is one operation, and the operation's identifier equals the name of the route's entry in the semantics document.
- The fragment is self-contained: it references no other file. The envelope's shape is written out in it, marked with the pattern it follows (the http-apis standard module's {record_kind: pattern, record_uuid: 2c25aa2b-8cb7-4994-89a6-63ed80aabb53, record_title: "The Response Envelope"}).
- Each operation declares its error codes in two tiers: the category, a value of the http-apis module's {record_kind: registry, record_uuid: 13914814-6e17-4658-a1ae-6f9c0ca83b5b, record_title: "Error Types"}, and the specific code, either a value of its {record_kind: registry, record_uuid: 5bc95bdb-e2cb-431c-bb2a-6a921b250092, record_title: "Error Detail Codes"} or one of the API's own state-refusal codes, named `{SUBJECT}_{CONDITION}`. Each operation lists every code it can answer, with the meaning of each, and answers no other.
- Paths, query parameters, request and response bodies and status codes are written here and nowhere else.
- A change of intent is a new version of the fragment beside the old one, never an edit in place. Editorial corrections are made in place.

## The Semantics Document

One document per group of resources. What it relates to is named in its header as typed references, never in prose: the standards it follows, the screens and components it serves, the acceptance criteria it realizes, and the datastores and item schemas it reads and writes. Those header fields are not yet defined; until they are, a design lists each such relationship under its own label, one reference object each, and does not describe it in prose.

Its sections, in this order:

1. A summary table: the method and path, one sentence on what it does, and its authentication, a value of `registry:route-authentication-requirements`.
2. One entry per route (below).
3. Data flows, numbered, for any screen or feature that needs a coordinated sequence of calls (parallel calls, progressive loading, writes in several steps). Left out when one endpoint serves it.

## A Route Entry

Each entry carries these parts in this order, leaving out only those that do not apply and never reordering them:

1. The method and path, as its heading.
2. Purpose: one plain sentence.
3. Contract: the operation in the contract file, by its identifier.
4. Authentication: the mechanism and any permission grants it requires, enforced in the handler.
5. The exact reads (key and key prefix) and writes (records created or updated, condition expressions, each write's origin from `registry:write-origins` and its concurrency guard under `guideline:concurrency-control-by-write-origin`, and the binding to the caller included).
6. Design rationale, optional: a question in bold, then prose.

The screens and components that consume a route, the item schemas behind it and the event contracts it emits are typed references of the route, never prose and never payloads, under the same rule as the document's header.

A calculation endpoint adds its inputs (each override it accepts and what it means), its computed outputs, and its persistence (by default, nothing is kept).

## When the Store Is Not Designed Yet

An endpoint is the client's contract and is defined from what clients need, so on a first pass its item-schema references and its reads and writes may be marked `TBD`. Once the schemas exist, the entry names them. A design is not offered for ratification with a `TBD` left in a route entry: each is filled or stated as an open question (`pattern:technical-design-parts` § Shape, part 14).
