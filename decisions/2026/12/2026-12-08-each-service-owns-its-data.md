---
decision_uuid: c53fc8dd-3aef-429f-bd36-1ad811bf5e92
decision_slug: 2026-12-08-each-service-owns-its-data
title: "Each service owns its stored data, and other services receive projections of it"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [repository-structure]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T16:16:50Z"}
---

# Each service owns its stored data, and other services receive projections of it

## Challenge Statement

A design of several services decides, for every record shape, which service keeps it and how any other service that needs its values gets them (`pattern:technical-design-parts` § Shape, part 6). No standard of this engine said so. One designer would give two services one shared table; another would have a service read its neighbour's store; a third would copy values by events. The three designs differ in their contracts, their failure modes and the number of use cases a change to one field reaches, and the difference shows only once data persists.

## Decision

Every stored record shape has one owning service, read and written by a small, known set of its use cases. A service that needs some of another's data never reads the owner's store or shares its table: it keeps a projection, an asynchronous copy holding only the fields it needs in its own shape, fed by the owner's events, and accepts the lag. Duplicating data this way is correct. The store is the one the product's stack selection chose. The rules: `guideline:services-own-their-data`.

## Rationale

Ownership follows what changes a thing (`decision:2026-11-27-design-principles`). A record shape changes with the use cases of the service that writes it, so that service owns it; a projection changes with the use cases of the service that reads it, so the reader owns that. A shared table joins both cadences: a change to one field, made for one service, can break the processes, reports and feeds of every other service that reads it, and failures cascade across the boundary the services were meant to hold.

Narrow ownership also keeps each part small enough to reason about whole. Whoever changes a service, a person or an agent, needs in view only the few use cases that touch its shapes, not every consumer of a shared schema; that agents are more reliable in such a context is a hypothesis this engine has not yet tested (`backlog:test-whether-narrow-independent-parts-are-safer-for-agents`). The price is duplication and the lag of event delivery, both accepted: the copies change for different reasons, so DRY of intent says they are not one thing (`guideline:design-principles` § DRY of intent), and a use case that cannot accept the lag is a reason to state a synchronous call as a design choice (`pattern:technical-design-parts` § Shape, part 22), not to share a store.

**When to revisit:** when a use case cannot accept a projection's lag and no synchronous call would serve it; when projections in a product multiply until keeping them current costs more than the coupling they avoid.

## Options Considered

### One owner per shape; others keep projections fed by events (chosen)

**Advantages**

- A change to a shape reaches only its owner's use cases.
- A service's failure stays inside it: a reader keeps serving from its projection while the owner is down.
- Each service fits in a small working context.
- Builds on the event rules already in force (`guideline:data-contracts-and-validation` § Events and messages).

**Disadvantages**

- Data is duplicated, and each projection needs a consumer and its tests.
- Readers of a projection see values as late as event delivery makes them.

### A shared table or schema

**Advantages**

- No duplication and no lag.

**Disadvantages**

- One field's change can break every service that reads it; failures cascade.
- Every change needs every consumer in view.

### A service reads the owner's store directly

**Advantages**

- No duplication; no consumer to write.

**Disadvantages**

- The owner's storage shape becomes a contract it cannot change alone.
- The reader fails when the owner's store does, and its access widens the owner's trust boundary.

## Consequences

- A design names each shape's owner, and each projection with the events that feed it.
- Every projection's consumer takes the event consumer case set (`pattern:case-set-event-consumer`).
- Synchronous calls between services, where a design needs one, are a design choice stated in the design; no standard governs them yet.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
