---
decision_uuid: 7da50089-2f78-4fec-8dba-2012e5e4e4a3
decision_slug: 2026-12-08-endpoints-are-specified-in-a-contract-file-and-a-semantics-document
title: "A design specifies its endpoints in a contract file and a semantics document"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [documentation]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
---

# A design specifies its endpoints in a contract file and a semantics document

## Challenge Statement

A design writes its contracts first (`guideline:data-contracts-and-validation` § HTTP contracts; `pattern:technical-design-parts` § Shape, part 7), but nothing said in what form. An endpoint has two kinds of fact: the wire contract a client codes against (paths, parameters, bodies, status codes), and what the endpoint means and does (who may call it, which records it reads and writes and under what conditions, which events it emits). Kept together in prose, the wire contract cannot be checked by a tool; kept apart with no rule, the same fact is written in both places and drifts, and two designers lay out the same endpoint differently, so a reader must reorient for every service.

## Decision

A design specifies each group of resources in two artifacts, each the one home of its part. The contract file is a self-contained API description fragment (OpenAPI): one operation per route, its identifier the name of the route's entry in the semantics document, with the envelope written out and error codes in two tiers; a change of intent is a new version of the fragment beside the old. The semantics document holds, in a fixed order, links to the standards it follows, a summary table with each route's authentication, one entry per route with its parts in a fixed order, and the data flows that need several calls. The rules: `guideline:endpoint-specification`.

## Rationale

The split follows who reads each fact and how. A client, a generator of client code and a contract test read the wire contract, and need it machine-readable and complete on its own; a person or an agent implementing or reviewing the endpoint needs its meaning, storage and effects, which this engine keeps out of the wire contract so the contract stays what clients read. Giving each fact one home is the repository's rule for every fact (reference, don't restate), and the identifier shared between an operation and its entry joins the two without copying either.

A fixed order of sections and of parts within an entry is what lets anyone read any service's endpoints without reorienting, and lets a reviewer see at a glance which part is missing. Allowing a first pass to mark storage `TBD` keeps the contract defined from what clients need rather than from the store's shape, and the precision test still requires every `TBD` to be settled or raised before ratification (`guideline:technical-design` § The precision test).

**When to revisit:** when a contract style other than HTTP needs specifying, such as an event contract with its own description format; when the description format chosen stops being the one tools for the product's stack read.

## Options Considered

### A contract file and a semantics document per group of resources (chosen)

**Advantages**

- The wire contract is machine-readable and complete, so tools can check and generate from it.
- Every fact has one home; the shared operation identifier joins them.
- A fixed order makes every service's endpoints read the same way.

**Disadvantages**

- Two files to keep in step for each group; a renamed route touches both.

### One prose document per group of resources

**Advantages**

- One file to read.

**Disadvantages**

- The wire contract cannot be checked or generated from.

### An annotated API description only

**Advantages**

- One machine-readable file.

**Disadvantages**

- Storage, conditions and effects would go into extension fields or free text, where no fixed order holds them.

## Consequences

- Part 7 of a design holds, for each group of resources, a contract file and a semantics document.
- A route entry names its concurrency guard (`guideline:concurrency-control-by-write-origin`) beside its writes.
- The envelope and the error vocabularies it uses come from the http-apis standard module, cited by the semantics document's links.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
