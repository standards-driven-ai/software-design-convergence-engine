---
guardrail_uuid: 82dc4db6-7156-4085-b52a-41d6eeb0261e
guardrail_slug: design-explicit-interfaces
title: "Design Explicit Interfaces"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: guideline, record_uuid: 8cb7d5e0-a5d0-4a76-a970-39c1e67c7c77, record_title: "Interfaces and Naming"}
---

# Design Explicit Interfaces

Check C5 of `guideline:design-checks`. Does every responsibility's input and output, and every contract, name its fields rather than pass an opaque aggregate for a known field set?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **No opaque aggregate.** No responsibility's inputs or outputs, and no contract, use an opaque aggregate where the field set is known (`guideline:interfaces-and-naming` § Explicit interfaces).
- **Open inputs say so.** An aggregate is used only for a genuinely open or uniform input, and the interface says so.
- **Never applied by the session that drafted the design** (`guideline:design-checks` § Who runs a model-run check): the reviewer is a second agent, a different model, or a closed question.

## Findings

Per `pattern:review-findings`. An opaque aggregate standing in for a known field set is `violation`, naming the interface; an aggregate whose openness the standards do not settle is `escalation`.
