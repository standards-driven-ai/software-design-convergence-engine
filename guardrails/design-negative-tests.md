---
guardrail_uuid: 0ad9cabc-6caf-47c4-91b6-209651947a9f
guardrail_slug: design-negative-tests
title: "Design Negative Tests"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
---

# Design Negative Tests

Check C7 of `guideline:design-checks`. Does every validation rule, authorization gate and documented error have a negative test specification?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Every failure path tested.** Every validation rule, authorization gate and documented error in the design has a negative test specification (`pattern:technical-design-parts` § Shape, part 12).
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. A rule, gate or error without a negative test specification is `violation`, naming it.
