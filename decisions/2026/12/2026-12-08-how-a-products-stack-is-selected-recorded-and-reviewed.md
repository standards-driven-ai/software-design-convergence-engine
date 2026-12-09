---
decision_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca
decision_slug: 2026-12-08-how-a-products-stack-is-selected-recorded-and-reviewed
title: "How a product's stack is selected, recorded and reviewed"
record_schema_version: 1
scope: repository
decided_on: 2026-12-08
concerns: [standards-packages]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-08, stated_at: "2026-12-08T22:11:32Z"}
related_records:
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
  - {record_kind: decision, record_uuid: b5fd20a5-193c-4eb4-b9c4-388072bca904, record_title: "Software Design's side of its boundaries"}
---

# How a product's stack is selected, recorded and reviewed

## Challenge Statement

Selecting a product's stack belongs entirely to this engine (`decision:2026-11-27-design-boundary`), and implementation applies the standards for the stack a design names. Until now nothing said how a stack is chosen, what the choice rests on, where it and its reasons are recorded, or how anyone later tells a poor choice from one that was simply outgrown. The provider, the client platform and the operational store are hard to change once a product is built on them, so a poor choice costs a rebuild.

Leaving it to each session does not leave it open; it hands it to whatever is popular. In experiments run on 2026-12-08, independent sessions given only a list of layers and a closed list of choices for each chose the same kind of technology for 92% of layer choices, and the stores they chose were relational, PostgreSQL most often, never DynamoDB. Asking each session to weigh the options layer by layer did not change that. Given a written standard with a default and conditions per layer, agreement rose to 99%, and sessions followed the standard even where it was wrong: they put a small documentation site on a host at 3 to 8 dollars a month because the standard named it, where every session without the standard chose a free host. The popular answer is rarely the best one for a given product, and a written standard is followed whether it is right or not.

Two of the inputs a selection needs, a product's targets and its running-cost ceiling, have no home, and no record defines a signal that a stack choice turned out poor.

## Decision

- **The method is a Design guideline, `guideline:stack-selection`, and selecting it is a choice the group makes.** A group selects its stack-selection method when it initializes this engine, as the standard that fills the engine's slot `stack-selection-method`; this guideline is the method wherever no other is selected.
- **A product's stack is part of its system's technical design** (`pattern:technical-design-parts` § Shape, part 25), ratified with it. Onboarding a product creates the design's first version, holding the stack, before any use case is designed; a product that already has a stack is judged for fit as if new.
- **The weighing is done once, in each layer's standard.** The advantages and disadvantages of each option for a layer are the Options Considered of the Decision behind that layer's standard; a session applies the outcome (closed questions, conditions, a default, an order of preference per posture) and does not weigh again for one product.
- **Layers are one registered list**, `registry:stack-layers`: a layer is a slot of this engine's selection, a stack bundle is a filled set of layers, and the list includes language, framework and the outside services a product uses.
- **Nine inputs, each asked as a closed question**, never assumed (`guideline:stack-selection` § Inputs). A product's targets, run-cost ceiling, load and time to first version are recorded by Software Product beside the product's posture. The group's standing choices (provider, shared services, who builds and runs things as roles, existing systems, tolerance for a vendor ending a product) are recorded as workspace Decisions, the home already ruled for a workspace's own rulings, each with its own review triggers.
- **A paid option is never selected over a free one** unless it offers value meaningful to the group and worth its cost from the group's perspective, recorded at selection.
- **Another agent reviews the selection** against the inputs, for each hard-to-reverse layer, before it is put to the member.
- **One question to the member** (apply, or walk through); a preference reaches one product, the group, or everyone, as its holder decides; a choice against the recommendation is recorded as a departure with its predicted consequence.
- **A poor selection is one where, given the inputs written down at selection time, the choice was sub-optimal.** A stack review is opened by the triggers the guideline lists, answers first whether the member departed from a recorded recommendation, names every cause with the home of its lesson, and answers separately whether the stack should change. Each poor selection writes a backlog item in the home of its lesson and adds a case to the layer standard's case bank.
- **A recommendation is applied for general users without the walk-through offer** only once its layer's standard passes blind runs on a case bank that includes boundary cases answered by someone other than its author, and the first three real products pass the review at selection with no poor selection. More follows after launch (`backlog:stack-recommendation-bar-after-launch`).
- **One design hypothesis is recorded and tested only when a default turns on it:** agents work more safely on loosely coupled, narrowly constrained, single-responsibility, independent parts of a system (`backlog:test-whether-narrow-independent-parts-are-safer-for-agents`).

