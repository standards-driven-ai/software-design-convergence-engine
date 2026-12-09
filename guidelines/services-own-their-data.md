---
guideline_uuid: 7dcb0fbd-51e3-4b9a-815c-fca7d2543fc4
guideline_slug: services-own-their-data
title: "Each Service Owns Its Data; Others Receive Projections"
record_schema_version: 1
standing: active
related_records:
  - {record_kind: decision, record_uuid: c53fc8dd-3aef-429f-bd36-1ad811bf5e92, record_title: "Each service owns its stored data, and other services receive projections of it"}
---

# Each Service Owns Its Data; Others Receive Projections

How a design assigns its stored data to services so that any one change reaches few use cases. Read it before deciding where a record shape lives, or how a service gets data another service holds. Why: `decision:2026-12-08-each-service-owns-its-data`.

## One Owner per Shape

- Every stored item or record shape has exactly one owning service, and a small, known set of use cases reads and writes it, always in the same ways. The owner is recorded on the shape as a typed reference to the owning service, not named in prose; the field is not yet defined.

## Other Services Receive Projections

- A service that needs some of another service's data never reads the owner's store and never shares its table.
- It receives an asynchronous copy, a projection, holding only the fields it needs in the shape it needs, and it accepts the replication lag, typically about a second. A projection is neither the whole item nor the owner's shape.
- A projection is kept current from the owner's events, by a consumer the receiving service subscribes itself, under the rules for events and their consumers in `guideline:data-contracts-and-validation` § Events and messages.
- Duplicating data across services in this way is correct, not a defect: the owner's copy and each projection change for different reasons (`guideline:design-principles` § DRY of intent).

## No Shared Schemas

- A single table or schema that many use cases and services depend on is avoided. A change to one of its fields, a member's standing for instance, can then break processes, reports and feeds that other services own, and failures cascade.
- A part of a system that is loosely coupled, narrowly scoped and has one responsibility fits in a small working context, so whoever changes it, a person or an agent, reasons about a few use cases rather than every consumer of a shared schema.

## Choosing the Store

- How popular a data technology is says nothing about its fit; the store is the one the product's stack selection chose (`guideline:stack-selection`).
