---
decision_uuid: 462e2e4b-ba64-4a17-9449-8720eee403f3
decision_slug: 2026-12-09-design-checks-are-guardrails-and-the-stack-selection-steps-are-patterns
title: "Design's checks are guardrails, and the stack-selection method's steps and records are patterns"
record_schema_version: 1
scope: repository
decided_on: 2026-12-09
concerns: [guardrails, repository-structure]
ratified: {member_uuid: d34b098e-07cd-4331-9010-6bf509f0f0dc, capability: ratify-decision, ratified_on: 2026-12-09, stated_at: "2026-12-09T11:05:00Z"}
related_records:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
  - {record_kind: decision, record_uuid: a4f54e25-8cfd-4a6d-8c77-76860e09cfca, record_title: "How a product's stack is selected, recorded and reviewed"}
  - {record_kind: decision, record_uuid: 85479847-c702-4872-a8d2-634cf8d8669a, record_title: "A technical design is precise enough that independent implementers fulfil the same responsibilities, layers and call graph"}
---

# Design's checks are guardrails, and the stack-selection method's steps and records are patterns

## Challenge Statement

The kernel rules that a pattern states one shape to apply and a guideline guides a choice, and that a standard holding both is split (the kernel's `decision:2026-12-08-a-pattern-states-a-shape-and-a-guideline-guides-a-choice`). The maintainer ruled on 2026-12-09 that standards are to favour patterns, keep guidelines for judgement, and carry checks as guardrails. Three of this engine's standards held content of the wrong kind:

- `guideline:design-checks` held the eleven checks a design passes (C1–C11) as a table. Each is one narrow question with its checklist, the definition of a guardrail, yet nothing could select or run it as one.
- `guideline:stack-selection` was mostly steps and record shapes applied as stated: the inputs asked, the layered evaluation, the review at selection, the recommendation, onboarding and the stack review. A check could not ask a closed question of any of them while they sat in prose among the judgements.
- `guideline:technical-design` § Who decides named the report every implementation session writes on the feedback path, tagged three ways, but gave it no shape; the implementation engine restates the same report in prose.

No technical design exists yet, and no path is ruled for where one lives in this repository.

## Decision

- **Each design check is a guardrail of this engine,** one per check: `guardrail:design-intake` (C1) to `guardrail:design-precision` (C11). `guideline:design-checks` keeps the ids, the kind of each check, who runs a model-run check, re-runs, hand-off and logging, and cites the guardrails. C11 uses the blind-reading pass, with reader instructions to derive the inventory, layers and call graph.
- **The guardrails are selected once technical designs have a surface,** and each rule-based one (C1–C4, C7, C8) once its code exists, since rule-based checks are never run by hand (`backlog:select-the-design-check-guardrails`, `backlog:mechanize-design-checks`).
- **The stack-selection method's steps and records are patterns:** `pattern:stack-selection-inputs` (question-set), `pattern:layered-stack-evaluation`, `pattern:stack-review-at-selection`, `pattern:onboarding-a-product-stack` and `pattern:stack-review` (repeatable-procedure), and `pattern:stack-recommendation` (data-shape). The guideline keeps which method applies, whose weighing holds, the cost judgement, how far a preference reaches, the cause table and what a poor selection is. What a selection leaves in the design has one home already, `pattern:technical-design-parts` § Shape, part 25, which the guideline cites.
- **The feedback path's report is `pattern:undecided-choice-report`** (data-shape); who rules for each home stays in `guideline:technical-design` § Who decides.
- **The kernel's `guardrail:standard-form` is selected** over this engine's guidance, `patterns/**` included, so a guideline that states a shape or a pattern that guides a choice is found when it is written.

## Rationale

A check stated as a guardrail is a record the review battery can select and run, with its question, checklist and finding classes in one place; a row of a table is a reminder someone must turn into a check each time. One guardrail per check keeps each question narrow, lets each be selected over its own surfaces, lets each rule-based one be replaced by code on its own, and keeps the C-numbers other records cite. Selecting them now would run eleven reviewers over every change to this engine's own standards, where there is nothing for them to read, and would put rule-based checks in an agent's hands against `decision:2026-11-27-design-checks`; so the records exist now and selection waits on a surface and on code.

The stack-selection steps carry no weighing of their own: the weighing is the layer standard's, and the steps only order and apply it. Under the kernel's test they are patterns, and as patterns each can carry its example and, where a shape allows, a closed conformance question. The cause table stays in the guideline because it maps a condition to a ruling, a choice the guideline states, and the judgement of what makes a selection poor rests on it.

The feedback report is written by every implementation session and read by whoever rules; a stated shape lets reports from different sessions be de-duplicated and routed without reading prose. Its homes stay in the guideline's table, so the vocabulary has one home.

**When to revisit:** when technical designs gain a home (then select the guardrails); when the stack-selection method is released as a standard module (`backlog:stack-selection-as-a-selectable-module`), which takes these patterns with it; when the kernel registers a form for decision tables or a kind for checklists that fits the cause table or the checks better.

## Options Considered

### One guardrail per check, patterns for the stack-selection steps (chosen)

Each check becomes its own guardrail; each applied step list or record shape becomes a pattern; the guidelines keep judgement and cite them.

**Advantages**

- Each check is selectable, runnable and replaceable by code on its own, with its findings classed in one place.
- Each pattern carries an example and, for shapes, a closed question a check can ask of each instance.
- The guidelines shrink to the judgements, which is what a guideline is for.

**Disadvantages**

- Eleven guardrail records and six patterns to keep, where there were two guidelines.
- The guardrails do nothing until selected, so the gap stays open until designs have a home.

### One general guardrail for all eleven checks

A single guardrail whose checklist holds every check.

**Advantages**

- One record and one reviewer.

**Disadvantages**

- Mixes rule-based checks, which must run in code, with model-run ones, which need a second agent; C11 needs two readers, which a checklist pass does not give.
- A finding cannot be selected or waived per check.

### Move the checks to a registry

The C1–C11 table as a registry of check ids with their per-value data.

**Advantages**

- Keeps the table whole, with no new kind of record in this engine.

**Disadvantages**

- A registry entry is not run by the battery; the checks would stay reminders.

## Consequences

- `guidelines/design-checks.md` lists the checks by guardrail; the guardrails sit in `guardrails/`, unselected until `backlog:select-the-design-check-guardrails`.
- `guidelines/stack-selection.md` cites six patterns; `guidelines/technical-design.md` cites `pattern:undecided-choice-report`.
- `.engine-review.yaml` selects `standard-form` over guidance, and its guidance surface takes in `patterns/**`.
- The implementation engine can cite `pattern:undecided-choice-report` in place of its prose once citations between engines are settled.

## Authors and Contributors

- **Authors:** `d34b098e-07cd-4331-9010-6bf509f0f0dc`
