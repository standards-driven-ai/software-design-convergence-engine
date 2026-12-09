---
decision_uuid: 4f2070d7-d1b0-436f-9630-8da240928a15
decision_slug: 2026-11-27-taking-in-a-use-case
title: "Design takes in a use case that meets its intake requirements, whoever made or supplied it"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [session-conduct]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Design takes in a use case that meets its intake requirements, whoever made or supplied it

## Challenge Statement

Every technical design starts from a `use-case` result. The shared `use-case` definition, `0.1.0`, is still to be written in the standards repository; until it exists, nothing says what Design may accept. A person may also write and supply a use case directly, and a supplied result records who supplied it. Designing from an incomplete use case forces the design to invent requirements, which this engine's standards rule out: a behaviour found with no specification is a gap to propose to its owner, never something to test into existence (guide *testing-practices* § Behaviour Is Specified Before It Is Tested, read 2026-11-27).

## Decision

Design takes in a `use-case` result from any maker or supplied by a person, a gap reported by implementation, or a request that does not come from product requirements. Until the shared definition replaces them, a use case is accepted only when it meets six intake requirements, checked in the fixed validation order; one that fails is returned naming what it misses, never repaired silently, and Design answers each question from its records before asking the use case's owner. The intake requirements and rules: `guideline:boundaries-and-intake` § Taking In a Use Case.

## Rationale

A design is only as precise as its input. Use cases are Design's main input, and each requirement on them serves the precision test (`decision:2026-11-27-what-design-produces`): numbered, sourced criteria are what test specifications cite, and they map to the design through the responsibilities it defines. Stating intake as requirements now, rather than waiting for the shared definition, lets Design work from supplied use cases immediately and defer to the definition when it lands; for a short time the two may differ, which deferring to the definition resolves. Waiting instead would leave Design unexercised and on the critical path of everything after it.

Rejecting rather than repairing keeps requirements with their owner: a design that quietly fills a gap in a use case has invented a requirement, and every implementation then builds it. A point the use case leaves open becomes an open question in the design for the same reason.

Use cases are not the only reason a design changes. When an implementation finds a gap the design missed, Design fixes the gap and, in the same change, updates its standards so the same kind of gap is not missed again; fixing the design alone would let the next design repeat it. Work that does not come from product requirements, such as tech debt, also needs a way in, so it comes as a direct request. A kind of input not foreseen here is added when it first arrives, rather than guessed at now. A supplied use case records its supplier by member UUID, which identifies who to ask without placing personal data in an engine's records.

**When to revisit:** when the shared `use-case` definition is ratified (this list is then replaced by a reference to it); when the kernel's supplied-result mechanism names the origin field; when the kernel request record is built (this Decision then cites it).

## Options Considered

### Intake requirements now, replaced by the shared definition later (chosen)

Design states its own intake requirements until the shared `use-case` definition replaces them: a use case must carry its identifier, its actors and the outcome they seek, numbered acceptance criteria that are testable and sourced, the feature elements it covers, its constraints and exclusions, and its origin. A use case that misses one is returned naming what it misses; one that passes but leaves a point open gets an open question in the design.

**Advantages**

- Design can take in supplied use cases before the definition exists.
- Every requirement serves the precision test, so a use case that passes intake can be designed without invention.
- Gaps reported by implementation and requests from outside product requirements have a defined way in.

**Disadvantages**

- For a short period the requirements and the definition may differ; resolved by deferring to the definition.

### Wait for the shared definition

**Advantages**

- One home for the intake rules from the start.

**Disadvantages**

- Design cannot be exercised until then, and it sits on the critical path of everything after it.

### Repair an incomplete use case in Design

**Advantages**

- Work never waits on the use case's owner.

**Disadvantages**

- Design invents requirements, which every implementation then builds.
- The owner of the use case never learns what was missing.

## Consequences

- When the shared definition is ratified, this Decision is revised to cite it and the list above is dropped.
- A supplied result records its supplier by a member UUID reference, which is not personal data. The field's exact shape waits on the kernel's supplied-result mechanism.
- A gap report changes both the design and Design's standards, so the same kind of gap is caught next time.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