The rules in full: `guideline:stack-selection`.

## Rationale

Standards exist here because the alternative is not neutrality but convergence on the popular answer. Popular is rarely optimal for a particular product, and a written standard is followed even where it is wrong. Both facts point the same way: the group's deliberate choice must be written down so it is the one applied, it must be well formed and well set, and something must guard against a standard that is consistently wrong. The ruling is built around those three needs.

Writing the choice down is the guideline and the layer standards. Weighing once per layer, in a Decision, puts the reasoning where it can be ratified, tested and improved, and gives every session the same outcome; asking each session to weigh reproduced the popular answer. A stack recorded in the technical design sits beside the infrastructure, quality targets and capacity and cost it explains, and is ratified with them, so no new record kind is needed; a Decision per product would put a single product's choice in a record kind that binds standards. A fixed stack per project shape is simpler but wrong in its premise: budget, load and posture determine a stack more than shape does, so the two bundles first wanted (a content site and an app) are kept as filled sets of layers that the method selects when the inputs fit. Making the method a selection made at initialization lets a group that selects differently do so without forking the engine, while every product of one group still follows one method.

Keeping the standard well set is the inputs and the cost rule. Inputs asked as closed questions, never assumed, are what make a later review possible: a selection can only be judged against what was written down. The cost rule addresses the one failure the experiments showed plainly, a paid option chosen because a standard named it; requiring the value to be recorded turns that from a silent default into a visible decision.

Guarding against a consistently wrong standard is the review at selection, the bar before general users, and the case bank. The review is done by an agent that reads the inputs rather than the standard, so it does not share the standard's blind spots, and in the experiments every agent asked the question caught every planted misfit. A blind second selection under the same standard would only reproduce the standard's answer. The bar measures fit, not agreement, because sessions agree on wrong answers as readily as on right ones.

The revisit rule needs "poor" defined, or every stack change looks like a failure of selection. Defined against the inputs written down at the time, and with the member's own departures asked about first, review sessions in the experiments matched the expected answer on every story; without the departure question, every session blamed the selection for a member's own choice. Separating the cause from the question of whether to change keeps a sound choice that was outgrown from being counted against the standard.

The workspace Decision is the home for the group's standing choices because it is already the ruled home for a workspace's own rulings, and a provider is a fact about the group, stated with its reason; an interim form would be a second home to migrate from. A group's selection of standards cannot hold it: a provider is not a standard.

The agent-safety hypothesis is a general claim about how a system is divided, not about one store: shared data defined once and used by many consumers lets one change reach many use cases, where per-service data with only the needed fields copied asynchronously keeps a change within a few use cases and a small context. It is plausible and untested, so it is recorded and tested when a default would turn on it, not cited as a reason before.

**When to revisit:** when a review finds the method itself (not a layer standard) produced a poor selection; when the case bank's pass rate for a layer standard falls after a change; when groups select a different stack-selection method; when a product's needs repeatedly fall outside `registry:stack-layers`; when the hypothesis test runs.

## Options Considered

### Method: a Design guideline, selectable at initialization, with the stack in the technical design (chosen)

The method is `guideline:stack-selection`, the default for the slot `stack-selection-method` a group fills when it initializes the engine; a product's stack and its reasons are a part of its system's technical design, created at onboarding.

**Advantages**

