---
pattern_uuid: 66b80629-032f-404e-80da-17bff2dc737c
pattern_slug: technical-design-parts
title: "The Parts of a Technical Design"
record_schema_version: 2
scope: repository
standing: active
pattern_type: data-shape
governed_by:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: decision, record_uuid: 04659aa6-4951-434a-bc83-694b04da7051, record_title: "A design derives each unit's test cases from one case set, its variant and its extensions, into unit and integration specifications"}
related_records:
  - {record_kind: guideline, record_uuid: 57d55eb8-6170-4b45-94ae-a8dd24bfde3d, record_title: "Design's Boundaries and Intake"}
---

# The Parts of a Technical Design

## Applies To

A technical design, the result this engine produces: the parts it holds, in order, which the designer writes and implementation, the design checks and the reviewer of a design read. How a design is made, who decides what, and how its test cases are written: `guideline:technical-design`. Why a design holds these parts: `decision:2026-11-27-what-design-produces`.

## Shape

A design of the system holds these parts, in this order, each present or stated as not applicable with a reason:

1. **Its inputs.** Each use case, by result reference, and the acceptance criteria covered (`guideline:boundaries-and-intake`).
2. **Responsibilities.** Each named kind of work, defined once and assigned to one layer (`guideline:design-principles`). Use cases map to the design through these responsibilities. Each is an instance of a type from the registry of responsibility types (`backlog:define-responsibilities`), with the parameters that express its case.
3. **The responsibility inventory.** The responsibilities each use case calls for, down to the lowest level each needs; for each: its type and parameters, its layer (`registry:function-layers`), what it takes and returns, the typed errors it raises, and its call edges, and its language-neutral id (`guideline:function-layers`, `guideline:interfaces-and-naming`). A function's spelling and parameter order are not specified: they shift by language, and are the stack adapter's. Cross-cutting responsibilities are designed once, in the factories' designs.
4. **Execution order and timing that carry behaviour**, stated, not implied by structure: the order of effects, failure precedence across several effects, and every Design row of `guideline:technical-design` § Who decides that a use case touches, concurrency included.
5. **Where managers sit.** Transaction, error and retry handling, named on the use-case function that holds them.
6. **Data.** Record shapes, their owner, schema version, and what is derived rather than stored (`guideline:data-contracts-and-validation`).
7. **Contracts.** Every external contract (HTTP endpoints, events, messages, component props, template variables), written contract first.
8. **Validation.** For each boundary, the rules in their fixed order and the typed error each failure raises.
9. **User experience and interface**, where the use case has one: screens and states, interaction, keyboard and focus, and how a supplied visual identity is realized in software (`guideline:boundaries-and-intake`).
10. **Infrastructure.** What the infrastructure is: the platform resources the system runs on, how each is configured, and how they connect, stated without naming any infrastructure-as-code tool. Its code is generated when the design is implemented (`guideline:boundaries-and-intake`).
11. **A migration plan**, when the design changes persisted data: the pattern, steps, order against deploys, data invariants, how to verify and when to stop, stated so the run needs no judgment. A design may name the pattern and target state and defer the rest until implementation is scheduled; it is then staged as pending the migration.
12. **Test specifications.** Language-neutral test cases, as data with ids (`guideline:technical-design` § Test cases), with every detail needed for a convergent implementation: for each responsibility, the positive and negative cases its layer requires, each citing the acceptance criterion it proves; integration tests where the truth lives in an engine such as a datastore or broker. A test added to fix a bug is added to this list.
13. **Deferred scope**, each item with its defined target, the trigger that reopens it and the gap meanwhile.
14. **Open questions**: every point the inputs and standards do not settle, never filled by invention.
15. **System context.** The system's boundary: the actors and outside systems it deals with, and every interface that crosses the boundary, each pointing to its contract in part 7.
16. **Quality targets.** Each quality criterion of the use cases designed, and each quality the system as a whole must hold (availability, latency, throughput, accessibility and the like), as a measurable target, with the responsibilities, limits and choices by which the design meets it and how it is measured.
17. **Capacity and cost.** The expected load and its growth, the resources each part of the system needs at that load, and what drives the cost of running it.
18. **Dependencies and their failures.** Each outside system, platform service and named package the system relies on: what it is relied on for, how it can fail or be unavailable, and what the system then does (time limits, retries, degraded behaviour, the error raised), consistent with the managers of part 5.
19. **Security and privacy.** The trust boundaries and the assets each protects; for each boundary, the threats in every category of a named threat model (STRIDE by default: spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege), each answered by a responsibility, a contract rule or a stated acceptance of the risk; who may do what, enforced in the handler; and every kind of personal data held, with its purpose, where it is stored, how long it is kept and how it is deleted.
20. **Observability.** The logs, metrics and traces the system emits, with their fields, and the conditions that raise an alert, each tied to a quality target of part 16 or a failure of part 18. Internal error details go to logs, never to a client.
21. **Rollout and rollback.** How a change to the system reaches production without breaking what runs: the order in which parts are released, how old and new versions coexist meanwhile, any switch that turns new behaviour on, and the condition and steps for rolling back. Persisted data is the migration plan's (part 11).
22. **Design choices.** Each significant choice the design makes that the standards do not already make, with the alternatives weighed and why the chosen one wins. A choice that should bind other designs is raised as a Decision instead.
23. **Risks and accepted debt.** Known risks to the design's targets, and any debt it takes on knowingly, each with what would retire it.
24. **Glossary.** Each term of the domain the design uses, defined once, named by the naming rules.
25. **Stack.** For each layer of `registry:stack-layers`: the choice (or none), the inputs it rested on, the rule that produced it, the assumptions that must stay true (as numbers where the inputs give numbers), any value that justified a paid option over a free one, the outcome of the review at selection, and any departure from the recommendation with its predicted consequence (`guideline:stack-selection` § The Record a Selection Leaves). Written in the design's first version, when the product is onboarded.

