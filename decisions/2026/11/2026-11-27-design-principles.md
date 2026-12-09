---
decision_uuid: f4b89f54-64ec-4117-8323-3c816bca766c
decision_slug: 2026-11-27-design-principles
title: "Designs separate responsibilities by owner, share by intent, and build only what a confirmed need requires"
record_schema_version: 1
scope: repository
decided_on: 2026-11-27
concerns: [documentation]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
---

# Designs separate responsibilities by owner, share by intent, and build only what a confirmed need requires

## Challenge Statement

A design is a long series of trade-offs: where a responsibility lives, when two things share code, what to build now and what to defer. Three principles in particular, least surprise, separation of concerns and DRY of intent, are to govern its designs. Without the principles stated here, each design session would weigh trade-offs by its own lights, and two sessions would decompose the same use case differently.

## Decision

A design follows these engineering principles: separation of concerns by responsibility and owner, DRY of intent rather than of content, least surprise, YAGNI with intent capture, the correct architecture over shortcuts with designs conforming to the standards, and vendor independence. The principles as a design applies them: `guideline:design-principles`.

## Rationale

Principles are what a design session falls back on when no specific standard covers a choice, so they decide whether two sessions resolve the same open choice the same way. Stating them as a standard lets a check cite one line rather than a judgment, so a reviewer can test a design against a stated line.

Least surprise carries the same reasoning that settled how tools are shaped: subcommands for different kinds of work and arguments for how the work is done, because nothing is gained by being strange or surprising. A design whose names and contracts behave as a reader expects needs no explanation and invites no misuse. Separation of concerns and DRY of intent are the two principles the layered architecture rests on: one gives each responsibility one owner, the other decides when two things share a home. YAGNI with intent capture keeps designs to confirmed needs without losing what was deferred. Preferring macro-services is strongly recommended when agents do the work, but it is a recommendation a project may elect against, and it does not apply to every stack, so it is stated as such. When no standard fits, a design raises the question rather than inventing a pattern in place, and the answer becomes a standard, so the same decision is not made twice; designs follow standards rather than precedents, because a standard is ratified and a precedent is only what happened before.

These principles are meant to be a shared, selectable standards package, possibly the default one, since they serve more than this engine. Homing them here first puts them in force for Design now; a shared package from the start would be the better home but would delay Design's first standards until the standards repository holds packages.

**When to revisit:** when a ratified design had to depart from one of these lines; when the shared standards repository holds packages. These principles are a shared, selectable standards package, which may also serve as the default; they are homed here until that repository exists. The principle that a design raises an unfitted choice to the ratifier, rather than inventing a pattern, is general beyond this engine and belongs in a shared package too.

## Options Considered

### This engine's own standard (chosen)

Design states these engineering principles as its own standard: separation of concerns by responsibility and owner, DRY of intent, least surprise, YAGNI with intent capture, the correct architecture over shortcuts with designs conforming to the standards, and vendor independence. Where no pattern or standard fits, the design raises the question to the ratifier rather than inventing one.

**Advantages**

- In force for Design now, every line stated in one guideline.
- Each design session resolves an uncovered choice by the same principles, and a check can cite the line.

**Disadvantages**

- Other engines needing the same principles would need them in a shared package, and moving them later means a second home for a while.

### A shared standards package from the start

**Advantages**

- One home for every engine that designs or builds software, and a natural default package.

**Disadvantages**

- The standards repository has no packages yet; this would delay Design's first standards.

### No stated principles; each design weighs its own trade-offs

**Advantages**

- Nothing to maintain.

**Disadvantages**

- Two sessions resolve the same open choice differently, so designs of the same use case diverge.
- A check has nothing to cite but judgment.

## Consequences

- Least surprise had no prior definition; its line in `guideline:design-principles` was drafted from the conventions for tools.
- When the shared standards repository holds packages, these principles move there and this Decision cites them.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