- Uses records that already exist: the technical design already has parts for infrastructure, quality targets, capacity and cost, design choices, and risks and accepted debt, so the stack's reasons, assumptions and departures sit beside what they explain.
- The stack is ratified with the design, by the same member, at the same time.
- A group that prefers another method selects it without forking the engine, and every product in that group follows one method.
- The two bundles first wanted survive as filled sets of layers the method selects when the inputs fit.

**Disadvantages**

- The design's first version now exists before any use case is designed, which changes when a design starts.
- Until the method is released as a module, there is nothing else to select (`backlog:stack-selection-as-a-selectable-module`).

### Method: a Decision per product records its stack

**Advantages**

- The reasons stand on their own, with options in full, in the form reasons are kept elsewhere.

**Disadvantages**

- This engine's Decisions bind standards and are ratified for every product; a product's stack binds one product.
- A new record kind would be needed in the workspace to hold it.

### Method: one fixed stack per project shape

**Advantages**

- Simplest to apply.

**Disadvantages**

- A project's shape does not determine its stack: budget, load and posture do, so two products of one shape would be forced onto one stack whatever their costs.

### Who weighs: once, in each layer's standard (chosen)

**Advantages**

- Followed exactly by different models in the experiments, so the group's choice is the one applied.
- The weighing is ratified once and can be tested and improved against cases.
- A preference becomes a testable claim in a standard, not a habit of a session.

**Disadvantages**

- A standard that is wrong is wrong everywhere, consistently; agreement is not fit.
- A standard's default tilts how sessions read its own conditions: in the experiments, one requirement was read as satisfiable under one default and not under the other.
- Each layer needs its standard written and tested before sessions can rely on it.

### Who weighs: each session, per product

**Advantages**

- No standards to write.

**Disadvantages**

- Sessions converge on what is popular, not on what the group chose.
- Nothing is written that can be tested or improved.

### Standing choices: a workspace Decision (chosen)

**Advantages**

- Workspace Decisions are already the ruled home for a workspace's own rulings; nothing new is created.
- A provider is a fact about the group, stated with its reason and options as any ruling is.
- It carries its own review triggers, and the provider is itself selected by this method and reviewed on its triggers.

**Disadvantages**

- This engine must read workspace Decisions as an input, which the guideline now says.
- Who builds and runs things must be recorded as roles and skills, never named people, which loses some precision.

### Standing choices: an interim rulings form until workspace Decisions are general

**Advantages**

- Lighter to write than a Decision.

**Disadvantages**

- A second home that later has to be migrated, for something whose home is already ruled.

### Standing choices: the group's selection of standards

**Advantages**

- The mechanism exists.

**Disadvantages**

- A provider is not a standard, so the selection would hold a fact it was not made for.

### Layers: one list shared with the engine's slots (chosen)

**Advantages**

- One list; the stack in the design and the standards in force cannot drift apart.
- Outside services (email, payments, observability, build and release, secrets) are layers like any other, so none is chosen outside the method.

**Disadvantages**

- The list must be kept in step with any change to how slots are named.

### Layers: a design vocabulary separate from the slots

**Advantages**

- Each list can change on its own.

**Disadvantages**

- Two lists that must agree, with nothing checking that they do.

### Cost: a paid option only for recorded value (chosen)

**Advantages**

- Stops the failure the experiments showed: a paid host chosen over a free one only because a standard named it.
- The value that justified the cost is on record, so a later review can test it.

**Disadvantages**

- One more thing to record at selection when a paid option is chosen.

### Cost: whatever the layer standard says

**Advantages**

- Nothing to add at selection.

**Disadvantages**

- A standard that names a paid option silently charges every product for it.

### Review: another agent checks the selection against the inputs (chosen)

**Advantages**

- In the experiments, every reviewer asked whether the stack could meet the inputs caught every planted misfit, with no false alarm.
- It reads the inputs, not the standard, so it does not share the standard's blind spots.
- Costs one agent run per product, for the hard-to-reverse layers only.

