---
backlog_item_uuid: 8f474e86-0c7c-468e-b3d5-bcf48a76a79f
backlog_item_slug: case-sets-not-yet-written
title: "Write the case sets and extensions the derivation reserves but does not yet hold"
record_schema_version: 1
scope: repository
backlog_item_status: open
categories: [gap]
discovered_on: 2026-12-08
discovered_by: "A Software Design session, 2026-12-08"
trigger: "A design has a unit that calls another service or a third party and waits for its answer, a route behind a gateway authorizer, a unit with a retry policy of its own, or a result returned in pages"
concerns: [vocabulary]
related_records:
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
---

# Write the case sets and extensions the derivation reserves but does not yet hold

## What

`pattern:deriving-required-test-cases` names four categories of unit it has no case set for yet, and escalates any unit that falls in one (§ When to Escalate: the case set or extension is not yet written):

- **An outbound integration client**: a unit that calls another service or a third party and waits for its answer.
- **A gateway authorizer**: the unit that authenticates a request before a route's handler is reached, and owns the refusal cases `pattern:case-set-api-endpoint-handler` leaves to it.
- **Retry and backoff**, an extension: a unit whose documentation declares a retry policy of its own.
- **Pagination**, an extension: a unit that returns a result in pages, or reads one from a paged query, with cases for each facet of the facet type `paging-style`, `paging-style-cursor` and `paging-style-limit-offset` (`guideline:data-contracts-and-validation` § When a List Is Paged by Cursor, § When a List Is Paged by Limit and Offset).

Category: gap.

## Why It Matters

Until each is written, a design whose unit falls in one of these categories escalates, so the unit's cases wait on a ruling rather than being derived, and two designers who rule separately can give the same unit different cases.

## Context to Resume

- **Defined target:** each written as a `test-case-set` pattern (`registry:pattern-types`) in the form of the case sets already held: Applies To, base cases, each with a UUID and a permanent identifier, variants with their selection rule, extensions, acceptable survivors, an example and a conformance question. Each extension states its trigger as a documented property, never one inferred from code. The derivation's step 1 and step 3 then name them, and its escalation for a case set not yet written no longer applies to them.
- **Known gap meanwhile:** a unit in one of these categories is escalated (`pattern:deriving-required-test-cases` § When to Escalate), and its specification is not written until the escalation is answered.
- The gateway authorizer is needed only once a product authenticates its callers; until then routes declare `authentication: unauthenticated` (`pattern:case-set-api-endpoint-handler` § Authentication Declaration).
- The decision that set up the case sets: `decision:2026-12-08-test-cases-are-derived-from-case-sets`.

## Intended Shape

Four `test-case-set` patterns, each backed by a Decision, cited from the derivation's steps 1 and 3 and from the case sets whose extensions name them.
