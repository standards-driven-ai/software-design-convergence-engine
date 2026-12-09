---
guardrail_uuid: 732804ae-fa70-41f6-a7b4-77eab38ba834
guardrail_slug: design-completeness
title: "Design Completeness"
record_schema_version: 1
standing: active
review_pass: checklist
governed_by:
  - {record_kind: decision, record_uuid: 027bef80-9e39-47fd-985b-fe5b15608880, record_title: "A technical design passes its checks before it is offered for ratification"}
enforces:
  - {record_kind: pattern, record_uuid: 66b80629-032f-404e-80da-17bff2dc737c, record_title: "The Parts of a Technical Design"}
---

# Design Completeness

Check C2 of `guideline:design-checks`. Does the design hold every part of a technical design, each present or stated as not applicable with a reason?

## Checklist

- **What is reviewed:** every technical design the change adds or changes, whole, with the standards it cites. A change that holds no technical design has nothing to review.
- **Every part.** Each part of `pattern:technical-design-parts` § Shape is present, or stated as not applicable with a reason.
- **Carried out in code, never by hand.** A rule-based check: a hybrid guardrail whose plan settles every item in code and asks no question (the kernel's `guideline:engine-guardrails` § The Home), built by `backlog:mechanize-design-checks`. It is selected once that code exists; until then no agent applies this checklist by hand (`guideline:design-checks` § Rule-based checks are tools).

## Findings

Per `pattern:review-findings`. A missing part, or one marked not applicable with no reason, is `violation`, naming the part by number.