**Disadvantages**

- Only plain misfits were tested; a subtler one, such as a cost that breaks the ceiling only at the growth load, was not.

### Review: a blind second selection under the same standard

**Advantages**

- Checks that the standard gives one answer.

**Disadvantages**

- Shares the standard's blind spots; it is the right tool for testing a standard against its case bank, not for checking a product's selection.

### Review: none; rely on the revisit triggers

**Advantages**

- Cheapest.

**Disadvantages**

- A poor choice is found only after the product is built on it.

### Member: one question, preference at three reaches, departures recorded (chosen)

**Advantages**

- No guessing at the member's experience, which no record holds.
- A preference reaches exactly as far as its holder decides: one product, the group, or everyone.
- A departure recorded with its predicted consequence is not later blamed on the selection.

**Disadvantages**

- One more question for every member, including those who would never walk through.

### Member: detect experience and offer the walk-through only to those with it

**Advantages**

- Fewer questions for general users.

**Disadvantages**

- No record holds experience, and a wrong guess hides the choice from someone who wanted it.

### Revisit: the rule with its terms filled in (chosen)

A stack change with every input and the owner's terms unchanged, and no recorded departure, opens a review; a selection is poor only when the review finds it chose sub-optimally from the inputs written at the time, or did not follow the standard.

**Advantages**

- Separates a poor selection from a missed need, a technology used poorly, an owner's change and a member's own choice.
- Each lesson reaches the owner who can act on it.
- A product nobody proposes to change is still reviewed when a layer standard changes.

**Disadvantages**

- More to record at selection.
- A re-run on every live product at each release of a layer standard costs one run per product.
- The case bank's durable home depends on an evaluation protocol not yet ruled.

### Revisit: a stack change with posture, goals and budget unchanged means a poor choice

**Advantages**

- Short.

**Disadvantages**

- Blames the selection for a member's departure, which every session in the experiments did.
- Says nothing when a misfit is hidden by a service added to make up for it.

### Bar: fit on a case bank and the first three products (chosen)

**Advantages**

- Tests fit, not only agreement, against answers written by someone other than the standard's author.
- A stated bar, which can be raised (`backlog:stack-recommendation-bar-after-launch`).

**Disadvantages**

- Three real products take time, so general users wait for the recommendation to be applied without the question.

### Bar: agreement between blind runs alone

**Advantages**

- Cheap and available now.

**Disadvantages**

- Sessions agree on wrong answers as readily as on right ones.

### Hypothesis: test it when a default turns on it (chosen)

**Advantages**

- Tests the hypothesis where it would matter, and spends days of agent time only then.

**Disadvantages**

- Until tested, the hypothesis cannot be cited as a reason for any default.

### Hypothesis: test it now

**Advantages**

- Settles it.

**Disadvantages**

- Spends the cost before it is known to matter.

### Hypothesis: never test it and never cite it

**Advantages**

- Free.

**Disadvantages**

- A plausible reason about how to divide systems for agents stays unexamined.

## Consequences

- `guideline:stack-selection` and `registry:stack-layers` are added; `pattern:technical-design-parts` gains part 25, the stack; `guideline:technical-design` § Who decides points to the method and says onboarding creates the design's first version.
- `engine.yaml` declares the slot `stack-selection-method`; it becomes required, with a default module, when the method is released as a module (`backlog:stack-selection-as-a-selectable-module`).
- Software Product records a product's targets, run-cost ceiling, load and time to first version beside its posture; until a product has them, the session asks at selection and records them in the design.
- The operational-data layer standard waits for standards for modelling data in a key-value store (`backlog:operational-data-layer-standard`). Its direction: the ecosystem default is a serverless relational store that pauses when idle, and a group may select the key-value default as its standing choice.
- Defaults for the other layers the first products need are written as those products need them (`backlog:layer-defaults-for-the-first-products`).
- Per product, a selection costs one selection run, one review run and one question to the member; per layer, one standard and one Decision, written once.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