The parts keep their numbers, so a later standard that cites a part by number stays correct; parts are added at the end.

## Example

The outline of a design of a single use case, a member checking whether a purchase is affordable, with each part's heading and one line of what it holds:

```markdown
# Technical design: purchase affordability

1. Inputs: use case `check-affordability` (result reference), criteria AC1 to AC4
2. Responsibilities: decide-is-affordable (decide), read-account-balance (read), report-affordability (respond)
3. Inventory: decide-is-affordable, atomic, takes balance and price, returns is_affordable, raises none, called by check-affordability
4. Execution order: the balance is read before the decision; no concurrent writes
5. Managers: the error manager on check-affordability
6. Data: account balance, owned by the accounts store, schema version 1; is_affordable derived, never stored
7. Contracts: GET /accounts/{account_id}/affordability?price=…
8. Validation: price present, a decimal, positive; else InvalidPrice
9. User experience: not applicable, no interface (the use case has none)
10. Infrastructure: one function behind an HTTP endpoint, reading one table
11. Migration plan: not applicable, no persisted data changes
12. Test specifications: UT-1 to UT-6 in the unit specifications, IT-1 and IT-2 in the integration specification for reading the balance, each citing AC1 to AC4 and its case identifiers
13. Deferred scope: currency conversion, target and trigger stated
14. Open questions: none
15. System context: the member's client and the accounts store
16. Quality targets: 95th-percentile latency under 200 ms, measured at the endpoint
17. Capacity and cost: 100 requests a minute, one table read each
18. Dependencies: the accounts store; unavailable gives StoreUnavailable after one retry
19. Security and privacy: the member may read only their own account, enforced in the handler; no personal data stored
20. Observability: a log line per request with account_id and outcome; alert on StoreUnavailable rate
21. Rollout and rollback: released behind no switch; rollback redeploys the prior version
22. Design choices: none beyond the standards
23. Risks and accepted debt: none
24. Glossary: affordable, a price at or below the balance
25. Stack: as the accounts service's design records it; this use case adds no layer
```

## Conformance Question

> Does the design hold each of the 25 parts, in order, each present or stated as not applicable with a reason?
